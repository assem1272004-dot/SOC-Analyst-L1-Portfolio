
# SOC Workbooks and Lookups

## 1. Introduction

SIEM workbooks and lookup tables help SOC analysts organize investigations, analyze security data, and enrich events with additional context.

They improve investigation efficiency and help analysts identify suspicious patterns.

## 2. SIEM Workbooks

A workbook is a collection of queries, visualizations, and investigation steps used to analyze security data.

### Common Uses

- Investigating security alerts.
- Monitoring suspicious activities.
- Visualizing security events.
- Tracking trends and patterns.
- Organizing investigation workflows.

### Benefits

- Structured investigations.
- Faster access to relevant information.
- Better visibility into security events.
- Repeatable investigation procedures.

## 3. Lookup Tables

A lookup table is a reference dataset that maps existing values to additional information.

It helps enrich security events and provides useful context during investigations.

### Example

An event contains the following IP address:

192.168.1.25

A lookup table may associate this IP address with:

- Hostname: WORKSTATION-01
- Department: Finance
- Owner: Employee-01
- Asset Type: Workstation

This additional context helps the analyst understand which asset generated the event.

## 4. Workbook vs Lookup Table

| Workbooks | Lookup Tables |
|---|---|
| Organize investigation queries | Store reference information |
| Visualize security data | Enrich event data |
| Support investigation workflows | Add contextual details |
| Help analyze trends | Help identify entities |

## 5. Practical Investigation Scenario

### Scenario: Suspicious Connection

A SIEM generates an alert after detecting repeated connections to a suspicious external IP address.

### Investigation Steps

1. Identify the source and destination IP addresses.
2. Review connection timestamps.
3. Examine related network events.
4. Use available lookup data to identify the affected host.
5. Check asset ownership and department.
6. Review additional activity involving the destination IP.
7. Document findings and escalate if necessary.

### Investigation Objective

Determine whether the connection is legitimate or potentially malicious using available logs and contextual information.

## 6. Key Takeaways

- Workbooks organize and visualize investigation data.
- Lookup tables enrich events with additional context.
- Context helps analysts make better investigation decisions.
- SIEM tools can combine queries and reference data to improve investigations.
- Findings should always be supported by evidence.

## 7. Learning Source

TryHackMe – SOC Analyst Level 1 Pathway.
