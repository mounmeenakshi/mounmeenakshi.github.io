---
widget: pages

# This file represents a page section.
headless: true

# Order that this section appears on the page.
weight: 80

title: Publications
subtitle: >
  See my <a href="https://scholar.google.com/citations?user=F2XYAP4AAAAJ&hl=en"
  target="_blank" rel="noopener">
  <i class="ai ai-google-scholar"></i></a>
  profile for all the papers.

content:
  filters:
    folders:
      - publications
    tag: ''
    category: ''
    publication_type: ''
    author: ''
    exclude_featured: false
    exclude_future: false
    exclude_past: false

  # 0 shows all papers.
  count: 0
  offset: 0
  # First-author papers have `weight: 10` and co-authored ones `weight: 20` in
  # content/publications/*/index.md. Each group is listed newest first.
  sort_by: Weight
  sort_ascending: true

design:
  view: citation
  columns: '2'
---
