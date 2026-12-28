---
{"dg-home":true,"dg-publish":true,"permalink":"/i-have-no-idea-what-i-m-doing/","tags":["gardenEntry"],"dgPassFrontmatter":true,"created":"2026-11-21T14:20:45.559+03:30","ctime":"2026-11-21T14:20:45.559+03:30","mtime":"2026-12-10T11:07:21.970+03:30","dg-note-properties":{}}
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





```base
views:
  - type: cards
    name: View
    filters:
      and:
        - file.tags.contains("1🔁")
    order:
      - file.name
      - file.ctime
      - source
      - tags
      - file.links
    cardSize: 350
    rowHeight: medium

```




<div class="transclusion internal-embed is-loaded"><div class="markdown-embed">






```base
filters:
  and:
    - file.tags.contains(link("Clippings"))
    - '!file.fullname.contains("Template")'
properties:
  file.name:
    displayName: Title
  note.author:
    displayName: Author
  note.created:
    displayName: Clipped
  note.published:
    displayName: Published
views:
  - type: table
    name: Clippings
    order:
      - file.name
      - author
      - created
      - published
    sort:
      - property: created
        direction: DESC
    columnSize:
      note.author: 140
  - type: table
    name: Author
    filters:
      and:
        - list(author).contains(this)
    order:
      - file.name
      - author
      - created
      - published
    sort:
      - property: clipped
        direction: DESC

```


</div></div>
