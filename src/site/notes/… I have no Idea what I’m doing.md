---
{"dg-home":true,"dg-publish":true,"permalink":"/i-have-no-idea-what-i-m-doing/","tags":["gardenEntry"],"dgPassFrontmatter":true,"created":"2026-11-21T14:20:45.559+03:30","ctime":"2026-11-21T14:20:45.559+03:30","mtime":"2026-12-10T10:10:36.611+03:30","dg-note-properties":{}}
---


<div class="transclusion internal-embed is-loaded"><a class="markdown-embed-link" href="//university/" aria-label="Open link"><svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="svg-icon lucide-link"><path d="M10 13a5 5 0 0 0 7.54.54l3-3a5 5 0 0 0-7.07-7.07l-1.72 1.71"></path><path d="M14 11a5 5 0 0 0-7.54-.54l-3 3a5 5 0 0 0 7.07 7.07l1.71-1.71"></path></svg></a><div class="markdown-embed">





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
    sort:
      - property: file.ctime
        direction: DESC
    rowHeight: medium
    indentProperties: false
    cardSize: 320
    imageAspectRatio: 0.8
  - type: table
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


</div></div>


<div class="transclusion internal-embed is-loaded"><a class="markdown-embed-link" href="//research/" aria-label="Open link"><svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="svg-icon lucide-link"><path d="M10 13a5 5 0 0 0 7.54.54l3-3a5 5 0 0 0-7.07-7.07l-1.72 1.71"></path><path d="M14 11a5 5 0 0 0-7.54-.54l-3 3a5 5 0 0 0 7.07 7.07l1.71-1.71"></path></svg></a><div class="markdown-embed">





```base
filters:
  and:
    - categories.contains(link("Research"))
views:
  - type: table
    name: Table

```


</div></div>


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


```base
views:
  - type: table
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
