
# SOC L1 Alert Triage

## 1. Introduction

Alert Triage is the process of reviewing, analyzing, and prioritizing security alerts to determine whether they represent genuine security threats.

A SOC Analyst L1 performs initial investigation to understand the alert, identify suspicious indicators, and decide whether escalation is required.

## 2. Alert Triage Process

The basic alert triage workflow includes:

1. Review the alert details.
2. Identify the affected host and user.
3. Examine the timestamp and event information.
4. Analyze source and destination IP addresses.
5. Review related logs and events.
6. Determine the severity and potential impact.
7. Classify the alert.
8. Document findings and escalate when necessary.

## 3. Important Alert Information

During an investigation, an analyst should examine:

- Alert Name
- Timestamp
- Source IP Address
- Destination IP Address
- Username
- Hostname
- Event ID
- Process Name
- Severity
- Related Events

## 4. Alert Classification

### True Positive (TP)
An alert correctly identifies genuine malicious or suspicious activity.

### False Positive (FP)
An alert identifies activity as suspicious, but investigation confirms it is legitimate.

### True Negative (TN)
A detection correctly identifies that no malicious activity occurred.

### False Negative (FN)
Malicious activity occurs but is not detected by the security system.

## 5. Investigation Example

### Scenario: Multiple Failed Login Attempts

A SIEM generates an alert after detecting multiple failed login attempts followed by a successful login from the same source IP address.

### Investigation Steps

- Review authentication logs.
- Identify the source IP address.
- Identify the targeted username.
- Examine the timestamps of failed and successful attempts.
- Check whether the successful login was expected.
- Review additional activity from the same source.

### Potential Threat

Brute Force Attack or possible account compromise.

### Recommended Actions

- Preserve relevant logs and evidence.
- Investigate the successful authentication.
- Check for suspicious activity after login.
- Escalate if compromise is suspected.

## 6. Key Takeaways

- Not every alert represents a real attack.
- Alert investigation requires supporting evidence.
- Context is important when determining alert severity.
- Proper documentation helps the SOC team continue investigations.
- L1 analysts should escalate incidents when they exceed their investigation scope.

## 7. Learning Source

TryHackMe – SOC Analyst Level 1 Pathway.
