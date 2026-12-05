---
{"tags":["categories"],"dg-publish":true,"permalink":"//projects/","dgPassFrontmatter":true,"created":"2026-01-09T03:31:50.000+03:30","ctime":"2026-01-09T03:31:50.000+03:30","mtime":"2026-11-27T19:29:00.000+03:30","dg-note-properties":{"tags":["categories"]}}
---



```base
filters:
  and:
    - '!file.name.contains("Template")'
    - note.categories.contains(link("Projects"))
properties:
  note.status:
    displayName: Status
  note.url:
    displayName: URL
  file.name:
    displayName: Name
  note.type:
    displayName: Type
  note.year:
    displayName: Year
views:
  - type: table
    name: Table
    order:
      - file.name
      - type
      - year
      - status
      - file.ctime
    sort:
      - property: status
        direction: ASC
      - property: year
        direction: DESC
    columnSize:
      file.name: 209
      note.type: 199

```

