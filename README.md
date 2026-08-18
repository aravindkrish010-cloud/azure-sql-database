
# Azure SQL Database — Hands-On CRUD Practice

## Overview
Deployed a managed Azure SQL Database (serverless, free tier) and connected to it using Visual Studio Code with the MSSQL extension. Practiced the full CRUD cycle — Create, Read, Update, Delete — directly against a live cloud database.

## What I Built
- Provisioned an Azure SQL logical server + database (`learndb`) on the free tier
- Configured server-level firewall rules to allow connections from my local machine
- Installed and configured VS Code with the MSSQL extension (Azure Data Studio was retired as of Feb 2026 — VS Code + MSSQL is Microsoft's current recommended path)
- Created a table, inserted records, queried, updated, and deleted data

## Architecture
```
Local machine (VS Code + MSSQL extension) → Firewall rule (client IP allowed) → Azure SQL Server → learndb database
```

## Skills Demonstrated
- Azure SQL Database (PaaS) — a managed database service, no OS/server to maintain
- Firewall/network security specific to databases (different model than a VM's NSG)
- SQL fundamentals: `CREATE TABLE`, `INSERT`, `SELECT`, `UPDATE`, `DELETE`
- Tooling migration awareness (Azure Data Studio → VS Code + MSSQL)
- Connection troubleshooting

## Troubleshooting Highlight
The first connection attempt failed with a **"Connection Timeout Expired"** error during the post-login phase, despite the firewall rule already containing the correct client IP address.

**Root cause:** the MSSQL extension's default connection settings didn't have "Trust server certificate" enabled, which is required for completing the TLS handshake with Azure SQL from a new client tool.

**Fix:** enabled "Trust server certificate" in the connection dialog and reconnected successfully.

## The Work

**1. Created a table and inserted student records:**

![Students table created](screenshots/students-created.png)

**2. Updated a record — changed a student's course:**

![Update query result](screenshots/update-query.png)

**3. Deleted a record and confirmed the final state:**

![Delete query result](screenshots/delete-query.png)

## Next Steps
- Automate table creation and seed data using a script (Python + `pyodbc` or similar)
- Connect this database to a small app (e.g., Azure Function or App Service) as a future project
- Explore Azure SQL's built-in monitoring and query performance tools

---
**Tech stack:** Azure SQL Database, VS Code, MSSQL extension, T-SQL
**Author:** Aravind Radhakrishnan

