## Prerequisites

- Hugo `0.172.0` must be installed on the local machine.

## Use Case

```mermaid
---
title: Build Production Static Site
---
flowchart TD
  Start(["Developer runs #quot;hugo --gc --minify#quot; in repository root"]) --> BuildCheck{"Production build succeeds?"}

  BuildCheck -- "Yes" --> Output["Static files are generated in #quot;public/#quot;"]
  BuildCheck -- "No" --> Error["Terminal displays build error"]

  style Output fill: honeydew, stroke: seagreen, color: darkgreen
  style Error fill: mistyrose, stroke: indianred, color: darkred
```

## Algorithm

```mermaid
---
title: Production Static Site Generation Algorithm
---
flowchart TD
  Start(["Hugo build starts"]) --> AcquireLock["Acquire file lock on #quot;.hugo_build.lock#quot;"]
  AcquireLock --> ReadConfig["Read configuration from #quot;hugo.toml#quot;"]
  ReadConfig --> CollectPages["Collect published, non-future Markdown files from #quot;content/#quot;"]
  CollectPages --> Render["Apply templates from #quot;layouts/#quot; to render HyperText Markup Language (HTML), feeds, and sitemap"]
  Render --> Minify["Minify generated output because #quot;--minify#quot; is set"]
  Minify --> Write["Write output files to #quot;public/#quot;"]
  Write --> GC["Run garbage collection on unused cache files because #quot;--gc#quot; is set"]
  GC --> SuccessCheck{"All steps succeed?"}

  SuccessCheck -- "Yes" --> Complete["Release lock and exit with code 0"]
  SuccessCheck -- "No" --> Fail["Release lock and exit with non-zero code"]

  style Complete fill: honeydew, stroke: seagreen, color: darkgreen
  style Fail fill: mistyrose, stroke: indianred, color: darkred
```
