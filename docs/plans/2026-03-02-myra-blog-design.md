# Myra's World — Blog Design Document

**Date**: 2026-03-02
**Status**: Approved

## Overview

A personal blog for Myra Goel (age 8) built with Jekyll and hosted on GitHub Pages. The blog supports mixed content (diary entries, creative writing, art, adventures) with a colorful, playful visual design. Two posting workflows: a simple GitHub Issue Form for easy posting, and direct Markdown editing for more control.

## Technical Stack

- **Platform**: Jekyll + GitHub Pages
- **Repository**: `<username>.github.io`
- **URL**: `https://<username>.github.io`
- **Automation**: GitHub Actions (issue-to-post conversion)
- **Theme**: Custom-built (no external theme dependency)

## Repository Structure

```
myragoel.github.io/
├── _config.yml
├── _posts/
│   ├── 2026-03-02-my-first-post.md
│   └── ...
├── _layouts/
│   ├── default.html
│   ├── post.html
│   └── category.html
├── _includes/
│   ├── header.html
│   └── footer.html
├── assets/
│   ├── css/style.css
│   └── images/posts/
├── categories/
│   ├── stories.md
│   ├── diary.md
│   ├── art.md
│   └── adventures.md
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   └── new-blog-post.yml
│   └── workflows/
│       └── create-post.yml
├── index.html
├── about.md
└── HOW-TO-POST.md
```

## Posting Workflows

### Easy Mode: GitHub Issue Form

1. Myra opens a bookmarked "New Blog Post" link
2. Fills in a form: Title (text), Category (dropdown), Content (text area with image drag-and-drop)
3. Clicks Submit
4. GitHub Action creates the `_posts/` file with correct naming and YAML front matter
5. Site rebuilds, issue auto-closes with confirmation comment

### Power Mode: Direct Markdown Edit

1. Navigate to `_posts/` folder on GitHub.com
2. Create a new file: `YYYY-MM-DD-title.md`
3. Write content with YAML front matter
4. Commit directly to main branch

## Visual Design

- **Color palette**: Coral, teal, sunshine yellow, lavender
- **Fonts**: Rounded sans-serif for headings (Nunito or Bubblegum Sans), clean body font
- **Layout**: Single-column, big text, generous whitespace
- **Category badges**: Color-coded (Stories=purple, Art=coral, Diary=teal, Adventures=yellow)
- **Post cards**: Homepage shows colorful cards with title, date, category badge, preview
- **Responsive**: Mobile-friendly for family reading on phones

## Pages

- **Homepage**: Post cards grid, filterable/grouped by category
- **Category pages**: Stories, Diary, Art, Adventures — each listing posts in that category
- **About page**: About Myra
- **Individual post pages**: Full post with colorful styling

## Navigation

Simple top nav: Home | Stories | Diary | Art | Adventures | About

## Categories

Posts are categorized via YAML front matter `category:` field:
- `stories` — Creative writing, fiction, poems
- `diary` — Daily thoughts, what happened today
- `art` — Drawings, paintings, crafts
- `adventures` — Trips, outings, park visits

## GitHub Action: Issue-to-Post

- Triggered on: issue created with "blog-post" label (applied via issue form)
- Extracts: title, category, body from issue
- Creates: `_posts/YYYY-MM-DD-slugified-title.md` with proper front matter
- Commits to main branch
- Comments on issue: "Your post is live!"
- Closes the issue

## What to Build

1. Jekyll site configuration (`_config.yml`)
2. Custom playful theme (layouts, CSS)
3. Homepage with post cards and category grouping
4. Post layout with colorful styling
5. Category pages (4 categories)
6. About page
7. GitHub Issue Form template (new-blog-post.yml)
8. GitHub Action workflow (create-post.yml)
9. Kid-friendly HOW-TO-POST.md guide
10. 2-3 example posts to seed the blog
