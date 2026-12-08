# WikiDrive for Gemini CLI

**Shareable Cloud LLM Wiki** — one cloud wiki that your AI remembers and you can share by link (*KO: AI가 기억하고, 링크로 공유하는 위키.*).

Keep your working rules, format templates, and personal Wiki documents in one cloud wiki synced across **Gemini CLI, ChatGPT, Claude, Cursor, and Codex**. Sharing works like Google Drive: **Private by default · Invite/Link (`/w/...`) · Public Share** in [My Drive](https://wikidrive.app/en-global/studio).

## Install

```bash
gemini extensions install https://github.com/wikidrive-app/wikidrive-gemini-extension
```

Then, in Gemini CLI:

```text
/mcp auth wikidrive
```

## Use

| You say | WikiDrive |
|---|---|
| `"Organize what you know about me into my WikiDrive LLM Wiki."` | Builds your starter LLM Wiki & returns a clickable link to your live graph |
| `"Reports start with the conclusion. Remember that."` | Saves the rule across Gemini CLI, ChatGPT, Claude & Cursor |
| `"Draft this week's report."` (any connected AI) | Applies your saved rules and templates |
| `"undo"` | Rolls back the latest save in one step |

Every save is quoted in the chat with a clickable My LLM Wiki link, and secrets are masked automatically. Hooks run locally (Node.js) and send nothing over the network.

## 한국어 안내

**AI가 기억하고, 링크로 공유하는 위키 — WikiDrive.**

내 작업 규칙, 템플릿, 개인 위키 문서를 클라우드에 모아 두고 Gemini CLI·ChatGPT·Claude·Cursor·Codex에서 함께 써요. 기본 비공개 · 초대/링크(`/w/...`) 공유 · 공개 공유를 지원하며, `"나에 대해 아는 내용을 내 WikiDrive LLM Wiki로 정리해 줘"` 한 마디로 시작해 답장의 링크로 [내 드라이브](https://wikidrive.app/ko-kr/studio) 그래프를 바로 볼 수 있어요.

## Links

[wikidrive.app](https://wikidrive.app) · [My Drive](https://wikidrive.app/en-global/studio) · [Privacy](https://wikidrive.app/en-global/privacy) · [Terms](https://wikidrive.app/en-global/terms) · [Support](https://wikidrive.app/en-global/connect) · [Claude plugin](https://github.com/wikidrive-app/wikidrive-claude-plugin) · [MCP server](https://github.com/wikidrive-app/wikidrive-mcp)
