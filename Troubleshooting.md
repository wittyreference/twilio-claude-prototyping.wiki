# Troubleshooting

Common issues and solutions when working with this template.

## Setup Issues

### Node.js Version Errors

**Error:** `engines.node` version mismatch

**Solution:**
```bash
# Check your Node version
node --version

# Should be 18+. If not, install via nvm:
nvm install 18
nvm use 18
```

### Twilio CLI Not Found

**Error:** `twilio: command not found`

**Solution:**
```bash
# Install globally
npm install -g twilio-cli

# Add to PATH if needed
export PATH="$PATH:$(npm bin -g)"

# Verify
twilio --version
```

### Serverless Plugin Missing

**Error:** `Plugin @twilio-labs/plugin-serverless not found`

**Solution:**
```bash
twilio plugins:install @twilio-labs/plugin-serverless
```

### Environment Variables Not Loading

**Symptoms:** `context.TWILIO_ACCOUNT_SID` is undefined

**Solutions:**
1. Ensure `.env` file exists in project root
2. Check for typos in variable names
3. Restart the local server
4. Verify file format (no spaces around `=`)

```bash
# Correct
TWILIO_ACCOUNT_SID=ACxxxxxxxx

# Wrong
TWILIO_ACCOUNT_SID = ACxxxxxxxx
```

---

## Authentication Errors

### Invalid Credentials

**Error:** `Authentication Error - invalid username`

**Solutions:**
1. Verify Account SID starts with `AC`
2. Check Auth Token is correct (not API Key)
3. Regenerate Auth Token in Console if needed

```bash
# Check current profile
twilio profiles:list

# Re-create profile
twilio profiles:remove my-profile
twilio profiles:create --profile my-profile
```

### Signature Validation Failed

**Error:** `Twilio Request Validation Failed` on protected functions

**Causes:**
- Missing X-Twilio-Signature header
- Wrong Auth Token in environment
- URL mismatch between webhook config and actual URL

**Solutions:**
1. For local testing, use public functions (*.js) instead
2. Ensure webhook URL matches exactly (including https)
3. Verify Auth Token matches account

---

## Deployment Issues

### Service Name Conflict

**Error:** `Service already exists with this name`

**Solution:**
```bash
# Use override flag
twilio serverless:deploy --override-existing-project

# Or change serviceName in .twilioserverlessrc
```

### Function Not Found After Deploy

**Symptoms:** 404 errors on deployed functions

**Solutions:**
1. Check function file extension (.js, .protected.js)
2. Verify functions are in `functions/` directory
3. Check deployment output for errors

```bash
# List deployed functions
twilio serverless:list
```

### Environment Variables Missing in Production

**Solution:**
```bash
# Import .env to deployed service
twilio serverless:env:import .env \
  --service-sid ZSxxxxxxxx \
  --environment production
```

---

## TwiML Errors

### Document Parse Failure (12100)

**Error:** `Document parse failure`

**Causes:**
- Invalid XML in TwiML response
- JavaScript error before TwiML generation
- Wrong Content-Type header

**Solutions:**
```javascript
// Always return valid TwiML
exports.handler = async (context, event, callback) => {
  const twiml = new Twilio.twiml.VoiceResponse();

  try {
    // Your logic
    twiml.say('Hello');
  } catch (error) {
    // Still return valid TwiML on error
    twiml.say('An error occurred. Please try again.');
  }

  return callback(null, twiml);
};
```

### Gather Not Working

**Symptoms:** Digits not captured, callback not triggered

**Solutions:**
1. Check `action` URL is correct and accessible
2. Verify `timeout` is sufficient
3. Ensure `numDigits` or `finishOnKey` is set

```javascript
const gather = twiml.gather({
  numDigits: 1,
  action: '/voice/handle-input',  // Must be accessible
  timeout: 5,
  method: 'POST'
});
gather.say('Press 1 for sales.');
```

### Dial Not Connecting

**Symptoms:** Call doesn't connect to dialed number

**Solutions:**
1. Verify the number format (E.164: +1234567890)
2. Check account has calling permissions
3. Ensure number is not on blocklist

```javascript
// Correct format
twiml.dial('+1234567890');

// Wrong
twiml.dial('123-456-7890');
```

---

## Messaging Errors

### Invalid 'To' Number (21211)

**Causes:**
- Number not in E.164 format
- Invalid phone number
- Landline for SMS

**Solution:**
```javascript
// Always use E.164 format
const message = await client.messages.create({
  to: '+1234567890',  // With + and country code
  from: context.TWILIO_PHONE_NUMBER,
  body: 'Hello'
});
```

### Unsubscribed Recipient (21610)

**Error:** `Attempt to send to unsubscribed recipient`

**Solution:**
- Respect opt-outs (STOP, UNSUBSCRIBE)
- Remove number from your list
- Never retry to opted-out numbers

### Rate Limit Exceeded

**Error:** `Too many requests`

**Solutions:**
1. Add delays between messages
2. Use message queuing
3. Request higher limits from Twilio

```javascript
// Add delay between sends
const delay = ms => new Promise(resolve => setTimeout(resolve, ms));

for (const recipient of recipients) {
  await client.messages.create({...});
  await delay(100);  // 100ms between messages
}
```

---

## Verify Errors

### Max Attempts Reached (60202)

**Error:** `Max send attempts reached`

**Solution:**
- Wait for cooldown period (default 10 minutes)
- Implement retry limits in your app
- Consider fallback to voice

```javascript
try {
  const verification = await client.verify.v2
    .services(serviceSid)
    .verifications.create({ to: phoneNumber, channel: 'sms' });
} catch (error) {
  if (error.code === 60202) {
    return callback(null, {
      success: false,
      error: 'Too many attempts. Please wait 10 minutes.'
    });
  }
}
```

### Invalid Phone Number (60223)

**Solutions:**
1. Validate number format before sending
2. Use E.164 format
3. Check number is mobile for SMS

---

## Sync Errors

### Document Not Found (54007)

**Solution:**
```javascript
try {
  const doc = await syncService.documents('my-doc').fetch();
} catch (error) {
  if (error.code === 54007) {
    // Create if doesn't exist
    const doc = await syncService.documents.create({
      uniqueName: 'my-doc',
      data: { initialized: true }
    });
  }
}
```

### Data Too Large (54301)

**Error:** `Document data too large`

**Solution:**
- Documents max 16KB
- Use Lists or Maps for larger data
- Compress data if possible

---

## Test Failures

### Tests Timeout

**Symptoms:** Tests hang or timeout

**Solutions:**
1. Add explicit timeouts
2. Mock external calls in unit tests
3. Use test credentials

```javascript
jest.setTimeout(10000);  // 10 second timeout

it('should complete within timeout', async () => {
  // test code
}, 5000);  // 5 second limit for this test
```

### Mock vs Real API

**Issue:** Tests using real Twilio API

**Note:** This template uses real APIs, not mocks. Ensure:
- Test credentials are configured
- Test phone numbers are used
- Rate limits are respected

---

## Webhook Debugging

### Webhook Not Receiving Requests

**Checklist:**
1. URL is publicly accessible (use ngrok for local)
2. Correct HTTP method (POST for most webhooks)
3. No firewall blocking
4. SSL certificate valid (for https)

```bash
# Start with ngrok for local testing
npm run start:ngrok

# Note the https URL and configure in Twilio Console
```

### Checking Webhook Logs

```bash
# View Twilio debugger logs
twilio debugger:logs:list --limit 10

# View serverless logs
twilio serverless:logs --service-sid ZSxxxx --tail
```

### Testing Webhooks Manually

```bash
# Simulate voice webhook
curl -X POST http://localhost:3000/voice/greeting \
  -d "From=+1234567890" \
  -d "To=+0987654321" \
  -d "CallSid=CAtest"

# Simulate SMS webhook
curl -X POST http://localhost:3000/messaging/incoming \
  -d "From=+1234567890" \
  -d "Body=Hello"
```

---

## Quick Diagnostic Commands

```bash
# Check CLI version
twilio --version

# Verify profile
twilio profiles:list

# Test API access
twilio api:core:accounts:fetch

# Check recent errors
twilio debugger:logs:list --limit 5

# List deployed services
twilio serverless:list

# View deployed environment variables
twilio serverless:env:list --service-sid ZSxxxx --environment production
```

---

## Getting Help

### Twilio Support

- [Twilio Console](https://console.twilio.com/) - Account management
- [Twilio Docs](https://www.twilio.com/docs) - Official documentation
- [Twilio Support](https://support.twilio.com/) - Contact support

### Claude Code

- Check CLAUDE.md files for project standards
- Use `/twilio-docs [topic]` for documentation
- Use `/twilio-logs` to analyze errors

### Community

- [Stack Overflow](https://stackoverflow.com/questions/tagged/twilio) - Q&A
- [Twilio GitHub](https://github.com/twilio) - Libraries and SDKs

---

## Related Pages

- [[Getting Started]] - Initial setup
- [[Twilio Serverless Guide]] - Deployment help
- [[Twilio API Reference]] - API documentation
