# 🛡️ Microsoft Sentinel — Multi-Workspace Incident Dashboard

<div align="center">
    <img src="https://github.com/mariocuomo/Sentinel-stuff/blob/main/SentinelMultipleWorkspacesIncidents/img/image1.png" width="800"> </img>
   <img src="https://github.com/mariocuomo/Sentinel-stuff/blob/main/SentinelMultipleWorkspacesIncidents/img/image2.png" width="800"> </img>
</div>


A Sentinel Workbook that provides a **centralized view of SecurityIncident data across multiple Microsoft Sentinel workspaces**, including cross-subscription and cross-tenant scenarios via Azure Lighthouse.

![Azure](https://img.shields.io/badge/Azure-Microsoft%20Sentinel-0078D4?logo=microsoftazure&logoColor=white)
![Workbook](https://img.shields.io/badge/Type-Azure%20Workbook-blue)

## ⚠️ Why This Exists

The multi-workspace incident view that was previously available in Microsoft Sentinel has been **removed** as part of the migration strategy towards **Microsoft Defender XDR**. This change is tracked in [Azure/Azure-Sentinel#13675](https://github.com/Azure/Azure-Sentinel/issues/13675).

This workbook is a **quick workaround** to restore the ability to monitor incidents across multiple Sentinel workspaces from a single pane of glass, until an equivalent capability is provided natively.

## 📋 Features

- **KPI tiles** — Total, New, Active, and Closed incident counts at a glance
- **Severity breakdown** — Pie chart with color-coded severity levels (High, Medium, Low, Informational)
- **Incident trend** — Daily bar chart showing incident creation over time
- **Detailed incident grid** — Filterable table with direct links to open incidents in Sentinel
- **Multi-workspace filtering** — Filter by workspace, tenant, severity, and status
- **Time range selector** — Customizable time window (1 day to 90 days, or custom)

## 🚀 Getting Started

### Prerequisites

- An Azure subscription with one or more **Microsoft Sentinel** workspaces
- For cross-tenant scenarios: [Azure Lighthouse](https://learn.microsoft.com/azure/lighthouse/overview) configured

### Setup

1. **Prepare the CSV file**

   Edit `WorkspaceReferences.csv` with your workspace information:

   ```csv
   WorkspaceName,WorkspaceRef
   MyWorkspace1,/subscriptions/<sub-id>/resourceGroups/<rg>/providers/Microsoft.OperationalInsights/workspaces/MyWorkspace1
   MyWorkspace2,/subscriptions/<sub-id>/resourceGroups/<rg>/providers/Microsoft.OperationalInsights/workspaces/MyWorkspace2
   ```

2. **Upload as a Sentinel Watchlist**

   - Go to your Microsoft Sentinel workspace in the Azure portal
   - Navigate to **Configuration > Watchlist**
   - Create a new watchlist with alias **`WorkspaceReferences`**
   - Upload the CSV file and set `WorkspaceName` as the search key

3. **Import the Workbook**

   - In Microsoft Sentinel, go to **Threat Management > Workbooks**
   - Click **Add workbook** > **Edit** > **Advanced Editor** (`</>`)
   - Paste the contents of `sentinel-incident-dashboard.workbook`
   - Click **Apply**, then **Save**

### WorkspaceRef Format

| Scenario | Format | Example |
|---|---|---|
| **Same subscription** | Workspace name | `workspace('myworkspace').SecurityIncident` |
| **Cross-subscription** (same tenant) | Workspace GUID | `workspace('xxxxxxxx-xxxx-...').SecurityIncident` |
| **Cross-subscription** (same tenant) | Full Resource ID | `workspace('/subscriptions/…/workspaces/ws').SecurityIncident` |
| **Cross-tenant** | Lighthouse + Resource ID | Configure Azure Lighthouse first, then use full Resource ID |

> 💡 **Tip:** Full **Resource ID** is the most portable format and works in all scenarios.

## 📁 Repository Structure

```
├── sentinel-incident-dashboard.workbook   # Azure Workbook definition (JSON)
├── WorkspaceReferences.csv                # Sample CSV template for the watchlist
└── README.md
```

## 🤝 Contributing

Contributions are welcome! Feel free to open an issue or submit a pull request.

## 📄 License

This project is provided as-is under the [MIT License](LICENSE).

