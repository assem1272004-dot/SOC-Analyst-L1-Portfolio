# Introduction to Phishing

## 1. What Is Phishing?

Phishing is a social engineering attack in which an attacker attempts to trick users into revealing sensitive information, clicking malicious links, or downloading harmful attachments.

Attackers often impersonate trusted organizations or individuals to gain the victim's trust.

## 2. Common Types of Phishing

### Email Phishing
Fraudulent emails sent to many users, usually impersonating legitimate organizations.

### Spear Phishing
A targeted phishing attack designed for a specific person or organization.

### Whaling
A targeted attack against senior executives or other high-profile individuals.

### Smishing
Phishing attacks conducted through SMS or text messages.

### Vishing
Phishing attacks conducted through voice calls.

### Clone Phishing
An attacker creates a copy of a legitimate email but replaces its original link or attachment with a malicious one.

## 3. Common Phishing Indicators

SOC analysts should look for indicators such as:

- Suspicious or lookalike sender domains.
- Unexpected requests for passwords or sensitive information.
- Urgent or threatening language.
- Unexpected attachments.
- Links whose actual destination differs from the displayed text.
- Unusual sender addresses or reply-to addresses.
- Requests for payments or changes to financial details.

A single indicator does not always confirm phishing. Analysts should evaluate the available evidence.

## 4. Phishing Investigation

When investigating a phishing alert, an L1 analyst should:

1. Identify the sender and recipient.
2. Review the email subject and message content.
3. Examine the sender address and reply-to address.
4. Inspect email headers when available.
5. Review URLs safely using approved security tools.
6. Identify unexpected attachments.
7. Check whether the user clicked a link or opened an attachment.
8. Search for related endpoint or network alerts.
9. Document findings and escalate suspicious activity according to SOC procedures.

Never open suspicious attachments or click suspicious links during an investigation.

## 5. Practical Investigation Scenario

### Scenario: Suspicious Password Verification Email

A user reports receiving an email claiming to be from Microsoft 365.

The email asks the user to verify their password through an unfamiliar link.

### Investigation Questions

- Does the sender domain belong to the legitimate organization?
- Does the reply-to address look suspicious?
- Does the displayed link match its actual destination?
- Does the message create unusual urgency?
- Did the user click the link?
- Are there related authentication or endpoint alerts?

### Possible SOC Actions

- Preserve the original email and available evidence.
- Investigate the sender, headers, and URLs safely.
- Check for related security events.
- Document the investigation.
- Escalate if malicious activity is suspected.

## 6. Key Takeaways

- Phishing uses social engineering to deceive users.
- Phishing can happen through email, SMS, and voice calls.
- Sender identity, URLs, attachments, and message content are important investigation elements.
- SOC analysts should correlate phishing alerts with endpoint and authentication logs.
- Evidence should be documented before escalation.
- Suspicious links and attachments should never be opened during an investigation.

## 7. Learning Source

TryHackMe – SOC Analyst Level 1 Pathway.
