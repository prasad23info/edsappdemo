# AGENTS.md

Edge Delivery Services. Read a block first. Omissions are in the repo or known.

## Avoid
- `scripts/aem.js` is vendored. Never edit.
- Markup comes from the backend. `curl localhost:3000/x.plain.html` first.
- `buildAutoBlocks` rewrites content before your block runs.
- Authors omit and add cells. Decorate defensively.
- No build step; devDependencies only.
- Scope CSS to `.blockname`; `-wrapper`/`-container` are section classes.
- `fragment/fragment.js` is the only cross-block import. Otherwise use `/scripts/`.

## Outdated
- `fstab.yaml`, `helix-query.yaml`, `paths.json` are retired. Config lives at tools.aem.live.

## Remember
- `npx -y @adobe/aem-cli up`: local code, previewed content.
- Merging `main` ships code; content publishes separately.
- A PR without a `{branch}--edsappdemo--prasad23info.aem.page/{path}` link is rejected.
- All committed files are served. Use `.hlxignore`.
- Skills: `aem-edge-delivery-services@adobe-skills`, enabled in `.claude/settings.json`; setup in `README.md`. Other agents: `npx skills add adobe/skills`. For docs, read the index at https://www.aem.live/llms.txt, or search `site:www.aem.live <terms>`.
- `/llms.txt` is public and maintained by hand. Update it when key pages change.
