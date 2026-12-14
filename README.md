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
