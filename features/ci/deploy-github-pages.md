## Prerequisites

- The GitHub repository must configure GitHub Pages to build from the `gh-pages` branch.

## Use Case

```mermaid
---
title: Deploy Static Site to gh-pages Branch
---
flowchart TD
  Start(["Developer pushes to #quot;main#quot; or triggers workflow manually"]) --> RunWorkflow["GitHub Actions runs #quot;.github/workflows/hugo.yaml#quot;"]
  RunWorkflow --> InstallCheck{"Hugo installation succeeds?"}

  InstallCheck -- "Yes" --> BuildCheck{"Hugo production build succeeds?"}
  InstallCheck -- "No" --> InstallError["Workflow fails during Hugo installation"]

  BuildCheck -- "Yes" --> PushCheck{"Push to #quot;gh-pages#quot; branch succeeds?"}
  BuildCheck -- "No" --> BuildError["Workflow fails during site build"]

  PushCheck -- "Yes" --> Published["Generated site is pushed to #quot;gh-pages#quot; and served by GitHub Pages"]
  PushCheck -- "No" --> PushError["Workflow fails while pushing to #quot;gh-pages#quot;"]

  style Published fill: honeydew, stroke: seagreen, color: darkgreen
  style InstallError fill: mistyrose, stroke: indianred, color: darkred
  style BuildError fill: mistyrose, stroke: indianred, color: darkred
  style PushError fill: mistyrose, stroke: indianred, color: darkred
```

## Sequence Diagram

```mermaid
sequenceDiagram
  autonumber
  title GitHub Pages Branch Deployment Flow

  actor developer as Developer
  participant runner as GitHub Actions Runner
  participant githubReleases as GitHub Releases
  participant githubRepo as GitHub Repository

  developer ->> runner: Pushes commit to "main".
  runner ->> githubReleases: GET /gohugoio/hugo/releases/download/v0.172.0/hugo_extended_0.172.0_linux-amd64.deb

  alt Download Succeeds
    githubReleases --) runner: 200 OK
    runner ->> githubRepo: Pushes generated "public/" files and "CNAME" to "gh-pages" branch.
    alt Push Succeeds
      githubRepo --) runner: Branch updated.
      runner --) developer: Marks workflow run as passed.
    else Push Fails
      githubRepo --) runner: Push rejected.
      runner --) developer: Marks workflow run as failed.
    end
  else Download Fails
    githubReleases --) runner: 404 Not Found
    runner --) developer: Marks workflow run as failed.
  end
```

### Step 2 - Download Hugo Release Package

The Continuous Integration (CI) runner downloads the Hugo Extended Debian package from GitHub Releases. Specifically, the request looks like this in curl:

```sh
% curl -i -L "https://github.com/gohugoio/hugo/releases/download/v0.172.0/hugo_extended_0.172.0_linux-amd64.deb" \
  -o hugo.deb
```

The response looks like this if the request succeeds:

```http
HTTP/1.1 200 OK
Content-Type: application/octet-stream
Content-Length: 21500000
Connection: keep-alive

<binary .deb package payload>
```

The response looks like this if the specified version does not exist:

```http
HTTP/1.1 404 Not Found
Content-Type: text/plain; charset=utf-8
Content-Length: 9
Connection: keep-alive

Not Found
```

## Algorithm

```mermaid
---
title: GitHub Pages Branch Build and Publish Algorithm
---
flowchart TD
  Start(["Workflow #quot;.github/workflows/hugo.yaml#quot; starts"]) --> Install["Download and install Hugo Extended #quot;0.172.0#quot; on Ubuntu runner"]
  Install --> Checkout["Check out #quot;main#quot; with recursive submodules and full Git history"]
  Checkout --> Build["Run #quot;hugo --gc --minify#quot; to generate static files in #quot;public/#quot;"]
  Build --> BuildOk{"Build exits with code 0?"}

  BuildOk -- "Yes" --> Publish["Publish #quot;public/#quot; and #quot;CNAME#quot; (#quot;levelrin.com#quot;) to #quot;gh-pages#quot; branch"]
  BuildOk -- "No" --> FailBuild["Stop workflow and report build error"]

  Publish --> PushOk{"Push to #quot;gh-pages#quot; succeeds?"}

  PushOk -- "Yes" --> Done["GitHub Pages serves updated site from #quot;gh-pages#quot;"]
  PushOk -- "No" --> FailPush["Stop workflow and report push error"]

  style Done fill: honeydew, stroke: seagreen, color: darkgreen
  style FailBuild fill: mistyrose, stroke: indianred, color: darkred
  style FailPush fill: mistyrose, stroke: indianred, color: darkred
```
