## Use Case

```mermaid
---
title: View List of All Tags
---
flowchart TD
  Start(["User clicks #quot;Tags#quot; in navigation bar or visits #quot;/tags/#quot;"]) --> HasTags{"Are any tags used in published posts?"}

  HasTags -- "Yes" --> ShowTags["Display alphabetical list of tags with post counts"]
  HasTags -- "No" --> ShowEmpty["Display message: #quot;No tags yet.#quot;"]

  ShowTags --> ClickTag["User clicks a specific tag"]
  ClickTag --> OpenTag["Navigate to #quot;/tags/<tag>/#quot;"]

  style OpenTag fill: honeydew, stroke: seagreen, color: darkgreen
  style ShowEmpty fill: honeydew, stroke: seagreen, color: darkgreen
```

## Algorithm

```mermaid
---
title: Tag Index Page Rendering Algorithm
---
flowchart TD
  Start(["Hugo renders #quot;/tags/#quot; with #quot;layouts/taxonomy.html#quot;"]) --> Collect["Collect all tag terms assigned across published posts"]
  Collect --> Sort["Sort tag terms alphabetically by title"]
  Sort --> CheckEmpty{"Is tag list empty?"}

  CheckEmpty -- "Yes" --> RenderEmpty["Render #quot;No tags yet.#quot; inside Bootstrap column"]
  CheckEmpty -- "No" --> RenderList["Render each tag link with a Bootstrap badge showing its post count"]

  RenderEmpty --> WrapBase["Wrap output in #quot;layouts/baseof.html#quot;"]
  RenderList --> WrapBase

  style WrapBase fill: honeydew, stroke: seagreen, color: darkgreen
```
