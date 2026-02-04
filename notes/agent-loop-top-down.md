# Agent Loop - Top Down Summary

## The Three Loops

The agent system has **three nested loops** working together:

```
┌─────────────────────────────────────────────────────────┐
│  MAIN LOOP                                              │
│  ┌─────────────────────────────────────────────────┐   │
│  │  PROCESSOR LOOP (inner)                         │   │
│  │  ┌─────────────────────────────────────────┐   │   │
│  │  │  Retry Loop (on API errors)             │   │   │
│  │  │  ...event handling...                   │   │   │
│  │  └─────────────────────────────────────────┘   │   │
│  └─────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────┘
```

---

## 1. Main Loop - The Conversation Manager

**Purpose:** Keeps the conversation going until the AI is done or user cancels.

**Flow:**

```
while (true):
  1. Scan message history (find last user/AI messages)
  2. Check exit conditions (AI finished? User aborted?)
  3. If exit → break
  4. Increment step counter
  5. Route to handler:
     • Subtask pending → Execute child agent
     • Compaction pending → Summarize old messages
     • Normal → Talk to AI
  6. Handle result:
     • "continue" → Loop again
     • "stop" → Exit
     • "compact" → Compact then loop
```

**Exit conditions:** AI gave final answer, user canceled, error, permission denied.

---

## 2. Processor Loop - The AI Turn Handler

**Purpose:** Handles one complete back-and-forth with the AI (one "turn").

**Flow:**

```
while (true) for retries:
  try:
    Stream LLM response
    For each event:
      • text-* → Capture AI text response
      • reasoning-* → Capture AI thinking
      • tool-input-* → Prepare tool call
      • tool-call → Execute tool + check doom loop
      • tool-result → Tool succeeded
      • tool-error → Tool failed
      • start-step → Snapshot files
      • finish-step → Calculate cost, generate patch
      • error → Throw for retry handling
    Return: "continue" | "stop" | "compact"
  catch error:
    If retryable → Wait, retry
    Else → Return "stop"
```

**Doom loop detection:** If same tool called 3× with same input → Ask permission.

---

## 3. Retry Loop - Error Recovery

**Purpose:** Handle transient API errors (rate limits, network issues).

**Flow:**

```
On error:
  Is it retryable? (429, timeout, 503)
  ├─ Yes: Exponential backoff, retry stream
  └─ No: Return "stop" (fatal error)
```

---

## Data Flow

```
User Message
    ↓
Main Loop ──► Check Exit?
    ↓ No
Route to Handler
    ├─ Subtask → Child agent loop
    ├─ Compact → Summarize messages
    └─ Normal ──► Processor Loop
                    ↓
            Stream AI Response
                    ↓
            Handle Events
                    ↓
            Return Result
                    ↓
            Main Loop decides:
            ├─ continue → Next turn
            ├─ stop → Exit
            └─ compact → Compact then continue
                    ↓
            Final Answer → User
```

---

## Key Concepts

**Step:** One AI turn (could involve multiple tool calls). Tracked by counter.

**Part:** Typed message fragment (text, tool, reasoning, patch, etc.).

**Tool State Machine:**

```
pending (AI describing) → running (executing) → completed | error
```

**Snapshot:** Git tree capture of file system at step start. Used to generate patches showing what changed.

**Compaction:** When context window full, summarize old messages to free tokens.

**Subtask:** Spawn isolated child agent session via Task tool.

---

## Event Types (17 total)

| Event          | When              | Action                   |
| -------------- | ----------------- | ------------------------ |
| `start`        | Stream begins     | Update UI status         |
| `reasoning-*`  | AI thinking       | Capture reasoning blocks |
| `text-*`       | AI responding     | Stream text to UI        |
| `tool-input-*` | Tool JSON parsing | Prepare tool part        |
| `tool-call`    | Tool ready        | Execute + doom check     |
| `tool-result`  | Tool success      | Mark completed           |
| `tool-error`   | Tool failure      | Mark error, may stop     |
| `start-step`   | Turn begins       | Snapshot files           |
| `finish-step`  | Turn ends         | Calc cost, make patch    |
| `error`        | API error         | Trigger retry/stop       |
| `finish`       | Stream ends       | Acknowledge              |

---

## Safety Features

1. **Doom Loop Protection** - 3 identical tool calls → Ask permission
2. **Max Steps Limit** - Force text answer after N steps
3. **Permission System** - Per-tool ask/allow/deny rules
4. **Context Compaction** - Auto-summarize at 90% capacity
5. **Retry Logic** - Exponential backoff for transient errors
6. **File Snapshots** - Track changes, enable revert

---

## Example: Multi-Step Task

User: "Add auth to my app"

```
Turn 1: AI explores codebase (glob, read tools)
  → finish: "tool-calls", returns: "continue"

Turn 2: AI installs deps + creates files (bash, write tools)
  → finish: "tool-calls", returns: "continue"

Turn 3: AI adds auth checks (read, edit tools) + answers
  → finish: "stop", returns: "continue"

Main Loop: Exit conditions met → Done!
```

Each turn = one iteration through the Main Loop and one complete Processor Loop execution.
