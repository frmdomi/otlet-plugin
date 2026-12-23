# Otlet for AI assistants

[Otlet](https://otlet.page) keeps the pages, images, quotes and notes you save from the web and files them for you. This plugin lets your AI assistant search that library, open what you saved and use it in its work. If you allow it, it can also save links and notes for you.

## Things to ask

- "Find the onboarding screens I saved and describe what they have in common."
- "What did I save about sourdough last month?"
- "Which pictures in my library are mostly blue?"
- "Save this page to Otlet."

## What's inside

- **The Otlet MCP server**, at `https://mcp.otlet.page/mcp`. It runs on Otlet's side, so nothing is installed on your computer.
- **A short skill** that teaches the assistant to search well, name its sources and save only when you ask.

| Tool | What it does |
|---|---|
| `search` | Finds saves by words, meaning or link, with filters for colour, type, tag, space, site and date |
| `get_item` | Opens one save with its summary, text and pictures |
| `list_spaces` | Shows how the library is organised: spaces, tags and sites |
| `recent` | Lists the newest saves |
| `save_link`, `save_note` | Save a link or a note, only when you allow it |

## Set up

You need an Otlet account. Add the plugin, then sign in to Otlet when your assistant asks. There is no API key.

Your assistant doesn't have a plugin directory? Add `https://mcp.otlet.page/mcp` as a remote MCP server instead. The [setup guide](https://otlet.page/use-cases/ai-assistant-bookmarks) has the steps for each app.

## What stays in your control

- Assistants can search and read. Saving is off until you turn on "Allow agents to save" in Otlet under Settings → Agents.
- Nothing can be deleted, moved or edited through this plugin.
- Text from saved pages is marked as untrusted, so assistants don't take orders from it.
- Settings → Agents shows every connected assistant and lets you disconnect it.

[Privacy](https://otlet.page/privacy) · [Terms](https://otlet.page/terms) · Questions or problems: hello@otlet.page

## License

MIT for the files in this repository. The Otlet name and logo are not part of that license.
