# Employee Leave Management & HR Capacity Analytics

An end-to-end enterprise **Leave Management & HR Capacity Analytics Portal** built with **Microsoft Power Apps**, **Dataverse**, **Power Automate**, **AI Builder (GPT Prompt)**, and **Power BI**. The solution automates employee leave submissions, classifies leave reasons using Generative AI, executes a sequential two-step approval workflow, updates real-time leave balances, syncs approved leaves to Outlook Calendar, and delivers executive capacity insights secured with Row-Level Security (RLS).

---

## Dashboard Report Preview

* **View Full Power BI Dashboard Report (PDF):** [Leave Management Power BI Report.pdf](PowerBI/Leave%20Management%20power%20BI%20report.pdf)
* **Download Interactive Power BI File (`.pbix`):** [Leave Management Power BI Report.pbix](PowerBI/Leave%20Management%20power%20BI%20report.pbix)

---

## End-to-End Video Walkthroughs

### Part 1: Power Apps Leave Submission & End-to-End App Test
https://github.com/annampaul27/Leave-Management-HR-Analytics/blob/main/Screen%20recording/part%202%20power%20app%20test.mp4

### Part 2: Two-Step Approval Workflow & AI Builder Leave Classification
https://github.com/annampaul27/Leave-Management-HR-Analytics/blob/main/Screen%20recording/part%201%20power%20approval%20and%20ai%20builder.mp4

### Part 3: Automated Outlook Calendar Sync & Team Calendar View
https://github.com/annampaul27/Leave-Management-HR-Analytics/blob/main/Screen%20recording/part%203%20calendar.mp4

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
├── PowerBI/
│   ├── Leave Management power BI report.pbix    # Interactive Power BI report
│   ├── Leave Management power BI report.pdf     # Exported PDF preview of the dashboard
│   ├── Leave_Analytics_PowerBI_Data.xlsx        # Sample HR leave dataset
│   └── Vibrant_Dark_HR_Theme.json.txt           # Custom dark-mode theme JSON
├── Screen recording/
│   ├── part 1 power approval and ai builder.mp4 # Two-step approval & AI Builder demo
│   ├── part 2 power app test.mp4                # Power Apps submission & live test demo
│   └── part 3 calendar.mp4                      # Outlook & team calendar sync demo
├── Solution/
│   ├── CanvasApps/                              # Extracted Power Apps Canvas package
│   ├── Formulas/                                # Power Fx & Dataverse formulas
│   ├── Workflows/                               # Power Automate cloud flow definitions
│   ├── [Content_Types].xml                      # Solution manifest metadata
│   ├── customizations.xml                       # Dataverse schema & app customizations
│   └── solution.xml                             # Unmanaged solution definition
└── README.md
```
## How to Clone, Open & Run Everything

<br>

### Step 1: Clone or Download This Repository

Click **Code → Download ZIP** at the top of this GitHub page and extract the folder to your computer (or clone via Git CLI):

```bash
git clone [https://github.com/annampaul27/Leave-Management-HR-Analytics.git](https://github.com/annampaul27/Leave-Management-HR-Analytics.git)
cd Leave-Management-HR-Analytics
```
### Step 2: Open the Power BI Dashboard (`PowerBI/`)
* **Quick Browser Preview:**
  * Click **[PowerBI/Leave Management power BI report.pdf](PowerBI/Leave%20Management%20power%20BI%20report.pdf)** directly in GitHub to view all dashboard pages without installing Power BI.
* **Interactive Desktop Report:**
  1. Install **Microsoft Power BI Desktop** (free on Windows).
  2. Open **`PowerBI/Leave Management power BI report.pbix`**.
  3. If prompted to update the data source path:
     * Go to **Home → Transform data → Data source settings**.
     * Select **`Leave_Analytics_PowerBI_Data.xlsx`** → click **Change Source** → browse to `PowerBI/Leave_Analytics_PowerBI_Data.xlsx` → click **OK** and **Close & Apply**.
  4. *(Optional)* To test **Row-Level Security (RLS)**, go to **Modeling → View as**, select the employee role, and enter a sample email address.

<br>

### Step 3: Import the Power Platform Solution (`Solution/`)
* **Prerequisites:** A Microsoft 365 Developer or Power Apps environment with **Dataverse** and **AI Builder** credits enabled.
  1. Compress the contents of the **`Solution/`** folder into a `.zip` file (select all files and subfolders inside `Solution/`, right-click → **Compress to ZIP file**).
  2. Sign in to **[make.powerapps.com](https://make.powerapps.com)** and select your target environment in the top-right corner.
  3. On the left menu, click **Solutions → Import solution**, browse to your `.zip` file, and click **Next**.
  4. Configure connections for **Microsoft Dataverse**, **Approvals**, **Office 365 Outlook**, and **AI Builder**, then click **Import**.
  5. Once imported:
     * Add a sample row for your email in the **`LeaveBalance`** table (`Entitled = 20`, `Used = 0`, `Remaining = 20`).
     * Open **Cloud flows**, verify **`Classify the Leave Reason`** is linked, and ensure the flow is **Turned on**.
     * Open the **Leave Management Canvas App** and press **`F5`** to run a test submission.

<br>

### Step 4: Watch the Screen Recordings (`Screen recording/`)
* Play all three videos directly inside this README using the embedded players above, or open the `.mp4` files inside the **`Screen recording/`** folder.

<br>

### Tech Stack
* **Frontend:** Power Apps (Canvas App)
* **Database:** Microsoft Dataverse
* **Automation & AI:** Power Automate, AI Builder (GPT Prompt), Office 365 Outlook Connector
* **Business Intelligence:** Power BI Desktop, DAX, Custom JSON Theming, Row-Level Security (RLS)
