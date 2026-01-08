# Slash Command Reference

Complete reference for all slash commands available in this template.

## Workflow Commands

### /orchestrate

**Run full development pipelines**

```
/orchestrate [workflow] [task description]
```

**Workflows:**

| Workflow | Pipeline |
|----------|----------|
| `new-feature` | architect → spec → test-gen → dev → review → test → docs |
| `bug-fix` | twilio-logs → architect → test-gen → dev → review → test |
| `refactor` | test → architect → dev → review → test |
| `hybrid` | Review document artifacts → subagent execution |

**Examples:**

```
/orchestrate new-feature Add voice IVR with 3 menu options
/orchestrate bug-fix SMS webhook returning 500 errors
/orchestrate refactor voice handlers to use shared helper
/orchestrate hybrid
```

---

## Development Subagents

### /architect

**Design review and pattern selection**

```
/architect [topic or feature]
```

**Responsibilities:**
- Evaluate architecture fit
- Select appropriate Twilio services
- Recommend file placement and access levels
- Maintain CLAUDE.md documentation

**Example:**

```
/architect voice IVR menu implementation
```

**Output:** Architecture review with recommendations, domain placement, and patterns to follow.

---

### /spec

**Create technical specifications**

```
/spec [feature name]
```

**Responsibilities:**
- Write detailed function specifications
- Define acceptance criteria
- Document error handling
- Create test requirements

**Example:**

```
/spec SMS keyword routing handler
```

**Output:** Comprehensive specification document with function details, inputs/outputs, and test cases.

---

### /test-gen

**Generate failing tests (TDD Red Phase)**

```
/test-gen [feature or spec]
```

**Responsibilities:**
- Write tests before implementation
- Cover happy path and edge cases
- Include error scenarios
- Generate test fixtures

**Example:**

```
/test-gen voice greeting handler
```

**Output:** Jest test file with failing tests ready for implementation.

---

### /dev

**Implement features (TDD Green Phase)**

```
/dev [task description]
```

**Responsibilities:**
- Write minimal code to pass tests
- Follow project patterns
- Add ABOUTME comments
- Keep implementation simple

**Example:**

```
/dev Implement voice greeting handler to pass tests
```

**Output:** Implementation code that passes all tests.

---

### /review

**Code review with security audit**

```
/review [file or feature]
```

**Responsibilities:**
- Review code quality
- Check security concerns
- Verify TDD compliance
- Suggest improvements

**Example:**

```
/review functions/voice/greeting.js
```

**Output:** Review feedback with approval/changes requested.

---

### /test

**Run and validate test suites**

```
/test [scope]
```

**Scopes:**
- `unit` - Unit tests only
- `integration` - Integration tests
- `e2e` - End-to-end tests
- `all` - All test suites
- `coverage` - Tests with coverage report

**Example:**

```
/test all
/test coverage
```

**Output:** Test results and coverage report.

---

### /docs

**Documentation updates**

```
/docs [scope or file]
```

**Responsibilities:**
- Update README files
- Maintain CLAUDE.md hierarchy
- Generate API documentation
- Update inline comments

**Example:**

```
/docs functions/voice
```

**Output:** Updated documentation files.

---

## Utility Commands

### /twilio-docs

**Search Twilio documentation**

```
/twilio-docs [topic]
```

**Example:**

```
/twilio-docs TwiML Gather verb options
/twilio-docs Verify API rate limits
```

**Output:** Relevant documentation excerpts and links.

---

### /twilio-logs

**Analyze Twilio debugger logs**

```
/twilio-logs [options]
```

**Options:**
- `--limit N` - Number of logs to fetch
- `--level error|warning` - Filter by severity
- `--sid XXXX` - Specific resource SID

**Example:**

```
/twilio-logs
/twilio-logs --limit 10 --level error
```

**Output:** Analyzed error logs with suggested fixes.

---

### /deploy

**Deployment with validation**

```
/deploy [environment]
```

**Environments:**
- `dev` - Development environment
- `staging` - Staging environment
- `prod` - Production environment

**Pre-deployment checks:**
- Tests pass
- Linting passes
- No hardcoded credentials

**Example:**

```
/deploy dev
/deploy prod
```

**Output:** Deployment status and URL.

---

### /context

**Context management**

```
/context [action]
```

**Actions:**
- `summarize` - Compress current context
- `load [topic]` - Load specific API context
- `analyze` - Show context usage

**Example:**

```
/context summarize
/context load voice
/context analyze
```

**Output:** Context optimization or loaded documentation.

---

## TDD Pipeline

The subagents enforce Test-Driven Development:

```
1. /test-gen   ─►  Write failing tests (Red)
2. /dev        ─►  Write code to pass (Green)
3. /review     ─►  Review and improve
4. /test       ─►  Verify all pass
```

**Important:** The `/dev` subagent will verify failing tests exist before implementing.

---

## Using Commands

### In Claude Code CLI

```bash
# Type the command directly
/architect voice IVR

# Or use with message
"Please /architect the voice IVR feature"
```

### In VS Code Extension

Type the slash command in the chat input.

### Chaining Commands

Run commands in sequence:

```
/architect voice IVR
# Review output, then:
/spec voice IVR menu
# Review spec, then:
/test-gen voice IVR
# etc.
```

Or use `/orchestrate` to run the full pipeline automatically.

---

## Related Pages

- [[Workflow Tutorials]] - Step-by-step examples
- [[Claude Code Best Practices]] - Optimization tips
- [[Architecture Overview]] - Project structure
