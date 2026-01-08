# Twilio Serverless Guide

Complete guide to Twilio Serverless Functions, CLI, and deployment.

## Overview

Twilio Serverless provides:
- **Zero-latency** access to Twilio APIs
- **Automatic scaling** with no infrastructure
- **Built-in** Twilio helper library
- **Environment variables** for configuration

---

## Function Structure

### Basic Handler

```javascript
// functions/voice/greeting.js
exports.handler = async (context, event, callback) => {
  // context: Environment variables, Twilio client
  // event: Request parameters
  // callback: Return response

  const twiml = new Twilio.twiml.VoiceResponse();
  twiml.say('Hello!');

  return callback(null, twiml);
};
```

### Handler Parameters

| Parameter | Description |
|-----------|-------------|
| `context` | Environment access and Twilio client |
| `event` | Request query params and body |
| `callback` | Response function: `callback(error, response)` |

### Context Object

```javascript
// Environment variables
const accountSid = context.TWILIO_ACCOUNT_SID;
const myVar = context.MY_CUSTOM_VAR;

// Twilio client (pre-authenticated)
const client = context.getTwilioClient();

// Domain info
const domain = context.DOMAIN_NAME;  // your-service-1234.twil.io
```

### Event Object

```javascript
// Query parameters: ?foo=bar
const foo = event.foo;

// POST body parameters
const from = event.From;
const to = event.To;
const body = event.Body;
```

---

## Access Levels

### Public Functions (*.js)

Anyone can access via URL.

```javascript
// functions/voice/greeting.js
// URL: https://your-service.twil.io/voice/greeting
```

Use for:
- Twilio webhooks
- Public API endpoints

### Protected Functions (*.protected.js)

Require valid Twilio request signature.

```javascript
// functions/api/send-sms.protected.js
// Only Twilio (or signed requests) can access
```

Use for:
- Status callbacks
- Sensitive operations

### Private Functions (*.private.js)

Only callable from other functions.

```javascript
// functions/helpers/format-phone.private.js
function formatPhone(number) {
  return number.replace(/\D/g, '');
}
module.exports = { formatPhone };

// Usage in another function:
const { formatPhone } = require(Runtime.getFunctions()['helpers/format-phone'].path);
```

Use for:
- Shared utilities
- Helper functions

---

## Twilio CLI

### Installation

```bash
# Install CLI
npm install -g twilio-cli

# Install serverless plugin
twilio plugins:install @twilio-labs/plugin-serverless

# Verify
twilio --version
```

### Profile Management

```bash
# Create profile (interactive)
twilio profiles:create

# Create with flags
twilio profiles:create \
  --account-sid ACxxxxxxxx \
  --auth-token xxxxxxxx \
  --profile my-project

# List profiles
twilio profiles:list

# Switch profile
twilio profiles:use my-project
```

### Local Development

```bash
# Start local server (port 3000)
twilio serverless:start

# With ngrok tunnel
twilio serverless:start --ngrok

# Custom port
twilio serverless:start --port 3001

# Live reload
twilio serverless:start --live

# Verbose logging
twilio serverless:start --detailed-logs
```

**Local URLs:**
- Functions: `http://localhost:3000/[path]`
- Assets: `http://localhost:3000/[filename]`

### Deployment

```bash
# Deploy to default environment
twilio serverless:deploy

# Deploy to specific environment
twilio serverless:deploy --environment dev
twilio serverless:deploy --environment production

# Deploy as production
twilio serverless:deploy --production

# With credentials (CI/CD)
twilio serverless:deploy \
  --account-sid ACxxxxxxxx \
  --api-key SKxxxxxxxx \
  --api-secret xxxxxxxx
```

### Environment Variables

```bash
# List deployed variables
twilio serverless:env:list \
  --service-sid ZSxxxxxxxx \
  --environment production

# Set variable
twilio serverless:env:set MY_VAR=value \
  --service-sid ZSxxxxxxxx \
  --environment production

# Import from .env
twilio serverless:env:import .env \
  --service-sid ZSxxxxxxxx \
  --environment production
```

### Viewing Logs

```bash
# Tail logs
twilio serverless:logs \
  --service-sid ZSxxxxxxxx \
  --environment production \
  --tail

# View debugger logs
twilio debugger:logs:list --limit 10
```

### Rollback

```bash
# List builds
twilio serverless:list builds --service-name prototype

# Activate previous build
twilio serverless:activate \
  --service-sid ZSxxxxxxxx \
  --build-sid BUxxxxxxxx \
  --environment production
```

---

## Configuration File

### .twilioserverlessrc

```json
{
  "serviceName": "prototype",
  "functionsFolder": "functions",
  "assetsFolder": "assets",
  "env": ".env",
  "pkgJson": true
}
```

| Option | Description |
|--------|-------------|
| `serviceName` | Unique name for your service |
| `functionsFolder` | Directory containing functions |
| `assetsFolder` | Directory for static assets |
| `env` | Path to environment file |
| `pkgJson` | Include package.json dependencies |

---

## Project Scripts

### package.json Scripts

```json
{
  "scripts": {
    "start": "twilio serverless:start",
    "start:ngrok": "twilio serverless:start --ngrok",
    "deploy:dev": "twilio serverless:deploy --environment dev",
    "deploy:prod": "twilio serverless:deploy --environment production",
    "test": "jest",
    "test:coverage": "jest --coverage",
    "lint": "eslint functions/"
  }
}
```

### Usage

```bash
npm start              # Local development
npm run start:ngrok    # With tunnel
npm run deploy:dev     # Deploy to dev
npm run deploy:prod    # Deploy to production
npm test               # Run tests
npm run lint           # Check code style
```

---

## Assets

### Static Files

Place files in `assets/` directory:

```
assets/
├── audio/
│   └── greeting.mp3
├── images/
│   └── logo.png
└── styles.css
```

### Accessing Assets

In TwiML:
```javascript
twiml.play(`https://${context.DOMAIN_NAME}/audio/greeting.mp3`);
```

In responses:
```javascript
const response = new Twilio.Response();
response.setBody(fs.readFileSync(Runtime.getAssets()['/data.json'].path));
```

### Asset Visibility

| Suffix | Access |
|--------|--------|
| Default | Public |
| `.private.ext` | Private (only from functions) |

---

## Dependencies

### Adding npm Packages

```bash
# Add to package.json
npm install lodash

# Or add to dependencies manually
```

Dependencies in `package.json` are deployed with your functions.

### Using Dependencies

```javascript
const _ = require('lodash');

exports.handler = async (context, event, callback) => {
  const result = _.chunk([1, 2, 3, 4], 2);
  return callback(null, { result });
};
```

---

## Error Handling

### Returning Errors

```javascript
exports.handler = async (context, event, callback) => {
  try {
    // Your logic
    return callback(null, { success: true });
  } catch (error) {
    console.error('Error:', error);
    return callback(error);  // 500 error
  }
};
```

### Custom Error Responses

```javascript
const response = new Twilio.Response();
response.setStatusCode(400);
response.setBody({ error: 'Invalid input' });
return callback(null, response);
```

### Debugging

1. Check Twilio Debugger:
   ```bash
   twilio debugger:logs:list --limit 10
   ```

2. Add console.log statements (visible in logs)

3. Test locally first:
   ```bash
   npm start
   curl http://localhost:3000/your-function
   ```

---

## Performance Tips

### Cold Starts

First invocation after idle period is slower. Mitigate with:
- Keep functions warm with scheduled pings
- Minimize dependencies
- Use built-in Twilio library

### Efficient Code

```javascript
// Good: Create client once
const client = context.getTwilioClient();

// Avoid: Creating multiple clients
// const client1 = context.getTwilioClient();
// const client2 = context.getTwilioClient();
```

### Timeout Limits

- Function timeout: 10 seconds (default)
- Maximum: 300 seconds (5 minutes)

For long operations, consider:
- Breaking into multiple functions
- Using webhooks for async processing

---

## Related Pages

- [[Getting Started]] - Setup instructions
- [[Architecture Overview]] - Project structure
- [[Twilio API Reference]] - API documentation
- [[Troubleshooting]] - Common issues
