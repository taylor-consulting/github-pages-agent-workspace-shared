---
name: Add Blog Post
description: Creates a new blog post for a Jekyll site (Minimal Mistakes theme). Use this skill whenever the user asks to write, draft, or create a new blog article or post.
---

# Add Blog Post Skill

## Resolving Site Config

`.agent/` is a submodule shared by several blogs, so nothing in it may hardcode one
site's settings. Every value comes from the config of the blog being written.

Resolve in this order, and stop at the first hit:

1. `.agent-config.yml` at the **parent repo root** — the site repo you are editing,
   not the submodule.
2. `.agent-config.yml` inside the site source directory (e.g. `docs/`).
3. Derived from the categories already used by existing posts in
   `blog.posts_dir` (most frequent first).
4. Nothing found — ask the user for the categories instead of inventing them.

Never read `.agent/templates/.agent-config.yml` for a real post; that is a
placeholder template with `"list of categories"` in it.

To see what will be used, run from the parent repo root:

```bash
python3 scripts/check-post.py --show-config
```

It prints the resolved source, posts dir, drafts dir, and categories, so the
choice is auditable rather than assumed.

## Site Overview

To determine site-specific settings, ALWAYS refer to:
1.  **`.agent-config.yml`**: Root configuration for agent settings (categories, tags, paths).
2.  **`docs/_config.yml`**: Jekyll site configuration (URL, timezone, theme).

- **Theme**: Minimal Mistakes
- **Posts directory**: Refer to `blog.posts_dir` in `.agent-config.yml` (default: `docs/_posts/`)
- **URL**: Refer to `site.url` in `.agent-config.yml` or `url` in `docs/_config.yml`
- **Timezone**: Refer to `site.timezone` in `.agent-config.yml` or `timezone` in `docs/_config.yml`

## Front Matter Template

Every post MUST begin with this front matter:

```yaml
---
title: "Your Post Title Here"
date: YYYY-MM-DD
last_modified_at: YYYY-MM-DD
categories:
  - Category Name
tags:
  - tag-one
  - tag-two
excerpt: "A concise 1-2 sentence summary of the post shown in listings and social previews."
header:
  teaser: /assets/img/your-image.jpg  # optional, omit if no image
toc: true
toc_label: "Contents"
toc_icon: "list"
---
```

### Front Matter Rules

- **title**: Use title case. Wrap in double quotes.
- **date**: Today's date in `YYYY-MM-DD` format (America/Chicago timezone).
- **last_modified_at**: Same as `date` when first created.
- **categories**: Choose 1–2 from `blog.categories` in `.agent-config.yml`. Do not invent categories.
- **tags**: Lowercase, hyphenated. Choose 2–6 relevant tags. Examples: `product-management`, `book-review`, `agile`, `leadership`, `software-development`, `tools`, `career`, `strategy`.
- **excerpt**: Required. Plain text, no markdown. 1–2 sentences max.
- **header.teaser**: Optional. Only include if a relevant image exists under `/assets/img/` (flat, no `teasers/` subdirectory). Otherwise omit the entire `header:` block.
- **toc**: Always `true` for posts longer than ~300 words. Set to `false` for very short posts.
- The following are set globally in `_config.yml` and do NOT need to be repeated in front matter unless overriding: `layout`, `author_profile`, `read_time`, `comments`, `share`, `related`, `show_date`.

## Post Body Guidelines

- Write in Joel's voice: conversational, practical, opinionated but humble, first-person.
- Use `##` for main sections (H2), `###` for subsections (H3). Never use H1 (`#`) — the title serves as H1.
- Use bullet lists for tips/takeaways, numbered lists for steps/sequences.
- Use `**bold**` for key terms and emphasis.
- Use `> blockquote` for notable quotes from books or people.
- End posts with a brief personal reflection or call-to-action section (e.g., "## My Takeaway" or "## Final Thoughts").
- For **book reviews**, include: a brief summary, key concepts/chapters, quotes, and personal takeaway.
- For **how-to posts**, include: problem statement, steps, example, and gotchas/tips.

## File Creation Steps

1. Determine today's date in `YYYY-MM-DD` format (America/Chicago).
2. Generate a URL-safe slug from the title: lowercase, words separated by hyphens, remove special characters.
3. Create the file at: `docs/_posts/YYYY-MM-DD-your-slug.md`. For an unpublished draft use `docs/_drafts/your-slug.md` — no date prefix, but keep `date:` in the front matter.
4. Write the complete front matter followed by the post body.
5. Validate: `python3 scripts/check-post.py <path>` from the repo root.
6. Confirm the file was created and show the user the file path and a preview of the front matter.

## Example

For a post titled "Book Review: The Mom Test" created on 2026-02-21:

- **File**: `docs/_posts/2026-02-21-book-review-the-mom-test.md`
- **Tags**: `book-review`, `product-management`, `customer-discovery`
- **Category**: `Book Review`
