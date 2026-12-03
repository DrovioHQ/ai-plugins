# Drovio

Run [Drovio](https://www.drovio.com) sessions from Claude. Drovio is screen
sharing for people and AI agents. This plugin lets Claude drive the Drovio app
on your computer: start a meeting and give you its link, call your contacts,
let guests in, share a screen or a window, and sum up what was said from the
live transcript and the chat.

## Requirements

- The Drovio desktop app, version 3.7.2 or later, running and signed in.
- Its command-line tool on your PATH. The Windows installer and the Linux
  packages put `drovio` there. On macOS, open Drovio's preferences, go to the
  AI & CLI tab and select Install next to CLI command.
- Claude Code, or Cowork on your computer: the plugin starts `drovio mcp`, a
  local MCP server.

The first time Claude calls a Drovio tool, the app asks you to allow it.

## Install

In Claude Code:

```
/plugin install drovio --marketplace DrovioHQ/ai-plugins
```

## Use it

- **meeting**: ask Claude to start a meeting, invite a contact, let a guest
  in, share your screen or end the session. In Claude Code, type
  `/drovio:meeting`.
- **recap**: during or after a session, ask what was decided, or type
  `/drovio:recap`. Live captions must be on for Claude to read what was said.

Claude asks you before anything that calls someone, lets someone in, shares
your screen or ends something in your name.

Examples:

- "Start a Drovio meeting and give me its link"
- "Call my contact Alex on Drovio"
- "Sum up what was decided in my Drovio session"

## Data and privacy

The plugin runs `drovio mcp` on your computer, which communicates only with
the Drovio app through a local connection. It sends nothing elsewhere and
stores nothing. What Claude reads through it (your account status, the session's
participants, chat, live transcript, contacts and the list of windows you
could share) goes to Claude as part of your conversation, under your Claude
account's terms. Participants decide in their own Drovio app whether AI apps
may read their captions and see their screen.

- Drovio's privacy policy: https://www.drovio.com/privacy-policy/
- Questions about your data: privacy@drovio.com

## Support

- Help center, for using Drovio: https://help.drovio.com/
- Technical documentation: https://docs.drovio.com/latest/
- Support: support@drovio.com
