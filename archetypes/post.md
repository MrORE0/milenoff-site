---
title: '{{ replace .File.ContentBaseName "-" " " | title }}'
date: {{ .Date }}
draft: true                      # true = hidden from the live site. Set to false (or delete the line) to publish.
categories: ["General"]          # shows under the title and on /categories. Use one or more, e.g. ["Hackathons", "AI"]
description: ""                  # one-line summary: used in search results and link previews
# toc: false                     # uncomment to hide the table of contents on the left
---

<!--
  HOW TO USE THIS TEMPLATE
  - Text inside an HTML comment (like this whole block) never shows up on the site.
  - Delete any block you don't need. Each one stands on its own.
  - Preview with:  hugo server -D     (-D shows drafts)
  - Publish by setting draft: false and pushing to main.
-->

Opening paragraph. Start with the hook: what happened, or why the reader should care. Keep it to two or three sentences.

<!--more-->

<!-- ^ optional: everything above this line is the summary used on list pages. -->

## First section heading

Headings (`##`) build the table of contents on the left, so give every section one. Use `###` for sub-sections.

### A sub-section

Normal paragraph text. Write it the way you'd say it out loud.

## Emphasis and key words

<!-- In blog posts, bold is amber and italic is teal (see static/css/custom.css). -->

- **Bold** for the one or two phrases per paragraph that you want people to remember.
- *Italic* for a gentle stress, a side remark or a quoted phrase.
- ***Bold and italic*** together, if you really need it.
- ~~Strikethrough~~ for a joke or a correction.
- `inline code` for commands, file names and variable names.
- {{ "{{<" }} key "Software Developer, IBM" {{ ">}}" }} for a bold key phrase with no colour (used on the About page).

## People: mentions

Thanks to {{ "{{<" }} mention name="Full Name" link="https://www.linkedin.com/in/their-profile/" {{ ">}}" }} for the help. You can also write it as {{ "{{<" }} mention "Full Name" "https://their-link.com" {{ ">}}" }}.

<!-- Leave the link out ({{ "{{<" }} mention "Full Name" {{ ">}}" }}) to get the @Name without a link. -->

## Links

A [normal link](https://example.com), a link to another page on this site: [my projects](/projects/), and a link to another post: [Breaking frontier models](/post/breaking-frontier-models/).

A bare URL becomes a link on its own: https://gohugo.io

## Lists

A bulleted list:

- First point
- Second point
  - A nested point
  - Another nested point
- Third point

A numbered list:

1. First step
2. Second step
3. Third step

A checklist:

- [x] Done
- [ ] Still to do

## Images

<!-- Put the image file in static/images/ and refer to it WITHOUT "static". -->

![Describe the image for people who can't see it](/images/my-image.png)

With a caption, using Hugo's built-in figure:

{{ "{{<" }} figure src="/images/my-image.png" alt="Describe the image" caption="A short caption under the image" {{ ">}}" }}

## Quotes

> A quote from someone, or a line you want to set apart.
>
> It can run over several lines.

## Code

Inline: run `hugo server -D` to preview.

A block, with the language after the three backticks so it gets coloured:

```python
def greet(name: str) -> str:
    return f"Hello, {name}!"

print(greet("world"))
```

```bash
git add .
git commit -m "New post"
git push
```

Plain text or output, with no language:

```
$ hugo
Total in 42 ms
```

## Tables

| Model | Score | Notes |
|-------|------:|-------|
| Solver | 100 | Optimised, knows the live state |
| Model  |  72 | Cracked under the load |

<!-- Colons in the divider row set the alignment: :--- left, :---: centre, ---: right -->

## A divider

Use three dashes on their own line to separate big parts of a post.

---

## Footnotes

You can add a footnote like this.[^1] They collect at the bottom of the post.

[^1]: This is the footnote text.

## Raw HTML (when Markdown can't do it)

{{ "{{<" }} rawhtml {{ ">}}" }}
<p style="text-align:center;">Centered text, an embed, or anything else HTML can do.</p>
{{ "{{<" }} /rawhtml {{ ">}}" }}

## Takeaway

End with what the reader should remember, and thank anyone who helped. If it's connected to a project, link it:

*You can read more on the [project page](/projects/your-project/).*
