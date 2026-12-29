---
title: "How to post here"
date: 2026-12-29T12:00:00+05:45
description: "Private cheat sheet. It stays a draft, so it never goes live."
tags: ["meta"]
draft: true
---

This page only shows up in `hugo server -D`. Delete the `first-post` folder when you no longer need it.

## New post

```bash
hugo new blog/my-post/index.md
hugo server -D
```

Write in `content/blog/my-post/index.md`. Set `draft: false` when it is ready, then commit and push.

## Requests and code

Name the language after the backticks to get colours:

```http
POST /api/v1/items HTTP/1.1
Host: app.example.test
Content-Type: application/json

{"name": "test"}
```

## Images

Put the file next to `index.md` and use its name:

```markdown
![what the picture shows](screenshot.png)
```

## Everything else

> Quotes look like this.

- lists
- **bold**, *italic* and [links](/blog/)

| Header | Meaning |
|---|---|
| `Host` | which site the request is for |
| `Origin` | which site sent it |
