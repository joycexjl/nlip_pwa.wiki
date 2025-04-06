# Overview
The NLIP (Natural Language Interface Protocol) PWA consists of three main components:
1. OVON Server (server/)
2. NLIP Backend Communication (network.ts)
3. Frontend UI Components (page-home.ts and page-chat.ts)

![](https://image.pipzza.pw/1743913840299.png)

## 1. OVON Server Implementation ([server/index.ts](https://github.com/joycexjl/nlip_pwa/blob/main/server/index.ts))

### 1.1 OVON Assistant Manifest
The server serves the OVON Assistant Manifest at the `/manifest` endpoint:

```typescript
app.get('/manifest', (req, res) => {
  try {
    const manifestPath = path.join(__dirname, 'assistant-manifest.json');
    const manifest = JSON.parse(fs.readFileSync(manifestPath, 'utf8'));
    res.json(manifest);
  } catch (error) {
    console.error('Error serving manifest:', error);
    res.status(500).json({ error: 'Failed to serve manifest' });
  }
});
```
[code](https://github.com/joycexjl/nlip_pwa/blob/947016b3c21b800b99ecad01396bb0910598b08d/server/index.ts#L52C1-L62C4)

This endpoint serves the `assistant-manifest.json` file, which should contain the OVON Assistant Manifest specification including:
- Schema version
- Assistant capabilities
- Supported formats
- Service endpoints

### 1.2 SSE Streaming Implementation
The server implements Server-Sent Events (SSE) for real-time transcription:

```typescript
app.get('/stream/:sessionId', (req, res) => {
  const sessionId = req.params.sessionId;
  
  // Set SSE headers
  res.setHeader('Content-Type', 'text/event-stream');
  res.setHeader('Cache-Control', 'no-cache');
  res.setHeader('Connection', 'keep-alive');
  res.flushHeaders();

  sseClients.set(sessionId, res);
  // ... cleanup on disconnect
});
```
[code](https://github.com/joycexjl/nlip_pwa/blob/947016b3c21b800b99ecad01396bb0910598b08d/server/index.ts#L64-L86)

This follows the OVON specification for real-time communication by:
- Maintaining persistent connections
- Using proper SSE headers
- Managing client sessions

### 1.3 Audio Processing
The server handles audio data according to OVON envelope specifications:

```typescript
app.post('/audio/:sessionId', express.raw({ type: 'application/json', limit: '1mb' }), (req, res) => {
  const sessionId = req.params.sessionId;
  const envelope = req.body;

  // Validate OVON envelope
  if (!envelope?.ovon?.conversation?.id || envelope.ovon.conversation.id !== sessionId) {
    return res.status(400).json({ error: 'Invalid OVON envelope or session ID mismatch' });
  }

  // Process audio data
  const audioData = envelope.ovon.events[0]?.parameters?.dialogEvent?.features?.audio?.tokens[0]?.value;
  // ... process audio
});
```
[code](https://github.com/joycexjl/nlip_pwa/blob/947016b3c21b800b99ecad01396bb0910598b08d/server/index.ts#L205-L248)

This implementation:
- Validates OVON envelope structure
- Extracts audio data from the envelope
- Processes audio through Google Speech API
- Returns responses in OVON format

## 2. NLIP Backend Communication ([network.ts](https://github.com/joycexjl/nlip_pwa/blob/main/src/components/network.ts))

### 2.1 Message Formatting
The network module formats messages according to NLIP specifications:

```typescript
interface Message {
  control?: boolean;
  format: Format;
  subformat: Subformat;
  content: string;
  submessages?: Submessage[];
}

interface Submessage {
  label?: string | number;
  format: Format;
  subformat: Subformat;
  content: string;
}
```
[code](https://github.com/joycexjl/nlip_pwa/blob/947016b3c21b800b99ecad01396bb0910598b08d/src/components/network.ts#L32-L45)

These interfaces define the NLIP message structure, supporting:
- Control messages
- Different content formats (text, binary, token, etc.)
- Submessages for complex content
- Proper format and subformat specifications

### 2.2 Initial Connection
The `sendInitialMessage()` function establishes the NLIP connection:

```typescript
export async function sendInitialMessage(): Promise<void> {
  if (hasSentInitialMessage) {
    return;
  }

  const request: Message = {
    format: 'text',
    subformat: 'english',
    content: 'NLIP_INIT',
  };

  // ... send request to NLIP endpoint
}
```
[code](https://github.com/joycexjl/nlip_pwa/blob/947016b3c21b800b99ecad01396bb0910598b08d/src/components/network.ts#L78-L130)

This follows NLIP protocol by:
- Sending an initialization message
- Setting proper format and subformat
- Handling connection state

### 2.3 Message Sending
The `sendTextMessage()` function handles text communication:

```typescript
export async function sendTextMessage(text: string, includeHistory = true): Promise<string> {
  await sendInitialMessage();

  let content = text;
  if (!serverStoresChatHistory && includeHistory) {
    const currentSession = getCurrentChatSession();
    if (currentSession) {
      const history = formatChatHistory(currentSession);
      content = `${history}\n${text}`;
    }
  }

  const request: Message = {
    format: 'text',
    subformat: 'english',
    content,
  };
  // ... send request
}
```
[code](https://github.com/joycexjl/nlip_pwa/blob/947016b3c21b800b99ecad01396bb0910598b08d/src/components/network.ts#L192-L239)

This implementation:
- Ensures initial connection
- Manages chat history
- Formats messages according to NLIP spec
- Handles responses properly

## 3. Frontend Implementation

### 3.1 Chat Session Management ([page-chat.ts](https://github.com/joycexjl/nlip_pwa/blob/main/src/pages/page-chat.ts))
The chat component manages sessions according to NLIP requirements:

```typescript
interface ChatSession {
  id: string;
  title: string;
  messages: ChatMessage[];
  createdAt: number;
  lastUpdated: number;
}

interface ChatMessage {
  type: 'user' | 'ai';
  content: string;
  timestamp: number;
  id: string;
  image?: {
    data: string;
    type: string;
  };
}
```
[code](https://github.com/joycexjl/nlip_pwa/blob/947016b3c21b800b99ecad01396bb0910598b08d/src/pages/page-chat.ts#L25-L42)

This structure:
- Maintains session state
- Tracks message history
- Supports multimedia content
- Follows NLIP message format requirements

### 3.2 Voice Input Handling ([page-home.ts](https://github.com/joycexjl/nlip_pwa/blob/main/src/pages/page-home.ts))
The home page implements voice input following OVON specifications:

```typescript
private async toggleTranscription() {
  if (!this.isRecording) {
    this.currentPartial = '';
    this.partialTranscriptions = [];
    await element.startRecording();
    this.isRecording = true;
  } else {
    await element.stopRecording();
    this.isRecording = false;
  }
}
```
[code](https://github.com/joycexjl/nlip_pwa/blob/947016b3c21b800b99ecad01396bb0910598b08d/src/pages/page-chat.ts#L686-L740)

This implementation:
- Manages recording state
- Handles transcription updates
- Integrates with OVON server
- Maintains proper state synchronization

### 3.3 File Upload Handling
Both pages implement file upload following NLIP specifications:

```typescript
export async function handleFileUpload(file: File): Promise<{ message?: string; url?: string }> {
  try {
    const uploadUrl = await requestUploadUrl();
    const formData = new FormData();
    formData.append('file', file);

    const uploadResponse = await fetch(uploadUrl, {
      method: 'POST',
      body: formData,
    });
    // ... handle response
  } catch (error) {
    console.error('Upload error:', error);
    throw error;
  }
}
```
[code](https://github.com/joycexjl/nlip_pwa/blob/947016b3c21b800b99ecad01396bb0910598b08d/src/components/network.ts#L344-L376)

This implementation:
- Requests upload URLs
- Handles file data properly
- Manages upload state
- Follows NLIP file handling specifications

## 4. Protocol Compliance

### 4.1 OVON Compliance
The implementation follows OVON specifications by:
- Using proper envelope structure
- Implementing SSE for real-time communication
- Handling audio data correctly
- Maintaining session state
- Following manifest requirements

### 4.2 NLIP Compliance
The implementation follows NLIP specifications by:
- Using correct message formats
- Supporting required content types
- Implementing proper initialization
- Handling file uploads correctly
- Managing chat history appropriately
