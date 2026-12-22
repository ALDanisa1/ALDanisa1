# Process model recovery

**Software reliability · BPMN · Change verification**

A recoverable file is not necessarily the right version. I worked through a recovery where the process model needed its saved structure and layout back without disturbing the records and artifacts around it.

## How I checked the recovery

```mermaid
flowchart LR
  A["Find candidate snapshots"] --> B["Compare structure and layout"]
  B --> C["Restore the selected model"]
  C --> D["Verify the result and nearby records"]
```

I compared the candidate snapshots against the expected diagram, checking tasks, connections, groups and timeline labels. After restoring the selected snapshot, I verified the restored model matched it and checked that related process records and files were unchanged.

**Why this matters:** A restore isn't done when a file opens. It’s done when the right version is back and nothing outside the intended change moved.

No client names, original diagrams, production logs, code or data are included.

[← Back to Explore my work](https://github.com/ALDanisa1/ALDanisa1#explore-my-work)
