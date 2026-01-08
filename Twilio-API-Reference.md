# Twilio API Reference

Quick reference for all Twilio APIs supported in this template.

## Voice

Handle phone calls with TwiML (Twilio Markup Language).

### TwiML Verbs

| Verb | Purpose | Example |
|------|---------|---------|
| `<Say>` | Text-to-speech | `twiml.say('Hello')` |
| `<Play>` | Play audio file | `twiml.play('https://example.com/audio.mp3')` |
| `<Gather>` | Collect DTMF/speech | `twiml.gather({ numDigits: 1 })` |
| `<Dial>` | Connect to another number | `twiml.dial('+1234567890')` |
| `<Record>` | Record audio | `twiml.record({ maxLength: 30 })` |
| `<Hangup>` | End the call | `twiml.hangup()` |
| `<Redirect>` | Redirect to URL | `twiml.redirect('/next-handler')` |
| `<Pause>` | Add silence | `twiml.pause({ length: 2 })` |

### Webhook Parameters

| Parameter | Description |
|-----------|-------------|
| `CallSid` | Unique call identifier |
| `From` | Caller's phone number |
| `To` | Called phone number |
| `CallStatus` | `ringing`, `in-progress`, `completed`, etc. |
| `Digits` | DTMF digits entered (after Gather) |

### Example: IVR Menu

```javascript
exports.handler = async (context, event, callback) => {
  const twiml = new Twilio.twiml.VoiceResponse();

  const gather = twiml.gather({
    numDigits: 1,
    action: '/voice/menu-selection',
    timeout: 5
  });
  gather.say('Press 1 for sales, 2 for support.');

  twiml.say('We didn\'t receive input. Goodbye.');
  return callback(null, twiml);
};
```

---

## Messaging

Send and receive SMS/MMS messages.

### Send SMS

```javascript
const client = context.getTwilioClient();
const message = await client.messages.create({
  to: '+1234567890',
  from: context.TWILIO_PHONE_NUMBER,
  body: 'Hello from Twilio!'
});
```

### Webhook Parameters

| Parameter | Description |
|-----------|-------------|
| `MessageSid` | Unique message identifier |
| `From` | Sender's phone number |
| `To` | Recipient's phone number |
| `Body` | Message text content |
| `NumMedia` | Number of media attachments |
| `MediaUrl0` | URL of first media attachment |

### Example: Auto-Reply

```javascript
exports.handler = async (context, event, callback) => {
  const twiml = new Twilio.twiml.MessagingResponse();
  twiml.message(`You said: ${event.Body}`);
  return callback(null, twiml);
};
```

---

## Verify

Phone verification and 2FA.

### Channels

| Channel | Description |
|---------|-------------|
| `sms` | SMS text message |
| `call` | Voice phone call |
| `email` | Email message |
| `whatsapp` | WhatsApp message |

### Start Verification

```javascript
const client = context.getTwilioClient();
const verification = await client.verify.v2
  .services(context.TWILIO_VERIFY_SERVICE_SID)
  .verifications.create({
    to: '+1234567890',
    channel: 'sms'
  });
// verification.status === 'pending'
```

### Check Code

```javascript
const check = await client.verify.v2
  .services(context.TWILIO_VERIFY_SERVICE_SID)
  .verificationChecks.create({
    to: '+1234567890',
    code: '123456'
  });
// check.status === 'approved' or 'pending'
```

### Status Values

| Status | Meaning |
|--------|---------|
| `pending` | Code sent, awaiting verification |
| `approved` | Code correct |
| `canceled` | Verification canceled |
| `max_attempts_reached` | Too many incorrect attempts |
| `expired` | Code has expired |

---

## Sync

Real-time state synchronization.

### Resource Types

| Type | Use Case | Example |
|------|----------|---------|
| **Document** | Single JSON object | Settings, config |
| **List** | Ordered collection | Chat history |
| **Map** | Key-value store | User sessions |
| **Stream** | Pub/sub messaging | Typing indicators |

### Document Operations

```javascript
const syncService = client.sync.v1.services(context.TWILIO_SYNC_SERVICE_SID);

// Create
const doc = await syncService.documents.create({
  uniqueName: 'my-doc',
  data: { key: 'value' },
  ttl: 3600  // Auto-delete after 1 hour
});

// Read
const doc = await syncService.documents('my-doc').fetch();

// Update
await syncService.documents('my-doc').update({
  data: { key: 'new-value' }
});

// Delete
await syncService.documents('my-doc').remove();
```

### List Operations

```javascript
// Add item
await syncService.syncLists('my-list').syncListItems.create({
  data: { message: 'Hello' }
});

// Get items
const items = await syncService.syncLists('my-list')
  .syncListItems.list({ limit: 20 });
```

### Map Operations

```javascript
// Set by key
await syncService.syncMaps('sessions').syncMapItems.create({
  key: 'user-123',
  data: { status: 'online' }
});

// Get by key
const item = await syncService.syncMaps('sessions')
  .syncMapItems('user-123').fetch();
```

---

## TaskRouter

Skills-based task routing.

### Core Concepts

| Concept | Description |
|---------|-------------|
| **Workspace** | Container for TaskRouter config |
| **Worker** | Agent who handles tasks |
| **Task** | Work item to route |
| **Task Queue** | Queue holding tasks |
| **Workflow** | Routing rules |
| **Activity** | Worker state (Available, Offline) |

### Create Task

```javascript
const workspace = client.taskrouter.v1
  .workspaces(context.TWILIO_TASKROUTER_WORKSPACE_SID);

const task = await workspace.tasks.create({
  workflowSid: context.TWILIO_TASKROUTER_WORKFLOW_SID,
  attributes: JSON.stringify({
    type: 'support',
    language: 'english',
    priority: 1
  })
});
```

### Update Worker Activity

```javascript
await workspace.workers(workerSid).update({
  activitySid: availableActivitySid
});
```

### Assignment Instructions

| Instruction | Action |
|-------------|--------|
| `accept` | Accept the reservation |
| `reject` | Reject the reservation |
| `dequeue` | Connect call to worker |
| `redirect` | Redirect to TwiML URL |

---

## Messaging Services

Sender pools and advanced messaging.

### Key Features

| Feature | Description |
|---------|-------------|
| **Sender Pool** | Multiple numbers for scale |
| **Sticky Sender** | Same number per recipient |
| **Geographic Matching** | Local numbers when possible |
| **A2P 10DLC** | US compliance registration |

### Send via Messaging Service

```javascript
const message = await client.messages.create({
  to: '+1234567890',
  messagingServiceSid: context.TWILIO_MESSAGING_SERVICE_SID,
  body: 'Hello!'
});
// Twilio selects optimal sender from pool
```

### Schedule Message

```javascript
const message = await client.messages.create({
  to: '+1234567890',
  messagingServiceSid: context.TWILIO_MESSAGING_SERVICE_SID,
  body: 'Scheduled reminder',
  scheduleType: 'fixed',
  sendAt: new Date(Date.now() + 3600000).toISOString()
});
```

---

## Conversation Relay

Connect calls to AI/LLM backends via WebSocket.

### TwiML Setup

```javascript
exports.handler = async (context, event, callback) => {
  const twiml = new Twilio.twiml.VoiceResponse();
  const connect = twiml.connect();
  connect.conversationRelay({
    url: 'wss://your-websocket-server.com/relay',
    voice: 'Polly.Amy'
  });
  return callback(null, twiml);
};
```

### WebSocket Protocol

Messages are JSON with `type` field:

| Type | Direction | Purpose |
|------|-----------|---------|
| `setup` | Server→Client | Initial config |
| `prompt` | Server→Client | User speech |
| `interrupt` | Server→Client | User interrupted |
| `response` | Client→Server | AI response text |
| `end` | Either | End session |

---

## Error Codes

### Common Errors

| Code | API | Meaning |
|------|-----|---------|
| 11200 | All | HTTP retrieval failure |
| 21211 | Messaging | Invalid 'To' number |
| 21610 | Messaging | Recipient opted out |
| 30003 | Messaging | Unreachable destination |
| 60202 | Verify | Max send attempts |
| 54007 | Sync | Document not found |

See [[Troubleshooting]] for solutions.

## Related Pages

- [[Architecture Overview]] - System design
- [[Twilio Serverless Guide]] - Deployment
- [[Workflow Tutorials]] - Practical examples
