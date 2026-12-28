---
{"tags":["categories"],"dg-publish":true,"permalink":"//university/","dgPassFrontmatter":true,"created":"2026-08-03T21:20:38.127+03:30","ctime":"2026-08-03T21:20:38.127+03:30","mtime":"2026-11-25T12:46:37.290+03:30","dg-note-properties":{"tags":["categories"]}}
---


```base
filters:
  or:
    - categories.contains(link("University"))
    - categories.contains(link("University notes"))
    - file.name.contains("Orgo II")
    - file.name.contains("orgo2")
    - file.name.contains("organic chemistry II")
views:
  - type: cards
    name: Structural Biochemistry
    filters:
      and:
        - Course == link("Structural Biochemistry")
    order:
      - file.name
      - Course
      - Session/s
      - file.tags
      - dg-publish
      - Review Status
      - Times read
    sort:
      - property: Session/s
        direction: DESC
    rowHeight: medium
    indentProperties: false
    cardSize: 320
    imageAspectRatio: 0.8
  - type: cards
    name: All
    order:
      - file.name
      - Course
      - file.tags
      - Session/s
    sort:
      - property: created
        direction: DESC
    rowHeight: medium
  - type: cards
    name: CMB I
    filters:
      and:
        - Course == link("CMB I")
    order:
      - file.name
      - Course
      - Session/s
      - file.tags
      - Review Status
    sort:
      - property: Session/s
        direction: DESC
    cardSize: 360
    imageAspectRatio: 0.85
  - type: cards
    name: Organic Chemistry II
    filters:
      or:
        - Course == link("Organic Chemistry II")
        - file.name.contains("organic chemistry II")
        - file.name.contains("Orgo II")
        - file.name.contains("orgo2")
    order:
      - file.name
      - tags
      - Session/s
      - Course
    cardSize: 320
  - type: cards
    name: Microbiology
    filters:
      and:
        - Course.contains(link("Microbiology course"))
    order:
      - file.name
      - tags
      - Professor
    sort:
      - property: file.name
        direction: DESC
    cardSize: 250
    imageAspectRatio: 0.85

```
