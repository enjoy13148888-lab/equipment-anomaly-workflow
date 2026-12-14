## ⚙️ How It Works
1. **Form submission** – A Microsoft Form collects Equipment ID, Issue Category, Severity (Critical / Major / Minor), and Description.
2. **Trigger & retrieval** – Power Automate starts when a new response is submitted and retrieves the response details.
3. **Central logging** – Every report is written to a Microsoft Lists log (`Equipment_Anomaly_Log`) with Status = Submitted.
4. **Severity routing** – A condition checks whether Severity is Critical. Major and Minor reports are logged only.
5. **Critical escalation** – Critical reports trigger a custom JSON Adaptive Card posted to Microsoft Teams (`adaptive-card/critical-alert-card.json`).
6. **Approval & write-back** – A "Start and wait for an approval" action notifies the approver, and the decision is written back to the log item.

## 🖼️ Screenshots
| Flow design | Teams alert card |
|---|---|
| ![Flow](assets/01-flow-architecture.png) | ![Teams](assets/02-teams-alert-card.png) |

| Approval | Log result |
|---|---|
| ![Approval](assets/03-approval-card.png) | ![Log](assets/04-lists-log-result.png) |

## 🧰 Tools Used
Microsoft Forms · Power Automate · Microsoft Lists · Microsoft Teams (Adaptive Cards) · Power Automate Approvals

## ⚠️ Limitations
- Personal proof-of-concept built with simulated data; not deployed in a real production environment and has no real users.
- Only the Critical path has escalation logic; Major/Minor are logged without notification.

## 🔭 Possible Next Steps
- Notification and SLA tracking for Major reports
- Error handling and retry logic
- A Power BI dashboard on top of the log to visualise anomaly trends by equipment and category
