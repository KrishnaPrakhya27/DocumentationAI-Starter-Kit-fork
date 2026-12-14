> **First-time setup:** this file came with your Documentation.AI project. Fill in **Terminology** and **Content boundaries** at the end for your product, and adjust **Style preferences**. While they say "Not filled in yet", an AI agent offers to fill them in with the person.

# Documentation project instructions

This repository is a documentation site built and hosted on [Documentation.AI](https://documentation.ai). This file gives AI agents (Claude Code, Codex, Cursor, GitHub Copilot and others) the context they need: how this project works, how to write its pages, and what the platform can do. Read it before you change anything here. It was written when this project was created: where it differs from the Authoring MCP Server's reference tools or the Documentation.AI docs, they are current and win.

## Tools for AI agents

- **Authoring MCP Server**: `https://api.documentation.ai/mcp`. It reads, edits and publishes this project: pages, `documentation.json`, media, branches, banners and deployments. Add it to your AI tool and sign in once in the browser; the same screen creates an account. Its `get_component_reference` and `get_config_reference` tools return the current syntax for components and for `documentation.json`. Every tool is listed at `https://documentation.ai/docs/ai/authoring-mcp-server.md`.
- **Documentation.AI docs**: the Reader MCP Server `https://documentation.ai/docs/_mcp` searches and reads the platform's documentation. The page index is `https://documentation.ai/docs/llms.txt`, and any docs page is available as Markdown by adding `.md` to its address.
- **Connecting an AI tool for the first time**: follow `https://documentation.ai/docs/setup.md`.

## How this project works

- Pages are `.mdx` files. Navigation, branding and site settings live in `documentation.json` at the root.
- A page is published only when its path is in the `navigation` of `documentation.json`. Any other file is never published, this one included. Navigation paths leave out `.mdx`: `guides/setup` is `guides/setup.mdx`.
- Reusable content lives in `snippets/` and is imported into pages. Snippets are never pages of their own.
- An OpenAPI spec (`.yaml` or `.json`) generates API reference pages from the `openapi` key of a navigation group.
- Images, videos and files are not committed. Upload them to the project's media library in the dashboard, or with the Authoring MCP Server's `import_media` and `request_upload` tools, and use their CDN addresses (`https://blob-cdn.documentation.ai/...`).
- When Linting is on, it checks the pages each deployment changes. Its configuration is `.vale.ini` at the root, with the words to accept and reject in `accept.txt` and `reject.txt`.

### How changes go live

All three ways deploy the same site:

- **Web Editor**: edit in the dashboard, then publish.
- **Authoring MCP Server**: edit with its tools, review with `list_changes` and `diff_page`, then call `publish`.
- **Git**: with GitHub or GitLab connected, a push to the deployment branch (the **Live** branch) deploys the site. Every other branch gets its own preview site, and pull requests get a preview build.

## Writing pages

- Start every page with YAML frontmatter. `title` is required. Add a `description` too: search engines, link previews and llms.txt use it. Optional keys: `metaTitle`, `metaDescription`, `ogImage`, `canonical`, `noindex`, `badges`, `badgesBefore`, `lang`, `hreflang` and `jsonld`.
- Don't add an H1: the page title comes from the frontmatter. Start sections at `##`.
- Link to other pages with absolute paths from the root, without `.mdx`: `[Quickstart](/quickstart)`.
- Component attributes are kebab-case with string values in double quotes, such as `default-open="false"`.
- Never self-close container components: Callout, Card, Columns, Tabs, Tab, Steps, Step, Expandable, ExpandableGroup, CodeGroup and Update.
- Leave a blank line around Markdown inside a component.
- In prose, wrap `{`, `}`, `<` and `>` in backticks. Outside code they are read as MDX and can break the page.
- Icons are Lucide names such as `rocket` or `book`, or a name with its library such as `fa-brands:github` or `tabler:rocket`.
- Math (`$...$` inline, `$$` lines for a block) renders only when `documentation.json` sets `"math": { "latex": true }`.

## Components

| Component | Use it for | Main attributes |
| --- | --- | --- |
| Callout | Notes, tips and warnings | `kind` (info, tip, success, alert, danger), `collapsed` |
| Card | A linked card | `title`, `href`, `icon`, `image`, `cta`, `horizontal` |
| Columns | A grid of cards or content | `cols` (1 to 5) |
| Tabs and Tab | Content in tabs | Tab: `title`, `icon` |
| Steps and Step | Numbered steps | Step: `title`, `icon`, `title-type` |
| Expandable and ExpandableGroup | Collapsible sections | `title`, `default-open`, `title-type` |
| CodeGroup | The same code in several languages, as tabs | `tabs`, `show-lines` |
| Code blocks | Fenced code | `title`, `icon`, `highlight`, `focus`, `show-lines`, `wrap`, `expandable`, `nocopy`; mark diff lines with `// [!code ++]` and `// [!code --]` |
| Image | Images with zoom | `src`, `alt`, `width`, `height`, `caption` |
| Video and Iframe | Embedded videos and pages | `src`, `render-type` (iframe or video), `title` |
| Icon | An icon inside text | `icon`, `size`, `color` |
| Tooltip | A definition shown on hover | `tip`, `headline`, `cta`, `href` |
| Mermaid diagrams | Flowcharts and diagrams | a fenced code block tagged `mermaid` |
| Inline math and Block math | Math | `$...$` and `$$` lines |
| ParamField and ResponseField | API parameters and response fields | one of `path`, `query`, `header` or `body`, then `param-type`; `name` and `field-type`; `required`, `enum`, `badges` |
| Request and Response | API request and response examples in tabs | `tabs`, `default-tab` |
| AuthParams and BodyParams | Authentication and request bodies, usually generated from an OpenAPI spec | `schemes`; ContentType `type` |
| Update | Changelog entries | `label`, `description`, `tags` |
| Board | A kanban board, for a roadmap | BoardColumn and BoardCard |
| CollectionList and CollectionContent | Lists of the pages under a navigation item | `node`, `layout` |
| Script and SVG | A script for one page; an SVG file drawn inline | `src` |
| Snippets | Shared content | `import Name from "/snippets/name.mdx"`, then the tag `Name` |

Use only Documentation.AI components. For the current list, the full syntax and examples, call `get_component_reference` or read `https://documentation.ai/docs/components/components.md`.

## documentation.json

`navigation` holds the site's structure. It can start with products, versions or languages, then tabs, dropdowns, groups and pages, and each container holds one kind of child. A page item has a `title`, a `path` and an `icon`, and can set `badge`, `show-sidebar`, `show-toc`, `show-parent-label` and `content-width`. A group with `openapi` generates a page for each endpoint of a spec, and `hidden-apis` leaves endpoints out. A page with `openapi` set to a spec, a method and a path, plus `openapi-mode`, shows that endpoint on a page you write.

The other top-level keys:

| Key | What it sets |
| --- | --- |
| `name`, `logo`, `logo-light`, `logo-dark`, `logo-small-light`, `logo-small-dark`, `logo-href`, `favicon` | The site name and logos |
| `template`, `theme`, `colors`, `fonts`, `background`, `appearance` | The look: template, colours, fonts, page background, and the theme readers start in |
| `navbar`, `footer`, `sidebar`, `global` | Header buttons and links, footer links, sidebar display, and links shown on every page |
| `initialRoute` | The page opened at the site's root |
| `icons` | The icon library for bare icon names |
| `math` | Math rendering (`latex`) |
| `seo` | Search engines and AI agents: robots, sitemap, `llms-txt:enabled`, `llms-full-txt:enabled`, `skill-md:enabled`, the default description and image, and the language |
| `ai` | The AI Assistant (`ai-assistant:enabled` and how it shows) and the `page-actions` on each page |
| `search` | How many results the AI Assistant retrieves per question, and whether it answers only from the reader's current product, version and language |
| `feedback` | Page reactions, the survey after them, and a link to raise a GitHub issue |
| `api` | The API playground |
| `related-pages` | The related pages listed at the foot of each page |
| `redirects` | Redirects, each with a `source` and a `destination`; `:name` and `:name*` match parts of a path |
| `integrations` | Analytics tools, Intercom and Crisp chat, and cookie consent (`cookies`) |
| `customCss`, `scripts` | Site-wide CSS and JavaScript files |
| `auth` | Who can read the site. It is set in the dashboard, never by hand |
| `url` | The canonical site address |

Keys with a colon, such as `llms-txt:enabled` and `ai-assistant:enabled`, are single keys. Write them exactly as shown, never as nested objects:

```json
{
  "seo": { "llms-txt:enabled": true, "llms-full-txt:enabled": true, "skill-md:enabled": true },
  "ai": { "ai-assistant:enabled": true, "page-actions": ["copy", "view", "claude", "chatgpt"] },
  "redirects": [{ "source": "/old-page", "destination": "/new-page" }]
}
```

The `page-actions` values are `copy` (Copy page), `view` (View as Markdown), `claude`, `chatgpt`, `perplexity` and `grok` (Open in Claude, ChatGPT, Perplexity or Grok), and `mcp` (Copy MCP server URL).

Banners and Linting are not in `documentation.json`: banners are set in the dashboard or with the Authoring MCP Server's banner tools, and Linting is turned on in the dashboard. For every key and value, call `get_config_reference` or read `https://documentation.ai/docs/customize/site-configuration.md`.

## Bringing in existing docs

To move docs from another platform into this project, use one of two ways. Both copy pages word for word, rebuild the sidebar, keep page addresses (with redirects where one changes), move images into the media library, and change the live site only when the result is merged.

- **In the dashboard**: **Migrate your existing docs** takes a link to the docs, a GitHub or GitLab repository, or a ZIP, and the AI Agent brings them in.
- **From Claude Code or Codex**: install the migrator plugin, then describe the migration. It stops at each decision for the person to choose.
  - Claude Code: `/plugin marketplace add documentation-ai/documentation-ai-migration-skills`, then `/plugin install documentation-ai-migration@documentation-ai-migration`.
  - Codex: `codex plugin marketplace add documentation-ai/documentation-ai-migration-skills`, then `codex plugin add documentation-ai-migration@documentation-ai-migration`.

Supported: Mintlify, GitBook, ReadMe, Document360, Docusaurus, Nextra, Fern, and any other live site or Markdown folder. Migrate only a site the person owns or has permission to copy. See the [migration overview](https://documentation.ai/docs/migrations/overview.md), the [install steps](https://documentation.ai/docs/migrations/install.md) and the [migration checklist](https://documentation.ai/docs/migrations/migration-checklist.md).

## What Documentation.AI does

Each feature links to its docs page as Markdown. Read the page before you use a feature. To start, read the [introduction](https://documentation.ai/docs/getting-started/introduction.md), the [core concepts](https://documentation.ai/docs/getting-started/core-concepts.md) and the [quickstart](https://documentation.ai/docs/getting-started/quickstart.md).

- **Write and publish**: the [Web Editor](https://documentation.ai/docs/write-and-publish/web-editor.md) with [real-time collaboration](https://documentation.ai/docs/write-and-publish/collaboration.md), the [Code Editor](https://documentation.ai/docs/write-and-publish/code-editor.md) workflow through Git, [reusable snippets](https://documentation.ai/docs/write-and-publish/snippets.md), [branches and previews](https://documentation.ai/docs/write-and-publish/branches-and-previews.md), [review and approval](https://documentation.ai/docs/write-and-publish/review-and-approval-workflow.md), [Linting](https://documentation.ai/docs/write-and-publish/linting.md), the [media library](https://documentation.ai/docs/write-and-publish/media-library.md), [PDF export](https://documentation.ai/docs/write-and-publish/pdf-export.md), [team roles](https://documentation.ai/docs/account-and-billing/team-management.md) and [audit logs](https://documentation.ai/docs/account-and-billing/audit-logs.md).
- **Organize**: [products, versions and languages](https://documentation.ai/docs/organize/dimensions.md), [localization](https://documentation.ai/docs/organize/localization.md), [views](https://documentation.ai/docs/organize/views.md), [groups](https://documentation.ai/docs/organize/groups.md) and [pages](https://documentation.ai/docs/organize/pages.md).
- **Customize**: [colors and typography](https://documentation.ai/docs/customize/colors-and-typography.md), [navigation and sidebar](https://documentation.ai/docs/customize/navigation-and-sidebar.md), [header and navbar](https://documentation.ai/docs/customize/header-and-navbar.md), [banners](https://documentation.ai/docs/customize/banners.md), [branding](https://documentation.ai/docs/customize/branding.md), [footer](https://documentation.ai/docs/customize/footer.md), [templates](https://documentation.ai/docs/customize/templates.md), [icons](https://documentation.ai/docs/customize/icons.md), [page configuration](https://documentation.ai/docs/customize/page-configuration.md), [custom CSS](https://documentation.ai/docs/customize/custom-css.md), [custom scripts](https://documentation.ai/docs/customize/custom-scripts.md) and [cookie consent](https://documentation.ai/docs/customize/cookie-consent.md).
- **Hosting and access**: a [custom domain](https://documentation.ai/docs/customize/custom-domain.md), a [subpath](https://documentation.ai/docs/customize/custom-subpath/overview.md) such as `example.com/docs`, [redirects](https://documentation.ai/docs/customize/redirects-and-rewrites.md), and [access control](https://documentation.ai/docs/customize/access-control/overview.md) with a password, Documentation.AI sign-in, email verification, JWT or OAuth.
- **SEO and GEO**: [metadata](https://documentation.ai/docs/seo-and-geo/metadata.md), [robots.txt](https://documentation.ai/docs/seo-and-geo/robots-txt.md), [llms.txt](https://documentation.ai/docs/seo-and-geo/llms-txt.md) and llms-full.txt, a [sitemap](https://documentation.ai/docs/seo-and-geo/sitemap.md), and skill.md, which Documentation.AI writes from your public pages to tell AI agents what your product does.
- **API documentation**: [OpenAPI import](https://documentation.ai/docs/api-documentation-and-playground/openapi-import.md), [organizing the API reference](https://documentation.ai/docs/api-documentation-and-playground/organize-api-reference.md), the [interactive playground](https://documentation.ai/docs/api-documentation-and-playground/interactive-playground-setup.md) and [code generation](https://documentation.ai/docs/api-documentation-and-playground/code-generation.md). API reference badges come from `x-badges` in a spec or `badges` in frontmatter.
- **AI**: the [AI Documentation Agent](https://documentation.ai/docs/ai/ai-documentation-agent.md) in the dashboard, [automations](https://documentation.ai/docs/ai/automations.md) that run documentation tasks on a trigger, [connectors](https://documentation.ai/docs/connectors/overview.md) to GitHub, Jira, Confluence, Linear, Notion, HubSpot, Plain, Intercom and reader and AI agent feedback, the [AI Assistant](https://documentation.ai/docs/ai/ai-assistant.md) on the published site and its [Assistant API](https://documentation.ai/docs/ai/assistant-api.md), [external sources](https://documentation.ai/docs/ai/external-sources.md) (PDFs and websites the AI Assistant also answers from), the [MCP servers](https://documentation.ai/docs/ai/mcp-servers.md) (every published site serves its own [Reader MCP Server](https://documentation.ai/docs/ai/reader-mcp-server.md) at `/_mcp`), [page actions](https://documentation.ai/docs/ai/page-actions.md) and [AI credits](https://documentation.ai/docs/ai/ai-credits.md).
- **Embedded docs**: [docs and the AI Assistant inside your product](https://documentation.ai/docs/embedded-docs/overview.md).
- **Integrations**: [GitHub](https://documentation.ai/docs/integrations/github.md), [GitLab](https://documentation.ai/docs/integrations/gitlab.md), [monorepos](https://documentation.ai/docs/integrations/monorepo.md), [deployment webhooks](https://documentation.ai/docs/integrations/deployment-webhooks.md), and [analytics and support tools](https://documentation.ai/docs/integrations/overview.md).
- **Analytics**: [how readers and AI agents use your docs](https://documentation.ai/docs/analytics/overview.md).
- **Migrations**: see Bringing in existing docs above.
- **REST API**: [read and update pages, manage media, publish and pull analytics from scripts and CI](https://documentation.ai/docs/api-reference/overview.md).

## Rules for AI agents working here

- Read a page before you change it, and keep its frontmatter.
- Add every new page to `navigation`.
- When you rename or move a page in Git, change its path in `navigation`, update the links to it, and add a redirect from its old address. The Web Editor does this for you.
- Keep `documentation.json` valid JSON, and check a setting with `get_config_reference` before you add it.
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
