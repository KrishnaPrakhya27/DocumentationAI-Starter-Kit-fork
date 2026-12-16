> **First-time setup:** this file came with your Documentation.AI project. Fill in **Terminology** and **Content boundaries** at the end for your product, and adjust **Style preferences**. While they say "Not filled in yet," an AI agent offers to fill them in with the person.

# Documentation project instructions

This repository is a documentation site built and hosted on [Documentation.AI](https://documentation.ai). This file is for AI agents working on it, such as Claude Code, Codex, Cursor, and GitHub Copilot.

## Read the Agents Guide first

Documentation.AI keeps an Agents Guide on one page, updated whenever the platform changes: which tools to use, every component and its attributes, every `documentation.json` setting, every feature, and how to bring in existing docs. Before your first task here, read it:

- `https://documentation.ai/docs/write-and-publish/agents-guide.md`, with a web fetch or `curl -sL https://documentation.ai/docs/write-and-publish/agents-guide.md`
- With the Authoring MCP Server connected (`https://api.documentation.ai/mcp`), use it directly: `get_component_reference` and `get_config_reference` return the current syntax.
- Without it, edit the files here and push them with Git, and use the REST API (`https://api.documentationai.app/api/v1`, with an API key the person gives you) for what Git can't do, such as adding images. The Agents Guide explains both.

Where this file and the guide differ, the guide wins. If you can't reach them, follow the essentials below, and never use another documentation platform's component or setting names: they do nothing here.

## Essentials

- Pages are `.mdx` files with YAML frontmatter, which needs a `title`. Add a `description` too. Don't add an H1: start sections at `##`.
- `documentation.json` at the root holds navigation, branding, and settings. A deployment publishes a page only when its path is in `navigation`, written without `.mdx`. It never publishes any other file, this one included.
- Components include Callout (with a `kind` such as info, tip, alert, or danger), Card, Columns, Tabs and Tab, Steps and Step, Expandable and ExpandableGroup, CodeGroup, Image, Video, Icon, Tooltip, ParamField, ResponseField, Update, and Board. Attributes are kebab-case, with string values in double quotes. Never self-close a container component.
- Keys with a colon, such as `llms-txt:enabled`, `llms-full-txt:enabled`, `skill-md:enabled`, and `ai-assistant:enabled`, are single keys. Write them exactly as shown, never as nested objects:

```json
{
  "seo": { "llms-full-txt:enabled": true },
  "ai": { "ai-assistant:enabled": true, "page-actions": ["copy", "claude"] },
  "redirects": [{ "source": "/old-page", "destination": "/new-page" }]
}
```

- `page-actions` takes values such as `copy` (Copy page) and `claude` (Open in Claude). The Agents Guide lists them all.
- A deployment publishes pages from this repository, but never images, videos, or other media files committed here: put them in the project's media library and use the address it gives each file.
- Changes go live when someone publishes them in the Web Editor or with the Authoring MCP Server's `publish` tool, or pushes them to the Live branch with Git or the REST API.

## Rules for AI agents working here

Each rule says what to do and why. The Agents Guide explains each one in full.

- **Read a page before you change it, and keep its frontmatter.** It holds the title, description, and SEO settings, and a teammate may have changed the page since you last read it.
- **Add every new page to `navigation`.** A deployment never publishes a page that isn't there, and search and llms.txt leave it out.
- **When you rename or move a page, keep its old address working.** Change its path in `navigation`, update the links to it, and add a redirect from the old address in `redirects`. The Authoring MCP Server's `move_page` does all three.
- **Keep `documentation.json` valid JSON.** If the deployment can't read it, it stops. Check a setting with `get_config_reference`, the Agents Guide, or the schema at `https://dashboard.documentation.ai/documentation.json` before you add it.
- **Put images, videos, and files in the media library, not in this repository.** Pages, snippets, OpenAPI specs, and `documentation.json` live in this repository as usual, but a deployment never publishes media files committed here, so a page that points to one shows a broken image.
- **Never write an API key into a file.** Anyone who can read this repository could use it. Keep it in an environment variable.
- **Don't change `auth` in `documentation.json`.** The dashboard's Settings › Access Control sets who can read the site, and every deployment replaces `auth` with that setting.
- **Never add this file to `navigation`.** It's for AI agents, not readers, and every file in `navigation` becomes a page on the site.
- **Follow Terminology, Style preferences, and Content boundaries below.** They're the team's rules. While Terminology or Content boundaries say "Not filled in yet," offer to fill them in with the person, and never invent them.

## Terminology

_Not filled in yet._ List your product's terms and the words to avoid, for example: say "sign in," not "log in."

## Style preferences

- Use active voice and second person ("you").
- Keep sentences short, one idea per sentence.
- Use sentence case for headings.
- Bold UI labels: click **Settings**.
- Use code formatting for file names, commands, paths, and code.

## Content boundaries

_Not filled in yet._ List what the docs must leave out, for example internal administrator tools.
