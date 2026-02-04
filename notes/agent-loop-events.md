# Agent Loop Events Reference

Complete list of all events handled by the agent loop processor.

## Event Overview

Events are streamed from the LLM (Language Model) and processed one at a time in `processor.ts:55-337`. Each event represents a piece of information from the AI's response.

## Event Types

### 1. `start`

**When it fires:** At the beginning of an LLM response stream.

**What it does:**

```typescript
case "start":
  SessionStatus.set(input.sessionID, { type: "busy" })
```

**Purpose:** Updates the UI to show the session is actively processing. The status is broadcast to all connected clients (terminal, web UI, IDE extensions).

**Side effects:** None (just UI update).

---

### 2. `reasoning-start`

**When it fires:** When the AI begins a reasoning/thinking block (e.g., Claude's extended thinking mode).

**What it does:**

```typescript
case "reasoning-start":
  if (value.id in reasoningMap) continue

  reasoningMap[value.id] = {
    id: Identifier.ascending("part"),
    messageID: input.assistantMessage.id,
    sessionID: input.assistantMessage.sessionID,
    type: "reasoning",
    text: "",
    time: { start: Date.now() },
    metadata: value.providerMetadata
  }
```

**Purpose:** Creates an empty reasoning part to capture the AI's thought process.

**State changes:**

- Adds entry to `reasoningMap` (temporary map during streaming)
- Part is NOT saved to session yet (waiting for content)

---

### 3. `reasoning-delta`

**When it fires:** As the AI streams reasoning content chunk by chunk.

**What it does:**

```typescript
case "reasoning-delta":
  if (value.id in reasoningMap) {
    const part = reasoningMap[value.id]
    part.text += value.text
    if (value.providerMetadata) part.metadata = value.providerMetadata
    if (part.text) await Session.updatePart({ part, delta: value.text })
  }
```

**Purpose:** Appends reasoning text to the part and streams it to the UI in real-time.

**State changes:**

- Appends text to the reasoning part
- Updates session storage with delta (for real-time UI updates)

---

### 4. `reasoning-end`

**When it fires:** When the AI finishes its reasoning block.

**What it does:**

```typescript
case "reasoning-end":
  if (value.id in reasoningMap) {
    const part = reasoningMap[value.id]
    part.text = part.text.trimEnd()
    part.time = { ...part.time, end: Date.now() }
    if (value.providerMetadata) part.metadata = value.providerMetadata
    await Session.updatePart(part)
    delete reasoningMap[value.id]
  }
```

**Purpose:** Finalizes the reasoning part and saves it to the session.

**State changes:**

- Trims trailing whitespace from text
- Sets end timestamp
- Saves complete part to session
- Removes from temporary `reasoningMap`

---

### 5. `tool-input-start`

**When it fires:** When the AI starts describing a tool call (JSON parsing begins).

**What it does:**

```typescript
case "tool-input-start":
  const part = await Session.updatePart({
    id: toolcalls[value.id]?.id ?? Identifier.ascending("part"),
    messageID: input.assistantMessage.id,
    sessionID: input.assistantMessage.sessionID,
    type: "tool",
    tool: value.toolName,
    callID: value.id,
    state: {
      status: "pending",
      input: {},
      raw: ""
    }
  })
  toolcalls[value.id] = part as MessageV2.ToolPart
```

**Purpose:** Creates a tool part in "pending" status while the AI's JSON arguments are being parsed.

**State changes:**

- Creates new tool part with status: "pending"
- Stores in `toolcalls` map keyed by callID
- Part shows in UI as "Waiting..."

---

### 6. `tool-input-delta`

**When it fires:** As chunks of tool input JSON are streamed.

**What it does:**

```typescript
case "tool-input-delta":
  // Currently a no-op
  break
```

**Purpose:** Placeholder for future use. Currently the JSON parsing happens entirely in the LLM layer, so we don't need to handle partial JSON here.

**State changes:** None.

---

### 7. `tool-input-end`

**When it fires:** When the AI finishes sending tool input JSON.

**What it does:**

```typescript
case "tool-input-end":
  // Currently a no-op
  break
```

**Purpose:** Placeholder. The actual transition to "running" happens on `tool-call` event.

**State changes:** None.

---

### 8. `tool-call`

**When it fires:** When the AI is ready to execute a tool (JSON parsing complete).

**What it does:**

```typescript
case "tool-call":
  const match = toolcalls[value.toolCallId]
  if (match) {
    // Update to running status
    const part = await Session.updatePart({
      ...match,
      tool: value.toolName,
      state: {
        status: "running",
        input: value.input,
        time: { start: Date.now() }
      },
      metadata: value.providerMetadata
    })
    toolcalls[value.toolCallId] = part as MessageV2.ToolPart

    // DOOM LOOP CHECK
    const parts = await MessageV2.parts(input.assistantMessage.id)
    const lastThree = parts.slice(-3)

    if (
      lastThree.length === 3 &&
      lastThree.every(p =>
        p.type === "tool" &&
        p.tool === value.toolName &&
        p.state.status !== "pending" &&
        JSON.stringify(p.state.input) === JSON.stringify(value.input)
      )
    ) {
      const agent = await Agent.get(input.assistantMessage.agent)
      await PermissionNext.ask({
        permission: "doom_loop",
        patterns: [value.toolName],
        sessionID: input.assistantMessage.sessionID,
        metadata: { tool: value.toolName, input: value.input },
        always: [value.toolName],
        ruleset: agent.permission
      })
    }
  }
```

**Purpose:**

1. Transitions tool from "pending" to "running"
2. Stores the parsed input arguments
3. Checks for doom loop (3 identical tool calls)
4. Triggers actual tool execution (happens via LLM layer)

**State changes:**

- Updates tool part status: "pending" → "running"
- Stores input arguments
- Sets start timestamp
- May trigger permission dialog (doom loop detection)

**Important:** This is where the actual tool execution is triggered. The LLM layer receives this event and routes it to the appropriate tool's `execute()` method.

---

### 9. `tool-result`

**When it fires:** When a tool execution completes successfully.

**What it does:**

```typescript
case "tool-result":
  const match = toolcalls[value.toolCallId]
  if (match && match.state.status === "running") {
    await Session.updatePart({
      ...match,
      state: {
        status: "completed",
        input: value.input ?? match.state.input,
        output: value.output.output,
        metadata: value.output.metadata,
        title: value.output.title,
        time: { start: match.state.time.start, end: Date.now() },
        attachments: value.output.attachments
      }
    })
    delete toolcalls[value.toolCallId]
  }
```

**Purpose:** Captures successful tool output and marks the tool as completed.

**State changes:**

- Updates status: "running" → "completed"
- Stores output text and metadata
- Sets end timestamp
- Saves any binary attachments (images, files, etc.)
- Removes from `toolcalls` tracking map

**When the AI sees this:** The tool result is included in the conversation history for the AI's next turn. The AI can then call more tools or provide a final answer based on the result.

---

### 10. `tool-error`

**When it fires:** When a tool execution fails or is denied.

**What it does:**

```typescript
case "tool-error":
  const match = toolcalls[value.toolCallId]
  if (match && match.state.status === "running") {
    await Session.updatePart({
      ...match,
      state: {
        status: "error",
        input: value.input ?? match.state.input,
        error: (value.error as any).toString(),
        time: { start: match.state.time.start, end: Date.now() }
      }
    }

    // Check if we should break the loop
    if (
      value.error instanceof PermissionNext.RejectedError ||
      value.error instanceof Question.RejectedError
    ) {
      blocked = true  // Will cause processor to return "stop"
    }

    delete toolcalls[value.toolCallId]
  }
```

**Purpose:**

1. Records the error
2. Marks tool as failed
3. Determines if the error should stop the entire conversation

**State changes:**

- Updates status: "running" → "error"
- Stores error message
- Sets end timestamp
- Sets `blocked = true` if permission was denied (stops main loop)
- Removes from `toolcalls` map

**Error types that block:**

- `PermissionNext.RejectedError` - User denied permission
- `Question.RejectedError` - User rejected a question/dialog

**Error types that don't block:**

- File not found
- Command failed
- Network errors (these may trigger retry)

---

### 11. `start-step`

**When it fires:** At the beginning of a "step" (one complete AI turn).

**What it does:**

```typescript
case "start-step":
  snapshot = await Snapshot.track()
  await Session.updatePart({
    id: Identifier.ascending("part"),
    messageID: input.assistantMessage.id,
    sessionID: input.sessionID,
    snapshot,
    type: "step-start"
  })
```

**Purpose:** Takes a snapshot of the file system to track what changes during this step.

**State changes:**

- Captures snapshot of all tracked files
- Creates "step-start" part in the message
- Stores snapshot ID for later comparison

**File tracking:** The snapshot captures hashes of all files in the workspace. Later, a patch is generated showing exactly what changed.

---

### 12. `finish-step`

**When it fires:** At the end of a step when the AI stops generating (finish reason determined).

**What it does:**

```typescript
case "finish-step":
  // Calculate token usage and cost
  const usage = Session.getUsage({
    model: input.model,
    usage: value.usage,
    metadata: value.providerMetadata
  })

  // Update assistant message
  input.assistantMessage.finish = value.finishReason
  input.assistantMessage.cost += usage.cost
  input.assistantMessage.tokens = usage.tokens

  // Create step-finish part
  await Session.updatePart({
    id: Identifier.ascending("part"),
    reason: value.finishReason,
    snapshot: await Snapshot.track(),
    messageID: input.assistantMessage.id,
    sessionID: input.sessionID,
    type: "step-finish",
    tokens: usage.tokens,
    cost: usage.cost
  })

  // Update message in storage
  await Session.updateMessage(input.assistantMessage)

  // Generate patch if files changed
  if (snapshot) {
    const patch = await Snapshot.patch(snapshot)
    if (patch.files.length) {
      await Session.updatePart({
        id: Identifier.ascending("part"),
        messageID: input.assistantMessage.id,
        sessionID: input.sessionID,
        type: "patch",
        hash: patch.hash,
        files: patch.files
      })
    }
    snapshot = undefined
  }

  // Summarize session
  SessionSummary.summarize({
    sessionID: input.sessionID,
    messageID: input.assistantMessage.parentID
  })

  // Check for context overflow
  if (await SessionCompaction.isOverflow({ tokens: usage.tokens, model: input.model })) {
    needsCompaction = true
  }
```

**Purpose:**

1. Records final metrics (tokens, cost, finish reason)
2. Generates file change patch
3. Summarizes the session
4. Checks if context compaction is needed

**State changes:**

- Sets `assistantMessage.finish` (why the AI stopped)
- Accumulates cost and token counts
- Creates "step-finish" part
- Creates "patch" part if files changed
- Sets `needsCompaction = true` if over context limit
- Clears snapshot variable

**Finish reasons:**

- `"stop"` - AI gave final text answer
- `"tool-calls"` - AI wants to use tools
- `"length"` - Hit token limit
- `"content_filter"` - Content was filtered
- `"unknown"` - Other/unknown reason

---

### 13. `text-start`

**When it fires:** When the AI starts generating regular text (not reasoning or tools).

**What it does:**

```typescript
case "text-start":
  currentText = {
    id: Identifier.ascending("part"),
    messageID: input.assistantMessage.id,
    sessionID: input.assistantMessage.sessionID,
    type: "text",
    text: "",
    time: { start: Date.now() },
    metadata: value.providerMetadata
  }
```

**Purpose:** Creates an empty text part to capture the AI's response.

**State changes:**

- Creates text part object (stored in `currentText` variable)
- Sets start timestamp
- NOT saved to session yet (waiting for content)

---

### 14. `text-delta`

**When it fires:** As the AI streams text content chunk by chunk.

**What it does:**

```typescript
case "text-delta":
  if (currentText) {
    currentText.text += value.text
    if (value.providerMetadata) currentText.metadata = value.providerMetadata
    if (currentText.text)
      await Session.updatePart({ part: currentText, delta: value.text })
  }
```

**Purpose:** Appends text to the part and streams it to the UI in real-time.

**State changes:**

- Appends text chunk
- Updates session with delta (for real-time UI)
- Stores provider metadata (if any)

**Note:** This is what makes the AI's response appear word-by-word in the UI.

---

### 15. `text-end`

**When it fires:** When the AI finishes generating text.

**What it does:**

```typescript
case "text-end":
  if (currentText) {
    currentText.text = currentText.text.trimEnd()

    // Allow plugins to modify final text
    const textOutput = await Plugin.trigger(
      "experimental.text.complete",
      { sessionID, messageID, partID: currentText.id },
      { text: currentText.text }
    )
    currentText.text = textOutput.text

    currentText.time = { start: Date.now(), end: Date.now() }
    if (value.providerMetadata) currentText.metadata = value.providerMetadata
    await Session.updatePart(currentText)
    currentText = undefined
  }
```

**Purpose:** Finalizes the text part and saves it to the session.

**State changes:**

- Trims trailing whitespace
- Allows plugins to modify text (experimental hook)
- Sets end timestamp
- Saves complete part to session
- Clears `currentText` variable

---

### 16. `error`

**When it fires:** When an error occurs during streaming (API error, network issue, etc.).

**What it does:**

```typescript
case "error":
  throw value.error  // Caught by outer try-catch
```

**Purpose:** Stops the stream and triggers error handling.

**State changes:** None directly (error is thrown).

**Error handling (outer catch block):**

```typescript
} catch (e: any) {
  const error = MessageV2.fromError(e, { providerID: input.model.providerID })
  const retry = SessionRetry.retryable(error)

  if (retry !== undefined) {
    // RETRYABLE ERROR
    attempt++
    const delay = SessionRetry.delay(attempt, error.name === "APIError" ? error : undefined)
    SessionStatus.set(input.sessionID, {
      type: "retry",
      attempt,
      message: retry,
      next: Date.now() + delay
    })
    await SessionRetry.sleep(delay, input.abort).catch(() => {})
    continue  // ← Retry the stream
  }

  // NON-RETRYABLE ERROR
  input.assistantMessage.error = error
  Bus.publish(Session.Event.Error, { sessionID, error })
}
```

**Retryable errors:**

- Rate limits (429)
- Temporary network failures
- Timeout errors
- Service unavailable (503)

**Non-retryable errors:**

- Authentication failures (401)
- Invalid requests (400)
- Content policy violations
- Context length exceeded

---

### 17. `finish`

**When it fires:** When the LLM stream completely ends (after all content).

**What it does:**

```typescript
case "finish":
  break  // No-op, just acknowledge
```

**Purpose:** Marks the end of the stream. No action needed because `finish-step` already handled the cleanup.

**State changes:** None.

---

## Event Flow Summary

### Typical Single-Turn Flow

```
start
  ↓
start-step
  ↓
text-start
  ↓
text-delta (many times)
  ↓
text-end
  ↓
finish-step
  ↓
finish
```

### Tool-Calling Flow

```
start
  ↓
start-step
  ↓
text-start → text-delta → text-end  (optional: "I'll help you...")
  ↓
tool-input-start
  ↓
tool-call
  ↓
[Tool executes]
  ↓
tool-result (success) OR tool-error (failure)
  ↓
text-start → text-delta → text-end  (optional: "Here's what I found...")
  ↓
finish-step
  ↓
finish
```

### Multi-Tool Flow

```
start
  ↓
start-step
  ↓
tool-input-start → tool-call → tool-result  (Tool 1)
  ↓
tool-input-start → tool-call → tool-result  (Tool 2)
  ↓
tool-input-start → tool-call → tool-error   (Tool 3 failed)
  ↓
finish-step
  ↓
finish
```

### Reasoning Flow (Claude Extended)

```
start
  ↓
start-step
  ↓
reasoning-start
  ↓
reasoning-delta (many times)
  ↓
reasoning-end
  ↓
text-start → text-delta → text-end
  ↓
finish-step
  ↓
finish
```

---

## State Variables During Processing

The processor maintains several state variables across events:

| Variable          | Type                          | Purpose                   | Events that modify it                                                                    |
| ----------------- | ----------------------------- | ------------------------- | ---------------------------------------------------------------------------------------- |
| `currentText`     | TextPart                      | Captures text response    | `text-start` (create), `text-delta` (append), `text-end` (save/clear)                    |
| `reasoningMap`    | Record<string, ReasoningPart> | Captures reasoning blocks | `reasoning-start` (create), `reasoning-delta` (append), `reasoning-end` (save/clear)     |
| `toolcalls`       | Record<string, ToolPart>      | Tracks active tool calls  | `tool-input-start` (create), `tool-call` (update), `tool-result/tool-error` (save/clear) |
| `snapshot`        | string                        | File system snapshot ID   | `start-step` (create), `finish-step` (use/clear)                                         |
| `blocked`         | boolean                       | Whether to stop the loop  | `tool-error` (set true if permission denied)                                             |
| `needsCompaction` | boolean                       | Whether context is full   | `finish-step` (set true if overflow)                                                     |
| `attempt`         | number                        | Retry attempt counter     | Error catch block (increment on retry)                                                   |

---

## Event Source

All these events come from the LLM layer (`LLM.stream()` in `session/llm.ts`). The specific events available depend on:

1. **Provider** (OpenAI, Anthropic, Google, etc.)
2. **Model** (some models support reasoning, some don't)
3. **Configuration** (tool calling enabled/disabled)
4. **Response type** (text vs tool calls vs reasoning)

The processor is provider-agnostic - it handles events from any LLM provider that implements the stream interface.
