# Example investigation report

This is the shape of the report the playbook produces. The scenario and data are fictional.

```
TICKET: SUP-1042: "Export" button greyed out on the Reports page for Northwind
ASK: Requester wants to export the monthly report from the Northwind workspace
CAUSE: Data. The workspace's plan settings have export_enabled = 0, so the Reports
       template renders the button disabled. It was switched off yesterday.
EVIDENCE:
  - templates/reports/toolbar.html:24: adds class "disabled" when data-export="0"
  - app/reports/toolbar.py:18: data-export comes from plan_settings.export_enabled
  - SELECT id, export_enabled, updated_at FROM plan_settings WHERE workspace_id = 7
      -> 3 | 0 | 2026-01-14 18:05
  - A comparable workspace's settings (id 4) have export_enabled = 1 and the button works
FIX: UPDATE plan_settings SET export_enabled = 1 WHERE id = 3;   -- for review, not run
VERIFY AFTER FIX: reload Reports in the Northwind workspace; Export is clickable and downloads a file
CONFIDENCE: high. Code path traced and the data matches; the 01-14 edit explains "worked yesterday".
UNVERIFIED: who changed the setting on 01-14, and why
OPEN: confirm with the workspace owner that export should be on
```
