# Automated Equipment Anomaly Reporting & Escalation System

An end-to-end low-code automation workflow built with **Microsoft Power Platform** to streamline semiconductor/manufacturing equipment anomaly reporting, automated logging, severity-based escalation, and managerial approval tracking.

## 🎯 Problem & Solution
* **Problem:** Manual anomaly reporting via emails or spreadsheets leads to delayed responses for critical equipment failures, inconsistent data logging, and lack of audit trails for approvals.
* **Solution:** Built an automated pipeline that captures structured anomaly reports, logs them centrally, dynamically routes **Critical** incidents to Microsoft Teams via custom JSON Adaptive Cards, and automates approval status write-backs.

## 🏗️ System Architecture

```mermaid
graph TD
    A[Microsoft Forms<br/>Equipment Anomaly Report] -->|Trigger| B[Power Automate<br/>Get Response Details]
    B --> C[Microsoft Lists<br/>Log Entry: Status = Submitted]
    C --> D{Severity == Critical?}
    D -->|No: Major / Minor| E[End Flow<br/>Logged Only]
    D -->|Yes: Critical| F[Microsoft Teams<br/>Post JSON Adaptive Card Alert]
    F --> G[Power Automate Approvals<br/>Start & Wait for Approval]
    G --> H[Microsoft Lists<br/>Update Status: Approve / Reject]
```

## 🛠️ Tech Stack
* **Data Collection:** Microsoft Forms
* **Database / Logging:** Microsoft Lists (SharePoint)
* **Workflow Orchestration:** Microsoft Power Automate
* **Alerting & UI:** Microsoft Teams, Adaptive Cards (JSON v1.4)

## 📊 Database Schema (`Equipment_Anomaly_Log`)
| Column Name | Type | Description |
| :--- | :--- | :--- |
| `EquipmentID` (Title) | Single line of text | Unique tool identifier (e.g., `EQP-METRO-01`, `LITHO-04`) |
| `IssueCategory` | Choice | Failure classification (e.g., Calibration Drift, Hardware Failure) |
| `Severity` | Choice | `Critical`, `Major`, `Minor` |
| `Description` | Multiple lines of text | Detailed anomaly description |
| `Status` | Single line of text | Auto-initialized as `Submitted`, updated to `Approve` / `Reject` |
| `ReportedBy` | Single line of text | Submitter's email address |

## 📸 Workflow Demo & Screenshots

### 1. Power Automate Flow Logic
![Flow Architecture](equipment-anomaly-workflow/assets/01-flow-architecture.png)

### 2. Real-Time Critical Alert (Teams Adaptive Card)
Custom JSON payload located at [`adaptive-card/critical-alert-card.json`](equipment-anomaly-workflow/adaptive-card/critical-alert-card.json).
![Teams Alert](equipment-anomaly-workflow/assets/02-teams-alert-card.png)

### 3. Automated Managerial Approval
![Approval Card](equipment-anomaly-workflow/assets/03-approval-card.png)

### 4. Automated Status Write-Back (Microsoft Lists)
![Lists Log](equipment-anomaly-workflow/assets/04-lists-log-result.png)

## ⚠️ Limitations
* Personal proof-of-concept built with simulated data; not deployed in a real production environment and has no real users.
* Only the Critical path has escalation logic; Major/Minor are logged without notification.

## 🔭 Possible Next Steps
* Notification and SLA tracking for Major reports
* Error handling and retry logic
* A Power BI dashboard on top of the log to visualise anomaly trends by equipment and category
