Learning Notes – Section 03

1. Endpoint Detection and Response (EDR)

What is EDR?

Endpoint Detection and Response (EDR) is a cybersecurity technology designed to continuously monitor endpoint devices such as workstations, laptops, and servers to detect suspicious activities and support incident investigation and response.

EDR collects endpoint telemetry, including process execution, network connections, file activity, and user behavior.

Key EDR Capabilities

- Endpoint Monitoring: Continuously monitors activities on endpoint devices.
- Threat Detection: Identifies suspicious behavior and potential security threats.
- Investigation: Provides detailed endpoint telemetry to help analysts understand suspicious activities.
- Threat Hunting: Helps security analysts search for indicators of compromise and malicious behavior.
- Incident Response: Supports response actions such as isolating compromised endpoints.

Important Endpoint Telemetry

EDR solutions can collect information such as:

- Process names and command-line arguments.
- Parent and child process relationships.
- File creation and modification activities.
- Network connections.
- User account activity.
- Registry changes on Windows systems.

Practical SOC Scenario

Scenario: Suspicious PowerShell Execution

A SOC analyst receives an alert indicating that PowerShell was executed with suspicious command-line arguments on an employee's workstation.

The analyst should investigate:

1. The process name and command-line arguments.
2. The parent process that launched PowerShell.
3. The username associated with the activity.
4. The process execution timestamp.
5. Any suspicious network connections.
6. Related endpoint activities.

Based on the collected evidence, the analyst can determine whether the activity is legitimate or potentially malicious.

If the endpoint is confirmed to be compromised, the analyst may recommend containment actions, such as isolating the device, according to organizational procedures and authorization.

Key Takeaways

- EDR provides visibility into endpoint activities.
- Process relationships are important during investigations.
- Endpoint telemetry helps analysts understand suspicious behavior.
- EDR supports threat detection, investigation, and incident response.


2. Security Information and Event Management (SIEM)

What is SIEM?

Security Information and Event Management (SIEM) is a cybersecurity solution that collects, centralizes, analyzes, and correlates log data from multiple sources across an organization's IT infrastructure.

SIEM helps SOC analysts detect suspicious activities, investigate security incidents, and monitor security events.

Key SIEM Capabilities

- Log Collection: Collects logs from different systems and security devices.
- Log Aggregation: Centralizes logs in one platform.
- Event Correlation: Connects related events from different sources to identify suspicious patterns.
- Threat Detection: Identifies potentially malicious activities based on rules and detection logic.
- Alerting: Generates alerts when suspicious conditions are detected.
- Investigation: Provides searchable security event data for incident analysis.

Common SIEM Data Sources

- Windows Event Logs.
- Linux System Logs.
- Firewall Logs.
- IDS/IPS Logs.
- Active Directory Logs.
- Endpoint Security Logs.
- Network Devices Logs.
- Cloud Service Logs.

Important SIEM Concepts

1. Log Collection

Gathering security logs from different systems and sending them to a centralized platform.

2. Event Correlation

Analyzing multiple events together to identify relationships that may indicate suspicious behavior.

3. Alert

A notification generated when an event or a group of events matches a detection rule or suspicious condition.

4. False Positive

An alert that indicates suspicious activity, but investigation shows that the activity is legitimate.

5. True Positive

An alert that correctly identifies actual suspicious or malicious activity.

Practical SOC Scenario

Scenario: Detecting Suspicious RDP Login Activity

A SIEM platform detects multiple failed login attempts followed by a successful RDP login.

The SOC analyst should investigate:

1. The source and destination IP addresses.
2. The username involved.
3. The timestamps of failed and successful login attempts.
4. Relevant Windows Event Logs.
5. Firewall and network activity.
6. Whether the successful login was authorized.

The analyst should correlate the available events to determine whether the activity indicates a possible brute-force attack or legitimate user behavior.

Key Takeaways

- SIEM provides centralized visibility into security events.
- Log correlation helps identify suspicious activity.
- Alerts require investigation before classification.
- SIEM supports incident detection, investigation, and reporting.
- Understanding log sources is essential for SOC analysts.

3. Splunk & Search Processing Language (SPL)

What is Splunk?

Splunk is a platform used to search, monitor, and analyze machine-generated data, including security logs and events.

In SOC environments, Splunk can be used as a SIEM solution to investigate suspicious activities, identify security threats, and monitor events across an organization's infrastructure.

Important Splunk Components

- Search & Reporting: Used to search and analyze collected data.
- Dashboards: Display security information and visualizations.
- Alerts: Notify analysts when specific conditions are met.
- Indexes: Store and organize indexed data.
- SPL: Search Processing Language used to query and analyze data.

What is SPL?

Search Processing Language (SPL) is Splunk's query language. It allows analysts to search, filter, transform, and analyze events.

Common SPL Commands

Command| Purpose
search| Search for events matching specific conditions
stats| Calculate statistics and aggregate results
table| Display selected fields
fields| Include or exclude fields
sort| Sort search results
head| Return the first results
dedup| Remove duplicate results based on selected fields
eval| Create or modify calculated fields
where| Filter results using expressions
timechart| Generate time-based visualizations

Practical SPL Examples

1. Search for failed login events

"index=windows EventCode=4625"

This query searches for Windows failed login events in the specified index.

2. Count events by source IP

"index=firewall | stats count by src_ip"

This query counts firewall events for each source IP address.

3. Display selected fields

"index=windows | table _time, host, user, EventCode"

This query displays specific fields to make investigation easier.

4. Sort events by time

"index=windows | sort - _time"

This query sorts events by timestamp in descending order.

5. Find unique source IP addresses

"index=firewall | dedup src_ip"

This query removes duplicate results based on the source IP field.

Practical SOC Scenario

Scenario: Investigating Failed Login Attempts

A SOC analyst receives an alert about multiple failed login attempts against a Windows server.

The analyst can use Splunk to:

1. Search for failed login events using Event ID 4625.
2. Identify source IP addresses.
3. Count failed attempts per source IP.
4. Identify targeted user accounts.
5. Review event timestamps.
6. Investigate whether a successful login occurred after the failed attempts.

Example query:

"index=windows EventCode=4625 | stats count by src_ip, user | sort - count"

This query helps identify source IP addresses and user accounts associated with repeated failed login attempts.

Key Takeaways

- Splunk helps SOC analysts investigate security events.
- SPL is essential for searching and analyzing log data.
- Filtering and aggregation make investigations more efficient.
- SPL queries help identify suspicious patterns and support incident investigations.

4. Incident Handling with Splunk

What is Incident Handling?

Incident Handling is the process of identifying, analyzing, containing, and responding to security incidents to minimize their impact on an organization.

Splunk can support incident handling by allowing SOC analysts to search security logs, correlate events, identify indicators of compromise, and investigate suspicious activities.

Key Investigation Activities

- Alert Investigation: Reviewing alerts to understand the suspicious activity.
- Log Analysis: Searching relevant logs to collect evidence.
- Event Correlation: Connecting related events across different data sources.
- Timeline Analysis: Understanding the sequence of activities during an incident.
- IOC Identification: Identifying suspicious IP addresses, domains, file hashes, and other indicators.
- Incident Documentation: Recording findings, evidence, and investigation results.

Incident Investigation Workflow

1. Receive and review the security alert.
2. Identify the affected host and user.
3. Collect relevant logs from available sources.
4. Search for suspicious processes and network connections.
5. Correlate events and build an incident timeline.
6. Determine the scope and potential impact.
7. Recommend containment or escalation actions.
8. Document the investigation findings.

Practical SOC Scenario

Scenario: Investigating a Suspicious Login

A SIEM alert indicates multiple failed login attempts followed by a successful login from an unfamiliar IP address.

The SOC analyst should investigate:

- Source and destination IP addresses.
- Username involved.
- Failed and successful login timestamps.
- Windows authentication events.
- Related network connections.
- Other suspicious activities associated with the affected account.

The analyst should determine whether the activity represents a possible account compromise.

If the incident is confirmed or highly suspicious, the analyst should escalate it according to the organization's incident response procedures.

Key Takeaways

- Incident handling requires structured investigation.
- Logs provide important evidence during investigations.
- Event correlation helps reconstruct suspicious activities.
- Accurate documentation supports escalation and response.
- L1 analysts should follow organizational procedures and escalate incidents when necessary.

---

5. Security Orchestration, Automation and Response (SOAR)

What is SOAR?

Security Orchestration, Automation and Response (SOAR) is a cybersecurity technology that helps security teams automate repetitive tasks, coordinate security tools, and improve incident response workflows.

SOAR enables SOC teams to handle security alerts more efficiently by using automated workflows called Playbooks.

Main SOAR Components

1. Security Orchestration

Integrates different security tools and systems so they can work together.

2. Security Automation

Automates repetitive security tasks to reduce manual effort.

3. Security Response

Coordinates actions taken to investigate, contain, and respond to security incidents.

What are SOAR Playbooks?

Playbooks are predefined workflows that describe the steps taken when a specific security incident occurs.

They help standardize incident response and reduce response time.

Examples of SOAR Automation

- Enriching suspicious IP addresses using threat intelligence services.
- Checking suspicious file hashes.
- Collecting additional information about affected users.
- Creating incident tickets automatically.
- Notifying security analysts.
- Initiating approved containment actions.

Practical SOC Scenario

Scenario: Phishing Email Investigation

A user reports receiving a suspicious email.

A SOAR playbook may automatically:

1. Extract email addresses, URLs, and file hashes.
2. Check indicators against threat intelligence sources.
3. Enrich the alert with additional information.
4. Create an incident ticket.
5. Notify the SOC analyst.
6. Request approval before performing sensitive response actions.

Benefits of SOAR

- Reduces repetitive manual tasks.
- Improves incident response efficiency.
- Standardizes investigation workflows.
- Integrates multiple security tools.
- Helps SOC analysts focus on complex investigations.

SIEM vs EDR vs SOAR

Technology| Primary Purpose
SIEM| Collecting, correlating, and analyzing security events
EDR| Monitoring and responding to endpoint threats
SOAR| Automating and coordinating security workflows

Key Takeaways

- SOAR improves security operations through automation.
- Playbooks define structured response workflows.
- Automation can reduce alert investigation time.
- Sensitive actions should follow approval and authorization procedures.

---

6. Elastic Stack Fundamentals

What is Elastic Stack?

Elastic Stack, formerly known as the ELK Stack, is a collection of tools used to collect, process, store, search, and visualize data.

It can be used for centralized log management, monitoring, troubleshooting, and security analysis.

Main Components of Elastic Stack

1. Elasticsearch

A distributed search and analytics engine that stores, indexes, and searches data.

2. Logstash

A data processing pipeline that collects, transforms, and sends data to destinations such as Elasticsearch.

3. Kibana

A visualization and analysis interface used to explore data, build dashboards, and investigate information stored in Elasticsearch.

4. Beats

Lightweight data shippers that collect and forward data from machines to Elasticsearch or Logstash.

How Elastic Stack Works

A simplified data flow:

1. Beats collect logs and metrics from endpoints.
2. Logstash processes and transforms incoming data when used.
3. Elasticsearch indexes and stores the data.
4. Kibana allows analysts to search, visualize, and explore the stored data.

Note: Not every deployment requires all four components. Beats can send data directly to Elasticsearch, and other ingestion methods are also available.

Important Elastic Stack Concepts

- Index: A logical collection of related documents.
- Document: A structured JSON record stored in Elasticsearch.
- Field: An individual piece of information inside a document.
- Query: A request used to search for specific data.
- Dashboard: A visual representation of data and metrics.
- Ingestion: The process of collecting and importing data into the platform.

Practical SOC Scenario

Scenario: Investigating Suspicious Network Activity

A SOC analyst notices unusual network connections from an internal workstation.

Using Elastic Stack, the analyst can:

1. Search for relevant network logs in Kibana.
2. Identify the source and destination IP addresses.
3. Filter events by timestamp.
4. Investigate unusual ports and connection patterns.
5. Correlate network events with endpoint information.
6. Build a timeline of suspicious activities.

Splunk vs Elastic Stack

Feature| Splunk| Elastic Stack
Search| SPL| Elasticsearch Query DSL / KQL in Kibana
Data Storage| Splunk Indexes| Elasticsearch Indices
Visualization| Splunk Dashboards| Kibana Dashboards
Data Analysis| SPL Commands| Elasticsearch Queries and Kibana
Data Ingestion| Forwarders and other inputs| Beats, Logstash, and other integrations

Both platforms can support security monitoring and incident investigation. Their architecture, query languages, licensing, and deployment options differ.

Key Takeaways

- Elastic Stack supports centralized data collection and analysis.
- Elasticsearch stores and searches indexed data.
- Logstash processes and transforms data.
- Beats collect and forward endpoint data.
- Kibana provides search and visualization capabilities.
- Elastic Stack can support security monitoring and SOC investigations.

---

7. Section 03 – Overall Summary

Throughout this section, I developed foundational knowledge of several technologies used in modern Security Operations Centers.

Main Skills and Knowledge Gained

- Understanding endpoint monitoring and threat detection using EDR.
- Understanding centralized log collection and event correlation using SIEM.
- Searching and analyzing security events using Splunk.
- Writing SPL queries to investigate suspicious activities.
- Understanding incident investigation workflows.
- Learning the fundamentals of SOAR and automated Playbooks.
- Understanding Elastic Stack architecture and its main components.
- Comparing different security monitoring and investigation platforms.

Conclusion

Completing this section strengthened my understanding of how SOC teams monitor security events, investigate suspicious activities, analyze logs, and support incident response operations.

I also gained foundational exposure to industry-relevant platforms such as Splunk and Elastic Stack.

Learning Path: TryHackMe – SOC Analyst Level 1

Section: 03 – SIEM, EDR, SOAR & Security Monitoring
