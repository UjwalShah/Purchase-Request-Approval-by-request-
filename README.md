# Purchase-Request-Approval-by-request-
Overview
This Power Automate flow automates the purchase request approval process by routing requests through different approval levels based on the requested amount. The flow records requests in SharePoint, manages approvals, updates request status, and notifies employees of approval outcomes. 【1-c5c288】

Business Scenario
Purchase requests require different approval levels depending on the request amount:

≤ ₹10,000 → Auto Approval
₹10,001 – ₹50,000 → Manager Approval
₹50,001 – ₹2,00,000 → Department Head Approval
₹2,00,000 → Department Head + Finance Approval

The solution ensures every request follows the correct approval path automatically. 【1-c5c288】

Connectors Used
Microsoft Forms
SharePoint
Approvals
Office 365 Outlook 【1-c5c288】
SharePoint List Structure
Purchase Requests
Columns:

Request ID
Employee Name
Employee Email
Department
Item Description
Amount
Status
Approval Level
Approval Comments
Submitted Date
Microsoft Form Fields
Employee Name
Employee Email
Department
Item Description
Purchase Amount
Approval Routing Rules
Auto Approval
Condition: Amount ≤ ₹10,000

Actions:

Automatically approve request
Update SharePoint item
Notify employee
Manager Approval
Condition: ₹10,001 – ₹50,000

Actions:

Send approval request to Manager
Update SharePoint based on outcome
Notify employee
Department Head Approval
Condition: ₹50,001 – ₹2,00,000

Actions:

Send approval request to Department Head
Update SharePoint based on outcome
Notify employee
Department Head + Finance Approval
Condition: Amount > ₹2,00,000

Actions:

Send approval request to Department Head
If approved, send approval request to Finance
Update SharePoint based on outcome
Notify employee
Flow Process
User submits purchase request form.
Flow retrieves form response details.
Request is stored in SharePoint with Pending status.
Amount is evaluated.
Appropriate approval path is selected.
Approval decision is recorded.
SharePoint item is updated.
Employee receives notification.
Flow ends.
Error Handling
Invalid approval response handled through approval outcome conditions.
Rejected requests are recorded in SharePoint.
Notification emails are sent for both approval and rejection scenarios.
Expected Outcome
Every purchase request follows the correct approval route.
Approval decisions are recorded automatically.
Employees are notified of final outcomes.
SharePoint maintains an accurate approval history.
Completion Criteria
≤ ₹10,000 requests are auto-approved.
₹10,001 – ₹50,000 requests require Manager approval.
₹50,001 – ₹2,00,000 requests require Department Head approval.
₹2,00,000 requests require Department Head and Finance approval.
SharePoint records are updated correctly.
Employees receive approval notifications. 【1-c5c288】
