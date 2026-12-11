# SOC Metrics and Objectives

## 1. Introduction

SOC metrics are measurements used to evaluate the performance and effectiveness of a Security Operations Center.

They help SOC teams understand how quickly they detect incidents, how efficiently they respond, and where improvements are needed.

## 2. Important SOC Metrics

### Mean Time to Detect (MTTD)

MTTD measures the average time taken to detect a security incident after it occurs.

A lower MTTD generally indicates faster detection.

### Mean Time to Respond (MTTR)

MTTR can refer to the average time taken to respond to an incident. Some organizations use MTTR to mean Mean Time to Recover.

Always check how the organization defines this metric.

### False Positive Rate

Measures the proportion of alerts classified as false positives.

A high rate may indicate that detection rules need improvement.

### Alert Volume

Measures the number of alerts generated during a specific period.

It helps teams understand alert workload and identify unusual increases.

### SLA Compliance

Measures whether the SOC team meets agreed response and escalation time targets.

## 3. SOC Metrics vs Objectives

Metrics provide measurable data about SOC performance.

Objectives describe what the SOC team wants to achieve.

Examples of SOC objectives:

- Reduce incident detection time.
- Improve alert investigation quality.
- Reduce unnecessary false positive alerts.
- Meet incident response SLAs.
- Improve threat detection coverage.

## 4. Simple MTTD Calculation

Imagine a SOC team investigates three incidents.

| Incident | Detection Time |
|---|---:|
| Incident 1 | 10 minutes |
| Incident 2 | 20 minutes |
| Incident 3 | 30 minutes |

MTTD = (10 + 20 + 30) / 3

MTTD = 20 minutes

This is a hypothetical example.

## 5. Why Metrics Matter

SOC metrics help organizations:

- Evaluate detection and response performance.
- Identify operational weaknesses.
- Improve investigation processes.
- Understand analyst workload.
- Support informed security decisions.

However, closing a large number of alerts does not automatically mean the SOC is performing well.

Accuracy, investigation quality, and effective incident handling are also important.

## 6. Key Takeaways

- MTTD measures average detection time.
- MTTR measures response or recovery time, depending on the organization's definition.
- False Positive Rate helps evaluate alert quality.
- Alert Volume helps measure workload.
- SLA Compliance tracks whether agreed targets are met.
- Metrics should measure quality and effectiveness, not just quantity.

## 7. Learning Source

TryHackMe – SOC Analyst Level 1 Pathway.
