# Claude Code Best Practices

Tips for effective AI-assisted development with Claude Code.

## CLAUDE.md Hierarchy

### Structure Your Documentation

Create layered CLAUDE.md files:

```
CLAUDE.md (Root)
├── Project standards
├── Coding conventions
├── Testing requirements
└── Available commands

functions/voice/CLAUDE.md
├── Voice API patterns
├── TwiML reference
└── Common use cases

functions/messaging/CLAUDE.md
├── SMS/MMS patterns
├── Webhook parameters
└── Error handling
```

### What to Include in Root CLAUDE.md

- Project overview and goals
- Code style guidelines
- Testing requirements
- Environment setup
- Available slash commands
- Team conventions

### What to Include in Subdirectory CLAUDE.md

- API-specific patterns
- Common code examples
- Webhook parameter tables
- Error codes and handling
- Best practices for that API

---

## Effective Prompting

### Be Specific

**Instead of:**
> "Add a voice handler"

**Say:**
> "Create a voice handler at functions/voice/greeting.js that:
> 1. Greets the caller with 'Welcome to Acme'
> 2. Presents a 3-option menu using Gather
> 3. Routes to /voice/menu-handler on input"

### Provide Context

Reference existing files:

```
"Following the pattern in functions/voice/hello.js, create a new
handler for the support menu"
```

### Use Slash Commands

Let subagents handle specialized tasks:

```
/architect voice IVR design
/spec greeting handler
/test-gen greeting handler tests
```

---

## TDD Workflow

### Red-Green-Refactor

1. **Red:** Write failing tests first (`/test-gen`)
2. **Green:** Write minimal code to pass (`/dev`)
3. **Refactor:** Improve while tests stay green (`/review`)

### Verify Tests Fail First

```bash
# Run tests before implementation
npm test

# Should see failures for new features
# FAIL  __tests__/unit/voice/greeting.test.js
```

### Keep Tests Focused

```javascript
// Good: One assertion per behavior
it('should greet the caller', () => {
  expect(twiml).toContain('Welcome');
});

it('should present menu options', () => {
  expect(twiml).toContain('<Gather');
});

// Avoid: Multiple unrelated assertions
it('should work correctly', () => {
  expect(twiml).toContain('Welcome');
  expect(twiml).toContain('<Gather');
  expect(response.statusCode).toBe(200);
});
```

---

## Plan Mode Usage

### When to Use Plan Mode

- Complex features spanning multiple files
- Architectural decisions
- Uncertain requirements
- Multi-step implementations

### Plan Mode Flow

1. Enter plan mode (Claude proposes or you request)
2. Explore codebase with read-only tools
3. Design implementation approach
4. Write plan to plan file
5. Exit plan mode for user approval
6. Execute the approved plan

### Good Plan Content

- Clear implementation steps
- File paths to modify
- Expected outcomes
- Verification method

---

## Context Management

### Monitor Context Usage

```
/context analyze
```

Shows how much context is used and what's loaded.

### Compress When Cluttered

```
/context summarize
```

Summarizes conversation history to free up context.

### Load Targeted Context

```
/context load voice
```

Loads the voice API CLAUDE.md for focused work.

### Context-Efficient Patterns

**Do:**
- Reference files by path instead of including full content
- Summarize long outputs
- Use skills for repeated patterns

**Don't:**
- Ask for entire large files repeatedly
- Include full test output in prompts
- Copy-paste large code blocks unnecessarily

---

## Code Review Patterns

### Use /review for Quality

```
/review functions/voice/greeting.js
```

Gets structured feedback on:
- Code quality
- Security issues
- Pattern compliance
- Improvement suggestions

### Review Checklist

Before considering code complete:
- [ ] Tests pass
- [ ] Linting passes
- [ ] ABOUTME comments present
- [ ] Error handling implemented
- [ ] No hardcoded credentials
- [ ] Follows project patterns

---

## Common Pitfalls

### Pitfall: Skipping Tests

**Problem:** Implementing without tests loses TDD benefits.

**Solution:** Always run `/test-gen` first, verify tests fail, then implement.

### Pitfall: Over-Engineering

**Problem:** Building complexity for hypothetical requirements.

**Solution:** Start with simplest solution. Only add complexity when tests require it.

### Pitfall: Ignoring Context Limits

**Problem:** Long sessions hit context limits unexpectedly.

**Solution:** Run `/context summarize` periodically. Start fresh sessions for new tasks.

### Pitfall: Not Using Subagents

**Problem:** Manual back-and-forth for structured tasks.

**Solution:** Use `/orchestrate` or individual subagents for development workflows.

### Pitfall: Hardcoded Values

**Problem:** Credentials or config in code.

**Solution:** Use environment variables via `context.VARIABLE_NAME`.

---

## Commit Practices

### Commit Incrementally

Commit after completing each atomic unit:
- Single function implementation
- Test file for a feature
- Bug fix

### Good Commit Messages

```bash
# Good
feat: Add voice greeting handler with menu options
fix: Handle missing Digits parameter in menu handler
test: Add unit tests for greeting handler

# Avoid
update code
fix stuff
wip
```

### Use Claude's Co-Author

Claude adds its co-author line automatically:
```
Co-Authored-By: Claude Opus 4.5 <noreply@anthropic.com>
```

---

## Session Management

### Start Fresh for New Features

Don't extend sessions indefinitely. Start fresh when:
- Switching to unrelated work
- Context is cluttered
- Previous context is no longer relevant

### Hand Off Context

When continuing work:

```
"Continuing from previous session. We implemented the voice greeting
handler. Now I need to add the menu selection handler that routes
based on DTMF input."
```

### Document Progress

Use `todo.md` or the TodoWrite tool to track multi-step work.

---

## Related Pages

- [[Context Management]] - Detailed context strategies
- [[Slash Command Reference]] - Command documentation
- [[Workflow Tutorials]] - Practical examples
- [[Architecture Overview]] - Project structure
