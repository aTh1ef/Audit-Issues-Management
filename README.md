## Overview

This project implements an **Audit Issues Management** solution on Microsoft Dataverse and Power Apps, with a model‑driven app (**Audit Issues Manager**) and an automation layer in Power Automate.  
It allows auditors to capture audit issues, track their lifecycle via a **Status** field, and automatically log every status change into a related **IssueEvents** timeline for each issue.[3][4]

***

## Business problem

Organizations often track audit issues in spreadsheets or basic ticketing systems that capture only the **current** status of each issue.  
Management and auditors need a full history of **when and how** the status changed to understand delays, re‑opens, and bottlenecks in remediation.

Key gaps the solution addresses:

- No unified app where users can create and update audit issues with all relevant metadata.  
- No automatic, tamper‑proof log of **status transitions** (New → In Progress → On Hold → Closed, etc.).  
- No easy way, inside the issue form, to see the full history of status changes over time.

The goal is to deliver:

- A **model‑driven app** where users can create and maintain audit issues.  
- A related **events timeline** that automatically logs each status change, with timestamp and friendly description.  
- A design built entirely on **Dataverse + Power Apps + Power Automate**, deployable as a Power Platform solution.

***

## Solution components

### Dataverse tables

1. **AuditIssues** (`cr185_auditissues`)  
   - Purpose: Stores each audit issue as a record.  
   - Key columns:  
     - `Issue Title` (primary column)  
     - `Description`  
     - `Status` (Choice) – New, In Progress, On Hold, Closed, etc.  
     - `Severity` (Choice) – Low/Medium/High.  
     - `BusinessUnit`, `OwnerEmail`, `Amount`, `DueDate`, `ClosedOn`, etc.  
   - Logical ID: `cr185_auditissuesid`.  

2. **IssueEvents** (`cr185_issueevents`)  
   - Purpose: Stores a log entry for each important event on an issue, starting with status changes.  
   - Key columns:  
     - `Event Title` (text) – e.g., “Status changed to In Progress”.  
     - `EventType` (Choice) – e.g., `StatusChanged`.  
     - `EventDate` (DateTime) – when the event occurred.  
     - `Issue` (lookup to `AuditIssues`) – parent issue this event belongs to.  
     - `Notes` (text) – e.g., “Status updated by flow”.  
   - Logical ID: `cr185_issueeventsid`.  

3. **Relationship**  
   - 1‑to‑many from **AuditIssues** to **IssueEvents** (one issue, many events).  
   - Lookup column on IssueEvents: `cr185_Issue` → `cr185_auditissues`.

### Model‑driven app: Audit Issues Manager

The **Audit Issues Manager** app is a model‑driven app that exposes the Dataverse tables.  

Key UX elements:

- **AuditIssues main form**  
  - Summary section with Severity, Status, Business Unit, OwnerEmail, Amount, DueDate, ClosedOn, etc.  
  - **Issue events subgrid** embedded on the form, showing all related **IssueEvents** for the current issue in chronological order.  

- **Views**  
  - “Active Audit Issues”, “My Audit Issues”, and any custom views grouped by Status/Severity.  

Users work primarily in this app: they open an issue, update Status, and see the resulting IssueEvents entries appear automatically without manually creating child records.

### Power Automate flow: Log Audit Issue Status Changes

An **Automated cloud flow** implements the status‑change logging.[5][3]

- **Trigger**:  
  - Connector: Microsoft Dataverse.  
  - Action: **When a row is added, modified or deleted**.  
  - Parameters:  
    - `Change type`: **Modified**.  
    - `Table name`: `AuditIssues`.  
    - `Scope`: `Organization`.[3]

- **Action**:  
  - Connector: Microsoft Dataverse.  
  - Action: **Add a new row** into `IssueEvents`.[5]

Field mappings (final design):

- `Event Title` – friendly message with Status label:

  ```text
  concat(
    'Status changed to ',
    triggerOutputs()?['body/_cr185_status_label']
  )
  ```

  Here `_cr185_status_label` comes from the trigger body and contains the human‑readable choice label (e.g., “In Progress”).[6][7]

- `EventType` – choice value representing `StatusChanged` (e.g., `201960000`).  

- `EventDate` – current time in UTC:

  ```text
  utcNow()
  ```


- `Issue` – lookup back to AuditIssues via `@odata.bind`:

  ```text
  concat(
    '/cr185_auditissueses(',
    triggerOutputs()?['body/cr185_auditissuesid'],
    ')'
  )
  ```

  Dataverse requires lookup references in the form `/entityset(key)` for `@odata.bind` (here `cr185_auditissueses` is the entity set name, and `cr185_auditissuesid` is the primary key from the trigger).[8]

- `Notes` – static text: `"Status updated by flow"`.

***

## Implementation details and troubleshooting

### 1. Environment alignment

Initially, Power Automate was opened in the **Default** environment while the `AuditIssues` table and model‑driven app lived in another environment.  
Result: the trigger’s **Table name** dropdown did not list `AuditIssues` at all; it seemed like the table “did not exist”.[3]

Resolution:

- Use the environment selector (top bar) in both Power Apps and Power Automate to choose the **same environment GUID** before configuring the flow.[3]

### 2. Fixing the Issue lookup (`@odata.bind`)

First attempts mapped the lookup using only the GUID from the trigger, which led to:

- `ODataUnrecognizedPathException` errors (`Resource not found for the segment '<guid>'`).   
- Then `/cr185_auditissueses()` (empty key) when the wrong trigger field path was used.

Resolution:

- From **Edit table** → **Advanced options**, capture:
  - Schema / logical name: `cr185_auditissues`.  
  - Infer entity set name: `cr185_auditissueses`.   
- Inspect trigger raw body to find the correct ID field: `cr185_auditissuesid`.  
- Build `@odata.bind` with a full path using `concat('/cr185_auditissueses(', triggerOutputs()?['body/cr185_auditissuesid'], ')' )`.

### 3. Using the Status label instead of numeric codes

By default, `Status` as a Choice column supplies a numeric value (0/1/20196xxx). The first implementation therefore logged titles like “Status changed to 1”.[7]

Resolution:

- Inspect trigger raw body and identify both:
  - `cr185_status`: numeric value.  
  - `_cr185_status_label`: human‑readable label (“New”, “In Progress”, “On Hold”, etc.).  
- Change Event Title expression to `concat('Status changed to ', triggerOutputs()?['body/_cr185_status_label'])`.

This ensures users see meaningful text in the IssueEvents subgrid.

### 4. Validating behavior

Validation steps:

- Use **Run history** to inspect each run’s Inputs/Outputs and confirm:
  - Trigger fires on each status change.[4][3]
  - `item/cr185_Issue@odata.bind` is a valid `/cr185_auditissueses(<guid>)` URI.   
  - `cr185_eventtitle` in the Add a new row body contains the expected friendly text.

- In the **Audit Issues Manager** app:
  - Change Status on an issue to trigger the flow.  
  - Refresh the **Issue events** subgrid and verify a new row is created with correct Event Title, type, date, and notes.
