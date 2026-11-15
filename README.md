# 🌾 AgriMedia Portal — কৃষি মিডিয়া পোর্টাল

A modern, responsive multimedia web portal that dynamically fetches and displays content from a shared Google Drive folder — built for **DAE Bangladesh** agricultural extension workers.

## ✨ Features

- 🎬 **Videos** — inline playable carousel with fullscreen support
- 📊 **Presentations** — embedded Google Slides / PPTX viewer
- 📄 **PDFs** — inline Drive PDF viewer (no redirects)
- 🖼 **Infographics** — responsive image grid with lightbox
- ⬇ **Direct Downloads** — every item has an Export button (bypasses Drive preview)
- 📱 **Fully responsive** — mobile, tablet, desktop

https://soil-media-portal.mithun-hstu.workers.dev/

## 🚀 Quick Start (visitors)

Just open the site — **no login, no API key**. Content loads automatically from `files.json`.

## ⚙️ Updating content (site owner)

The site needs **no API key anywhere**. Content is listed in `files.json` (id, name, mimeType).
To add an item: upload it to the Drive folder, set **Anyone with the link → Viewer**, and add its entry to `files.json`. Then `npx wrangler deploy`.

Viewing uses Drive `/preview` embeds; downloads use Drive's public download link.

## 🌐 Deploy

```bash
# GitHub Pages — push this repo and enable Pages on main branch
# Vercel — import repo, deploy as static site (zero config)
```

## 🏗 Tech Stack

Single-file HTML/CSS/JS — no build step, no dependencies, no framework.
Uses Google Drive API v3 for file listing and direct download links.

---

**Department of Agricultural Extension (DAE) · কৃষি সম্প্রসারণ অধিদপ্তর**  
Built by Abu Md. Moniruzzaman · Additional Deputy Director (Horticulture) · Kurigram
