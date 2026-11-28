# Employee Leave Management & HR Capacity Analytics

An end-to-end enterprise **Leave Management & HR Capacity Analytics Portal** built with **Microsoft Power Apps**, **Dataverse**, **Power Automate**, **AI Builder (GPT Prompt)**, and **Power BI**. The solution automates employee leave submissions, classifies leave reasons using Generative AI, executes a sequential two-step approval workflow, updates real-time leave balances, syncs approved leaves to Outlook Calendar, and delivers executive capacity insights secured with Row-Level Security (RLS).

---

## Dashboard & Application Previews

### Power BI Executive HR Analytics Dashboard
![HR Leave Analytics Dashboard](Screenshots/dashboard-overview.png)

### Power Apps Leave Management & Power Automate Workflow
| Power Apps Portal | Power Automate Two-Step & AI Flow |
| :---: | :---: |
| ![Power Apps Request Screen](Screenshots/powerapps-request.png) | ![Power Automate Flow](Screenshots/powerautomate-flow.png) |

---

## End-to-End Video Walkthroughs

### 1. Power Apps Leave Submission, Balance Tracking & Calendar View
https://github.com/annampaul27/Leave-Management-HR-Analytics/blob/main/Demo/01-powerapps-submission.mp4

### 2. AI Builder Leave Classification & Two-Step Approval Workflow
https://github.com/annampaul27/Leave-Management-HR-Analytics/blob/main/Demo/02-ai-builder-two-step-approval.mp4

### 3. Power BI Executive HR Dashboard & Row-Level Security (RLS)
https://github.com/annampaul27/Leave-Management-HR-Analytics/blob/main/Demo/03-powerbi-hr-dashboard.mp4

---

## System Architecture & Key Features

### 1. Power Apps Canvas Application
* **Employee Self-Service Portal:** Submit new leave requests (`Annual`, `Sick`, `Casual`), view live `Entitled`, `Used`, and `Remaining` leave balances, and cancel pending requests.
* **Built-in Validation:** Prevents invalid date ranges and overlapping leave submissions.
* **Team Calendar & Manager Approval Screens:** Dedicated views for tracking approved team absences and reviewing pending approvals.

### 2. Microsoft Dataverse Data Model
* **`LeaveRequests` Table:** Stores employee metadata, leave type, start/end dates, duration, reason, AI-predicted category, and multi-stage approval status.
* **`LeaveBalance` Table:** Tracks annual leave entitlements, utilized days, and remaining balances per employee.

### 3. AI Builder & Power Automate Two-Step Workflow
* **AI Builder GPT Classification (`Classify the Leave Reason`):** Automatically analyzes free-text leave reasons upon submission and tags each record as `Sick`, `Annual`, or `Others`.
* **Sequential Two-Step Approval:** Routes requests first to the reporting manager and subsequently to HR/second-level approvers via Microsoft Teams and Outlook.
* **Automated Post-Approval Actions:** Decrements the employee's `Remaining` balance in Dataverse and creates an approved leave event in **Outlook Calendar**.

### 4. Power BI HR Capacity Analytics & Row-Level Security
* **Dark Executive UI:** Custom charcoal-dark JSON theme (`#121417`) with rounded KPI cards, trend sparklines, and neon accents.
* **Core Visuals:**
  * **Team × Month Leave Heatmap:** Chronologically sorted (`Jan`–`Dec`) matrix highlighting peak absence periods across departments.
  * **Remaining Balance Breakdown:** Stacked bar and multi-team trend charts segmented by leave category (`Annual`, `Sick`, `Casual`).
  * **Interactive Slicers:** Filter dynamically by Department/Team, Leave Type, and Month.
* **Row-Level Security (RLS):** Enforces employee-level data privacy using `[Employee Email] = USERPRINCIPALNAME()`.

---

## Repository Structure

```text
Leave-Management-HR-Analytics/
├── Demo/
│   ├── 01-powerapps-submission.mp4          # Canvas App submission & balance walkthrough
│   ├── 02-ai-builder-two-step-approval.mp4  # AI Builder tagging & two-step approval flow
│   └── 03-powerbi-hr-dashboard.mp4          # Power BI visuals, slicers & RLS walkthrough
├── PowerBI/
│   ├── Leave_Analytics_Dashboard.pbix       # Interactive Power BI report
│   ├── Leave_Analytics_PowerBI_Data.xlsx    # Sample HR leave dataset
│   └── Vibrant_Dark_HR_Theme.json           # Custom dark-mode theme file
├── PowerPlatform/
│   └── leave_management_1_0_0_1.zip         # Unmanaged Power Platform solution package
├── Screenshots/
│   ├── dashboard-overview.png               # Power BI dashboard preview
│   ├── powerapps-request.png                # Power Apps UI preview
│   └── powerautomate-flow.png               # Power Automate flow preview
└── README.md
```
How to Clone, Open & Run Everything
Step 1: Clone or Download This Repository
Run the following command in your terminal (or click Code → Download ZIP at the top of this GitHub page):

Bash
git clone [https://github.com/annampaul27/Leave-Management-HR-Analytics.git](https://github.com/annampaul27/Leave-Management-HR-Analytics.git)
cd Leave-Management-HR-Analytics
Step 2: Open the Power BI Dashboard (PowerBI/)
Install Microsoft Power BI Desktop (free on Windows).

Navigate to the PowerBI/ folder and double-click Leave_Analytics_Dashboard.pbix.

If prompted to update the data source path:

Go to Home → Transform data → Data source settings.

Select Leave_Analytics_PowerBI_Data.xlsx → click Change Source → browse to PowerBI/Leave_Analytics_PowerBI_Data.xlsx on your machine → click OK and Close & Apply.

(Optional) To test Row-Level Security (RLS):

Go to Modeling → View as → select the employee role and enter a sample email address to verify dynamic filtering.

Step 3: Import the Power Platform Solution (PowerPlatform/)
Prerequisites: A Microsoft 365 Developer or Power Apps environment with Dataverse and AI Builder credits enabled.

Sign in to make.powerapps.com and select your target environment in the top-right corner.

On the left navigation menu, click Solutions → Import solution.

Click Browse, select PowerPlatform/leave_management_1_0_0_1.zip, and click Next.

Configure or create connections for Microsoft Dataverse, Approvals, Office 365 Outlook, and AI Builder, then click Import.

Once imported, open the solution:

Seed Sample Balance: Open the LeaveBalance table and add a test row for your user email (Entitled = 20, Used = 0, Remaining = 20).

Verify AI Prompt & Flow: Open Cloud flows, verify the Classify the Leave Reason AI Builder prompt is linked, and ensure the flow status is Turned on.

Launch the App: Open the Leave Management Canvas App and click Play (F5) to submit a test leave request.

Step 4: Watch the Demo Videos (Demo/)
Watch all three walkthroughs directly in your browser using the embedded players at the top of this README, or open the .mp4 files locally inside the Demo/ folder using any media player.

Author & GitHub Deployment Reference
GitHub Repository: github.com/annampaul27/Leave-Management-HR-Analytics

Publishing Commands Used:

Bash
git init
git add .
git commit -m "Add Power Platform solution, Power BI dashboard, and demo recordings"
git branch -M main
git remote add origin [https://github.com/annampaul27/Leave-Management-HR-Analytics.git](https://github.com/annampaul27/Leave-Management-HR-Analytics.git)
git push -u origin main
Tech Stack
Frontend: Power Apps (Canvas App)

Database: Microsoft Dataverse

Automation & AI: Power Automate, AI Builder (GPT Prompt), Office 365 Outlook Connector

Business Intelligence: Power BI Desktop, DAX, Custom JSON Theming, Row-Level Security (RLS)
