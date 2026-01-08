# Architecture Overview

This page explains the structure and design principles of the Twilio Claude Code Prototyping Template.

## Directory Structure

```
twilio-claude-prototyping/
├── .claude/
│   ├── commands/            # Slash command definitions
│   │   ├── orchestrate.md   # Workflow coordinator
│   │   ├── architect.md     # Design review
│   │   ├── spec.md          # Specification writer
│   │   ├── dev.md           # Developer subagent
│   │   └── ...
│   ├── skills/              # Context engineering skills
│   │   ├── context-fundamentals.md
│   │   ├── context-compression.md
│   │   └── ...
│   ├── references/          # Quick reference docs
│   │   └── twilio-cli.md    # CLI command reference
│   └── hooks/               # Automation scripts
│
├── .github/
│   ├── prompts/             # Document-driven workflow templates
│   │   ├── brainstorm.md    # Idea exploration
│   │   ├── plan.md          # Implementation planning
│   │   ├── spec.md          # Specification writing
│   │   └── execute.md       # Code generation
│   └── workflows/           # GitHub Actions CI/CD
│
├── functions/               # Twilio serverless functions
│   ├── voice/               # Voice API handlers
│   ├── messaging/           # SMS/MMS handlers
│   ├── conversation-relay/  # Voice AI WebSocket
│   ├── verify/              # Phone verification
│   ├── sync/                # Real-time state
│   ├── taskrouter/          # Task routing
│   ├── messaging-services/  # Sender pools
│   └── helpers/             # Shared utilities
│
├── assets/                  # Static files (audio, images)
├── __tests__/               # Test suites
│   ├── unit/
│   ├── integration/
│   └── e2e/
├── postman/                 # Newman E2E collections
│
├── CLAUDE.md                # Root project standards
├── WALKTHROUGH.md           # Comprehensive tutorial
└── package.json             # Dependencies and scripts
```

## Function Access Levels

Twilio Serverless uses file naming to control access:

| Suffix | Access | Use Case |
|--------|--------|----------|
| `*.js` | **Public** | Webhooks Twilio calls directly (voice/sms handlers) |
| `*.protected.js` | **Protected** | Requires valid Twilio signature (API endpoints) |
| `*.private.js` | **Private** | Only callable from other functions (helpers) |

### Example

```javascript
// functions/voice/greeting.js - PUBLIC
// Anyone can access via URL
exports.handler = async (context, event, callback) => {
  const twiml = new Twilio.twiml.VoiceResponse();
  twiml.say('Hello!');
  return callback(null, twiml);
};

// functions/verify/start.protected.js - PROTECTED
// Requires X-Twilio-Signature header
exports.handler = async (context, event, callback) => {
  // Only Twilio can call this
};

// functions/helpers/format-phone.private.js - PRIVATE
// Only callable from other functions
function formatPhone(number) {
  return number.replace(/\D/g, '');
}
module.exports = { formatPhone };
```

## CLAUDE.md Hierarchy

The project uses layered documentation for AI context:

```
CLAUDE.md (Root)
├── Project standards
├── Coding guidelines
├── Testing requirements
└── Command reference

functions/voice/CLAUDE.md
├── Voice API specifics
├── TwiML verb reference
└── Webhook parameters

functions/messaging/CLAUDE.md
├── Messaging patterns
├── SMS/MMS handling
└── Media attachments

... (each API directory has its own)
```

### Loading Context

Claude Code automatically loads:
1. Root `CLAUDE.md` for all tasks
2. Subdirectory `CLAUDE.md` when working in that directory
3. Reference docs when explicitly loaded

## Data Flow Patterns

### Inbound Voice Call

```
Phone Call → Twilio → Webhook URL → functions/voice/*.js → TwiML Response → Twilio → Caller
```

### Outbound SMS

```
Your Code → Twilio REST API → Twilio → Carrier → Recipient Phone
              ↓
         Status Callback → functions/messaging/status.protected.js
```

### Real-time State (Sync)

```
Function A → Sync Document → Webhook Event → Function B
    ↓              ↓              ↓
  Update       Real-time       React to
  State       Propagation      Changes
```

### Task Routing (TaskRouter)

```
Incoming Call → Create Task → Workflow Routes → Worker Assignment
                    ↓              ↓                    ↓
              Task Attributes  Skills Matching   Assignment Callback
```

## Design Principles

### 1. Start Simple
Default to simpler APIs. Only use advanced APIs (Sync, TaskRouter, Messaging Services) when requirements demand it.

### 2. Serverless-First
All functions run on Twilio's serverless infrastructure for zero-latency access to Twilio APIs.

### 3. TDD Workflow
Write tests first, implement to pass tests, then refactor.

### 4. AI-Assisted Development
Use slash commands and subagents for structured development workflows.

### 5. Context Engineering
Manage AI context efficiently with skills and the CLAUDE.md hierarchy.

## Environment Variables

All sensitive data goes in environment variables:

| Variable | Purpose |
|----------|---------|
| `TWILIO_ACCOUNT_SID` | Account identifier |
| `TWILIO_AUTH_TOKEN` | Account authentication |
| `TWILIO_PHONE_NUMBER` | Default outbound number |
| `TWILIO_VERIFY_SERVICE_SID` | Verify service |
| `TWILIO_SYNC_SERVICE_SID` | Sync service |
| `TWILIO_TASKROUTER_WORKSPACE_SID` | TaskRouter workspace |
| `TWILIO_MESSAGING_SERVICE_SID` | Messaging service |

Access in functions via `context.VARIABLE_NAME`.

## CI/CD Pipeline

```
Push to develop → CI Tests → Deploy to Dev Environment
Push to main → CI Tests → Deploy to Production
```

GitHub Actions handle:
- Linting
- Unit tests
- Integration tests
- Deployment

## Related Pages

- [[Getting Started]] - Setup instructions
- [[Twilio API Reference]] - API documentation
- [[Twilio Serverless Guide]] - Deployment details
- [[Claude Code Best Practices]] - AI workflow optimization
