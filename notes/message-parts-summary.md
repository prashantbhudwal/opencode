# Message Parts System - Quick Summary

## Core Concept

Messages are containers. **Parts** are the content inside.

```
Message {
  id, role, sessionID,
  parts: [Part, Part, Part, ...]
}
```

## 12 Part Types

| Type          | Purpose                              | Who Creates It    |
| ------------- | ------------------------------------ | ----------------- |
| `text`        | Regular content (questions, answers) | User, AI          |
| `reasoning`   | AI thinking/thought process          | AI (Claude, etc.) |
| `tool`        | Tool calls with execution status     | AI                |
| `file`        | Attachments, images, binaries        | User              |
| `step-start`  | Marks beginning of AI turn           | System            |
| `step-finish` | Marks end of AI turn + metrics       | System            |
| `patch`       | What files changed this turn         | System            |
| `snapshot`    | File system state capture            | System            |
| `compaction`  | Context window overflow task         | System            |
| `subtask`     | Spawn child agent request            | AI or User        |
| `agent`       | @mention of another agent            | User              |
| `retry`       | API error retry notification         | System            |

## Tool Part Lifecycle

```
pending → running → completed
              ↓
            error
```

## Message Types

**User Message** (`role: "user"`)

- Parts: `text`, `file`, `agent`
- Has: `agent`, `model`, `tools`, `system` settings

**Assistant Message** (`role: "assistant"`)

- Parts: `text`, `reasoning`, `tool`, `step-start`, `step-finish`, `patch`
- Has: `finish`, `cost`, `tokens`, `error`

## Why This Design?

1. **Streaming** - Parts update independently (text streams in real-time while tool waits)
2. **Type Safety** - Discriminated union prevents invalid states
3. **Rich Content** - Mix text, reasoning, tools, files in one message
4. **State Machine** - Tool part tracks execution lifecycle

## Example Flow

```
User: "Create a button"
  └─ Message { role: "user", parts: [text: "Create a button"] }

AI: (thinking) + "I'll help" + writes file
  └─ Message { role: "assistant", parts: [
       step-start,
       reasoning: "User wants a React button...",
       text: "I'll create a button for you",
       tool: { name: "write", state: "completed", output: "..." },
       step-finish: { reason: "stop", cost: 0.002 },
       patch: { files: ["Button.tsx"] }
     ]}
```
