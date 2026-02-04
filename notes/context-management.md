# Chat Context Management in OpenCode

## Overview

OpenCode manages chat context through a multi-stage pipeline that goes from storage → preparation → LLM. Here's the complete flow:

```
Storage
  ↓
Retrieve Messages
  ↓
Filter Compacted (hide old summarized messages)
  ↓
Insert Reminders & System Prompts
  ↓
Load Instruction Files (AGENTS.md, etc.)
  ↓
Convert to LLM Format
  ↓
Provider-Specific Normalization
  ↓
Send to LLM
```

---

## 1. Message Storage & Retrieval

**Storage Structure** (`session/message-v2.ts`):

- Messages stored at `["message", sessionID, messageID]`
- Parts stored separately at `["part", messageID]`
- Types: User, Assistant (with parts: text, tool, reasoning, file, etc.)

**Retrieval** (`session/message-v2.ts:644-658`):

```typescript
// filterCompacted() - Hides messages before last compaction
const msgs = await MessageV2.filterCompacted(MessageV2.stream(sessionID))
// Only returns messages AFTER the last compaction summary
```

This is the first line of defense - old compacted messages are filtered out before processing.

---

## 2. Context Injections

### A. System-Reminder Tags (`session/prompt.ts:579-596`)

On steps > 1, user messages get wrapped:

```typescript
if (step > 1 && lastFinished) {
  for (const msg of messages) {
    if (msg is newer than lastFinished) {
      msg.text = `<system-reminder>
The user sent the following message:
${msg.text}

Please address this message and continue with your tasks.
</system-reminder>`
    }
  }
}
```

**Purpose:** Helps AI stay focused on recent user input during multi-step tasks.

### B. Mode-Specific Reminders (`session/prompt.ts:1200-1338`)

**Plan Mode** (read-only):

```typescript
userMessage.parts.push({
  type: "text",
  text: `<system-reminder>
You are in PLAN MODE. You CANNOT modify files, use tools, or execute commands.
ONLY ask clarifying questions and create a detailed implementation plan.
</system-reminder>`,
  synthetic: true,
})
```

**Build Mode** (after switching from plan):

```typescript
// Informs AI it can now make changes and references the plan file
```

### C. Max Steps Prompt (`session/prompt.ts:608-615`)

When agent reaches step limit:

```typescript
...(isLastStep ? [{
  role: "assistant",
  content: MAX_STEPS_PROMPT  // "You have reached the step limit..."
}] : [])
```

**Forces final text answer instead of more tool calls.**

---

## 3. System Prompt Assembly

### Where It Happens (`session/llm.ts:67-97`)

```typescript
system.push(
  [
    ...(input.agent.prompt ? [input.agent.prompt] : SystemPrompt.provider(input.model)),
    ...input.system,
    ...(input.user.system ? [input.user.system] : []),
  ]
    .filter((x) => x)
    .join("\n"),
)
```

### Components:

**1. Agent-Specific Prompt** (`agent/agent.ts`):
Each agent has a `prompt` field with specific instructions.

**2. Provider-Specific Base Prompt** (`session/system.ts:18-25`):

```typescript
function provider(model) {
  if (isAnthropic) return PROMPT_ANTHROPIC
  if (isOpenAI) return PROMPT_BEAST
  if (isGemini) return PROMPT_GEMINI
  return PROMPT_ANTHROPIC_WITHOUT_TODO
}
```

**3. Environment Context** (`session/system.ts:27-50`):

```typescript
function environment(model) {
  return [
    `Model: ${model.name}`,
    `Working directory: ${cwd}`,
    `Git repo: ${repo}`,
    `Platform: ${platform}`,
    `Date: ${date}`,
    // File tree (disabled)
  ]
}
```

**4. User System Override** (`session/prompt.ts:605`):
Users can provide custom system prompts per message.

**5. Instruction Files** (`session/instruction.ts:166-190`):
Dynamically loaded based on directory hierarchy:

- `AGENTS.md` (project level)
- `CLAUDE.md`
- `CONTEXT.md`
- `~/.opencode/AGENTS.md` (global)

---

## 4. Context Compaction (Compression)

### When It Triggers (`session/prompt.ts:501-513`)

```typescript
if (lastFinished && (await SessionCompaction.isOverflow({ tokens, model }))) {
  await SessionCompaction.create({ sessionID, agent, model, auto: true })
  continue // Will compact next iteration
}
```

**Overflow detection** (`session/compaction.ts:30-39`):

```typescript
const count = tokens.input + tokens.cache.read + tokens.output
const usable = model.limit.input || contextWindow - outputLimit
return count > usable
```

### How It Works (`session/compaction.ts:92-193`)

1. **Create compaction assistant** (special "compaction" agent)
2. **Send summary request:**
   ```
   "Provide a detailed prompt for continuing our conversation above"
   ```
3. **AI summarizes** all previous context
4. **Create summary message** as new "user" message
5. **Mark old messages** as compacted (hidden from future LLM calls)
6. **Continue loop** with shorter context

**Result:**

```
Before: [User1, AI1, User2, AI2, User3, AI3]  ← 8000 tokens
After:  [Summary(1-4), User3, AI3]            ← 2000 tokens
```

### Background Pruning (`session/compaction.ts:49-90`)

After each loop iteration:

- Protects recent 40K tokens of tool calls
- Marks old tool outputs with `time.compacted` timestamp
- Shows "[Old tool result content cleared]" in UI
- **Never prunes:** `skill` tool outputs

---

## 5. Message Format Conversion

### To LLM Format (`session/message-v2.ts:438-609`)

`MessageV2.toModelMessages()` converts internal parts to AI SDK format:

**Text parts:** → `{ type: "text", text: "..." }`

**File parts:** → `{ type: "file", file: { url, mimeType } }`

**Tool parts:** → Tool call/result format with state tracking

**Compaction parts:** → `"What did we do so far?"`

**Subtask parts:** → `"The following tool was executed by the user"`

### Provider Transformations (`provider/transform.ts`)

**Caching** (Anthropic/OpenRouter/Bedrock):

```typescript
// Adds cacheControl to first 2 system messages and last 2 messages
applyCaching(messages)
```

**Message Normalization:**

- **Claude:** Sanitizes tool call IDs (replaces invalid chars)
- **Mistral:** Normalizes tool IDs to 9 alphanumeric chars
- **Mistral:** Fixes tool→user sequences by inserting assistant message
- **All:** Removes empty messages and parts

---

## 6. Token Management

### Estimation (`util/token.ts`)

```typescript
const CHARS_PER_TOKEN = 4
export function estimate(input: string) {
  return Math.round((input || "").length / CHARS_PER_TOKEN)
}
```

Simple character-based estimation (4 chars ≈ 1 token).

### Model Limits (`provider/provider.ts`)

Each model defines:

```typescript
{
  limit: {
    context: 200000,  // Total window
    input: 128000,    // Input limit (optional)
    output: 32000,    // Output limit
  }
}
```

### Usage Tracking (`session/processor.ts:236-277`)

```typescript
const usage = Session.getUsage({ model, usage: event.usage })
assistantMessage.tokens = usage.tokens // { input, output, reasoning, cache }
assistantMessage.cost += usage.cost
```

---

## 7. Complete Context Flow Example

**User:** "Create a React button"

**Step 1: Preparation**

```
Retrieve: [User: "Create a React button"]
Filter: No compaction yet (all messages)
Reminders: step=1, so no system-reminder wrapping
System: [Agent prompt + Provider prompt + Environment]
Instructions: Load AGENTS.md if exists
Format: Convert to [{ role: "user", content: "Create a React button" }]
Send to LLM
```

**Step 2: AI responds with tools**

```
AI: "I'll help you create a button"
Tool: glob pattern="**/*.{tsx,jsx}"
Tool: write file="Button.tsx"
Finish: "tool-calls" (wants more tools)
```

**Step 3: Next iteration (step=2)**

```
Retrieve: [User msg, AI msg with tools]
Filter: No compaction needed
Reminders: step>1, so wrap any NEW user messages:
  <system-reminder>
  The user sent the following message:
  {text}

  Please address this message and continue with your tasks.
  </system-reminder>
System: Same as before
Format: Include tool results from previous turn
Send to LLM
```

**Step 4: Context overflow scenario**

```
If tokens > 90% of limit:
  → Trigger compaction
  → Create summary of first N messages
  → Continue with: [Summary, Recent messages only]
```

---

## Key Design Decisions

1. **Parts-based architecture** - Messages split into typed parts (text, tool, file) for granular updates

2. **Compaction over truncation** - Summarizes old context rather than just dropping it

3. **Ephemeral reminders** - System-reminder tags injected at query time, not stored

4. **Provider-specific transforms** - Each LLM provider gets custom message formatting

5. **Caching hints** - Automatic prompt caching for supported providers (Anthropic)

6. **Protected tool outputs** - Recent tool calls preserved, old ones marked as compacted

7. **Instruction file hierarchy** - AGENTS.md files loaded based on directory structure

---

## Files to Know

| File                            | Purpose                                     |
| ------------------------------- | ------------------------------------------- |
| `session/prompt.ts:501-629`     | Main context preparation, compaction checks |
| `session/prompt.ts:1200-1338`   | Reminder injection logic                    |
| `session/message-v2.ts:438-609` | Message → LLM format conversion             |
| `session/compaction.ts`         | Overflow detection and compaction           |
| `session/system.ts`             | Base system prompts                         |
| `session/instruction.ts`        | Dynamic instruction file loading            |
| `provider/transform.ts`         | Provider-specific normalization             |
