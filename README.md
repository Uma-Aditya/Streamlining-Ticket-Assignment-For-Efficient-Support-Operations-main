# Streamlining Ticket Assignment for Efficient Support Operations

Documentation and video demonstration repository for a ServiceNow ITSM rule-based ticket assignment automation system designed to route support incidents to the appropriate assignment groups automatically.

## Overview

Manual triage of incoming IT support tickets introduces delays and misrouted assignments. This project documents a ServiceNow developer-instance implementation (`dev270972.service-now.com`) that uses custom tables, roles, access control lists (ACLs), Assignment Rules, Business Rules, Client Scripts, and Flow Designer flows to automate ticket routing by issue category and priority.

> **Repository Scope:** This repository contains the project documentation PDF and a screen-recorded ServiceNow demonstration video. No executable code, ServiceNow Update Sets (`.xml`), or API scripts are included in the repository.

## Documented System Components

According to `Document/STREAMLstreamlining ticket assignment doc.pdf`, the ServiceNow implementation includes:
- **Custom Table:** `u_operations_related` ("Operations related") alongside standard ServiceNow tables (`incident`, `sys_user`, `sys_user_group`, `cmdb_ci`, `task`).
- **Flow Designer Flows:** Automated flows (`Regarding Platform`, `Regarding Certificate`) for routing and assignment.
- **Access Control & Groups:** Roles (`Platform_role`, `Certification_role`, `u_operations_related_user`), assignment groups (`Platform`, `certificates`), ACLs, and custom Form Design.
- **REST API Examples (in PDF):** Example Python `requests` snippets targeting ServiceNow's `/api/now/table/incident/{sys_id}` endpoint.

## Project Folder Structure

```text
Streamlining-Ticket-Assignment-For-Efficient-Support-Operations-main/
├── README.md
├── Document/
│   ├── readme.md
│   └── STREAMLstreamlining ticket assignment doc.pdf
└── video demo/
    ├── readme.md
    └── ServiceNow - Google Chrome 2025-06-28 08-14-37 (1) (1).mp4
```

## How to View

- Open `Document/STREAMLstreamlining ticket assignment doc.pdf` for architecture notes, table/flow configuration details, and ServiceNow UI screenshots (pages 7–15).
- Play `video demo/ServiceNow - Google Chrome 2025-06-28 08-14-37 (1) (1).mp4` for the recorded walkthrough.

## Known Limitations

- **No Exported Code or Update Sets:** Although the PDF references an `API_Integration/` directory (`create_incident.py`, `get_incident_by_id.py`, `update_assignment.py`, `delete_ticket.py`), those Python scripts and ServiceNow XML Update Sets are not present in this repository.
- **Documented Implementation Constraints (PDF p. 16):** Category-to-group mappings are hardcoded, REST examples use Basic Auth, and chat-triggered submissions are simulated rather than connected to live Virtual Agent or Microsoft Teams channels.

## License

No license file is currently present in this repository.
