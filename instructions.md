# Portfolio repository instructions

These instructions apply to anyone working on the portfolio or its private content checkout.

## Where to make changes

The public `shravani.roy` repo contains the Astro site, project and work entries, and deployment workflow. The private `shravani.roy-content` repo holds blog Markdown, gallery photos, and portraits. Its local checkout is `.private-content/` inside the site repo.

- Edit blog posts in `.private-content/published/src/content/blog/`. Keep images next to their post when it uses relative image paths, or under `.private-content/published/public/blog/` for images served from the blog path.
- Edit gallery photos in `.private-content/published/src/assets/photography/` and update the captions and alt text in `.private-content/published/src/data/photography.ts` as needed.
- Keep unpublished posts and their images in `.private-content/drafts/` and original photos in `.private-content/originals/`. To publish a draft, set `draft: false` and move the post and its images to the appropriate published paths.

Make source edits in `.private-content/`. The preparation script replaces the prepared copies in the site checkout. Keep private source files, their prepared copies, and credentials out of commits to the public repo. Older public commits still contain previously published source files.

## Preview locally

Use Node.js 22 to match GitHub Actions. If the private checkout is missing, follow the clone and install commands in [README.md](README.md).

From the site repo root, refresh the prepared content and start the dev server. Run the preparation command again after editing private content.

```sh
node scripts/prepare-content.mjs
npm run dev
```

For changes to site code or published content, run the relevant checks and inspect the affected page. To match the GitHub Pages path in a production preview, use the same base for the build and preview and open `/shravani.roy/`.

```sh
npm run lint
BASE_PATH=/shravani.roy npm run build
BASE_PATH=/shravani.roy npm run preview
```

For documentation changes, verify the paths, links, and commands against the repo. Review changes in both repos when the work touches both.

## Review before committing

Show Shravani the files changed, the checks and their results, and any choices that need her confirmation. Get her explicit approval of the reviewed changes before any Git commit in either repo, even if the original request asked for a commit. Stage only the approved files in the correct repo.

Confirm that Shravani has authorized any push. A push to `main` in either repo can make changes public through the deployment workflow.

## Deployment and RSS

[GitHub Actions](.github/workflows/deploy.yml) deploys changes on pushes to the site repo’s `main`. It also checks the private repo’s `main` at minutes 17 and 47 each hour in UTC. A scheduled run skips publishing when both commits match the live deployment. A manual run on the site’s `main` can publish sooner.

The workflow uses a read-only deploy key stored in the site repo’s `CONTENT_DEPLOY_KEY` Actions secret. It copies the configured paths under `published/` and uploads the built site to GitHub Pages. Rendered articles and published images are public.

The [public RSS feed](https://oscillations-waves.github.io/shravani.roy/rss.xml) lists published blog posts and project entries. Ask My Blog uses the feed to find published blog articles and indexes their rendered pages.
