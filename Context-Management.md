# Context Management

Strategies for optimizing AI context in Claude Code sessions.

## Understanding Context

### What Uses Context

- Conversation history
- File contents you've read
- Tool outputs
- System prompts (CLAUDE.md files)

### Context Limits

Claude has a finite context window. Long sessions can fill it, causing:
- Loss of earlier context
- Degraded response quality
- Need for summarization

---

## The /context Command

### Analyze Usage

```
/context analyze
```

Shows:
- Current context usage percentage
- Loaded files and their sizes
- Conversation history length

### Summarize Context

```
/context summarize
```

Compresses conversation history while preserving:
- Key decisions made
- Files modified
- Current task state

### Load Specific Context

```
/context load voice
/context load messaging
/context load verify
```

Loads the CLAUDE.md for that API domain.

---

## Context-Efficient Patterns

### Reference Files by Path

**Instead of:**
> "Here's the content of greeting.js: [entire file]"

**Say:**
> "Using the pattern in functions/voice/greeting.js, create a similar handler"

Claude will read the file when needed.

### Summarize Large Outputs

After running tests with verbose output:

```
"Summarize: Tests passed with 2 warnings about deprecated APIs.
All 15 unit tests pass. Coverage is 87%."
```

Instead of including the full test output.

### Use Skills for Repeated Patterns

Load skills at session start:

```
"Load .claude/skills/context-compression.md for this session"
```

Then reference patterns:

```
"Using the TwiML compression pattern from the loaded skill..."
```

---

## Compression Techniques

### TwiML Compression

Full TwiML:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<Response>
  <Say voice="Polly.Amy">Welcome to our service.</Say>
  <Gather numDigits="1" action="/menu" timeout="5">
    <Say>Press 1 for sales, 2 for support.</Say>
  </Gather>
  <Say>Goodbye.</Say>
  <Hangup/>
</Response>
```

Compressed reference:
```
TwiML: Say(greeting) → Gather(1 digit, /menu) → Say(options) → fallback Say+Hangup
```

### Webhook Payload Compression

Full payload:
```json
{
  "AccountSid": "ACxxxxxxxx",
  "ApiVersion": "2010-04-01",
  "CallSid": "CAxxxxxxxx",
  "CallStatus": "ringing",
  "Called": "+1234567890",
  "Caller": "+0987654321",
  "Direction": "inbound",
  "From": "+0987654321",
  "To": "+1234567890"
}
```

Compressed:
```
Incoming call: From +0987654321 → To +1234567890, Status: ringing
```

### Test Output Compression

Full output:
```
PASS __tests__/unit/voice/greeting.test.js
  Voice Greeting Handler
    ✓ should return TwiML response (23 ms)
    ✓ should include greeting message (12 ms)
    ✓ should have Gather element (8 ms)
    ✓ should set correct action URL (15 ms)

Test Suites: 1 passed, 1 total
Tests:       4 passed, 4 total
```

Compressed:
```
✓ greeting.test.js: 4/4 tests pass (greeting, message, gather, action URL)
```

---

## Session Management

### When to Start Fresh

Start a new session when:
- Switching to unrelated task
- Context feels cluttered
- Responses reference wrong context
- Starting a new feature

### Handing Off Context

When continuing work in new session:

```
"Previous session summary:
- Implemented: voice/greeting.js, voice/menu-handler.js
- Tests: All passing
- Current task: Add error handling for invalid menu selections
- Relevant files: functions/voice/menu-handler.js"
```

### Progress Tracking

Use todo.md for multi-session work:

```markdown
## Voice IVR Implementation

- [x] Create greeting handler
- [x] Create menu handler
- [x] Write unit tests
- [ ] Add error handling
- [ ] Deploy to dev
- [ ] E2E testing
```

---

## Loading Context Strategically

### At Session Start

Load only what you need:

```
"For this session, I'm working on voice handlers.
Load functions/voice/CLAUDE.md for context."
```

### Before Specific Tasks

```
"Before implementing Sync: load functions/sync/CLAUDE.md"
```

### Reference Documentation

```
"Using .claude/references/twilio-cli.md, help me deploy"
```

---

## Multi-Agent Context

### Orchestrator Awareness

When using `/orchestrate`, each subagent gets:
- Relevant CLAUDE.md files
- Task-specific instructions
- Output from previous subagents

### Handoff Patterns

Subagents pass context forward:

```
/architect output:
"Architecture Review: Voice IVR
Recommendation: PROCEED
Directory: functions/voice/
Pattern: Standard TwiML webhook"

/spec receives this context automatically
```

### Context Isolation

Each subagent focuses on its task:
- `/architect` - Architecture decisions
- `/spec` - Specifications
- `/dev` - Implementation only

This prevents context pollution.

---

## Skills Reference

### context-fundamentals.md

Core principles:
- Context is precious - use efficiently
- Prefer references over inclusions
- Summarize proactively
- Load targeted context

### context-compression.md

Techniques for:
- TwiML compression
- Webhook payload compression
- Test output compression
- Error message compression

### multi-agent-patterns.md

Patterns for:
- Orchestrated workflows
- Context handoff between subagents
- Parallel agent execution
- State preservation

### memory-systems.md

State tracking with:
- URL parameters
- Cookies
- Twilio Sync
- Session management

---

## Quick Reference

| Situation | Action |
|-----------|--------|
| Session getting long | `/context summarize` |
| Starting voice work | `/context load voice` |
| Check context usage | `/context analyze` |
| Reference a file | Mention path, don't paste content |
| Large tool output | Summarize key points |
| New unrelated task | Start fresh session |
| Multi-step work | Track in todo.md |

---

## Related Pages

- [[Claude Code Best Practices]] - General tips
- [[Slash Command Reference]] - Command details
- [[Architecture Overview]] - Project structure
