# Call Deliverability

Guide to improving call answer rates with Twilio's trust and verification features.

## Why Call Deliverability Matters

Modern phone systems increasingly filter calls:
- **Carrier filtering** blocks suspected spam
- **Device apps** label unknown callers
- **Users ignore** unidentified numbers
- **Answer rates** have dropped significantly

Twilio offers solutions to verify your identity and improve trust.

---

## The Trust Ecosystem

### STIR/SHAKEN

**S**ecure **T**elephone **I**dentity **R**evisited / **S**ignature-based **H**andling of **A**sserted information using to**KEN**s

A framework for call authentication:

1. **Originating carrier** cryptographically signs the call
2. **Terminating carrier** verifies the signature
3. **Attestation level** indicates trust:

| Level | Meaning |
|-------|---------|
| **A** | Full attestation - Caller identity verified |
| **B** | Partial attestation - Customer verified, not number |
| **C** | Gateway attestation - No verification |

### Impact on Your Calls

- **Level A** calls are less likely to be blocked
- **Unverified** calls may show "Spam Likely"
- **Proper setup** improves answer rates

---

## Twilio Trust Hub

### What It Is

Trust Hub is Twilio's platform for:
- Registering your business identity
- Verifying phone numbers
- Enabling trust products

### Getting Started

1. **Go to Trust Hub** in [Twilio Console](https://console.twilio.com/us1/develop/phone-numbers/manage/trust-hub)
2. **Create Business Profile** with your company info
3. **Verify** your business (may require documentation)
4. **Add products** (Trusted Calling, Branded Calling)

---

## Trusted Calling (SHAKEN)

### What It Does

- Registers your numbers for **STIR/SHAKEN**
- Achieves **A-level attestation**
- Reduces spam labeling

### Requirements

- Verified business profile in Trust Hub
- US phone numbers
- Voice capability on numbers

### Registration Process

1. Complete Trust Hub business profile
2. Navigate to **Trusted Calling** product
3. Add phone numbers to register
4. Wait for verification (usually < 24 hours)

### Verification in Code

Check attestation status:

```javascript
const client = context.getTwilioClient();

// Get number info
const number = await client.incomingPhoneNumbers
  .list({ phoneNumber: '+1234567890' });

// Check Trust Hub status
console.log(number[0].identitySid);  // Identity association
```

---

## Voice Integrity

### What It Does

- Monitors call reputation
- Alerts on spam labeling
- Provides remediation guidance

### Dashboard Features

Access via [Twilio Console](https://console.twilio.com/us1/develop/phone-numbers/manage/voice-integrity):

- **Call reputation scores** per number
- **Spam label alerts**
- **Answer rate trends**
- **Remediation suggestions**

### Common Issues

| Issue | Cause | Solution |
|-------|-------|----------|
| "Spam Likely" label | Aggressive calling patterns | Reduce call frequency |
| Low answer rates | Number not trusted | Enable Trusted Calling |
| Carrier blocking | Pattern matches spam | Review calling behavior |

### Best Practices

1. **Maintain consistent caller ID** - Don't rotate numbers
2. **Honor opt-outs** - Remove numbers that request it
3. **Reasonable frequency** - Don't over-call
4. **Business hours** - Call during appropriate times
5. **Register numbers** - Enable STIR/SHAKEN

---

## Branded Calling

### What It Does

Displays your **business name** on recipient's phone instead of just the number.

Example:
- Without: `+1 (555) 123-4567`
- With: `Acme Corp +1 (555) 123-4567`

### Benefits

- **Increased answer rates** (up to 30% improvement)
- **Brand recognition**
- **Trust signals** to recipients

### Requirements

- Verified business in Trust Hub
- Business brand registration
- Numbers registered for branded calling
- Supported by recipient's carrier

### Registration Process

1. Complete Trust Hub verification
2. Add **Branded Calling** product
3. Create **Business Brand**:
   - Business name (as displayed)
   - Logo (optional)
   - Website
4. Associate phone numbers
5. Wait for carrier approval (varies by carrier)

### Supported Carriers

Branded Calling works with major US carriers:
- AT&T
- T-Mobile
- Verizon
- (Coverage expanding)

Note: Display depends on recipient's carrier and device support.

---

## Call Patterns to Avoid

### Spam-Like Behavior

| Pattern | Issue | Better Approach |
|---------|-------|-----------------|
| High-volume bursts | Triggers filters | Spread calls over time |
| Rotating caller IDs | Looks like spoofing | Use consistent numbers |
| Calling blocked numbers | Wastes resources | Honor opt-outs |
| After-hours calls | Poor user experience | Respect time zones |
| Short ring times | Suspicious pattern | Allow full ring duration |

### Calling Frequency

Recommendations:
- **Same number**: Max 1 call per day
- **Same campaign**: Max 3 calls per week
- **After opt-out**: Never call again

---

## Number Hygiene

### Monitor Your Numbers

```javascript
// Check number reputation via Voice Integrity API
const client = context.getTwilioClient();

// Get voice insights
const insights = await client.insights.v1
  .calls.list({ limit: 20 });
```

### Rotate Flagged Numbers

If a number gets flagged:
1. Stop using it immediately
2. Wait 30+ days
3. Re-register through Trust Hub
4. Or replace with new number

### Pool Management

For high-volume calling:
- Use multiple numbers
- Distribute calls evenly
- Monitor each number's reputation
- Replace degraded numbers

---

## Implementation Checklist

### Initial Setup

- [ ] Complete Trust Hub business profile
- [ ] Verify business identity
- [ ] Register for STIR/SHAKEN (Trusted Calling)
- [ ] Enable Voice Integrity monitoring
- [ ] Consider Branded Calling registration

### Ongoing Maintenance

- [ ] Monitor Voice Integrity dashboard weekly
- [ ] Track answer rates
- [ ] Review spam label alerts
- [ ] Update business profile as needed
- [ ] Replace flagged numbers

### Code Practices

- [ ] Use environment variables for phone numbers
- [ ] Log call outcomes
- [ ] Implement opt-out handling
- [ ] Respect rate limits

---

## Troubleshooting

### "Spam Likely" Labels

1. Check Voice Integrity dashboard
2. Verify STIR/SHAKEN registration
3. Review calling patterns
4. Reduce call frequency
5. Consider number replacement

### Low Answer Rates

1. Enable Branded Calling
2. Verify business in Trust Hub
3. Call during business hours
4. Use consistent caller ID
5. A/B test with/without branding

### Carrier Blocking

1. Contact Twilio support
2. Provide call logs
3. Review for spam patterns
4. Register with carrier ecosystems
5. Consider Trusted Calling upgrade

---

## Resources

### Twilio Documentation

- [Trust Hub Overview](https://www.twilio.com/docs/trust-hub)
- [STIR/SHAKEN](https://www.twilio.com/docs/voice/trusted-calling-with-shakenstir)
- [Voice Integrity](https://www.twilio.com/docs/voice/voice-integrity)
- [Branded Calling](https://www.twilio.com/docs/voice/branded-calling)

### Industry Resources

- [STIR/SHAKEN Framework](https://www.fcc.gov/call-authentication)
- [Robocall Mitigation](https://www.fcc.gov/robocalls)

---

## Related Pages

- [[Twilio API Reference#voice|Voice API Reference]]
- [[Troubleshooting]] - Common issues
- [[Getting Started]] - Initial setup
