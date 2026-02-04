# Agent Loop Control Flow - Detailed Version

The OpenCode agent loop is the core engine that manages conversations between users and AI agents. This document explains the complete flow in detail.

## Architecture Overview

The system has three nested loops:

1. **Main Loop** (`prompt.ts:272`) - Manages the overall conversation lifecycle
2. **Processor Loop** (`processor.ts:49`) - Handles a single AI interaction (one "turn")
3. **Retry Loop** - Handles transient API errors within the processor

## Part 1: Main Loop - The Conversation Manager

### Entry Point

When a user sends a message via the CLI or UI:

```typescript
// prompt.ts:152-180
async prompt(input: { sessionID: string; content: string }) {
  // 1. Create user message in the session
  const userMessage = await Session.updateMessage({...})

  // 2. Start the main loop
  return this.loop(input.sessionID)
}
```

### The Main Loop Structure

```
┌─────────────────────────────────────────────────────────────────┐
│                    MAIN LOOP (prompt.ts:259-641)                 │
│                                                                  │
│  while (true) {                                                  │
│    1. Set status to "busy"                                       │
│    2. Scan message history                                       │
│    3. Check exit conditions                                      │
│    4. Increment step counter                                     │
│    5. Route to appropriate handler                               │
│    6. Handle result, repeat or exit                              │
│  }                                                               │
└─────────────────────────────────────────────────────────────────┘
```

### Step 1: Status Management (Line 273)

```typescript
SessionStatus.set(sessionID, { type: "busy" })
```

This updates the UI to show the session is actively working. The status is broadcast to all connected clients (terminal, web UI, etc.).

### Step 2: Message History Analysis (Lines 276-293)

The loop scans all messages backwards to find four key things:

```typescript
let lastUser: MessageV2.User | undefined // Most recent user message
let lastAssistant: MessageV2.Assistant | undefined // Most recent AI message
let lastFinished: MessageV2.Assistant | undefined // Most recent COMPLETED AI message
let tasks: (CompactionPart | SubtaskPart)[] = [] // Pending work items
```

**Why scan backwards?** Because we need the _most recent_ of each type, and backwards iteration is faster when the recent messages are at the end.

**What are "parts"?** Messages are split into typed parts:

- `text` - Regular text content
- `tool` - Tool call with status, input, output
- `reasoning` - AI thinking/reasoning blocks
- `compaction` - Pending compaction task
- `subtask` - Pending subagent task

### Step 3: Exit Conditions (Lines 296-303)

The loop checks if it should stop:

```typescript
if (
  lastAssistant?.finish && // AI has a finish reason
  !["tool-calls", "unknown"].includes(lastAssistant.finish) && // Not calling tools
  lastUser.id < lastAssistant.id // AI responded AFTER user
) {
  break // ← EXIT THE LOOP
}
```

**Exit scenarios:**

- `finish: "stop"` - AI gave final text answer
- `finish: "end_turn"` - AI is done (Claude format)
- `finish: "length"` - Hit token limit
- User aborts (Ctrl+C) - `abort.aborted` is true

**Continue scenarios:**

- `finish: "tool-calls"` - AI wants to use tools, keep looping
- `finish: undefined` - Still streaming, keep waiting
- No assistant message yet - Need to generate first response

### Step 4: Step Counter (Line 305)

```typescript
step++
if (step === 1) {
  ensureTitle({ session, modelID, providerID, history })
}
```

The step counter tracks how many AI "turns" have happened. On the first step, it asynchronously generates a session title by asking the AI to summarize the initial request.

### Step 5: Route to Handler (Lines 315-629)

Based on what work is pending, the loop routes to one of three handlers:

#### Handler A: Subtask Execution (Lines 319-484)

When a `subtask` part exists, it means a parent agent invoked a child agent via the `task` tool.

**What is a subtask?**

```typescript
// Example: User says "Explore the codebase to find auth code"
// The "explore" subagent is invoked as a subtask
{
  type: "subtask",
  agent: "explore",           // Which subagent to use
  prompt: "Find auth code",   // What to tell the subagent
  description: "Exploration", // Human-readable description
  model: { providerID, modelID } // Optional: use different model
}
```

**Execution flow:**

1. Get the Task tool definition
2. Create a new assistant message for this subtask
3. Create a tool part with status "running"
4. Build a `Tool.Context` object:
   ```typescript
   {
     agent: "explore",
     messageID: assistantMessage.id,
     sessionID: sessionID,
     abort: abortSignal,
     callID: uniqueID,
     messages: conversationHistory,
     metadata(input) { /* update tool state */ },
     ask(req) { /* request permission */ }
   }
   ```
5. Call `taskTool.execute(args, context)`
6. The Task tool:
   - Creates a new child session
   - Copies relevant context
   - Runs the subagent's loop independently
   - Captures all output
   - Returns summary + artifacts
7. Update tool part status to "completed" or "error"
8. **Loop back to main loop start**

#### Handler B: Compaction (Lines 487-498)

When a `compaction` part exists:

```typescript
if (task?.type === "compaction") {
  await SessionCompaction.compact({
    sessionID,
    agent,
    model,
    messages,
  })
  continue // ← Back to loop start with shorter history
}
```

Compaction summarizes older messages to free up tokens. See "Context Compaction" section below for details.

#### Handler C: Normal Processing (Lines 500-629)

This is the most common path - just talking to the AI normally.

**Step C1: Check for context overflow (Lines 501-513)**

```typescript
if (lastFinished && !lastFinished.summary && (await SessionCompaction.isOverflow({ tokens, model }))) {
  await SessionCompaction.create({ sessionID, agent, model, auto: true })
  continue // ← Will hit Handler B next iteration
}
```

If the last finished message has too many tokens for the model's context window, trigger compaction.

**Step C2: Get agent configuration (Lines 516-518)**

```typescript
const agent = await Agent.get(lastUser.agent)
const maxSteps = agent.steps ?? Infinity // Default: unlimited
const isLastStep = step >= maxSteps // Force final answer if true
```

Each agent can configure a `steps` limit. When reached, the system forces the AI to provide a text response (no more tool calls).

**Step C3: Insert reminders (Lines 519-596)**

On steps > 1, wrap user messages with reminders:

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

This helps the AI stay focused on the user's most recent input when working on multi-step tasks.

**Step C4: Resolve available tools (Lines 560-568)**

```typescript
const tools = await resolveTools({
  agent, // Agent configuration (which tools are allowed)
  session, // Session settings
  model, // Model info (some models don't support tools)
  tools: lastUser.tools, // User can override tool list
  processor,
  bypassAgentCheck, // If user used @agent mention
  messages,
})
```

Tool resolution considers:

- Agent's `tools` field (whitelist)
- Agent's `permission` rules (ask/allow/deny)
- Model capabilities (some models don't support function calling)
- User overrides

**Step C5: Create processor (Lines 525-553)**

```typescript
const processor = SessionProcessor.create({
  assistantMessage: await Session.updateMessage({...}),
  sessionID,
  model,
  abort
})
```

Creates a new assistant message to capture this turn's response, and initializes the processor.

**Step C6: Call processor (Lines 600-619)**

```typescript
const result = await processor.process({
  user: lastUser,
  agent,
  abort,
  sessionID,
  system: [...environmentPrompts, ...instructionPrompts],
  messages: [
    // Conversation history
    ...MessageV2.toModelMessages(sessionMessages, model),
    ...(isLastStep ? [{ role: "assistant", content: MAX_STEPS_PROMPT }] : []),
  ],
  tools, // Available tools
  model, // Model configuration
})
```

The `process()` call enters the **Processor Loop** (inner loop). When it returns:

- `"continue"` → Go back to main loop start for next turn
- `"stop"` → Break main loop, conversation done
- `"compact"` → Trigger compaction, then continue

## Part 2: Processor Loop - The AI Interaction Handler

Located in `processor.ts:45-401`, this handles a single back-and-forth with the AI.

### Structure

```typescript
async process(streamInput: LLM.StreamInput) {
  while (true) {  // ← Retry loop for transient errors
    try {
      const stream = await LLM.stream(streamInput)

      for await (const event of stream.fullStream) {
        // Handle each event type
        switch (event.type) {
          case "text-delta": ...
          case "tool-call": ...
          case "finish-step": ...
          // etc.
        }
      }

      return "continue" | "stop" | "compact"

    } catch (error) {
      // Handle error, maybe retry
      if (retryable(error)) {
        attempt++
        await sleep(delay)
        continue  // ← Retry
      }
      return "stop"
    }
  }
}
```

### Event Types Handled

The processor receives a stream of events from the AI. Here are all event types:

#### 1. `start` (Line 58-60)

```typescript
case "start":
  SessionStatus.set(input.sessionID, { type: "busy" })
```

AI started responding. Update status.

#### 2. `reasoning-start/delta/end` (Lines 62-101)

For models that support reasoning/thinking (like Claude's extended thinking):

```typescript
case "reasoning-start":
  // Create empty reasoning part
  reasoningMap[id] = { type: "reasoning", text: "", time: { start: Date.now() } }

case "reasoning-delta":
  // Append text: reasoningMap[id].text += event.text
  await Session.updatePart({ part, delta: event.text })

case "reasoning-end":
  // Finalize: trim text, set end time, save
  reasoningMap[id].text = reasoningMap[id].text.trimEnd()
  reasoningMap[id].time.end = Date.now()
  await Session.updatePart(reasoningMap[id])
  delete reasoningMap[id]
```

Reasoning is shown to the user in collapsible blocks.

#### 3. `tool-input-start` (Lines 103-118)

AI started describing a tool call (parsing JSON):

```typescript
case "tool-input-start":
  const part = await Session.updatePart({
    type: "tool",
    tool: event.toolName,
    callID: event.id,
    state: {
      status: "pending",    // Waiting for full input
      input: {},            // Will be filled as JSON parses
      raw: ""               // Raw JSON string
    }
  })
  toolcalls[event.id] = part
```

#### 4. `tool-input-delta/end` (Lines 120-124)

Currently no-ops - the JSON parsing happens in the LLM layer.

#### 5. `tool-call` (Lines 126-170) - THE IMPORTANT ONE

AI is ready to actually execute a tool:

```typescript
case "tool-call":
  const match = toolcalls[event.toolCallId]
  if (match) {
    // Update to "running" status
    const part = await Session.updatePart({
      ...match,
      state: {
        status: "running",
        input: event.input,        // Parsed JSON arguments
        time: { start: Date.now() }
      }
    })
    toolcalls[event.toolCallId] = part

    // DOOM LOOP CHECK (Lines 143-168)
    const parts = await MessageV2.parts(input.assistantMessage.id)
    const lastThree = parts.slice(-3)  // Last 3 parts

    if (
      lastThree.length === 3 &&
      lastThree.every(p =>
        p.type === "tool" &&
        p.tool === event.toolName &&
        p.state.status !== "pending" &&
        JSON.stringify(p.state.input) === JSON.stringify(event.input)
      )
    ) {
      // Same tool, same input, 3 times = DOOM LOOP
      await PermissionNext.ask({
        permission: "doom_loop",
        patterns: [event.toolName],
        metadata: { tool: event.toolName, input: event.input }
      })
    }
  }
```

After this, the actual tool execution happens. The tool runs, then sends back a `tool-result` or `tool-error` event.

#### 6. `tool-result` (Lines 172-194)

Tool executed successfully:

```typescript
case "tool-result":
  const match = toolcalls[event.toolCallId]
  if (match && match.state.status === "running") {
    await Session.updatePart({
      ...match,
      state: {
        status: "completed",
        input: event.input ?? match.state.input,
        output: event.output.output,        // Tool output (text)
        metadata: event.output.metadata,    // Structured metadata
        title: event.output.title,          // Human-readable title
        time: { start: match.state.time.start, end: Date.now() },
        attachments: event.output.attachments  // Binary files, images, etc.
      }
    })
    delete toolcalls[event.toolCallId]
  }
```

#### 7. `tool-error` (Lines 196-221)

Tool failed:

```typescript
case "tool-error":
  const match = toolcalls[event.toolCallId]
  if (match && match.state.status === "running") {
    await Session.updatePart({
      ...match,
      state: {
        status: "error",
        error: event.error.toString(),
        time: { start: match.state.time.start, end: Date.now() }
      }
    })

    // Check if we should stop the loop
    if (error instanceof PermissionNext.RejectedError ||
        error instanceof Question.RejectedError) {
      blocked = true  // Will cause "stop" result
    }
    delete toolcalls[event.toolCallId]
  }
```

#### 8. `start-step` (Lines 225-234)

Beginning of a "step" (one AI turn):

```typescript
case "start-step":
  snapshot = await Snapshot.track()  // Capture file system state
  await Session.updatePart({
    type: "step-start",
    snapshot,
    messageID: input.assistantMessage.id
  })
```

Takes a snapshot of all files in the workspace for change tracking.

#### 9. `finish-step` (Lines 236-277)

End of a step:

```typescript
case "finish-step":
  // Calculate token usage and cost
  const usage = Session.getUsage({ model, usage: event.usage })
  input.assistantMessage.finish = event.finishReason
  input.assistantMessage.cost += usage.cost
  input.assistantMessage.tokens = usage.tokens

  // Save step-finish part
  await Session.updatePart({
    type: "step-finish",
    reason: event.finishReason,
    tokens: usage.tokens,
    cost: usage.cost,
    snapshot: await Snapshot.track()
  })

  // Generate patch (what changed?)
  if (snapshot) {
    const patch = await Snapshot.patch(snapshot)
    if (patch.files.length) {
      await Session.updatePart({
        type: "patch",
        hash: patch.hash,
        files: patch.files  // List of changed files with diffs
      })
    }
  }

  // Check if we need compaction
  if (await SessionCompaction.isOverflow({ tokens: usage.tokens, model })) {
    needsCompaction = true
  }
```

#### 10. `text-start/delta/end` (Lines 279-326)

Regular text response from AI:

```typescript
case "text-start":
  currentText = { type: "text", text: "", time: { start: Date.now() } }

case "text-delta":
  currentText.text += event.text
  await Session.updatePart({ part: currentText, delta: event.text })

case "text-end":
  currentText.text = currentText.text.trimEnd()
  currentText.time.end = Date.now()
  await Session.updatePart(currentText)
  currentText = undefined
```

#### 11. `error` (Lines 222-223, 339-363)

Something went wrong:

```typescript
case "error":
  throw event.error  // Will be caught by outer try-catch

// In the catch block:
} catch (e) {
  const error = MessageV2.fromError(e)
  const retry = SessionRetry.retryable(error)

  if (retry !== undefined) {
    attempt++
    const delay = SessionRetry.delay(attempt, error)
    SessionStatus.set(input.sessionID, { type: "retry", attempt, next: Date.now() + delay })
    await SessionRetry.sleep(delay, input.abort)
    continue  // ← Retry the whole stream
  }

  // Not retryable
  input.assistantMessage.error = error
  return "stop"
}
```

Retryable errors include rate limits, temporary network issues, etc. Uses exponential backoff.

### Processor Return Values

After processing all events, the processor returns:

```typescript
// Lines 378-401
const p = await MessageV2.parts(input.assistantMessage.id)
for (const part of p) {
  if (part.type === "tool" && part.state.status not in ["completed", "error"]) {
    // Mark incomplete tools as aborted
    await Session.updatePart({ ...part, state: { status: "error", error: "Tool execution aborted" }})
  }
}

input.assistantMessage.time.completed = Date.now()
await Session.updateMessage(input.assistantMessage)

if (needsCompaction) return "compact"
if (blocked) return "stop"
if (input.assistantMessage.error) return "stop"
return "continue"
```

- `"compact"` → Context overflow, need to summarize
- `"stop"` → Error or permission denied, end conversation
- `"continue"` → Normal completion, ready for next turn

## Part 3: Tool Execution Details

Tools are the building blocks agents use to interact with the world.

### Tool Interface

All tools implement this structure:

```typescript
// tool/tool.ts
interface Tool {
  id: string // Unique identifier (e.g., "read", "write")
  name: string // Human-readable name

  init(): Promise<{
    description: string // What the tool does
    parameters: JSONSchema // Input validation schema
    execute(args, context): Promise<Output>
  }>
}
```

### Tool Context

When a tool executes, it receives a `Context` object:

```typescript
interface Context {
  agent: string // Current agent name
  messageID: string // Current message ID
  sessionID: string // Current session ID
  abort: AbortSignal // Cancellation signal
  callID: string // Unique call identifier
  extra: Record<string, any> // Extra data (e.g., bypassAgentCheck)
  messages: Message[] // Conversation history

  // Methods:
  metadata(input): Promise<void> // Update tool state
  ask(request): Promise<void> // Request user permission
}
```

### Tool Categories

**File System Tools:**

- `read` - Read file contents
- `write` - Write new files
- `edit` - Modify existing files
- `glob` - Find files by pattern
- `grep` - Search file contents

**Execution Tools:**

- `bash` - Run shell commands
- `task` - Invoke subagents

**Knowledge Tools:**

- `webfetch` - Fetch web pages
- `websearch` - Search the web
- `codesearch` - Search code examples

**Management Tools:**

- `todo_read` - Check todo list
- `todo_write` - Update todo list

### Permission System

Tools can require user permission:

```typescript
// In a tool's execute() method:
await context.ask({
  permission: "file_write",
  patterns: ["/path/to/file.ts"],
  description: "Write to file.ts",
  always: ["read"], // Don't ask again for "read" tool
})
```

Permission rules are configured per-agent:

```typescript
// agent/agent.ts
{
  name: "build",
  permission: [
    { pattern: "write", rule: "allow" },      // Can write files freely
    { pattern: "bash", rule: "ask" },        // Must ask for bash commands
    { pattern: "bash rm -rf", rule: "deny" } // Never allow rm -rf
  ]
}
```

## Part 4: Context Compaction

When conversations get too long, they must be summarized.

### When to Compact

Compaction triggers when:

1. Token count exceeds model's context window
2. Manually triggered by system

```typescript
// compaction.ts
async function isOverflow({ tokens, model }) {
  const limit = model.contextWindow
  const used = tokens.input + tokens.output + tokens.reasoning
  return used > limit * 0.9 // Compact at 90% capacity
}
```

### Compaction Process

```
1. Identify cutoff point (keep recent N messages)
2. Take messages before cutoff
3. Send to AI: "Summarize these messages"
4. Create summary message
5. Mark old messages as "compacted" (hidden from LLM)
6. Insert summary at the beginning
```

**Result:**

```
Before: [User1, AI1, User2, AI2, User3, AI3, User4, AI4]  ← 8000 tokens
After:  [Summary(1-4), User3, AI3, User4, AI4]            ← 2000 tokens
```

The summary captures key context so the AI can continue meaningfully.

## Part 5: Subagent / Task Tool

The `task` tool is special - it spawns a completely separate agent loop.

### Why Subagents?

1. **Isolation** - Subagent can't mess up parent session state accidentally
2. **Specialization** - Different agents have different tools/prompts
3. **Parallelism** - Can run multiple subagents at once
4. **Budgeting** - Subagent has its own step/token limits

### How It Works

```typescript
// When parent agent calls task tool:
async execute(args, context) {
  // 1. Create child session
  const childSession = await Session.create({
    parentID: context.sessionID,
    agent: args.subagent_type,  // e.g., "explore", "general"
    path: context.path           // Same working directory
  })

  // 2. Copy relevant context (files mentioned, recent messages)
  await copyContext(context.sessionID, childSession.id)

  // 3. Create user message in child with the prompt
  await Session.updateMessage({
    sessionID: childSession.id,
    role: "user",
    content: args.prompt
  })

  // 4. Run child loop until completion
  const result = await SessionPrompt.loop(childSession.id)

  // 5. Gather results
  const output = extractResults(result)

  // 6. Return to parent
  return {
    output: output.summary,
    attachments: output.files,
    metadata: { childSessionID: childSession.id }
  }
}
```

The parent sees the subtask as a single tool call that returns after the child completes.

## Part 6: Complete Flow Example

Let's trace through a real example: User asks "Create a React component for a button"

### Step 0: User Message

```
User: "Create a React component for a button"
```

System creates user message, calls `loop()`.

### Step 1: First AI Turn

**Main Loop Iteration 1:**

- step = 1
- No exit conditions (no assistant message yet)
- No pending tasks
- Route to Normal Processing

**Processor:**

- Stream starts
- AI thinks (reasoning blocks)
- AI decides to first check existing files:
  ```
  tool-call: glob pattern="**/*.{tsx,jsx}"
  ```
- Tool executes, returns file list
- AI sees existing structure, decides where to put component
- AI calls write tool:
  ```
  tool-call: write filePath="src/components/Button.tsx"
  ```
- Tool executes, writes file
- AI provides final text response with usage instructions
- finish-step: finishReason = "stop"

**Processor returns:** `"continue"`

**Main Loop:**

- Check exit: lastFinished.finish = "stop" → YES
- Exit loop

### Step 2: Final Answer

Loop exits, returns final assistant message to user.

Result: User sees the created file and instructions.

---

### More Complex Example: Multi-step Task

User: "Add authentication to my app"

**Step 1:**

- AI: "I'll help you add auth. Let me first explore your codebase."
- Tool: `glob` to find entry points
- Tool: `read` to check package.json for existing auth libraries
- AI sees no auth yet, decides on strategy
- AI: "I'll use NextAuth. Let me create the setup."
- finishReason = "tool-calls" (more work to do)
- Returns: "continue"

**Step 2:**

- AI installs dependency:
  - Tool: `bash` command="npm install next-auth"
- AI creates auth config:
  - Tool: `write` file="auth.ts"
- AI creates API route:
  - Tool: `write` file="app/api/auth/[...nextauth]/route.ts"
- finishReason = "tool-calls"
- Returns: "continue"

**Step 3:**

- AI protects a page:
  - Tool: `read` file="app/dashboard/page.tsx"
  - Tool: `edit` to add auth check
- AI: "I've set up NextAuth. You can now log in at /api/auth/signin"
- finishReason = "stop"
- Returns: "continue"

**Main Loop:** Exit conditions met → Done!

---

## Summary

The agent loop is a sophisticated state machine that:

1. **Manages conversation state** - Tracks messages, steps, tool calls
2. **Streams AI responses** - Handles real-time text, reasoning, and tools
3. **Executes tools safely** - With permissions, doom loop detection, retries
4. **Handles subagents** - Spawns child sessions for specialized tasks
5. **Manages context** - Compacts when conversations get too long
6. **Tracks changes** - Snapshots and patches show what files changed

The loop continues until the AI provides a final answer, an error occurs, or the user cancels.
