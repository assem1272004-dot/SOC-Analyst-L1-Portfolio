# SOC L1 Alert Reporting

## 1. Introduction

Alert Reporting is the process of documenting security alert investigations in a clear, structured, and accurate way.

A SOC Analyst L1 must communicate investigation findings so that other analysts and security teams can understand the alert and continue the investigation when necessary.

## 2. Main Components of an Alert Report

A professional alert report should include:

### Alert Information
- Alert Name
- Alert ID
- Severity
- Detection Time
- Affected Host
- Affected Username

### Technical Details
- Source IP Address
- Destination IP Address
- Protocol and Port
- Process Name
- File Hash (if applicable)
- Relevant Event IDs
- Related Logs

### Investigation Findings
- What triggered the alert?
- What activities were observed?
- What evidence was collected?
- Is there any indication of malicious activity?
- Are additional investigations required?

### Conclusion
- Alert Classification
- Investigation Summary
- Recommended Actions
- Escalation Status

## 3. Important Reporting Principles

A good SOC report should be:

- Accurate: Include verified information.
- Clear: Use simple and professional language.
- Objective: Avoid unsupported assumptions.
- Concise: Focus on relevant evidence.
- Complete: Include the information needed for further investigation.

## 4. Example: Suspicious PowerShell Execution

### Scenario

A SIEM generates an alert after detecting suspicious PowerShell activity on an employee workstation.

### Initial Investigation

The analyst reviews:
- Process execution logs.
- Username and hostname.
- Execution timestamp.
- Parent and child processes.
- Network connections associated with the process.
- Related security events.

### Findings

The PowerShell execution requires further investigation because its purpose and legitimacy have not yet been confirmed.

### Classification

Pending further investigation.

### Recommended Actions

- Preserve relevant logs.
- Investigate the PowerShell command and its parent process.
- Review associated network connections.
- Escalate to the next-level analyst if suspicious behavior is confirmed or remains concerning.

## 5. Alert Reporting Template

The following template can be used when documenting an alert:

**Alert Name:**

**Alert ID:**

**Severity:**

**Timestamp:**

**Affected Host:**

**Affected User:**

**Source IP:**

**Destination IP:**

**Description:**

**Investigation Steps:**

**Findings:**

**Classification:**

**Recommended Actions:**

**Escalation Status:**

## 6. Key Takeaways

- Documentation is an essential SOC responsibility.
- Reports must be based on evidence.
- Clear reporting improves communication between SOC teams.
- Unconfirmed suspicious activity should not be reported as a confirmed attack.
- Proper escalation ensures that complex incidents receive further investigation.

## 7. Learning Source

TryHackMe – SOC Analyst Level 1 Pathway.
