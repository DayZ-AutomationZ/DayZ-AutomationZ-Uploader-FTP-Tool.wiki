Welcome to the DayZ-AutomationZ-Uploader-FTP-Tool wiki!
[![02-profiles-tab.png](https://i.postimg.cc/nzFK5Wxx/02-profiles-tab.png)](https://postimg.cc/67PG4YTb)
# Profiles: manage many servers
Profiles store FTP/FTPS connection details for each server you manage.
## What a Profile contains
- Name (label)
- Host / Port
- Username / Password
- Optional FTPS (FTP over TLS)
- Remote root (example: `/dayzstandalone` on many DayZ hosts)
## Why this is useful
- Add as many servers as you want (test / staging / live, or multiple communities).
- Switch targets instantly by selecting a different profile.
- Reduces human error (wrong host / wrong root / wrong server).

[![03-mappings-tab.png](https://i.postimg.cc/LX9k7WS2/03-mappings-tab.png)](https://postimg.cc/Ff6JkD1B)
Mappings: define what goes where
Mappings are the rules that connect a preset file to a remote destination path.
Fields explained
⦁	Name: human label (example: "Raids ON")
⦁	Enabled: included in uploads when checked
⦁	Local file: filename inside the selected preset folder
⦁	Remote path: destination relative to the Profile's Remote root
⦁	Backup before overwrite: download remote file first for rollback safety
Key rule
Overwriting only happens when the remote filename matches exactly (including case).

[![04-confirm-dialog.png](https://i.postimg.cc/hjD8wYnq/04-confirm-dialog.png)](https://postimg.cc/t1cVn27r)
Confirmation: final safety step
AutomationZ always asks for confirmation before uploading.
Why this exists
⦁	Prevents "wrong server" mistakes when you manage many profiles.
⦁	Prevents "wrong preset" mistakes when switching modes.
⦁	Keeps the tool safe and intentional (controlled automation).

[![01-upload-complete-and-log.png](https://i.postimg.cc/TwdjSsxT/01-upload-complete-and-log.png)](https://postimg.cc/KKWg3J4W)
# Upload: completion, backups, and logs
This screenshot shows a full upload cycle: upload finishes successfully and the log proves what happened.
## What it proves
- Enabled mappings were processed for the selected preset and profile.
- If backup is enabled, the remote file is downloaded first and stored locally.
- Every action is written to the log (backup + upload destination).
## What to look at
- Popup: "Upload complete." confirms all enabled mappings finished without errors.
- Log lines:
  - `Backup OK: <remote> -> <local backup>`
  - `Uploaded: <local> -> <remote>`
## Why it matters
Repeatable deployments with rollback safety and full visibility (no silent overwrites).

---
🧩 Part of AutomationZ Control Center
This tool is part of the AutomationZ Admin Toolkit:

- AutomationZ Mod Update Auto Deploy (steam workshop)
- AutomationZ Restart Companion (works together with Mod Update Auto Deploy)
- AutomationZ Uploader
- AutomationZ Scheduler
- AutomationZ Server Backup Scheduler
- AutomationZ Server Health
- AutomationZ Config Diff 
- AutomationZ Admin Orchestrator
- AutomationZ Log Cleanup Scheduler
- AutomationZ_Restart_Loop_Guard

Together they form a complete server administration solution.

### 💚 Support the project

AutomationZ tools are built for server owners by a server owner.  
If these tools save you time or help your community, consider supporting development.

☕ Ko-fi: https://ko-fi.com/dannyvandenbrande  
💬 Discord: https://discord.gg/6g8EPES3BP  

Created by **Danny van den Brande**  
DayZ AutomationZ


Part of the **AutomationZ** project  
Built to reduce admin workload and remove unnecessary manual server management.

If this tool saves you time or stress, consider supporting development.
[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/R6R51QD7BU)
