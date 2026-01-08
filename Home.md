# Twilio Claude Code Prototyping Template

Welcome to the wiki for the Twilio Claude Code Prototyping Template - a GitHub template repository optimized for rapid Twilio CPaaS prototyping with Claude Code.

## Start Here

| If you want to... | Go to... |
|-------------------|----------|
| Set up the project | [[Getting Started]] |
| Understand the architecture | [[Architecture Overview]] |
| Look up a Twilio API | [[Twilio API Reference]] |
| Learn the slash commands | [[Slash Command Reference]] |
| Follow a tutorial | [[Workflow Tutorials]] |
| Optimize your AI workflow | [[Claude Code Best Practices]] |
| Manage context efficiently | [[Context Management]] |
| Deploy your functions | [[Twilio Serverless Guide]] |
| Improve call deliverability | [[Call Deliverability]] |
| Fix an issue | [[Troubleshooting]] |

## Features

- **Twilio Serverless Functions** - Pre-configured for Voice, Messaging, Conversation Relay, Verify, Sync, TaskRouter, and Messaging Services
- **Test-Driven Development** - Jest for unit/integration tests, Newman for E2E
- **CI/CD Pipeline** - GitHub Actions for testing and deployment
- **Claude Code Optimized** - Custom slash commands, CLAUDE.md hierarchy, and specialized subagents

## Quick Links

### Twilio APIs
- [[Twilio API Reference#voice|Voice]] - TwiML, webhooks, IVR
- [[Twilio API Reference#messaging|Messaging]] - SMS/MMS
- [[Twilio API Reference#verify|Verify]] - Phone verification, 2FA
- [[Twilio API Reference#sync|Sync]] - Real-time state
- [[Twilio API Reference#taskrouter|TaskRouter]] - Skills-based routing
- [[Twilio API Reference#messaging-services|Messaging Services]] - Sender pools

### Development Workflows
- [[Workflow Tutorials#document-driven-pipeline|Document-Driven Pipeline]] - Complex projects
- [[Workflow Tutorials#subagent-pipeline|Subagent Pipeline]] - Rapid prototyping
- [[Workflow Tutorials#hybrid-approach|Hybrid Approach]] - Production features

### Slash Commands
- `/orchestrate` - Run full development pipelines
- `/architect` - Design review and pattern selection
- `/spec` - Create technical specifications
- `/dev` - Implement features (TDD Green Phase)
- `/test` - Run and validate tests

See [[Slash Command Reference]] for the complete list.

## Repository Structure

```
twilio-claude-prototyping/
├── .claude/commands/        # Slash commands for Claude Code
├── .claude/skills/          # Context engineering skills
├── .claude/references/      # CLI command reference
├── .github/prompts/         # Document-driven workflow templates
├── functions/               # Twilio serverless functions
│   ├── voice/               # Voice call handlers
│   ├── messaging/           # SMS/MMS handlers
│   ├── verify/              # Phone verification
│   ├── sync/                # Real-time state sync
│   ├── taskrouter/          # Task routing
│   └── messaging-services/  # Sender pools
└── __tests__/               # Test suites
```

## External Resources

- [Main Repository](https://github.com/wittyreference/twilio-claude-prototyping)
- [WALKTHROUGH.md](https://github.com/wittyreference/twilio-claude-prototyping/blob/main/WALKTHROUGH.md) - Comprehensive tutorial
- [Twilio Documentation](https://www.twilio.com/docs)
- [Claude Code](https://claude.ai/code)
