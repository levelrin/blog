# Blog

This repository contains a static blog built with Hugo.

## Prerequisites

You must install Hugo before testing the site locally. Specifically, this project uses Hugo `0.172.0`.

## Test the Site Locally

Run the built-in Hugo development server to preview the site on your machine.

1. Open a terminal in the repository root.
2. Start the local server with the following command:

```sh
hugo server
```

3. Open `http://localhost:1313/` in your browser.

By default, Hugo hides draft pages. However, you can include drafts by passing the `-D` flag:

```sh
hugo server -D
```

Also, the server watches your files for changes. Therefore, the page reloads automatically when you edit content or configuration files.

## Test a Production Build

Run the production build command to verify that Hugo generates the static site without errors.

```sh
hugo --gc --minify
```

Hugo writes the generated files to the `public/` directory.
