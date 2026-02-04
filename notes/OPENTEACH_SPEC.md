    # OpenTeach - Mobile Education Agent Specification

## 1. Product Overview

**OpenTeach** is a mobile-first AI agent for educators in India. It enables teachers to generate lesson plans, assessments, and educational content by reading reference materials from their Google Drive and producing markdown outputs.

### Core Constraints

1. **Output format**: Always Markdown (AI-native format)
2. **Reference-based**: Every output must cite reference materials (PDFs, docs, web search)
3. **Target users**: Top 0.1-0.5% cutting-edge educators (professional teachers)
4. **Platform**: Android primary (mobile-first)
5. **File system**: Google Drive as the filesystem (no local storage beyond cache)

### What It Is

- A chat interface app that connects to Google Drive
- An AI agent that reads Drive files, generates educational content
- Outputs saved back to Drive in structured folders

### What It Is Not

- A student-facing app
- A learning management system
- A file management tool (Drive handles that)

---

## 2. Architecture Overview

### High-Level Flow

```
┌─────────────────────────────────────────────────────────┐
│                   MOBILE APP (Expo)                      │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐  │
│  │  Chat UI     │    │  File Cache  │    │  Auth        │  │
│  │  (Router v4) │    │  (FS)        │    │  (Google)    │  │
│  └──────────────┘    └──────────────┘    └──────────────┘  │
└──────────────────────────┬──────────────────────────────┘
                           │ HTTPS
                           ▼
┌─────────────────────────────────────────────────────────┐
│                   BACKEND API (Bun/Hono)                   │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐│
│  │  Agent Loop  │    │  Drive Proxy │    │  Claude API  ││
│  │  (Vercel AI) │    │  (OAuth)     │    │  Integration ││
│  └──────────────┘    └──────────────┘    └──────────────┘│
└─────────────────────────────────────────────────────────┘
                           │
              ┌────────────┴────────────┐
              ▼                         ▼
        ┌──────────┐             ┌──────────┐
        │  Google  │             │  Anthropic│
        │  Drive   │             │  Claude   │
        └──────────┘             └──────────┘
```

### Key Architecture Decisions

1. **User-centric OAuth**: Each teacher authenticates with their own Google account. API quotas and storage apply to their account, not our app.

2. **No background processing**: Agent runs synchronously in foreground. Max task duration: 20 minutes. Teacher sees progress in real-time.

3. **Local file cache**: Download up to 20 files from Drive to local device storage for fast grep/read operations. Cache invalidates on folder reconnect.

4. **Markdown-only output**: All generated content is markdown with YAML frontmatter for metadata.

5. **Output/ folder convention**: Every connected folder gets an `output/` subfolder where generated content is saved.

---

## 3. File System Specification

### Drive Folder Structure

Each connected folder follows this convention:

```
/My Drive/Class 7/Science/Photosynthesis/
├── NCERT_Chapter_1.pdf              # Reference material
├── Previous_Lessons.docx            # Reference material
├── Worksheets/                      # Subfolder (recursive)
│   ├── Worksheet_1.pdf
│   └── Worksheet_2.pdf
├── AGENTS.md                        # Instructions for agent (optional)
└── output/                          # Auto-created by app
    ├── 2024_01_15_lesson_plan.md
    ├── 2024_01_16_assessment.md
    └── 2024_01_17_activities.md
```

### File Limit Rule

- **Maximum 20 files per folder** (recursively counted)
- If limit exceeded, stop at 20 and notify user: "Only reading first 20 files. Please organize into subfolders."
- Rationale: Context window limits, processing time, mobile bandwidth

### Supported File Types

| Type        | Extension  | Read Method                   | Notes           |
| ----------- | ---------- | ----------------------------- | --------------- |
| PDF         | .pdf       | Export to text via Drive API  | Primary format  |
| Word        | .docx      | Export via Drive API          | Convert to text |
| Markdown    | .md        | Direct download               | Native format   |
| Images      | .jpg, .png | OCR (Tesseract or Vision API) | For worksheets  |
| Text        | .txt       | Direct download               | Simple format   |
| Google Docs | .gdoc      | Export to markdown            | Convert format  |

### Output File Format

All outputs are Markdown with YAML frontmatter:

```markdown
---
title: "Photosynthesis - Class 7 Science"
subject: "Science"
grade: 7
board: "CBSE"
duration: "45 minutes"
references:
  - "NCERT_Chapter_1.pdf"
  - "https://example.com/science-article"
source_folder: "Photosynthesis"
created: "2024-01-15T10:30:00Z"
model: "claude-3-5-sonnet"
version: 1
---

# Learning Objectives

1. Understand the process of photosynthesis
2. Identify the role of chlorophyll
3. ...

# Lesson Plan

## Introduction (10 min)

...

## Activities

...

## Assessment

...
```

### AGENTS.md Convention

Optional file placed in root of connected folder:

```markdown
# Agent Instructions for Class 7 Science

## Teaching Style

- Use inquiry-based learning
- Include hands-on activities
- Connect to real-world examples

## Constraints

- Lessons must fit in 45 minutes
- Include at least one group activity
- Provide differentiated instruction options

## Output Format

- Always include learning objectives
- Provide homework suggestions
- Link to NCERT curriculum objectives

## Assessment Guidelines

- 20% MCQ, 30% short answer, 50% long answer
- Include rubrics
- Provide answer keys
```

---

## 4. Agent Loop Specification

### Agent Tool Set

The agent has access to these tools:

```typescript
interface ToolSet {
  // Drive operations
  drive_list: (folderId: string) => File[] // List files in folder
  drive_read: (fileId: string) => string // Read file content
  drive_write: (folderId: string, content: string, filename: string) => File
  drive_mkdir: (parentId: string, name: string) => Folder

  // Local operations (on cached files)
  glob: (pattern: string) => string[] // Find files matching pattern
  grep: (pattern: string, files: string[]) => Match[] // Search content
  read: (filepath: string, offset?: number, limit?: number) => string

  // External operations
  web_search: (query: string) => SearchResult[] // Perplexity/Serper
  web_fetch: (url: string) => string // Read webpage content
}
```

### Agent Loop Flow

```
Teacher Request
      ↓
System: "You are an educational content generator..."
      ↓
Agent receives request + AGENTS.md context
      ↓
Agent decides what information it needs:
  - Read AGENTS.md (always first if exists)
  - List files in folder
  - Read specific files
  - Search web for supplementary info
      ↓
For each file needed:
  - If not cached: download from Drive → cache
  - Read content → add to conversation context
      ↓
Agent generates content using:
  - Reference materials (20 files max in context)
  - Web search results
  - AGENTS.md instructions
  - Claude's knowledge
      ↓
Agent writes output to output/ folder
      ↓
Return final response to teacher with Drive link
```

### Token Management

- **Input context**: Up to 20 files × 50KB = 1MB text ≈ 250K tokens (with Claude 3.5 Sonnet's 200K context window)
- **Output**: Unlimited streaming (Claude supports up to 8192 output tokens, then continue pattern)
- **Truncation**: Files truncated at 50KB per file (configurable)

### Error Handling

| Error Type       | Behavior                                                   |
| ---------------- | ---------------------------------------------------------- |
| Network failure  | Retry 3× with exponential backoff, then show error to user |
| Drive API limit  | Wait and retry (unlikely with user OAuth)                  |
| File too large   | Truncate and note in response                              |
| Claude API error | Show error, partial output if available                    |
| Invalid folder   | Clear cache, prompt to reconnect                           |

---

## 5. Mobile App Specification (Expo)

### Tech Stack

- **Framework**: Expo SDK 52 with Expo Router v4
- **Navigation**: File-based routing with Expo Router
- **State**: Zustand or React Query for server state
- **Storage**: AsyncStorage for auth tokens, expo-file-system for cache
- **Voice**: expo-av for recording, Whisper API for transcription
- **UI**: React Native Paper or Tamagui

### Screen Structure

```
app/
├── (auth)/
│   ├── login.tsx           # Google Sign-In
│   └── _layout.tsx         # Auth layout
├── (app)/
│   ├── _layout.tsx         # Main app layout with drawer
│   ├── index.tsx           # Home / folder list
│   ├── chat/
│   │   ├── [folderId].tsx  # Chat interface for specific folder
│   │   └── _layout.tsx     # Chat layout
│   ├── settings.tsx        # App settings
│   └── _layout.tsx         # Root layout
├── components/
│   ├── Chat.tsx            # Chat component
│   ├── Message.tsx         # Message bubble
│   ├── FileList.tsx        # Drive file list
│   └── ...
└── hooks/
    ├── useDrive.ts         # Drive API hooks
    ├── useAgent.ts         # Agent loop hook
    └── ...
```

### Core Components

#### Chat Interface

```typescript
interface ChatScreenProps {
  folderId: string
  folderName: string
}

// Features:
// - Message list (user + assistant)
// - Text input with send button
// - Voice input button (hold to record)
// - File attachment (select from Drive)
// - Streaming response display
// - Progress indicator for long tasks
// - Cancel button during generation
```

#### Folder Browser

```typescript
interface FolderBrowserProps {
  onSelect: (folder: DriveFolder) => void
}

// Features:
// - List folders from Drive
// - Show folder contents count
// - "Connect" button to start chat
// - Refresh button
// - Search folders
```

### Data Flow

```
User opens app
      ↓
Check AsyncStorage for auth tokens
      ↓
If no tokens → Show login screen
      ↓
If tokens → Validate with Google
      ↓
Show folder list
      ↓
User selects folder
      ↓
Download AGENTS.md + up to 20 files to cache
      ↓
Open chat interface
      ↓
User sends message
      ↓
Send to backend with:
  - message text
  - folderId
  - access_token
  - cached file metadata
      ↓
Stream response back
      ↓
Display in chat UI
      ↓
Option to open output in Drive app
```

---

## 6. Backend API Specification

### Tech Stack

- **Runtime**: Bun (TypeScript)
- **Framework**: Hono (lightweight, fast)
- **AI**: Vercel AI SDK with Anthropic provider
- **Drive**: Google Drive API v3

### API Endpoints

#### POST /api/agent/chat

Main chat endpoint that runs the agent loop.

**Request:**

```json
{
  "message": "Create a 45-minute lesson plan on photosynthesis",
  "folderId": "1a2b3c4d5e6f",
  "accessToken": "ya29.a0AfH6SMBx...",
  "sessionId": "uuid-for-conversation-context",
  "history": [
    { "role": "user", "content": "..." },
    { "role": "assistant", "content": "..." }
  ]
}
```

**Response (Streaming):**

```
Server-Sent Events (SSE)

event: status
data: {"step": "reading_files", "progress": 0.2}

event: tool_call
data: {"tool": "drive_read", "file": "NCERT.pdf"}

event: content
data: {"text": "Creating lesson plan..."}

event: done
data: {"outputUrl": "https://drive.google.com/file/d/...", "filename": "2024_01_15_lesson_plan.md"}
```

#### POST /api/drive/sync

Sync folder contents to cache.

**Request:**

```json
{
  "folderId": "1a2b3c4d5e6f",
  "accessToken": "ya29.a0AfH6SMBx...",
  "maxFiles": 20
}
```

**Response:**

```json
{
  "files": [
    { "id": "...", "name": "NCERT.pdf", "mimeType": "application/pdf", "size": 12345 },
    { "id": "...", "name": "AGENTS.md", "mimeType": "text/markdown", "size": 2345 }
  ],
  "totalSize": 45678,
  "truncated": false
}
```

#### GET /api/drive/file/:fileId

Download and return file content.

**Headers:**

```
Authorization: Bearer <accessToken>
```

**Response:**

```json
{
  "content": "file content as string",
  "mimeType": "application/pdf",
  "name": "NCERT.pdf",
  "truncated": false
}
```

### Agent Loop Implementation

```typescript
// Pseudo-code for agent loop
async function runAgent(input: AgentInput): AsyncGenerator<AgentEvent> {
  // 1. Setup
  const driveClient = createDriveClient(input.accessToken);
  const files = await listFolder(driveClient, input.folderId);
  const cache = await downloadFiles(driveClient, files.slice(0, 20));

  // 2. Read AGENTS.md if exists
  const agentsMd = cache.find(f => f.name === 'AGENTS.md');
  const instructions = agentsMd ? await readFile(agentsMd.path) : '';

  // 3. Setup Vercel AI SDK
  const stream = await streamText({
    model: anthropic('claude-3-5-sonnet-20241022'),
    messages: [
      { role: 'system', content: buildSystemPrompt(instructions) },
      ...input.history,
      { role: 'user', content: input.message }
    ],
    tools: {
      drive_list: tool({...}),
      drive_read: tool({...}),
      web_search: tool({...}),
      write_output: tool({...})
    },
    maxTokens: 8192
  });

  // 4. Stream response
  for await (const chunk of stream) {
    yield { type: 'content', text: chunk.text };

    if (chunk.toolCalls) {
      yield { type: 'tool_call', tool: chunk.toolCalls };
    }
  }

  // 5. Save output to Drive
  const output = stream.fullResponse;
  const savedFile = await writeToDrive(driveClient, input.folderId, output);

  yield { type: 'done', fileUrl: savedFile.webViewLink };
}
```

---

## 7. Authentication & Security

### OAuth Flow

**Mobile App (Expo Auth Session):**

```typescript
import * as Google from "expo-auth-session/providers/google"

// Configuration
const [request, response, promptAsync] = Google.useAuthRequest({
  clientId: "YOUR_GOOGLE_CLIENT_ID",
  scopes: ["https://www.googleapis.com/auth/drive.readonly", "https://www.googleapis.com/auth/drive.file"],
  extraParams: {
    access_type: "offline", // Request refresh token
    prompt: "consent", // Force consent screen
  },
})

// Usage
const result = await promptAsync()
if (result.type === "success") {
  const { access_token, refresh_token } = result.params
  // Send to backend
}
```

**Backend (Token Management):**

- Store refresh_token encrypted at rest
- Use access_token for immediate API calls
- Auto-refresh when access_token expires (1 hour)
- Never log or expose tokens

### Security Considerations

1. **Token Storage**:
   - Mobile: SecureStore (iOS Keychain / Android Keystore)
   - Backend: Database with encryption at rest

2. **Scope Limitations**:
   - `drive.readonly`: Read-only access to Drive
   - `drive.file`: Access to files created by the app only
   - NOT `drive` (full access) - respect user privacy

3. **Data Handling**:
   - File contents pass through memory only, not stored
   - Cache auto-clears on app close
   - No logging of file contents

4. **API Security**:
   - Rate limiting per user
   - Input validation on all endpoints
   - CORS restricted to app domain

---

## 8. Offline & Error Handling

### Offline Mode

**Capabilities:**

- Draft messages saved locally
- Queue requests for when online
- View cached files while offline
- Cannot generate new content (requires Claude API)

**Implementation:**

```typescript
const offlineQueue = {
  async add(request: AgentRequest) {
    const queue = await AsyncStorage.getItem("offline_queue")
    const requests = queue ? JSON.parse(queue) : []
    requests.push({ ...request, timestamp: Date.now() })
    await AsyncStorage.setItem("offline_queue", JSON.stringify(requests))
  },

  async process() {
    const queue = await AsyncStorage.getItem("offline_queue")
    if (!queue) return

    const requests = JSON.parse(queue)
    for (const request of requests) {
      try {
        await sendToAgent(request)
      } catch (e) {
        // Keep in queue if fails
        return
      }
    }
    await AsyncStorage.removeItem("offline_queue")
  },
}
```

### Error Recovery

| Scenario                    | Behavior                                                  |
| --------------------------- | --------------------------------------------------------- |
| Network lost mid-generation | Show "Connection lost" banner, attempt resume if possible |
| Claude API rate limit       | Exponential backoff, show "Thinking longer than usual..." |
| Drive API error             | Clear cache, prompt to reconnect folder                   |
| App killed by OS            | On reopen, check for incomplete tasks, offer to resume    |
| Phone dies                  | Lost that generation, start over                          |

---

## 9. Performance Specifications

### Response Times

| Operation              | Target       | Maximum    |
| ---------------------- | ------------ | ---------- |
| Folder sync (20 files) | < 5 seconds  | 10 seconds |
| Simple chat response   | < 10 seconds | 30 seconds |
| Lesson plan generation | < 2 minutes  | 5 minutes  |
| Complex assessment     | < 3 minutes  | 10 minutes |
| Web search query       | < 5 seconds  | 10 seconds |

### Cache Management

```typescript
interface CacheConfig {
  maxFiles: 20;                    // Max files to cache
  maxFileSize: 50 * 1024 * 1024;   // 50MB per file
  totalCacheSize: 200 * 1024 * 1024; // 200MB total
  ttl: 24 * 60 * 60 * 1000;        // 24 hours TTL
}
```

### Memory Usage

- **Target**: < 150MB RAM usage
- **Peak**: < 300MB during large file processing
- **Background**: < 50MB when minimized

---

## 10. MVP Scope

### Phase 1 (MVP - 6 weeks)

**Core features:**

- [ ] Google Sign-In with user OAuth
- [ ] Connect one Drive folder
- [ ] List and cache up to 20 files
- [ ] Basic chat interface
- [ ] Generate markdown lesson plans
- [ ] Save to output/ folder
- [ ] Text input only

**Explicitly out of scope:**

- [ ] Voice input
- [ ] Multiple folder connections
- [ ] AGENTS.md support
- [ ] Web search
- [ ] Image OCR
- [ ] Offline mode
- [ ] Progress streaming

### Phase 2 (2-3 months post-MVP)

- [ ] Voice input with Whisper
- [ ] AGENTS.md support
- [ ] Web search integration
- [ ] Multiple folder connections
- [ ] Progress streaming UI
- [ ] Basic offline queue

### Phase 3 (6 months)

- [ ] Image OCR for worksheets
- [ ] Shared folder support (Google Workspace)
- [ ] Template library
- [ ] Analytics dashboard
- [ ] Vernacular language support

---

## 11. Success Metrics

### Technical Metrics

- Average response time < 2 minutes
- 99% uptime for backend API
- < 1% crash rate on mobile
- Cache hit rate > 80%

### User Metrics

- Time to first lesson plan < 5 minutes
- 70%+ users create at least 3 lesson plans in first week
- 80%+ users return within 7 days
- NPS score > 50

### Business Metrics

- 100 teachers in first month
- 500 teachers in 3 months
- 2,000 teachers in 6 months
- Conversion to paid tier > 10%

---

## 12. Open Questions

1. **Pricing model**: Free tier with limits, or direct paid from day 1?
2. **Server costs**: Claude API costs scale with usage - pricing strategy?
3. **Vernacular support**: Hindi first, then regional languages?
4. **School partnerships**: B2B sales vs. B2C organic growth?
5. **Content moderation**: Review generated content for accuracy?

---

## 13. Appendix

### A. Google Drive API Quotas (Per User)

- **Queries per day**: 1,000,000,000 (effectively unlimited)
- **Queries per 100 seconds**: 20,000
- **Queries per 100 seconds per user**: 1,000
- **File downloads**: No hard limit
- **Uploads**: 750GB per day

**For our use case:** A teacher generating 10 lesson plans/day uses ~100 API calls - well within limits.

### B. Claude API Pricing

**Claude 3.5 Sonnet:**

- Input: $3 per 1M tokens
- Output: $15 per 1M tokens

**Example calculation:**

- 20 files × 25KB = 500KB text ≈ 125K tokens input
- Output lesson plan: 5KB ≈ 12.5K tokens
- Cost per generation: $0.375 + $0.1875 = **~$0.56 per lesson plan**

### C. Recommended Project Structure

```
openteach/
├── apps/
│   └── mobile/                    # Expo app
│       ├── app/                   # Expo Router screens
│       ├── components/            # React components
│       ├── hooks/                 # Custom hooks
│       ├── lib/                   # Utilities
│       └── package.json
├── packages/
│   ├── api/                       # Hono backend
│   │   ├── src/
│   │   │   ├── routes/
│   │   │   ├── agent/
│   │   │   ├── drive/
│   │   │   └── index.ts
│   │   └── package.json
│   ├── shared/                    # Shared types
│   └── config/                    # Shared config
├── turbo.json
└── package.json
```

---

_Specification Version: 1.0_
_Last Updated: 2024-01-15_
_Status: Draft_
