# Elastic Stack: The Basics
## Security Operations Center (SOC) Investigation Portfolio

### 1. Project Overview

The Elastic Stack is a collection of technologies used to collect, process, store, search, and visualize data.

Security Operations Centers use Elastic technologies to analyze logs, monitor security events, investigate suspicious activity, and support threat detection.

This project explores the fundamentals of the Elastic Stack, its architecture, log analysis, Kibana searches, and the role of Elastic Security in security investigations.

### 2. Project Objectives

- Understand the Elastic Stack architecture.
- Learn the roles of Elasticsearch, Logstash, and Kibana.
- Understand how security logs are collected and processed.
- Learn the fundamentals of searching and filtering logs.
- Understand data fields and timestamps.
- Explore dashboards and visualizations.
- Understand how Elastic Security supports alert investigation.
- Develop practical SOC log analysis skills.

### 3. What is the Elastic Stack?

The Elastic Stack is a data platform used for searching, analyzing, storing, and visualizing data.

Its traditional core components are:

- Elasticsearch
- Logstash
- Kibana

Additional technologies such as Beats and Elastic Agent can collect and forward data.

Elastic Security provides security monitoring, detection, investigation, and related security capabilities within the Elastic ecosystem.

### 4. Elastic Stack Architecture

#### Elasticsearch

Elasticsearch is a distributed search and analytics engine.

It stores indexed data and enables users to search, filter, aggregate, and analyze events.

Security teams can use it to search authentication logs, network events, endpoint activity, and other security information.

#### Logstash

Logstash is a data processing pipeline.

It can:

- Receive data from different sources.
- Parse incoming logs.
- Transform data.
- Filter events.
- Enrich information.
- Forward processed data to a destination.

#### Kibana

Kibana provides a graphical interface for interacting with Elasticsearch.

It supports:

- Searching data
- Visualizing information
- Creating dashboards
- Analyzing events
- Monitoring information
- Supporting investigations

#### Beats

Beats are lightweight data shippers designed to collect and forward data.

Examples include:

- Filebeat: Log collection
- Metricbeat: System and service metrics
- Winlogbeat: Windows event logs

#### Elastic Agent

Elastic Agent can collect logs, metrics, and security information from systems using integrations and centralized management capabilities.

### 5. Data Flow

A typical log processing workflow:

1. A system generates logs.
2. A collection agent gathers the data.
3. Data may pass through Logstash for processing.
4. Elasticsearch stores and indexes the information.
5. Kibana provides search and visualization.
6. Security analysts investigate events and alerts.

The exact architecture depends on the organization's environment and configuration.

### 6. Important Concepts

**Index:** A structure used to organize searchable data.

**Document:** A stored record containing information in JSON format.

**Field:** An individual attribute within a document.

**Mapping:** Defines how fields are represented and indexed.

**Query:** A request to search or filter data.

**Aggregation:** Summarizes data into useful statistics.

**Data View:** A Kibana configuration used to access a group of data indices or data streams.

**Event:** A recorded activity, such as a login attempt or network connection.

### 7. Basic Log Searching in Kibana

Kibana Discover can be used to search and explore data.

Analysts can:

- Select a data view.
- Set a time range.
- Search for events.
- Filter by fields.
- Examine individual records.
- Compare events.
- Identify patterns.

#### Example: Searching Failed Authentication Events

Using KQL in Kibana:

```text
event.category: authentication AND event.outcome: failure
```

This searches for authentication events where the outcome is failure, assuming the relevant fields exist and are populated.

#### Example: Searching a Specific User

```text
user.name: "admin"
```

Searches events associated with the specified username.

#### Example: Filtering by Host

```text
host.name: "workstation-01"
```

Searches events associated with a specified hostname.

#### Example: Filtering by Event Category

```text
event.category: process
```

Searches process-related events when the category field is available.

Note: Kibana Query Language (KQL) is used for filtering data in Kibana. It is not the same as the Elasticsearch Query DSL or SQL.

### 8. Security Investigation: Repeated Failed Logins

#### Scenario

An organization identifies repeated authentication failures associated with a user account.

The analyst must determine whether the activity represents normal user behavior, an account issue, or suspicious authentication activity.

#### Investigation Process

**Step 1: Identify Authentication Events**

Search for authentication-related events and filter unsuccessful outcomes.

**Step 2: Identify the Account**

Review the user.name field and determine which account is involved.

**Step 3: Identify Source Information**

Review source.ip, source.geo, host.name, and related fields if available.

**Step 4: Analyze the Timeline**

Set an appropriate time range and identify when failures occurred.

**Step 5: Review Successful Authentication**

Search for successful authentication events associated with the account and examine their context.

**Step 6: Correlate Events**

Compare timestamps, source addresses, usernames, and other available evidence.

**Step 7: Document Findings**

Record the activity, supporting evidence, classification, and recommended response.

### 9. Elastic Security

Elastic Security provides security capabilities within the Elastic ecosystem.

Depending on configuration and licensing, capabilities may include:

- Security event monitoring
- Detection rules
- Alerts
- Investigation workflows
- Endpoint security integrations
- Threat intelligence integrations
- Timeline investigation
- Case management
- Threat hunting

### 10. Detection Rules

Detection rules identify activity that meets defined security conditions.

Examples of detection use cases:

- Repeated authentication failures
- Suspicious process activity
- Unusual account behavior
- Potential privilege escalation
- Suspicious network activity
- Unexpected administrative actions

Rules require appropriate data sources, field mappings, thresholds, and validation.

### 11. Dashboards and Visualizations

Kibana dashboards can display:

- Authentication activity
- Failed login trends
- Security alerts
- Endpoint activity
- Network traffic
- Events by hostname
- Events by user
- Alert severity distribution

Visualizations help analysts identify trends and suspicious patterns.

### 12. SOC Analyst Workflow

A typical Elastic investigation may involve:

1. Reviewing the alert.
2. Opening relevant events.
3. Selecting the correct time range.
4. Filtering related data.
5. Identifying affected accounts and systems.
6. Correlating events.
7. Reviewing supporting evidence.
8. Classifying the activity.
9. Documenting findings.
10. Escalating when necessary.

### 13. Limitations

Elastic investigations depend on available data, integrations, mappings, permissions, and configuration.

Not every environment contains all fields used in example searches.

A missing event does not automatically prove that an activity did not occur.

Analysts should verify data availability and avoid making conclusions based on incomplete evidence.

### 14. Skills Developed

- Elastic Stack fundamentals
- Elasticsearch concepts
- Log collection and processing
- Kibana Discover
- KQL search fundamentals
- Security event investigation
- Alert analysis
- Dashboard understanding
- Detection concepts
- Incident documentation

### 15. Conclusion

The Elastic Stack provides powerful capabilities for searching, analyzing, and visualizing data.

Understanding Elasticsearch, Logstash, Kibana, data collection, fields, searches, dashboards, and Elastic Security helps SOC analysts investigate security events and identify suspicious activity.

These skills are relevant to SIEM operations, threat detection, incident response, and cloud security monitoring.

### Project Status

Learning and practical exercises are in progress.

Search queries and investigation scenarios in this document are educational examples. Actual findings should be documented after completing hands-on labs.
