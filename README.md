# Tokidoki

Add a Markdown file to `_posts/` named `YYYY-MM-DD-article-slug.md`. The homepage lists posts newest first.

```yaml
---
title: "Article title"
summary: "A short description for the article list."
image: /assets/images/article-slug.jpg
image_alt: "Describe what the thumbnail shows."
---
```

Write the article after the closing `---`. `summary` and `image` are optional. Without a summary the index uses the post excerpt. Place local thumbnails under `assets/images/` and use `image_alt` when the image conveys information. Thumbnails are cropped to 3:2, and images in the body retain their original proportions.
