# Student Leave Approval System

An automated workflow built in n8n that processes student leave requests directly from Google Sheets and integrates with Gmail.

## Features
* **Automated Trigger:** Monitored via a Google Sheets row-added hook.
* **Smart Routing:** Evaluates request properties through an IF logic router.
* **Instant Notifications:** Automatically sends out response approvals or rejections via Gmail.
* **Sync Updates:** Rewrites status adjustments back into the tracking spreadsheet.
