# WikiDrive for Gemini CLI

**Your AI forgets. WikiDrive doesn't.**

Say how you work once. Gemini CLI, ChatGPT, Claude and Cursor remember it.

## Install

```bash
gemini extensions install https://github.com/wikidrive-app/wikidrive-gemini-extension
```

Then, in Gemini CLI:

```
/mcp auth wikidrive
```

## Use

| You say | WikiDrive |
|---|---|
| "Reports start with the conclusion. Remember that." | Saves the rule |
| "Draft this week's report." (any AI) | Follows your rule |
| "undo" | Removes the last save |

Every save is shown in the chat. Hooks run locally (Node.js) and send nothing over the network.

## Links

[wikidrive.app](https://wikidrive.app) · [Privacy](https://wikidrive.app/en-global/privacy) · [Terms](https://wikidrive.app/en-global/terms) · [Support](https://wikidrive.app/en-global/connect) · [Claude plugin](https://github.com/wikidrive-app/wikidrive-claude-plugin) · [MCP server](https://github.com/wikidrive-app/wikidrive-mcp)