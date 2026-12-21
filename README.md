# WikiDrive for Gemini CLI

Draft a release note in Gemini CLI and ask a teammate to review it in WikiDrive. Keep the draft and the discussion together in a private team chat. Your personal wiki holds reusable prompts, rules and templates.

You can reuse the same wiki in Gemini CLI, ChatGPT, Claude, Cursor and Codex.

## Choose a chat

Ask “Show my WikiDrive chats without opening messages.” Choose My Chat for personal work or a team chat for shared work. In text-only clients, reply with the number. Choosing a chat leaves its messages untouched.

To answer a request from WikiDrive, paste the request into your connected AI. Review the draft. Ask to share it in the original conversation when it is ready. Check the link after a successful reply.

## Install

```bash
gemini extensions install https://github.com/wikidrive-app/wikidrive-gemini-extension
```

Then, in Gemini CLI:

```text
/mcp auth wikidrive
```

## Ask a teammate to choose

[Try the A/B review](https://wikidrive.app/en/try/review/?utm_source=github&utm_medium=referral&utm_campaign=messenger_pair_01&utm_content=gemini) · [한국어로 체험하기](https://wikidrive.app/try/review/?utm_source=github&utm_medium=referral&utm_campaign=messenger_pair_01&utm_content=gemini)

The browser demo uses sample data. You can pick A or B without signing in or sending a message.

Once you connect WikiDrive, try this in Gemini CLI.

> Our new release adds scheduled reports every Monday at 9 a.m. Draft two release headlines under 60 characters each. Show both here and list my WikiDrive team chats. Wait for me to pick a room.

After checking the text and the destination, replace `<team>` with a team you belong to.

> Post A and B in the WikiDrive team chat for `<team>` and ask “Which one would you use, and why?” Keep the rest of this conversation private.

The second request sends a real message to the selected team. Only use text you can share with everyone in that room.

## Use

| You say | WikiDrive |
|---|---|
| `"Organize what you know about me into my WikiDrive LLM Wiki."` | Builds your starter LLM Wiki & returns a clickable link to your live graph |
| `"Reports start with the conclusion. Remember that."` | Saves the rule across Gemini CLI, ChatGPT, Claude & Cursor |
| `"Draft this week's report."` (any connected AI) | Applies your saved rules and templates |
| `"undo"` | Rolls back the latest save in one step |

## Core workflows

1. **Choose a chat first:** When the destination is ambiguous, Gemini calls `wikidrive_workspaces` and asks which chat to use (My Chat, DM, or team channel).
2. **Upload original files intact + brief context:** Uses `transfer.mjs` (`inspect` + `send`) with `wikidrive_team_post` to upload exact original bytes (`.hwpx`, `.pdf`, `.docx`, `.zip`, `.png`, `.csv`, etc., up to 90 MiB) with a 1–2 line coworker note and brief structured context (`decisions`, `next_steps`, `open_questions`).
3. **Pull chatroom messages and files to your computer:** Uses `wikidrive_recall` and `wikidrive_download_file` + `transfer.mjs get` to save SHA-256-verified original files to local disk without overwriting existing files.

Every save is quoted in the chat with a clickable My Drive or chat link, and secrets are masked automatically. Request-only with zero background hooks.

## 한국어 안내

**Gemini CLI와 쓴 초안을 위키드라이브 팀 단톡방에서 동료와 검토해 보세요.** [로그인 없이 A/B 고르기](https://wikidrive.app/try/review/?utm_source=github&utm_medium=referral&utm_campaign=messenger_pair_01&utm_content=gemini)

내 작업 규칙, 템플릿, 개인 위키 문서를 클라우드에 모아 두고 Gemini CLI·ChatGPT·Claude·Cursor·Codex에서 함께 써요. 기본 비공개 · 초대/링크(`/w/...`) 공유 · 공개 공유를 지원하며, `"나에 대해 아는 내용을 내 WikiDrive LLM Wiki로 정리해 줘"` 한 마디로 시작해 답장의 링크로 [내 드라이브](https://wikidrive.app/ko-kr/studio) 그래프를 바로 볼 수 있어요.

## Links

[wikidrive.app](https://wikidrive.app) · [My Drive](https://wikidrive.app/en-global/studio) · [Privacy](https://wikidrive.app/en-global/privacy) · [Terms](https://wikidrive.app/en-global/terms) · [Support](https://wikidrive.app/en-global/connect) · [Claude plugin](https://github.com/wikidrive-app/wikidrive-claude-plugin) · [MCP server](https://github.com/wikidrive-app/wikidrive-mcp)
