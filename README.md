# Personal website

My CV and blog, built with [Hugo](https://gohugo.io/) and a customised copy of the [JuiceBar](https://github.com/hotjuicew/hugo-JuiceBar) theme. The site is dark mode only.

## Running it locally

You need Hugo and [Dart Sass](https://sass-lang.com/install) (the theme compiles SCSS with it):

```bash
brew install hugo
brew tap dart-lang/dart && brew install sass/sass/sass
```

Then:

```bash
hugo server -D      # preview at http://localhost:1313, -D includes drafts
hugo                # build the site into public/
```

## Project layout

| Path | What it is |
|------|------------|
| `content/about.md` | About / CV page |
| `content/post/` | Blog posts |
| `content/projects/` | One file per project |
| `static/` | Files served as is: `cv.pdf`, `images/`, `css/custom.css` |
| `layouts/` | My overrides of the theme (these win over `themes/JuiceBar/`) |
| `archetypes/post.md` | Template for new blog posts |
| `hugo.toml` | Site settings, menu, social links |
| `netlify.toml` | Build settings for Netlify |

Don't edit files inside `themes/JuiceBar/`. To change a template, copy it to the same path under `layouts/` and edit the copy.

## Writing a blog post

Create a post from the template:

```bash
hugo new post/my-post-title.md
```

This makes `content/post/my-post-title.md` with the title and date filled in and `draft: true`. The template is a ready-made cheat sheet: it contains an example of everything you can use in a post. Delete the blocks you don't need and replace the example text with your own.

It covers:

- **Front matter:** `title`, `date`, `draft`, `categories`, `description`, and `toc: false` to hide the table of contents
- **Headings** (`##`, `###`), which build the table of contents on the left
- **Emphasis:** bold, *italic*, ~~strikethrough~~, `inline code`
- **Links** to other sites, other pages and other posts
- **Lists:** bullets, numbered, nested and checklists
- **Images**, including captions (put the files in `static/images/`)
- **Quotes**, **code blocks** with a language, **tables**, dividers, footnotes
- **Raw HTML**, when Markdown isn't enough
- **Shortcodes**, described below

`<!--more-->` marks the end of the summary shown on list pages. Text inside `<!-- ... -->` never appears on the site, so the template's instructions are safe to leave in while you write.

### Shortcodes

Mention someone with a link, shown as a bold `@Name`:

```
{{< mention name="Full Name" link="https://www.linkedin.com/in/someone/" >}}
{{< mention "Full Name" "https://example.com" >}}
{{< mention "Full Name" >}}
```

Bold a key word or phrase with no colour (used for roles and skills on the About page):

```
{{< key "Software Developer, IBM" >}}
```

### Publishing a post

1. Set `draft: false` (or delete the line).
2. Check it with `hugo server`.
3. Commit and push to `main`:
   ```bash
   git add .
   git commit -m "New post: my post title"
   git push
   ```

Netlify rebuilds and publishes the site on every push to `main`.

In blog posts, **bold** is amber and *italic* is teal. The colours, fonts and text sizes are in `static/css/custom.css`.

## Adding a project

Create `content/projects/my-project.md`:

```markdown
---
title: "My Project"
weight: 5                  # lower numbers appear first
description: "One line shown on the projects list."
tech: ["Python", "Flask"]
github: "https://github.com/me/my-project"   # optional, shows a Source link
demo: ""                                      # optional, shows a Live demo link
article: ""                                   # optional, shows an Article link
---

Write about the project here.
```

## Updating the CV

Replace `static/cv.pdf` and update the matching text in `content/about.md`. The About page links to `/cv.pdf?v=2`. Change the number after `v=` when you replace the file, so browsers don't show a cached copy.

## Deployment

Netlify builds the site with the settings in `netlify.toml` (it installs Dart Sass, then runs Hugo). To set it up, import this repository in Netlify and choose the `main` branch. The build command and publish directory are read from `netlify.toml`.

## Credits

Theme: [JuiceBar](https://github.com/hotjuicew/hugo-JuiceBar) by hotjuicew (MIT licence, included in `themes/JuiceBar/LICENSE`).
