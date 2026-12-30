# Report data

Replace `__DATA__` in `report-template.html` with one JSON object. Write every `<` inside it as `\u003c`, so text from a record can't break the page.

```json
{
  "portal": "1234567",
  "checked": "December 29, 2026",
  "timezone": "America/New_York",
  "objects": { "2-1111111": ["project", "projects"] },
  "apps": [
    {
      "id": "dialer",
      "name": "Phone dialer",
      "summary": "Logs a call each time someone dials.",
      "lists": { "0-48": "Phone dialer" }
    }
  ],
  "counts": [["dialer", "0-48", "2026-11", 92]],
  "records": [
    ["0-48", "5550001", "dialer", "Call with Northfield Tile", "2026-11-04T18:00:00Z", "Completed", "", ["old-owner"], null]
  ],
  "findings": [
    {
      "id": "old-owner",
      "label": "Calls under an old login",
      "headline": "92 calls belong to someone who left",
      "summary": "One or two sentences on what happened.",
      "fix": "what to do, starting with a verb.",
      "count": 92
    }
  ],
  "fieldsNote": "How many records the property list came from.",
  "fields": [["Call outcome", "Calls", "Phone dialer"]],
  "connected": [["Phone dialer", "Installed 2024", "dialer"], ["Chat widget", "Installed 2023", null]],
  "notChecked": ["Workflows. The browser step was skipped."]
}
```

- `objects`: singular and plural names for custom objects, and for any type the page says it doesn't know.
- `apps`: every app, in the order you want them listed. `summary` is one sentence. The timeline shows the first seven and groups the rest when there are more than eight, but all of them are in the menu.
- `apps.lists`: optional. For each type, the exact `hs_object_source_detail_1` value, which adds a button to open that app's full list in HubSpot. Leave it out if the app has had more than one name, because the list would be short.
- `counts`: app, type, month and number created. This draws the timeline, so it covers every record even when `records` doesn't.
- `records`: type, record ID, app ID, name, date in ISO format, current status, note, finding IDs and a pair ID. Use the same pair ID on records that belong together, such as duplicates. Use `null` if there isn't one.
- How many `records` to include: all of them up to about 3,000. On a bigger account, include up to 60 for each finding and the 25 newest for each app and type.
- `findings.count`: the full number, when `records` holds only some of them. If a finding counts pairs, put the number of records in `records`.
- `findings.months`: optional `[app ID, "YYYY-MM", number]` rows, so the timeline highlights the full amount when `records` holds only some.
- `findings.list`: optional button to a filtered HubSpot list, such as `{"object": "0-27", "filters": [{"property": "hs_task_status", "operator": "EQ", "value": "NOT_STARTED"}]}`. Use it only when the list's count matches yours.
- `findings.head` and `findings.table`: column names and rows, for a finding that isn't about records, such as who installed each app.
- `fields`: property, record type and the apps that set it.
- `connected`: app name, when or by whom it was installed, and its app ID here, or `null` if it left no records.
- `notChecked`: required. There is always something you couldn't see.
- `example`: set to `true` only for made-up data. It turns the links off.
