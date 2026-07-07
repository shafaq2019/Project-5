## Workflow Automation — Zapier

Automated the "Receive applications" step of the mapped process: 
every incoming admission inquiry email is logged to a Google Sheet 
automatically.

**Trigger:** Gmail — New Email (polls every 2 min)
**Action:** Google Sheets — Create Spreadsheet Row 
(Date, From, Subject, Status)

![Zapier Workflow](zapier-workflow.png)
![Automated Sheet Output](sheet-output.png)

### Debugging Notes
- "Successful run" ≠ correct output — the Zap ran 31 times writing 
  empty rows because field mapping wasn't saved. Lesson: always 
  verify the payload, not just the status.
- Self-sent test emails + polling delays require patience and 
  Zap History diagnostics rather than assumptions.

### Next Iteration
- Add a Filter step (only subjects containing "admission") — 
  implementing the "Screening passed?" decision from the flowchart 
  in software.
