# Workflow Tutorials

Step-by-step guides for building common Twilio applications.

## Choosing Your Workflow

This template offers two development approaches:

| Workflow | Best For | How It Works |
|----------|----------|--------------|
| **Document-Driven** | Complex projects, team collaboration | Use `.github/prompts/` templates |
| **Subagent Pipeline** | Rapid prototyping | Use `/slash` commands |
| **Hybrid** | Production features | Documents for planning, subagents for execution |

---

## Document-Driven Pipeline

Use for complex projects requiring planning artifacts.

### Step 1: Brainstorm

Use `.github/prompts/brainstorm.md`:

```
"Using the template at .github/prompts/brainstorm.md, help me brainstorm
a voice IVR system for a dental office"
```

**Creates:** Concept document with Twilio service recommendations

### Step 2: Plan

Use `.github/prompts/plan.md`:

```
"Using the template at .github/prompts/plan.md, create an implementation
plan for the dental office IVR"
```

**Creates:** `prompt_plan.md` with phases and `todo.md` for tracking

### Step 3: Specify

Use `.github/prompts/spec.md`:

```
"Using the template at .github/prompts/spec.md, write specifications
for the greeting handler"
```

**Creates:** Detailed specification document

### Step 4: Execute

Use `.github/prompts/execute.md`:

```
"Using the template at .github/prompts/execute.md, implement the
greeting handler following TDD"
```

**Creates:** Tests and implementation code

---

## Subagent Pipeline

Use for rapid prototyping with real-time feedback.

### Full Pipeline

```
/orchestrate new-feature Voice IVR for dental office
```

Runs: architect → spec → test-gen → dev → review → test → docs

### Manual Pipeline

Run each step individually:

```
/architect voice IVR for dental office
# Review recommendations

/spec dental office IVR greeting handler
# Review specification

/test-gen greeting handler
# Review failing tests

/dev implement greeting handler
# Review implementation

/review functions/voice/greeting.js
# Address feedback

/test all
# Verify everything passes

/docs functions/voice
# Update documentation
```

---

## Hybrid Approach

Best of both worlds for production features.

### Pipeline

```
Documents → /architect (review) → /spec (refine) → Subagent execution
```

### Steps

1. **Create planning documents** using `.github/prompts/`
2. **Run architect review:**
   ```
   /architect review prompt_plan.md
   ```
3. **Refine specification:**
   ```
   /spec refine
   ```
4. **Execute with subagents:**
   ```
   /orchestrate hybrid
   ```

---

## Tutorial: Voice IVR Menu

Build a phone menu with options.

### Goal

Create an IVR that:
1. Greets the caller
2. Presents menu options
3. Routes based on selection

### Step 1: Create Greeting Handler

```javascript
// functions/voice/greeting.js
exports.handler = async (context, event, callback) => {
  const twiml = new Twilio.twiml.VoiceResponse();

  const gather = twiml.gather({
    numDigits: 1,
    action: '/voice/menu-handler',
    timeout: 5
  });

  gather.say({ voice: 'Polly.Amy' },
    'Welcome to Acme Corp. ' +
    'Press 1 for sales. ' +
    'Press 2 for support. ' +
    'Press 3 for billing.'
  );

  // No input fallback
  twiml.say('We didn\'t receive your selection. Goodbye.');
  twiml.hangup();

  return callback(null, twiml);
};
```

### Step 2: Create Menu Handler

```javascript
// functions/voice/menu-handler.js
exports.handler = async (context, event, callback) => {
  const twiml = new Twilio.twiml.VoiceResponse();
  const digit = event.Digits;

  switch (digit) {
    case '1':
      twiml.say('Connecting you to sales.');
      twiml.dial('+1234567890'); // Sales number
      break;
    case '2':
      twiml.say('Connecting you to support.');
      twiml.dial('+1234567891'); // Support number
      break;
    case '3':
      twiml.say('Connecting you to billing.');
      twiml.dial('+1234567892'); // Billing number
      break;
    default:
      twiml.say('Invalid selection.');
      twiml.redirect('/voice/greeting');
  }

  return callback(null, twiml);
};
```

### Step 3: Write Tests

```javascript
// __tests__/unit/voice/greeting.test.js
describe('Voice Greeting', () => {
  it('should present menu options', async () => {
    const { handler } = require('../../../functions/voice/greeting');
    const context = createTestContext();
    const event = {};
    const callback = jest.fn();

    await handler(context, event, callback);

    const [, twiml] = callback.mock.calls[0];
    expect(twiml.toString()).toContain('Press 1 for sales');
    expect(twiml.toString()).toContain('<Gather');
  });
});
```

### Step 4: Deploy and Configure

```bash
npm run deploy:dev
```

Configure your Twilio number's voice webhook to point to:
`https://your-service.twil.io/voice/greeting`

---

## Tutorial: SMS Auto-Responder

Build a keyword-based SMS responder.

### Goal

Respond to keywords:
- "HELP" → Support information
- "HOURS" → Business hours
- Anything else → Default reply

### Implementation

```javascript
// functions/messaging/auto-respond.js
exports.handler = async (context, event, callback) => {
  const twiml = new Twilio.twiml.MessagingResponse();
  const body = event.Body.toUpperCase().trim();

  switch (body) {
    case 'HELP':
      twiml.message(
        'Need help? Call us at 1-800-555-1234 or ' +
        'email support@example.com'
      );
      break;
    case 'HOURS':
      twiml.message(
        'We are open Monday-Friday 9am-5pm EST. ' +
        'Closed weekends and holidays.'
      );
      break;
    case 'STOP':
      // Twilio handles STOP automatically
      return callback(null, twiml);
    default:
      twiml.message(
        'Thanks for your message! Reply HELP for support ' +
        'or HOURS for business hours.'
      );
  }

  return callback(null, twiml);
};
```

---

## Tutorial: Phone Verification

Implement 2FA with Twilio Verify.

### Step 1: Start Verification

```javascript
// functions/verify/start.protected.js
exports.handler = async (context, event, callback) => {
  const client = context.getTwilioClient();
  const { phoneNumber } = event;

  try {
    const verification = await client.verify.v2
      .services(context.TWILIO_VERIFY_SERVICE_SID)
      .verifications.create({
        to: phoneNumber,
        channel: 'sms'
      });

    return callback(null, {
      success: true,
      status: verification.status
    });
  } catch (error) {
    return callback(null, {
      success: false,
      error: error.message
    });
  }
};
```

### Step 2: Check Code

```javascript
// functions/verify/check.protected.js
exports.handler = async (context, event, callback) => {
  const client = context.getTwilioClient();
  const { phoneNumber, code } = event;

  try {
    const check = await client.verify.v2
      .services(context.TWILIO_VERIFY_SERVICE_SID)
      .verificationChecks.create({
        to: phoneNumber,
        code: code
      });

    return callback(null, {
      success: check.status === 'approved',
      status: check.status
    });
  } catch (error) {
    return callback(null, {
      success: false,
      error: error.message
    });
  }
};
```

---

## Tutorial: Real-Time Dashboard with Sync

Track call state across webhooks.

### Step 1: Store State

```javascript
// functions/sync/store-call-state.protected.js
exports.handler = async (context, event, callback) => {
  const client = context.getTwilioClient();
  const syncService = client.sync.v1
    .services(context.TWILIO_SYNC_SERVICE_SID);

  await syncService.documents.create({
    uniqueName: `call-${event.CallSid}`,
    data: {
      status: 'started',
      from: event.From,
      startTime: new Date().toISOString(),
      selections: []
    },
    ttl: 3600
  });

  return callback(null, { success: true });
};
```

### Step 2: Update State

```javascript
// functions/sync/update-call-state.protected.js
exports.handler = async (context, event, callback) => {
  const client = context.getTwilioClient();
  const syncService = client.sync.v1
    .services(context.TWILIO_SYNC_SERVICE_SID);

  const doc = await syncService.documents(`call-${event.CallSid}`).fetch();

  await syncService.documents(`call-${event.CallSid}`).update({
    data: {
      ...doc.data,
      selections: [...doc.data.selections, event.Digits],
      lastUpdate: new Date().toISOString()
    }
  });

  return callback(null, { success: true });
};
```

---

## Related Pages

- [[Slash Command Reference]] - Command details
- [[Twilio API Reference]] - API documentation
- [[Architecture Overview]] - Project structure
- [[Troubleshooting]] - Common issues
