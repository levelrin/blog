## Use Case

```mermaid
---
title: View Latest Articles on Home Page
---
flowchart TD
  Start(["User navigates to #quot;/#quot;"]) --> HasPosts{"Are published posts available?"}

  HasPosts -- "Yes" --> ShowList["Display post previews ordered from latest on top with date, word count, reading time, and comment count"]
  HasPosts -- "No" --> ShowEmpty["Display message: #quot;No posts yet.#quot;"]

  ShowList --> ClickPost["User clicks a post title or #quot;Continue...#quot;"]
  ClickPost --> OpenPost["Navigate to the selected post page"]

  style OpenPost fill: honeydew, stroke: seagreen, color: darkgreen
  style ShowEmpty fill: honeydew, stroke: seagreen, color: darkgreen
```

## Sequence Diagram

```mermaid
sequenceDiagram
  autonumber
  title Load Disqus Comment Counts on Home Page

  actor user as User
  participant browser as Browser
  participant disqus as Disqus Server

  user ->> browser: Opens the home page.
  browser ->> disqus: GET /count.js

  alt Script Download Succeeds
    disqus --) browser: 200 OK
    browser --) user: Updates comment links with Disqus comment counts.
  else Script Download Fails
    disqus --) browser: 404 Not Found
    browser --) user: Keeps fallback "Comments" links.
  end
```

### Step 2 - Fetch Disqus Comment Count Script

The browser requests the Disqus comment count script using the shortname configured in `hugo.toml`. Specifically, the request looks like this in curl:

```sh
% curl -i -X GET "https://dummy-shortname.disqus.com/count.js"
```

The response looks like this if the request succeeds:

```http
HTTP/1.1 200 OK
Content-Type: application/javascript; charset=utf-8
Connection: keep-alive

/* Disqus comment count script payload */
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
title: Home Page Article Listing Algorithm
---
flowchart TD
  Start(["Hugo renders home page with #quot;layouts/home.html#quot;"]) --> Filter["Select regular published pages in #quot;content/posts/#quot;"]
  Filter --> Sort["Sort selected pages by publication date in descending order"]
  Sort --> CheckEmpty{"Is sorted list empty?"}

  CheckEmpty -- "Yes" --> RenderEmpty["Render #quot;No posts yet.#quot; inside Bootstrap column"]
  CheckEmpty -- "No" --> RenderCards["Render each post title, date, word count, reading time, comment link, summary preview, and #quot;Continue...#quot; link"]

  RenderCards --> CheckDisqus{"Is #quot;services.disqus.shortname#quot; set in #quot;hugo.toml#quot;?"}
  CheckDisqus -- "Yes" --> IncludeCountScript["Include async Disqus #quot;count.js#quot; script"]
  CheckDisqus -- "No" --> WrapBase["Wrap output in #quot;layouts/baseof.html#quot;"]

  IncludeCountScript --> WrapBase
  RenderEmpty --> WrapBase

  style WrapBase fill: honeydew, stroke: seagreen, color: darkgreen
```
