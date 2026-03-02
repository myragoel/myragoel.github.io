# Myra's World Blog — Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Build a colorful, playful Jekyll blog for an 8-year-old that deploys on GitHub Pages with two posting workflows — a GitHub Issue Form (easy mode) and direct Markdown editing (power mode).

**Architecture:** Jekyll static site with custom theme (no gem-based theme). GitHub Issue Form + GitHub Action automates post creation from issues. All content lives in `_posts/` as Markdown with YAML front matter. GitHub Pages builds and serves the site automatically.

**Tech Stack:** Jekyll, GitHub Pages, GitHub Actions, HTML/CSS, Liquid templating, Google Fonts (Bubblegum Sans + Nunito)

**Project Directory:** `/c/project/myragoel` (will become the GitHub repo `<username>.github.io`)

**Note:** Every command should be run from `/c/project/myragoel`. Prefix commands with `cd /c/project/myragoel &&` since the shell resets working directory between invocations.

---

### Task 1: Jekyll Site Foundation

**Goal:** Create the base Jekyll configuration and Gemfile so the site can build.

**Files:**
- Create: `_config.yml`
- Create: `Gemfile`
- Create: `.gitignore`

**Step 1: Create `_config.yml`**

```yaml
title: "Myra's World"
description: "A colorful blog by Myra Goel — stories, diary, art, and adventures!"
author: "Myra Goel"
url: "" # Will be set to https://<username>.github.io when deployed
baseurl: ""

# Build settings
markdown: kramdown
permalink: /:year/:month/:day/:title/

# Collections
collections_dir: ""

# Category settings
category_dir: categories

# Defaults - every post gets layout: post automatically
defaults:
  - scope:
      path: ""
      type: "posts"
    values:
      layout: "post"
  - scope:
      path: ""
    values:
      layout: "default"

# Exclude from build
exclude:
  - Gemfile
  - Gemfile.lock
  - node_modules
  - docs
  - HOW-TO-POST.md
  - README.md
```

**Step 2: Create `Gemfile`**

```ruby
source "https://rubygems.org"

gem "github-pages", group: :jekyll_plugins
```

**Step 3: Create `.gitignore`**

```
_site/
.sass-cache/
.jekyll-cache/
.jekyll-metadata
Gemfile.lock
*.swp
.DS_Store
```

**Step 4: Verify build (if Ruby is installed)**

Run: `cd /c/project/myragoel && bundle install && bundle exec jekyll build 2>&1 | tail -5`
Expected: Build may warn about missing layouts, but should not error fatally. If Ruby isn't available, skip — GitHub Pages will build it.

**Step 5: Commit**

```bash
cd /c/project/myragoel && git add _config.yml Gemfile .gitignore && git commit -m "feat: add Jekyll site configuration and Gemfile"
```

---

### Task 2: Default Layout and Includes (Header + Footer)

**Goal:** Create the main page wrapper, navigation header, and footer. These are the building blocks every page uses.

**Context:** Jekyll uses Liquid templating. `_layouts/default.html` is the outer shell. `_includes/` are reusable snippets pulled in with `{% include header.html %}`. The nav links to Home, each category, and About.

**Files:**
- Create: `_layouts/default.html`
- Create: `_includes/header.html`
- Create: `_includes/footer.html`

**Step 1: Create `_layouts/default.html`**

This is the HTML skeleton that wraps every page. It loads Google Fonts, the stylesheet, and includes the header/footer.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>{% if page.title %}{{ page.title }} — {{ site.title }}{% else %}{{ site.title }}{% endif %}</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Bubblegum+Sans&family=Nunito:wght@400;600;700&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="{{ '/assets/css/style.css' | relative_url }}">
</head>
<body>
  {% include header.html %}
  <main class="content">
    {{ content }}
  </main>
  {% include footer.html %}
</body>
</html>
```

**Step 2: Create `_includes/header.html`**

Navigation with Home, category links, and About. Uses a simple responsive nav.

```html
<header class="site-header">
  <div class="header-inner">
    <a href="{{ '/' | relative_url }}" class="site-title">{{ site.title }}</a>
    <nav class="site-nav">
      <button class="nav-toggle" aria-label="Toggle navigation">&#9776;</button>
      <ul class="nav-links">
        <li><a href="{{ '/' | relative_url }}">Home</a></li>
        <li><a href="{{ '/categories/stories' | relative_url }}" class="cat-stories">Stories</a></li>
        <li><a href="{{ '/categories/diary' | relative_url }}" class="cat-diary">Diary</a></li>
        <li><a href="{{ '/categories/art' | relative_url }}" class="cat-art">Art</a></li>
        <li><a href="{{ '/categories/adventures' | relative_url }}" class="cat-adventures">Adventures</a></li>
        <li><a href="{{ '/about' | relative_url }}">About</a></li>
      </ul>
    </nav>
  </div>
</header>
```

**Step 3: Create `_includes/footer.html`**

```html
<footer class="site-footer">
  <div class="footer-inner">
    <p>&copy; {{ 'now' | date: "%Y" }} {{ site.title }} &mdash; Made with &#10084; by Myra</p>
  </div>
</footer>
```

**Step 4: Commit**

```bash
cd /c/project/myragoel && git add _layouts/default.html _includes/header.html _includes/footer.html && git commit -m "feat: add default layout with header and footer navigation"
```

---

### Task 3: Colorful Playful CSS Theme

**Goal:** Create the full stylesheet — colors, fonts, layout, category badges, post cards, responsive design.

**Context:** Color palette from design: coral (#FF6B6B), teal (#4ECDC4), sunshine yellow (#FFE66D), lavender (#A78BFA). Category colors: Stories=purple (#A78BFA), Art=coral (#FF6B6B), Diary=teal (#4ECDC4), Adventures=yellow (#FFE66D). Fonts: Bubblegum Sans for headings, Nunito for body.

**Files:**
- Create: `assets/css/style.css`

**Step 1: Create the full stylesheet**

```css
/* ============================================
   Myra's World — Colorful Playful Theme
   ============================================ */

/* --- Reset & Base --- */
*, *::before, *::after {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

:root {
  --coral: #FF6B6B;
  --teal: #4ECDC4;
  --yellow: #FFE66D;
  --lavender: #A78BFA;
  --pink: #FF9FF3;
  --bg: #FFF9F0;
  --text: #2D3436;
  --text-light: #636E72;
  --white: #FFFFFF;
  --shadow: 0 4px 12px rgba(0,0,0,0.08);
  --shadow-hover: 0 8px 24px rgba(0,0,0,0.12);
  --radius: 16px;
}

html {
  font-size: 18px;
}

body {
  font-family: 'Nunito', sans-serif;
  background-color: var(--bg);
  color: var(--text);
  line-height: 1.7;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

a {
  color: var(--teal);
  text-decoration: none;
  transition: color 0.2s;
}

a:hover {
  color: var(--coral);
}

img {
  max-width: 100%;
  height: auto;
  border-radius: var(--radius);
}

/* --- Typography --- */
h1, h2, h3, h4 {
  font-family: 'Bubblegum Sans', cursive;
  color: var(--coral);
  line-height: 1.3;
}

h1 { font-size: 2.4rem; }
h2 { font-size: 1.8rem; }
h3 { font-size: 1.4rem; }

/* --- Header --- */
.site-header {
  background: var(--white);
  border-bottom: 4px solid var(--yellow);
  padding: 1rem 0;
  box-shadow: var(--shadow);
  position: sticky;
  top: 0;
  z-index: 100;
}

.header-inner {
  max-width: 900px;
  margin: 0 auto;
  padding: 0 1.5rem;
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 0.5rem;
}

.site-title {
  font-family: 'Bubblegum Sans', cursive;
  font-size: 2rem;
  color: var(--coral);
  text-decoration: none;
}

.site-title:hover {
  color: var(--teal);
}

.nav-toggle {
  display: none;
  background: none;
  border: 2px solid var(--teal);
  border-radius: 8px;
  font-size: 1.5rem;
  padding: 0.2rem 0.6rem;
  cursor: pointer;
  color: var(--teal);
}

.nav-links {
  list-style: none;
  display: flex;
  gap: 1.2rem;
  flex-wrap: wrap;
}

.nav-links a {
  font-weight: 700;
  font-size: 0.95rem;
  padding: 0.3rem 0.7rem;
  border-radius: 8px;
  transition: background 0.2s, color 0.2s;
}

.nav-links a:hover {
  background: var(--yellow);
  color: var(--text);
}

.cat-stories { color: var(--lavender); }
.cat-diary { color: var(--teal); }
.cat-art { color: var(--coral); }
.cat-adventures { color: #E67E22; }

/* --- Main Content --- */
.content {
  max-width: 900px;
  margin: 2rem auto;
  padding: 0 1.5rem;
  flex: 1;
  width: 100%;
}

/* --- Homepage --- */
.hero {
  text-align: center;
  margin-bottom: 2.5rem;
}

.hero h1 {
  font-size: 2.8rem;
  margin-bottom: 0.5rem;
}

.hero p {
  font-size: 1.2rem;
  color: var(--text-light);
}

.post-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 1.5rem;
}

/* --- Post Cards --- */
.post-card {
  background: var(--white);
  border-radius: var(--radius);
  box-shadow: var(--shadow);
  overflow: hidden;
  transition: transform 0.2s, box-shadow 0.2s;
  display: flex;
  flex-direction: column;
}

.post-card:hover {
  transform: translateY(-4px);
  box-shadow: var(--shadow-hover);
}

.post-card-body {
  padding: 1.2rem 1.5rem;
  flex: 1;
  display: flex;
  flex-direction: column;
}

.post-card-body h2 {
  font-size: 1.3rem;
  margin-bottom: 0.5rem;
}

.post-card-body h2 a {
  color: var(--text);
}

.post-card-body h2 a:hover {
  color: var(--coral);
}

.post-card-meta {
  font-size: 0.85rem;
  color: var(--text-light);
  margin-bottom: 0.8rem;
  display: flex;
  align-items: center;
  gap: 0.6rem;
}

.post-card-excerpt {
  color: var(--text-light);
  font-size: 0.95rem;
  flex: 1;
}

/* --- Category Badges --- */
.category-badge {
  display: inline-block;
  font-size: 0.75rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  padding: 0.2rem 0.6rem;
  border-radius: 20px;
  color: var(--white);
}

.category-badge.stories { background: var(--lavender); }
.category-badge.diary { background: var(--teal); }
.category-badge.art { background: var(--coral); }
.category-badge.adventures { background: var(--yellow); color: var(--text); }

/* --- Individual Post --- */
.post-header {
  margin-bottom: 2rem;
  padding-bottom: 1rem;
  border-bottom: 3px dashed var(--yellow);
}

.post-header h1 {
  margin-bottom: 0.5rem;
}

.post-meta {
  color: var(--text-light);
  font-size: 0.95rem;
  display: flex;
  align-items: center;
  gap: 0.8rem;
}

.post-content {
  font-size: 1.1rem;
  line-height: 1.8;
}

.post-content p {
  margin-bottom: 1.2rem;
}

.post-content h2 {
  margin: 2rem 0 1rem;
}

.post-content h3 {
  margin: 1.5rem 0 0.8rem;
}

.post-content ul, .post-content ol {
  margin: 1rem 0 1.2rem 1.5rem;
}

.post-content li {
  margin-bottom: 0.4rem;
}

.post-content blockquote {
  border-left: 4px solid var(--lavender);
  padding: 0.8rem 1.2rem;
  margin: 1.2rem 0;
  background: rgba(167, 139, 250, 0.08);
  border-radius: 0 var(--radius) var(--radius) 0;
  font-style: italic;
}

.post-content img {
  display: block;
  margin: 1.5rem auto;
  box-shadow: var(--shadow);
}

.post-content code {
  background: rgba(78, 205, 196, 0.15);
  padding: 0.15rem 0.4rem;
  border-radius: 4px;
  font-size: 0.9em;
}

/* --- Category Page --- */
.category-header {
  margin-bottom: 2rem;
}

.category-header h1 {
  font-size: 2.2rem;
}

.category-header p {
  color: var(--text-light);
  font-size: 1.1rem;
}

/* --- About Page --- */
.about-content {
  font-size: 1.1rem;
}

.about-content h1 {
  margin-bottom: 1rem;
}

/* --- Footer --- */
.site-footer {
  background: var(--white);
  border-top: 4px solid var(--teal);
  padding: 1.5rem 0;
  margin-top: 3rem;
  text-align: center;
}

.footer-inner {
  max-width: 900px;
  margin: 0 auto;
  padding: 0 1.5rem;
  color: var(--text-light);
  font-size: 0.9rem;
}

/* --- Responsive --- */
@media (max-width: 600px) {
  html {
    font-size: 16px;
  }

  .hero h1 {
    font-size: 2rem;
  }

  .post-grid {
    grid-template-columns: 1fr;
  }

  .nav-toggle {
    display: block;
  }

  .nav-links {
    display: none;
    width: 100%;
    flex-direction: column;
    gap: 0.5rem;
    padding-top: 0.5rem;
  }

  .nav-links.active {
    display: flex;
  }

  .header-inner {
    flex-wrap: wrap;
  }
}
```

**Step 2: Create the `assets/images/posts/` directory**

```bash
cd /c/project/myragoel && mkdir -p assets/images/posts && touch assets/images/posts/.gitkeep
```

**Step 3: Commit**

```bash
cd /c/project/myragoel && git add assets/ && git commit -m "feat: add colorful playful CSS theme and asset directories"
```

---

### Task 4: Post Layout

**Goal:** Create the layout template for individual blog posts.

**Context:** This layout extends `default.html` and renders a single post with title, date, category badge, and the post content. It uses Liquid filters to format dates and generate category badge classes.

**Files:**
- Create: `_layouts/post.html`

**Step 1: Create `_layouts/post.html`**

```html
---
layout: default
---
<article class="post">
  <div class="post-header">
    <h1>{{ page.title }}</h1>
    <div class="post-meta">
      <time>{{ page.date | date: "%B %d, %Y" }}</time>
      {% if page.category %}
        <span class="category-badge {{ page.category }}">{{ page.category }}</span>
      {% endif %}
    </div>
  </div>
  <div class="post-content">
    {{ content }}
  </div>
</article>
```

**Step 2: Commit**

```bash
cd /c/project/myragoel && git add _layouts/post.html && git commit -m "feat: add post layout with title, date, and category badge"
```

---

### Task 5: Homepage

**Goal:** Create the homepage that shows all posts as colorful cards in a grid, with the hero section at the top.

**Context:** Jekyll provides `site.posts` which is a list of all posts sorted by date (newest first). We loop over them and render each as a card with title, date, category badge, and an excerpt. Jekyll auto-generates excerpts from the first paragraph.

**Files:**
- Create: `index.html`

**Step 1: Create `index.html`**

```html
---
layout: default
title: Home
---
<div class="hero">
  <h1>Welcome to Myra's World!</h1>
  <p>Stories, diary entries, art, and adventures — all by Myra.</p>
</div>

<div class="post-grid">
  {% for post in site.posts %}
  <div class="post-card">
    <div class="post-card-body">
      <div class="post-card-meta">
        <time>{{ post.date | date: "%B %d, %Y" }}</time>
        {% if post.category %}
          <span class="category-badge {{ post.category }}">{{ post.category }}</span>
        {% endif %}
      </div>
      <h2><a href="{{ post.url | relative_url }}">{{ post.title }}</a></h2>
      <p class="post-card-excerpt">{{ post.excerpt | strip_html | truncatewords: 30 }}</p>
    </div>
  </div>
  {% endfor %}
</div>
```

**Step 2: Commit**

```bash
cd /c/project/myragoel && git add index.html && git commit -m "feat: add homepage with post cards grid and hero section"
```

---

### Task 6: Category Layout and Category Pages

**Goal:** Create a layout for category listing pages and the 4 category pages (stories, diary, art, adventures).

**Context:** Each category page uses front matter to specify which category to filter. The category layout loops over `site.posts` and shows only posts matching that category. Each category has a description and its own color identity.

**Files:**
- Create: `_layouts/category.html`
- Create: `categories/stories.md`
- Create: `categories/diary.md`
- Create: `categories/art.md`
- Create: `categories/adventures.md`

**Step 1: Create `_layouts/category.html`**

```html
---
layout: default
---
<div class="category-header">
  <h1>{{ page.title }}</h1>
  <p>{{ page.description }}</p>
</div>

{% assign filtered_posts = site.posts | where: "category", page.category_filter %}

{% if filtered_posts.size > 0 %}
<div class="post-grid">
  {% for post in filtered_posts %}
  <div class="post-card">
    <div class="post-card-body">
      <div class="post-card-meta">
        <time>{{ post.date | date: "%B %d, %Y" }}</time>
        <span class="category-badge {{ post.category }}">{{ post.category }}</span>
      </div>
      <h2><a href="{{ post.url | relative_url }}">{{ post.title }}</a></h2>
      <p class="post-card-excerpt">{{ post.excerpt | strip_html | truncatewords: 30 }}</p>
    </div>
  </div>
  {% endfor %}
</div>
{% else %}
<p>No posts in this category yet. Be the first to write one!</p>
{% endif %}
```

**Step 2: Create `categories/stories.md`**

```markdown
---
layout: category
title: Stories
description: "Creative writing, fiction, and poems by Myra."
category_filter: stories
permalink: /categories/stories/
---
```

**Step 3: Create `categories/diary.md`**

```markdown
---
layout: category
title: Diary
description: "Myra's daily thoughts and what happened today."
category_filter: diary
permalink: /categories/diary/
---
```

**Step 4: Create `categories/art.md`**

```markdown
---
layout: category
title: Art
description: "Drawings, paintings, and crafts by Myra."
category_filter: art
permalink: /categories/art/
---
```

**Step 5: Create `categories/adventures.md`**

```markdown
---
layout: category
title: Adventures
description: "Myra's trips, outings, and park visits."
category_filter: adventures
permalink: /categories/adventures/
---
```

**Step 6: Commit**

```bash
cd /c/project/myragoel && git add _layouts/category.html categories/ && git commit -m "feat: add category layout and 4 category pages"
```

---

### Task 7: About Page

**Goal:** Create a simple, warm About page for Myra.

**Files:**
- Create: `about.md`

**Step 1: Create `about.md`**

```markdown
---
layout: default
title: About Me
permalink: /about/
---

<div class="about-content" markdown="1">

# Hi, I'm Myra!

I'm 8 years old and I love writing stories, drawing, and going on adventures.

This is my blog where I share all kinds of things — stories I make up, what happens in my day, art I create, and places I go!

Thanks for visiting my world!

</div>
```

**Step 2: Commit**

```bash
cd /c/project/myragoel && git add about.md && git commit -m "feat: add About Me page"
```

---

### Task 8: Seed the Blog with Example Posts

**Goal:** Create 3 example posts (one per category except one category gets demonstrated in HOW-TO-POST) so the blog doesn't look empty and Myra can see the format.

**Context:** Jekyll requires post filenames to follow `YYYY-MM-DD-title.md` format inside `_posts/`. Each post needs YAML front matter with `title`, `date`, and `category`.

**Files:**
- Create: `_posts/2026-03-01-welcome-to-my-blog.md`
- Create: `_posts/2026-03-01-the-magic-cat.md`
- Create: `_posts/2026-03-02-my-painting-today.md`

**Step 1: Create diary post**

`_posts/2026-03-01-welcome-to-my-blog.md`:

```markdown
---
title: "Welcome to My Blog!"
date: 2026-03-01
category: diary
---

Hi everyone! This is my very first blog post!

My name is Myra and I'm 8 years old. I decided to start this blog to share my stories, drawings, and adventures with you.

I'm so excited to write here. Stay tuned for more posts!
```

**Step 2: Create story post**

`_posts/2026-03-01-the-magic-cat.md`:

```markdown
---
title: "The Magic Cat"
date: 2026-03-01
category: stories
---

Once upon a time, there was a cat named Whiskers who could fly.

Every night when everyone was asleep, Whiskers would spread her wings and fly over the city. She would visit the moon and bring back moonbeams in her paws.

One day, a little girl named Luna saw Whiskers flying. "Can I come with you?" she asked.

Whiskers nodded and they flew together all the way to the stars.

**The End!**
```

**Step 3: Create art post**

`_posts/2026-03-02-my-painting-today.md`:

```markdown
---
title: "My Painting Today"
date: 2026-03-02
category: art
---

Today I painted a rainbow over a big green mountain!

I used watercolors and mixed blue and yellow to make the green. My favorite part was the purple stripe in the rainbow.

Mom said it looks like a real place. Maybe one day I'll visit a mountain with a rainbow on top!
```

**Step 4: Commit**

```bash
cd /c/project/myragoel && git add _posts/ && git commit -m "feat: add 3 example blog posts to seed the blog"
```

---

### Task 9: GitHub Issue Form Template

**Goal:** Create the Issue Form that Myra fills out to create a new blog post. This is the "Easy Mode" workflow.

**Context:** GitHub Issue Forms use YAML to define form fields. The form appears when Myra creates a new issue. It includes a title field, a category dropdown, and a content textarea. The form auto-applies a `blog-post` label which triggers the GitHub Action in the next task.

**Files:**
- Create: `.github/ISSUE_TEMPLATE/new-blog-post.yml`

**Step 1: Create the issue form template**

```yaml
name: "New Blog Post"
description: "Write a new blog post! Fill in the form and click Submit."
title: "[Blog] "
labels: ["blog-post"]
body:
  - type: markdown
    attributes:
      value: |
        ## Write a New Blog Post!
        Fill in the boxes below and click **Submit** at the bottom. Your post will appear on the blog in about 2 minutes!

  - type: input
    id: post-title
    attributes:
      label: "Post Title"
      description: "What do you want to call your post?"
      placeholder: "My Amazing Day"
    validations:
      required: true

  - type: dropdown
    id: category
    attributes:
      label: "Category"
      description: "What kind of post is this?"
      options:
        - diary
        - stories
        - art
        - adventures
    validations:
      required: true

  - type: textarea
    id: content
    attributes:
      label: "Your Post"
      description: "Write your post here! You can drag pictures into this box too!"
      placeholder: "Start writing your post here..."
    validations:
      required: true
```

**Step 2: Commit**

```bash
cd /c/project/myragoel && git add .github/ISSUE_TEMPLATE/new-blog-post.yml && git commit -m "feat: add GitHub Issue Form template for easy blog posting"
```

---

### Task 10: GitHub Action — Issue-to-Post Automation

**Goal:** Create the GitHub Action that converts submitted issues (from the form) into blog post files automatically.

**Context:** When an issue with the `blog-post` label is opened, this action: (1) parses the issue form fields, (2) creates a Markdown file in `_posts/` with proper naming and front matter, (3) commits it to the main branch, (4) comments on the issue "Your post is live!", (5) closes the issue. This uses `issue_body` parsing for GitHub Issue Form fields, which are rendered as headings + content in the issue body.

**Files:**
- Create: `.github/workflows/create-post.yml`

**Step 1: Create the workflow**

```yaml
name: Create Blog Post from Issue

on:
  issues:
    types: [opened]

permissions:
  contents: write
  issues: write

jobs:
  create-post:
    if: contains(github.event.issue.labels.*.name, 'blog-post')
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Parse issue and create post
        uses: actions/github-script@v7
        with:
          script: |
            const issue = context.payload.issue;
            const body = issue.body;

            // Parse issue form fields
            // GitHub Issue Forms render as:
            // ### Label\n\nValue\n\n### Next Label\n\nValue
            const sections = {};
            const regex = /### (.+?)\s*\n\n([\s\S]*?)(?=\n### |\s*$)/g;
            let match;
            while ((match = regex.exec(body)) !== null) {
              sections[match[1].trim()] = match[2].trim();
            }

            const postTitle = sections['Post Title'] || 'Untitled Post';
            const category = sections['Category'] || 'diary';
            const content = sections['Your Post'] || '';

            // Create filename
            const now = new Date();
            const date = now.toISOString().split('T')[0];
            const slug = postTitle
              .toLowerCase()
              .replace(/[^a-z0-9]+/g, '-')
              .replace(/^-|-$/g, '');
            const filename = `_posts/${date}-${slug}.md`;

            // Create file content
            const fileContent = [
              '---',
              `title: "${postTitle}"`,
              `date: ${date}`,
              `category: ${category}`,
              '---',
              '',
              content,
              ''
            ].join('\n');

            // Commit the file using the GitHub API
            const { data: ref } = await github.rest.git.getRef({
              owner: context.repo.owner,
              repo: context.repo.repo,
              ref: 'heads/main'
            });

            const { data: blob } = await github.rest.git.createBlob({
              owner: context.repo.owner,
              repo: context.repo.repo,
              content: Buffer.from(fileContent).toString('base64'),
              encoding: 'base64'
            });

            const { data: tree } = await github.rest.git.createTree({
              owner: context.repo.owner,
              repo: context.repo.repo,
              base_tree: ref.object.sha,
              tree: [{
                path: filename,
                mode: '100644',
                type: 'blob',
                sha: blob.sha
              }]
            });

            const { data: commit } = await github.rest.git.createCommit({
              owner: context.repo.owner,
              repo: context.repo.repo,
              message: `New blog post: ${postTitle}`,
              tree: tree.sha,
              parents: [ref.object.sha]
            });

            await github.rest.git.updateRef({
              owner: context.repo.owner,
              repo: context.repo.repo,
              ref: 'heads/main',
              sha: commit.sha
            });

            // Comment on the issue
            await github.rest.issues.createComment({
              owner: context.repo.owner,
              repo: context.repo.repo,
              issue_number: issue.number,
              body: `Your blog post "${postTitle}" is now live! 🎉\n\nCheck it out on your blog in about 1-2 minutes!`
            });

            // Close the issue
            await github.rest.issues.update({
              owner: context.repo.owner,
              repo: context.repo.repo,
              issue_number: issue.number,
              state: 'closed'
            });
```

**Step 2: Commit**

```bash
cd /c/project/myragoel && git add .github/workflows/create-post.yml && git commit -m "feat: add GitHub Action to create posts from issue form submissions"
```

---

### Task 11: Kid-Friendly HOW-TO-POST Guide

**Goal:** Create a simple, friendly guide that Myra (or a parent) can reference for both posting methods.

**Files:**
- Create: `HOW-TO-POST.md`

**Step 1: Create `HOW-TO-POST.md`**

```markdown
# How to Write a New Blog Post

## The Easy Way (Recommended!)

1. Click this link: **[Write a New Post](../../issues/new?template=new-blog-post.yml)**
2. Type your **post title** (like "My Day at the Park")
3. Pick a **category** from the dropdown:
   - **diary** — what happened today, your thoughts
   - **stories** — made-up stories, poems
   - **art** — drawings, paintings, crafts
   - **adventures** — trips, park visits, outings
4. Write your post in the big text box!
5. To **add a picture**: drag the image file into the text box
6. Click the green **Submit new issue** button
7. Wait about 2 minutes, then check your blog!

## The Power Way (For When You're Older!)

1. Go to the `_posts` folder in this repository
2. Click **Add file** → **Create new file**
3. Name your file like this: `2026-03-02-my-title-here.md`
   - Start with today's date (year-month-day)
   - Then a dash and your title with dashes instead of spaces
4. At the very top of the file, type this:

```
---
title: "Your Title Here"
date: 2026-03-02
category: diary
---
```

5. Below that, write your post!
6. Click **Commit changes** at the bottom
7. Your post will be live in about 1 minute!

## Tips

- You can use **bold** by putting two stars around a word: `**bold**`
- You can use *italic* by putting one star around a word: `*italic*`
- Start a line with `#` for a big heading, `##` for a smaller one
- To add a picture, just drag it into the editor!
```

**Step 2: Commit**

```bash
cd /c/project/myragoel && git add HOW-TO-POST.md && git commit -m "feat: add kid-friendly HOW-TO-POST guide"
```

---

### Task 12: Mobile Nav Toggle Script

**Goal:** Add a tiny JavaScript snippet to make the hamburger menu work on mobile.

**Context:** The header has a `.nav-toggle` button that's hidden on desktop and shown on mobile (via CSS). We need a small script to toggle the `.active` class on `.nav-links` when the button is clicked.

**Files:**
- Modify: `_layouts/default.html` (add script before `</body>`)

**Step 1: Add script to `_layouts/default.html`**

Add the following just before the closing `</body>` tag:

```html
  <script>
    document.querySelector('.nav-toggle').addEventListener('click', function() {
      document.querySelector('.nav-links').classList.toggle('active');
    });
  </script>
```

**Step 2: Commit**

```bash
cd /c/project/myragoel && git add _layouts/default.html && git commit -m "feat: add mobile nav toggle script"
```

---

### Task 13: Local Build Verification and Final Commit

**Goal:** Verify the entire site builds correctly and do a final review.

**Step 1: Verify directory structure**

```bash
cd /c/project/myragoel && find . -not -path './.git/*' -not -path './.git' | sort
```

Expected: All files from Tasks 1-12 should be present.

**Step 2: Attempt Jekyll build (if Ruby available)**

```bash
cd /c/project/myragoel && bundle install 2>&1 | tail -3 && bundle exec jekyll build 2>&1 | tail -5
```

Expected: Build succeeds. If Ruby is not installed, skip — GitHub Pages will build it.

**Step 3: Verify git log**

```bash
cd /c/project/myragoel && git log --oneline
```

Expected: Clean commit history with one commit per task.

**Step 4: Final status check**

```bash
cd /c/project/myragoel && git status
```

Expected: Clean working tree, nothing to commit.

---

### Task 14: Create GitHub Repository and Deploy

**Goal:** Create the GitHub repo and push, which triggers GitHub Pages deployment.

**Step 1: Create the GitHub repository**

```bash
cd /c/project/myragoel && gh repo create <username>.github.io --public --source=. --push
```

Replace `<username>` with the actual GitHub username. The repo name MUST be `<username>.github.io` for GitHub Pages to auto-deploy.

**Step 2: Enable GitHub Pages (if not auto-enabled)**

```bash
gh api repos/<username>/<username>.github.io/pages -X POST -f source.branch=main -f source.path=/
```

**Step 3: Verify deployment**

```bash
gh api repos/<username>/<username>.github.io/pages | jq '.html_url, .status'
```

Expected: URL shows `https://<username>.github.io` and status is "built" (may take 1-2 minutes).

**Step 4: Open the blog!**

Visit `https://<username>.github.io` in a browser to verify everything looks correct.

---

## Summary

| Task | Description | Files |
|------|-------------|-------|
| 1 | Jekyll foundation | `_config.yml`, `Gemfile`, `.gitignore` |
| 2 | Default layout + header/footer | `_layouts/default.html`, `_includes/header.html`, `_includes/footer.html` |
| 3 | Colorful CSS theme | `assets/css/style.css` |
| 4 | Post layout | `_layouts/post.html` |
| 5 | Homepage | `index.html` |
| 6 | Category layout + pages | `_layouts/category.html`, `categories/*.md` |
| 7 | About page | `about.md` |
| 8 | Example posts | `_posts/*.md` (3 posts) |
| 9 | GitHub Issue Form | `.github/ISSUE_TEMPLATE/new-blog-post.yml` |
| 10 | GitHub Action | `.github/workflows/create-post.yml` |
| 11 | HOW-TO-POST guide | `HOW-TO-POST.md` |
| 12 | Mobile nav toggle | `_layouts/default.html` (script) |
| 13 | Build verification | (no new files) |
| 14 | Deploy to GitHub | (push + GitHub Pages setup) |
