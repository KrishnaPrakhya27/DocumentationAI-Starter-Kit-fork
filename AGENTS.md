> **First-time setup:** this file came with your Documentation.AI project. Fill in **Terminology** and **Content boundaries** at the end for your product, and adjust **Style preferences**. While they say "Not filled in yet", an AI agent offers to fill them in with the person.

# Documentation project instructions

This repository is a documentation site built and hosted on [Documentation.AI](https://documentation.ai). This file is for AI agents working on it, such as Claude Code, Codex, Cursor and GitHub Copilot.

## Read the AI agent guide first

Documentation.AI keeps an AI agent guide on one page, updated whenever the platform changes: every component and its attributes, every `documentation.json` setting, every feature, and how to bring in existing docs. Before your first task here, read it:

- `https://documentation.ai/docs/write-and-publish/ai-agent-guide.md`, with a web fetch or `curl -sL https://documentation.ai/docs/write-and-publish/ai-agent-guide.md`
- With the Authoring MCP Server connected (`https://api.documentation.ai/mcp`), `get_component_reference` and `get_config_reference` return the current syntax.

Where this file and the guide differ, the guide wins. If you cannot reach them, follow the essentials below, and never use another documentation platform's component or setting names: they do nothing here.

## Essentials

- Pages are `.mdx` files with YAML frontmatter. `title` is required; add a `description` too. Don't add an H1: start sections at `##`.
- `documentation.json` at the root holds navigation, branding and settings. A page is published only when its path is in `navigation`, written without `.mdx`. Any other file is never published, this one included.
- Components include Callout (with a `kind` such as info, tip, alert or danger), Card, Columns, Tabs and Tab, Steps and Step, Expandable and ExpandableGroup, CodeGroup, Image, Video, Icon, Tooltip, ParamField, ResponseField, Update and Board. Attributes are kebab-case, with string values in double quotes. Never self-close a container component.
- Keys with a colon, such as `llms-txt:enabled`, `llms-full-txt:enabled`, `skill-md:enabled` and `ai-assistant:enabled`, are single keys. Write them exactly as shown, never as nested objects:

```json
{
  "seo": { "llms-full-txt:enabled": true },
  "ai": { "ai-assistant:enabled": true, "page-actions": ["copy", "claude"] },
  "redirects": [{ "source": "/old-page", "destination": "/new-page" }]
}
```

- `page-actions` takes values such as `copy` (Copy page) and `claude` (Open in Claude); the AI agent guide lists them all.
- Images, videos and files are never committed. They go in the project's media library, and pages use their CDN addresses.
- Changes go live when they are published in the Web Editor, published with the Authoring MCP Server's `publish` tool, or pushed to the Live branch when Git is connected.

## Rules for AI agents working here

- Read a page before you change it, and keep its frontmatter.
- Add every new page to `navigation`.
- When you rename or move a page in Git, change its path in `navigation`, update the links to it, and add a redirect from its old address. The Web Editor does this for you.
- Keep `documentation.json` valid JSON, and check a setting with `get_config_reference` or the AI agent guide before you add it.
- Don't commit images, videos or files.
- Don't edit `auth` in `documentation.json`.
- Never add this file to `navigation`.
- Follow Terminology, Style preferences and Content boundaries below. While Terminology or Content boundaries say "Not filled in yet", offer to fill them in with the person, and never invent them.

## Terminology

_Not filled in yet._ List your product's terms and the words to avoid, for example: say "sign in", not "log in".

## Style preferences

- Use active voice and second person ("you").
- Keep sentences short, one idea per sentence.
- Use sentence case for headings.
- Bold UI labels: click **Settings**.
- Use code formatting for file names, commands, paths and code.

## Content boundaries

_Not filled in yet._ List what must not be documented, for example internal admin features.
