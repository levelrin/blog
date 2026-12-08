## Use Case

```mermaid
---
title: View Blog Posts Filtered by Tag
---
flowchart TD
  Start(["User clicks a tag on #quot;/tags/#quot; or visits #quot;/tags/<tag>/#quot;"]) --> HasPosts{"Are published posts assigned to this tag?"}

  HasPosts -- "Yes" --> ShowPosts["Display matching posts ordered from latest on top"]
  HasPosts -- "No" --> ShowEmpty["Display message: #quot;No posts yet.#quot;"]

  ShowPosts --> ClickPost["User clicks a post title"]
  ClickPost --> OpenPost["Navigate to the selected post page"]

  style OpenPost fill: honeydew, stroke: seagreen, color: darkgreen
  style ShowEmpty fill: honeydew, stroke: seagreen, color: darkgreen
```

## Algorithm

```mermaid
---
title: Tag Term Page Rendering Algorithm
---
flowchart TD
  Start(["Hugo renders #quot;/tags/<tag>/#quot; with #quot;layouts/term.html#quot;"]) --> Collect["Collect published pages belonging to the selected tag"]
  Collect --> Sort["Sort matching pages by publication date in descending order"]
  Sort --> CheckEmpty{"Is sorted list empty?"}

  CheckEmpty -- "Yes" --> RenderEmpty["Render #quot;No posts yet.#quot; inside Bootstrap column"]
  CheckEmpty -- "No" --> RenderList["Render each post title link and formatted date in Bootstrap flush list"]

  RenderEmpty --> WrapBase["Wrap output in #quot;layouts/baseof.html#quot;"]
  RenderList --> WrapBase

  style WrapBase fill: honeydew, stroke: seagreen, color: darkgreen
```
