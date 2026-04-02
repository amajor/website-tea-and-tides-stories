# Tea & Tides Stories — GitHub Pages Site

A Jekyll-based static site for [teaandtidesstories.com](https://teaandtidesstories.com), 
hosted free on GitHub Pages and designed to be edited easily in Obsidian.

---

## 🚀 Quick Start: Deploying to GitHub Pages

### First-time setup

1. **Create a new GitHub repository** named `tea-and-tides` (or whatever you prefer — private or public works)
2. **Push this folder** to that repo:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/tea-and-tides.git
   git push -u origin main
   ```
3. **Enable GitHub Pages** in your repo settings:
   - Go to **Settings → Pages**
   - Source: **GitHub Actions**
4. **Point your domain** to GitHub Pages:
   - In your domain registrar (where you bought `teaandtidesstories.com`), set these DNS records:
     ```
     A    @    185.199.108.153
     A    @    185.199.109.153
     A    @    185.199.110.153
     A    @    185.199.111.153
     CNAME www  YOUR_USERNAME.github.io
     ```
   - In GitHub Pages settings, enter your custom domain: `teaandtidesstories.com`
   - Check "Enforce HTTPS" once it's verified (takes up to 24 hours)

### After that — deploys are automatic!

Every time you push to `main`, GitHub Actions builds and deploys the site automatically. 
Usually live in under 2 minutes.

---

## ✏️ Editing in Obsidian

This site is designed to be fully editable in Obsidian. Open this entire folder as your Obsidian vault.

### Adding or editing a book

Book files live in `_books/`. Each is a Markdown file with YAML frontmatter at the top.

**To add a new book**, duplicate any existing file in `_books/` and update the fields:

```yaml
---
title: Your Book Title
author: Author Name
category: Nonfiction          # Nonfiction, Journal, Fiction, Kids, etc.
tags:
  - eBook                     # eBook, Paperback, Kindle, etc.
  - Boat Life
featured: false               # true = shows on homepage
order: 6                      # controls sort order on Books page
cover_image: /assets/images/books/cover-your-book.jpg
amazon_url: https://www.amazon.com/dp/YOUR_ASIN/
kindle_url: https://www.amazon.com/dp/YOUR_ASIN/
goodreads_url: 
published: "2025"
format:
  - eBook
pages: 
isbn: 
description: >
  Short description used in meta tags and card previews.
---

Your full book description goes here in Markdown.

## A Header

More content...
```

After saving, commit and push to deploy.

### Adding a news post

News posts live in `_news/`. Name files like `YYYY-MM-DD-post-slug.md`:

```yaml
---
title: "Your Post Title"
date: 2025-06-01
excerpt: "A one-sentence summary shown in listings."
---

Your post content here in Markdown.
```

### Editing FAQs

Open `_data/faqs.yml` and add/edit entries:

```yaml
- question: Your question here?
  answer: >
    Your answer here. Keep it friendly and concise.
```

### Editing site-wide settings

Open `_config.yml` to update:
- Site title, description, email
- Sister sites listed in the footer and Projects page

---

## 🖼️ Images

Place images in `assets/images/`:
- **Book covers** → `assets/images/books/cover-your-book.jpg` (recommended: 600×800px, JPG)
- **Author photos** → `assets/images/authors/name.jpg` (recommended: 400×400px, square)
- **Project screenshots** → `assets/images/projects/`
- **Hero background** → `assets/images/hero-bg.jpg` (recommended: 1800×1200px)

---

## 📁 Site Structure

```
tea-and-tides/
├── _books/          ← Book pages (one .md per book)
├── _news/           ← News/blog posts (one .md per post)
├── _authors/        ← Author profile pages
├── _data/
│   └── faqs.yml     ← FAQ content
├── _layouts/        ← Page templates (don't edit unless needed)
├── _includes/       ← Reusable partials (nav, footer, book-card)
├── assets/
│   ├── css/main.css ← All styles
│   ├── js/main.js   ← JavaScript
│   └── images/      ← All site images
├── _config.yml      ← Site settings ← EDIT THIS
├── index.html       ← Homepage
├── about.html       ← About page
├── books.html       ← Books listing
├── authors.html     ← Authors listing
├── news.html        ← News listing
├── projects.html    ← Sister sites page
├── faqs.html        ← FAQs
├── CNAME            ← Your custom domain
└── .github/
    └── workflows/
        └── deploy.yml ← Auto-deploy on push
```

---

## 🔧 Running Locally (Optional)

If you want to preview before pushing:

```bash
# Install Ruby dependencies (one time)
bundle install

# Start local server
bundle exec jekyll serve

# Open http://localhost:4000
```

---

## ➕ Adding Future Sites to the Network

To add a new sister site (e.g., your author page), add it to `_config.yml`:

```yaml
sister_sites:
  - name: Your Author Site
    url: https://yourauthorsite.com
    description: Short description
```

It will automatically appear in the footer, homepage network section, and Projects page.
