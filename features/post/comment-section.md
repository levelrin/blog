## Prerequisites

- The Disqus shortname must be configured under `services.disqus.shortname` in `hugo.toml`.

## Use Case

```mermaid
---
title: View and Post Comments via Disqus
---
flowchart TD
  Start(["User scrolls to the bottom of a blog post"]) --> HostCheck{"Is the site running on #quot;localhost#quot; or #quot;127.0.0.1#quot;?"}

  HostCheck -- "Yes" --> LocalNotice["Display message: #quot;Disqus comments not available by default when the website is previewed locally.#quot;"]
  HostCheck -- "No" --> LoadCheck{"Disqus embed script loads successfully?"}

  LoadCheck -- "Yes" --> ShowThread["Display interactive Disqus comment section"]
  LoadCheck -- "No" --> ShowFallback["Comment container stays empty or displays script notice"]

  style ShowThread fill: honeydew, stroke: seagreen, color: darkgreen
  style LocalNotice fill: honeydew, stroke: seagreen, color: darkgreen
  style ShowFallback fill: mistyrose, stroke: indianred, color: darkred
```

## Sequence Diagram

```mermaid
sequenceDiagram
  autonumber
  title Load Disqus Comment Section on a Published Post

  actor user as User
  participant browser as Browser
  participant disqus as Disqus Server

  user ->> browser: Opens a published blog post.
  browser ->> disqus: GET /embed.js

  alt Script Download Succeeds
    disqus --) browser: 200 OK
    browser --) user: Displays the Disqus comment thread.
  else Script Download Fails
    disqus --) browser: 404 Not Found
    browser --) user: Leaves the comment container empty.
  end
```

### Step 2 - Fetch Disqus Embed Script

The browser requests the Disqus embed script using the shortname configured in `hugo.toml`. Specifically, the request looks like this in curl:

```sh
% curl -i -X GET "https://dummy-shortname.disqus.com/embed.js"
```

The response looks like this if the request succeeds:

```http
HTTP/1.1 200 OK
Content-Type: application/javascript; charset=utf-8
Connection: keep-alive

/* Disqus embed script payload */
```

The response looks like this if the configured shortname is invalid:

```http
HTTP/1.1 404 Not Found
Content-Type: text/plain; charset=utf-8
Connection: keep-alive

Not Found
```

## Algorithm

```mermaid
---
title: Disqus Comment Section Rendering Algorithm
---
flowchart TD
  Start(["Hugo renders post with #quot;layouts/posts/single.html#quot;"]) --> CheckShortname{"Is #quot;services.disqus.shortname#quot; set in #quot;hugo.toml#quot;?"}

  CheckShortname -- "No" --> SkipSection["Omit comment section from rendered post"]
  CheckShortname -- "Yes" --> EmbedInternal["Insert Hugo internal Disqus template inside a bordered section"]

  EmbedInternal --> RuntimeCheck{"Browser hostname is local?"}

  RuntimeCheck -- "Yes" --> LocalMessage["Render local preview notice inside #quot;#disqus_thread#quot;"]
  RuntimeCheck -- "No" --> InjectScript["Append async Disqus #quot;embed.js#quot; script tag to document"]

  style SkipSection fill: honeydew, stroke: seagreen, color: darkgreen
  style LocalMessage fill: honeydew, stroke: seagreen, color: darkgreen
  style InjectScript fill: honeydew, stroke: seagreen, color: darkgreen
```
