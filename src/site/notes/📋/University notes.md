---
{"tags":["categories"],"dg-publish":true,"permalink":"//university-notes/","dgPassFrontmatter":true,"created":"2026-08-03T19:43:47.000+03:30","ctime":"2026-08-03T19:43:47.000+03:30","mtime":"2026-11-27T19:24:19.000+03:30","dg-note-properties":{"tags":["categories"]}}
---



```base
filters:
  and:
    - categories.contains(link("University notes"))
views:
  - type: table
    name: Semester 3
    filters:
      or:
        - Course.contains(link("CMB I course"))
        - Course.contains(link("Probability I course"))
        - Course.contains(link("Microbiology course"))
        - Course.contains(link("Organic Chemistry II course"))
        - Course.contains(link("Microbiology Laboratory"))
        - Course.contains(link("CMB I Laboratory"))
        - Course.contains(link("Organic Chemistry II Laboratory"))
        - Course.contains(link("Structural Biochemistry Laboratory"))
    order:
      - file.name
      - Course
      - Subject
      - file.ctime
    limit: 100
    image: note.Subject
  - type: table
    name: Table
    filters:
      and:
        - '!file.name.contains("template")'
    sort:
      - property: file.ctime
        direction: DESC

```
