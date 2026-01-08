# Getting Started

This guide walks you through setting up the Twilio Claude Code Prototyping Template and deploying your first function.

## Prerequisites

Before you begin, ensure you have:

- **Node.js 18+** - [Download](https://nodejs.org/)
- **Twilio Account** - [Sign up free](https://www.twilio.com/try-twilio)
- **Git** - [Download](https://git-scm.com/)
- **Claude Code** - [Get access](https://claude.ai/code)

## Step 1: Clone the Repository

```bash
# Clone the template
git clone https://github.com/wittyreference/twilio-claude-prototyping.git
cd twilio-claude-prototyping

# Or use GitHub's "Use this template" button to create your own repo
```

## Step 2: Install Dependencies

```bash
npm install
```

## Step 3: Install Twilio CLI

```bash
# Install Twilio CLI globally
npm install -g twilio-cli

# Install the serverless plugin
twilio plugins:install @twilio-labs/plugin-serverless

# Verify installation
twilio --version
```

## Step 4: Configure Twilio Profile

```bash
# Create a profile (interactive)
twilio profiles:create

# Or with flags
twilio profiles:create \
  --account-sid ACxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx \
  --auth-token your_auth_token \
  --profile my-project
```

Find your credentials at [console.twilio.com](https://console.twilio.com/).

## Step 5: Configure Environment Variables

```bash
# Copy the example file
cp .env.example .env
```

Edit `.env` with your credentials:

```bash
# Required
TWILIO_ACCOUNT_SID=ACxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
TWILIO_AUTH_TOKEN=your_auth_token_here
TWILIO_PHONE_NUMBER=+1xxxxxxxxxx

# Optional - add as needed
TWILIO_VERIFY_SERVICE_SID=VAxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
TWILIO_SYNC_SERVICE_SID=ISxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
TWILIO_TASKROUTER_WORKSPACE_SID=WSxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
TWILIO_MESSAGING_SERVICE_SID=MGxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

## Step 6: Start Local Development

```bash
# Start the local server
npm start

# Your functions are now available at http://localhost:3000
```

To test webhooks locally, use ngrok:

```bash
# Start with ngrok tunnel
npm run start:ngrok

# Note the ngrok URL for configuring Twilio webhooks
```

## Step 7: Run Tests

```bash
# Run all tests
npm test

# Run with coverage
npm run test:coverage
```

## Step 8: Deploy to Twilio

```bash
# Deploy to development environment
npm run deploy:dev

# Deploy to production
npm run deploy:prod
```

## Verify Your Setup

### Check Local Server

1. Start the server: `npm start`
2. Visit `http://localhost:3000/voice/hello` in your browser
3. You should see TwiML XML response

### Make a Test Call

1. Start with ngrok: `npm run start:ngrok`
2. Copy the ngrok URL (e.g., `https://abc123.ngrok.io`)
3. Configure your Twilio phone number:
   - Go to [console.twilio.com/phone-numbers](https://console.twilio.com/us1/develop/phone-numbers/manage/incoming)
   - Select your number
   - Set Voice webhook to: `https://abc123.ngrok.io/voice/hello`
4. Call your Twilio number

## Next Steps

- [[Architecture Overview]] - Understand the project structure
- [[Twilio API Reference]] - Explore available APIs
- [[Workflow Tutorials]] - Build your first feature
- [[Slash Command Reference]] - Learn the Claude Code commands

## Common Setup Issues

### "Module not found" errors
```bash
# Clear node_modules and reinstall
rm -rf node_modules
npm install
```

### Twilio CLI not found
```bash
# Ensure global npm bin is in PATH
export PATH="$PATH:$(npm bin -g)"
```

### Environment variables not loading
- Ensure `.env` file exists in project root
- Check for typos in variable names
- Restart the local server after changes

See [[Troubleshooting]] for more solutions.
