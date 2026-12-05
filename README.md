# edsappdemo
Demo website built with Edge Delivery Services for Adobe Experience Manager Sites.

## Environments
- Preview: https://main--edsappdemo--prasad23info.aem.page/
- Live: https://main--edsappdemo--prasad23info.aem.live/

## Documentation

Before using the aem-boilerplate, we recommend you to go through the documentation on https://www.aem.live/docs/ and more specifically:
1. [Developer Tutorial](https://www.aem.live/developer/tutorial)
2. [The Anatomy of a Project](https://www.aem.live/developer/anatomy-of-a-project)
3. [Web Performance](https://www.aem.live/developer/keeping-it-100)
4. [Markup, Sections, Blocks, and Auto Blocking](https://www.aem.live/developer/markup-sections-blocks)

## Installation

```sh
npm i
```

## Linting

```sh
npm run lint
```

## AI agent skills

[`.claude/settings.json`](.claude/settings.json) registers the [adobe/skills](https://github.com/adobe/skills) marketplace and enables the `aem-edge-delivery-services` plugin for Claude Code.

Install it once per clone, after trusting the folder:

- VS Code: type `/plugins`, then install `aem-edge-delivery-services` with **Install for this project**.
- Terminal: `claude plugin install aem-edge-delivery-services@adobe-skills --scope project`

Auto-update is on, so Claude Code picks up new plugin versions after a session starts. Run `/reload-plugins` when prompted. To update by hand:

```sh
claude plugin marketplace update adobe-skills
claude plugin update aem-edge-delivery-services@adobe-skills
```

Other agents can copy the skills with `npx skills add adobe/skills`.

## Local development

1. Create a new repository based on the `aem-boilerplate` template
1. Add the [AEM Code Sync GitHub App](https://github.com/apps/aem-code-sync) to the repository
1. Install the [AEM CLI](https://github.com/adobe/helix-cli): `npm install -g @adobe/aem-cli`
1. Start AEM Proxy: `aem up` (opens your browser at `http://localhost:3000`)
1. Open the `edsappdemo` directory in your favorite IDE and start coding :)
