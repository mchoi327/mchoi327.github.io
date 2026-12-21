# Mingeun Choi

I maintain [my academic website](https://mchoi327.github.io/) in plain HTML, CSS, and JavaScript. GitHub Pages publishes the site from `main`.

## Files

The home page (`index.html`) links to `research.html`, `publications.html`, and `teaching.html`. It also shows the three most recent entries from `news.html`.

The pages share `header.html`, `style.css`, and `site.js`. My CV and its download manifest are in `files/`.

## Images

Keep each original in `images/originals/` and its WebP copy in `images/`. Use the same filename apart from the extension. The profile photo is `profile_mingeun_choi.webp`. For news, use `news_YYYYMMDD_event.ext` with the date of the news item, even if the photo was taken later.

Keep the original aspect ratio and limit the width to 1660 px. Leave smaller images at their original size. Start with WebP quality 85 for photos. For certificates and other documents, use a higher setting or lossless compression to keep the text legible.

Handle cropping in CSS. Use `loading="eager"` for the profile photo and the first image in `news.html`. Set `loading="lazy"` on the remaining news images.

## Local preview

Serve this folder with a local HTTP server. The navigation and news feed won't load if you open the HTML files directly. There's no build step.
