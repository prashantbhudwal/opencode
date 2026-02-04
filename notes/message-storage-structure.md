# Message Storage Data Structure

## Storage Architecture

Messages are stored as **JSON files on disk** using the Storage namespace. The structure is hierarchical based on entity types.

## File System Layout

```
~/.opencode/data/                          # Global data directory
├── project/
│   ├── <project-id-1>.json                # Project metadata
│   └── <project-id-2>.json
├── session/
│   └── <project-id>/
│       ├── <session-id-1>.json            # Session info
│       └── <session-id-2>.json
├── message/
│   └── <session-id>/
│       ├── <message-id-1>.json            # Message metadata (User/Assistant)
│       └── <message-id-2>.json
├── part/
│   └── <message-id>/
│       ├── <part-id-1>.json               # Message parts (text, tool, etc.)
│       └── <part-id-2>.json
├── session_diff/
│   └── <session-id>.json                  # File change diffs per session
├── todo/
│   └── <session-id>.json                  # Todo list per session
└── snapshot/
    └── <project-id>/                      # Git snapshots for change tracking
```

## Storage Key Patterns

```typescript
// Session storage
Storage.write(["session", projectID, sessionID], sessionInfo)

// Message storage
Storage.write(["message", sessionID, messageID], messageInfo)

// Part storage
Storage.write(["part", messageID, partID], partInfo)

// Todo storage
Storage.write(["todo", sessionID], todos)

// Diff storage
Storage.write(["session_diff", sessionID], diffs)
```

## Data Types

### 1. Session Info (session/[project]/[id].json)

```json
{
  "id": "ses_abc123",
  "projectID": "proj_def456",
  "title": "Create React button",
  "time": {
    "created": 1704067200000,
    "lastActive": 1704067500000
  },
  "model": {
    "providerID": "openai",
    "modelID": "gpt-4"
  },
  "agent": "build",
  "permission": [{ "permission": "write", "pattern": "*", "action": "allow" }],
  "parentID": null,
  "revert": {
    "messageID": "msg_xyz789",
    "snapshot": "snap_abc123"
  },
  "summary": {
    "additions": 150,
    "deletions": 30,
    "files": 5
  }
}
```

### 2. User Message (message/[session]/[id].json)

```json
{
  "id": "msg_user_123",
  "sessionID": "ses_abc123",
  "role": "user",
  "time": {
    "created": 1704067200000
  },
  "summary": {
    "title": "User request",
    "body": "Create a button component",
    "diffs": []
  },
  "agent": "build",
  "model": {
    "providerID": "openai",
    "modelID": "gpt-4"
  },
  "system": "custom system prompt",
  "tools": {
    "read": true,
    "write": true
  },
  "variant": null
}
```

### 3. Assistant Message (message/[session]/[id].json)

```json
{
  "id": "msg_assistant_456",
  "sessionID": "ses_abc123",
  "role": "assistant",
  "time": {
    "created": 1704067201000,
    "completed": 1704067205000
  },
  "error": null,
  "parentID": "msg_user_123",
  "modelID": "gpt-4",
  "providerID": "openai",
  "mode": "build",
  "agent": "build",
  "path": {
    "cwd": "/Users/dev/project",
    "root": "/Users/dev/project"
  },
  "summary": false,
  "cost": 0.002,
  "tokens": {
    "input": 1500,
    "output": 800,
    "reasoning": 200,
    "cache": {
      "read": 500,
      "write": 100
    }
  },
  "finish": "stop"
}
```

### 4. Text Part (part/[message]/[id].json)

```json
{
  "id": "part_text_789",
  "sessionID": "ses_abc123",
  "messageID": "msg_user_123",
  "type": "text",
  "text": "Create a React button component",
  "synthetic": false,
  "ignored": false,
  "time": {
    "start": 1704067200000,
    "end": null
  },
  "metadata": {}
}
```

### 5. Tool Part (part/[message]/[id].json)

```json
{
  "id": "part_tool_abc",
  "sessionID": "ses_abc123",
  "messageID": "msg_assistant_456",
  "type": "tool",
  "callID": "call_def789",
  "tool": "write",
  "state": {
    "status": "completed",
    "input": {
      "filePath": "src/Button.tsx",
      "content": "export function Button() {...}"
    },
    "output": "File written successfully",
    "title": "Write Button.tsx",
    "metadata": {},
    "time": {
      "start": 1704067202000,
      "end": 1704067203000,
      "compacted": null
    },
    "attachments": []
  },
  "metadata": {}
}
```

### 6. Reasoning Part (part/[message]/[id].json)

```json
{
  "id": "part_reason_xyz",
  "sessionID": "ses_abc123",
  "messageID": "msg_assistant_456",
  "type": "reasoning",
  "text": "The user wants a button component...",
  "metadata": {},
  "time": {
    "start": 1704067201000,
    "end": 1704067201500
  }
}
```

### 7. Step Parts (part/[message]/[id].json)

Step Start:

```json
{
  "id": "part_step_start",
  "sessionID": "ses_abc123",
  "messageID": "msg_assistant_456",
  "type": "step-start",
  "snapshot": "snap_abc123"
}
```

Step Finish:

```json
{
  "id": "part_step_finish",
  "sessionID": "ses_abc123",
  "messageID": "msg_assistant_456",
  "type": "step-finish",
  "reason": "stop",
  "snapshot": "snap_def456",
  "cost": 0.002,
  "tokens": {
    "input": 1500,
    "output": 800,
    "reasoning": 200,
    "cache": { "read": 500, "write": 100 }
  }
}
```

### 8. Patch Part (part/[message]/[id].json)

```json
{
  "id": "part_patch_ghi",
  "sessionID": "ses_abc123",
  "messageID": "msg_assistant_456",
  "type": "patch",
  "hash": "snap_abc123",
  "files": ["/Users/dev/project/src/Button.tsx"]
}
```

### 9. File Part (part/[message]/[id].json)

```json
{
  "id": "part_file_jkl",
  "sessionID": "ses_abc123",
  "messageID": "msg_user_123",
  "type": "file",
  "mime": "text/plain",
  "filename": "requirements.txt",
  "url": "file:///Users/dev/project/requirements.txt",
  "source": {
    "type": "file",
    "path": "requirements.txt",
    "text": {
      "value": "File content here...",
      "start": 0,
      "end": 100
    }
  }
}
```

### 10. Subtask Part (part/[message]/[id].json)

```json
{
  "id": "part_subtask_mno",
  "sessionID": "ses_abc123",
  "messageID": "msg_user_123",
  "type": "subtask",
  "prompt": "Explore codebase to find auth code",
  "description": "Codebase exploration",
  "agent": "explore",
  "model": {
    "providerID": "openai",
    "modelID": "gpt-4"
  },
  "command": "/explore"
}
```

### 11. Agent Part (part/[message]/[id].json)

```json
{
  "id": "part_agent_pqr",
  "sessionID": "ses_abc123",
  "messageID": "msg_user_123",
  "type": "agent",
  "name": "explore",
  "source": {
    "value": "@explore",
    "start": 0,
    "end": 9
  }
}
```

### 12. Compaction Part (part/[message]/[id].json)

```json
{
  "id": "part_compact_stu",
  "sessionID": "ses_abc123",
  "messageID": "msg_user_123",
  "type": "compaction",
  "auto": true
}
```

### 13. Retry Part (part/[message]/[id].json)

```json
{
  "id": "part_retry_vwx",
  "sessionID": "ses_abc123",
  "messageID": "msg_assistant_456",
  "type": "retry",
  "attempt": 1,
  "error": {
    "name": "APIError",
    "message": "Rate limit exceeded",
    "statusCode": 429,
    "isRetryable": true
  },
  "time": {
    "created": 1704067200000
  }
}
```

### 14. Session Diff (session_diff/[session].json)

```json
[
  {
    "file": "src/Button.tsx",
    "before": "export function Button() {}",
    "after": "export function Button({ label }) { return <button>{label}</button> }",
    "additions": 3,
    "deletions": 1
  }
]
```

### 15. Todo List (todo/[session].json)

```json
[
  {
    "id": "todo_1",
    "content": "Create button component",
    "status": "completed",
    "time": {
      "created": 1704067200000,
      "completed": 1704067500000
    }
  },
  {
    "id": "todo_2",
    "content": "Add button styles",
    "status": "pending",
    "time": {
      "created": 1704067500000
    }
  }
]
```

## Key Design Features

1. **Separate storage for parts** - Messages and parts stored separately for granular updates during streaming

2. **JSON files** - Human-readable, easy to debug

3. **Hierarchical keys** - ["message", sessionID, messageID] format

4. **Time tracking** - Every entity has creation/completion timestamps

5. **Token tracking** - Assistant messages track input/output/reasoning/cache tokens

6. **State management** - Tool parts have full state machine (pending/running/completed/error)

7. **File references** - Parts can reference files by URL (file:// protocol)

8. **Snapshots** - Git tree hashes for change tracking

## Storage Operations

```typescript
// Write
await Storage.write(["message", sessionID, messageID], messageData)

// Read
const msg = await Storage.read<MessageV2.Info>(["message", sessionID, messageID])

// Update
await Storage.update<Session.Info>(["session", projectID, sessionID], (draft) => {
  draft.title = "New title"
})

// Remove
await Storage.remove(["message", sessionID, messageID])

// List
const keys = await Storage.list(["message", sessionID])
// Returns: [["message", sessionID, "msg_1"], ["message", sessionID, "msg_2"]]
```

## File Locking

Storage uses file locking for concurrent access:

```typescript
using _ = await Lock.write(target)
await Bun.write(target, JSON.stringify(content, null, 2))
```

This prevents corruption when multiple processes write to the same file.
