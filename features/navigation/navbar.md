## Use Case

```mermaid
---
title: Navigate Between Home and Tags via Navigation Bar
---
flowchart TD
  Start(["User opens any page on the blog"]) --> DisplayNav["Display Bootstrap navigation bar with #quot;Home#quot; and #quot;Tags#quot; buttons"]
  DisplayNav --> ClickAction{"Which button does the user click?"}

  ClickAction -- "#quot;Home#quot;" --> OpenHome["Navigate to #quot;/#quot; and highlight #quot;Home#quot;"]
  ClickAction -- "#quot;Tags#quot;" --> OpenTags["Navigate to #quot;/tags/#quot; and highlight #quot;Tags#quot;"]

  style OpenHome fill: honeydew, stroke: seagreen, color: darkgreen
  style OpenTags fill: honeydew, stroke: seagreen, color: darkgreen
```

## Algorithm

```mermaid
---
title: Navigation Bar Rendering Algorithm
---
flowchart TD
  Start(["Hugo renders page using #quot;layouts/baseof.html#quot;"]) --> RenderBrand["Render logo from #quot;static/images/logo.png#quot; and site title from #quot;hugo.toml#quot; linking to home page"]
  RenderBrand --> CheckHome{"Is current page the home page?"}

  CheckHome -- "Yes" --> ActiveHome["Mark #quot;Home#quot; link as active"]
  CheckHome -- "No" --> InactiveHome["Render #quot;Home#quot; link as inactive"]

  ActiveHome --> CheckTags{"Is current page part of the #quot;tags#quot; taxonomy?"}
  InactiveHome --> CheckTags

  CheckTags -- "Yes" --> ActiveTags["Mark #quot;Tags#quot; link as active"]
  CheckTags -- "No" --> InactiveTags["Render #quot;Tags#quot; link as inactive"]

  ActiveTags --> Output["Inject responsive Bootstrap navbar above main page content"]
  InactiveTags --> Output

  style Output fill: honeydew, stroke: seagreen, color: darkgreen
```
