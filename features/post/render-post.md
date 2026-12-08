## Use Case

```mermaid
---
title: Read a Blog Post Styled with Bootstrap
---
flowchart TD
  Start(["User opens a post at #quot;/posts/<slug>/#quot;"]) --> LoadAssets{"Bootstrap assets load from Content Delivery Network (CDN)?"}

  LoadAssets -- "Yes" --> Styled["Display post with Bootstrap typography and centered layout"]
  LoadAssets -- "No" --> Unstyled["Display post with unstyled browser defaults"]

  style Styled fill: honeydew, stroke: seagreen, color: darkgreen
  style Unstyled fill: mistyrose, stroke: indianred, color: darkred
```

## Sequence Diagram

```mermaid
sequenceDiagram
  autonumber
  title Load Bootstrap Assets for a Blog Post

  actor user as User
  participant browser as Browser
  participant jsdelivr as jsDelivr CDN

  user ->> browser: Opens a blog post page.
  browser ->> jsdelivr: GET /npm/bootstrap@5.3.8/dist/css/bootstrap.min.css

  alt Stylesheet Download Succeeds
    jsdelivr --) browser: 200 OK
  else Stylesheet Download Fails
    jsdelivr --) browser: 404 Not Found
  end

  browser ->> jsdelivr: GET /npm/bootstrap@5.3.8/dist/js/bootstrap.bundle.min.js

  alt JavaScript Download Succeeds
    jsdelivr --) browser: 200 OK
  else JavaScript Download Fails
    jsdelivr --) browser: 404 Not Found
  end

  browser --) user: Renders the blog post page.
```

### Step 2 - Fetch Bootstrap Stylesheet

The browser fetches the Bootstrap Cascading Style Sheets (CSS) file from jsDelivr CDN. Specifically, the request looks like this in curl:

```sh
% curl -i -X GET "https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/css/bootstrap.min.css"
```

The response looks like this if the request succeeds:

```http
HTTP/1.1 200 OK
Content-Type: text/css; charset=utf-8
Cache-Control: public, max-age=31536000, immutable

/* Bootstrap v5.3.8 CSS payload */
```

The response looks like this if the requested asset is unavailable:

```http
HTTP/1.1 404 Not Found
Content-Type: text/plain; charset=utf-8

Couldn't find the requested file.
```

### Step 5 - Fetch Bootstrap JavaScript Bundle

The browser fetches the Bootstrap JavaScript bundle from jsDelivr CDN. Specifically, the request looks like this in curl:

```sh
% curl -i -X GET "https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/js/bootstrap.bundle.min.js"
```

The response looks like this if the request succeeds:

```http
HTTP/1.1 200 OK
Content-Type: application/javascript; charset=utf-8
Cache-Control: public, max-age=31536000, immutable

/* Bootstrap v5.3.8 JavaScript bundle payload */
```

The response looks like this if the requested asset is unavailable:

```http
HTTP/1.1 404 Not Found
Content-Type: text/plain; charset=utf-8

Couldn't find the requested file.
```

## Algorithm

```mermaid
---
title: Blog Post Rendering Algorithm
---
flowchart TD
  Start(["Hugo processes Markdown file in #quot;content/posts/#quot;"]) --> Parse["Parse front matter and convert Markdown body using #quot;layouts/_markup/render-blockquote.html#quot; for blockquotes"]
  Parse --> ApplySingle["Apply #quot;layouts/posts/single.html#quot; inside centered Bootstrap column"]
  ApplySingle --> HasTitle{"Front matter includes #quot;title#quot;?"}

  HasTitle -- "Yes" --> RenderTitle["Render heading with post title"]
  HasTitle -- "No" --> RenderMeta["Render #quot;date#quot; (Created), #quot;lastmod#quot; (Updated), and #quot;location#quot; when present"]

  RenderTitle --> RenderMeta
  RenderMeta --> HasTags{"Front matter includes #quot;tags#quot;?"}

  HasTags -- "Yes" --> RenderTags["Render clickable Bootstrap tag badges linking to #quot;/tags/<tag>/#quot;"]
  HasTags -- "No" --> RenderBody["Render converted post body"]

  RenderTags --> RenderBody
  RenderBody --> WrapBase["Wrap output in #quot;layouts/baseof.html#quot; with Bootstrap 5.3.8 links"]

  style WrapBase fill: honeydew, stroke: seagreen, color: darkgreen
```
