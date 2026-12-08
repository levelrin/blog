## Prerequisites

- Hugo `0.172.0` must be installed on the local machine.

## Use Case

```mermaid
---
title: Preview Site Locally
---
flowchart TD
  Start(["Developer opens terminal in repository root"]) --> ChooseMode{"Include draft posts?"}

  ChooseMode -- "Yes" --> RunDraft["Developer runs #quot;hugo server -D#quot;"]
  ChooseMode -- "No" --> RunNormal["Developer runs #quot;hugo server#quot;"]

  RunDraft --> ServerCheck{"Local server starts without errors?"}
  RunNormal --> ServerCheck

  ServerCheck -- "Yes" --> OpenBrowser["Developer opens #quot;http://localhost:1313/#quot; in browser"]
  ServerCheck -- "No" --> ShowError["Terminal displays Hugo build or server error"]

  OpenBrowser --> Preview["Site renders locally with live reload"]

  style Preview fill: honeydew, stroke: seagreen, color: darkgreen
  style ShowError fill: mistyrose, stroke: indianred, color: darkred
```

## Algorithm

```mermaid
---
title: Local Preview Server Algorithm
---
flowchart TD
  Start(["Hugo server command starts"]) --> ReadConfig["Read site settings from #quot;hugo.toml#quot;"]
  ReadConfig --> OverrideBase["Override #quot;baseURL#quot; with #quot;http://localhost:1313/#quot;"]
  OverrideBase --> LoadContent["Load content from #quot;content/#quot; and templates from #quot;layouts/#quot;"]
  LoadContent --> FilterDrafts{"#quot;-D#quot; flag provided?"}

  FilterDrafts -- "Yes" --> IncludeDrafts["Include pages with #quot;draft = true#quot;"]
  FilterDrafts -- "No" --> ExcludeDrafts["Exclude pages with #quot;draft = true#quot;"]

  IncludeDrafts --> BuildMemory["Render site into memory"]
  ExcludeDrafts --> BuildMemory

  BuildMemory --> BuildOk{"Rendering succeeds?"}

  BuildOk -- "Yes" --> Watch["Serve site on port 1313 and watch workspace files for live reload"]
  BuildOk -- "No" --> ErrorOut["Output template or content error to terminal"]

  style Watch fill: honeydew, stroke: seagreen, color: darkgreen
  style ErrorOut fill: mistyrose, stroke: indianred, color: darkred
```
