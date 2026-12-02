---
name: portfolio-maintenance
description: Use when working in Shravani Roy's Astro portfolio repository on site code, blog posts, gallery photos, documentation, Git commits, or GitHub Pages publishing.
---

# Portfolio maintenance

Read `instructions.md` at the root of the portfolio checkout before editing. Check Git status in the site repo and, when relevant, `.private-content/` before editing. Keep user edits intact.

- Edit blog Markdown, photos, and captions in `.private-content/`. Treat the matching files in the public site checkout as generated copies. Use `node scripts/prepare-content.mjs` from the site root to refresh them for verification.
- Keep drafts and their images in `drafts/` and original photos in `originals/` in the private checkout. Keep private source and credentials out of the public Git index.
- Match the verification to the change. Check paths and commands for documentation. Verify the affected page and run the relevant lint or build checks for site or published content changes. A GitHub Pages build uses `BASE_PATH=/shravani.roy`.
- Present the reviewed diff or a summary, the check results, and any choices that need Shravani’s confirmation. Get her explicit approval of those changes before creating a commit in either repo, even if the original request asked for a commit. Stage only approved files in the appropriate repo.
- Confirm that Shravani has authorized a push. A push to either repo’s `main` can publish changes. For work requested locally, leave publishing to the user unless she separately authorizes it.
