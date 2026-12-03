# Drovio for ChatGPT and Codex

Run [Drovio](https://www.drovio.com) sessions from ChatGPT and Codex. Drovio
is screen sharing for people and AI agents. This plugin lets the assistant
drive the Drovio app on your computer through its `drovio` command: start a
meeting and give you its link, call your contacts, let guests in, share a
screen or a window, and sum up what was said from the live transcript and
the chat.

## Requirements

- The Drovio desktop app, version 3.7.2 or later, running and signed in.
- Its command-line tool on your PATH. The Windows installer and the Linux
  packages put `drovio` there. On macOS, open Drovio's preferences, go to the
  AI & CLI tab and select Install next to CLI command.
- The ChatGPT desktop app or Codex, in a thread that runs on your computer.
- `drovio` reaches the Drovio app through a local connection, which a sandbox
  without network access blocks. Allow it when the assistant asks, or let
  Codex use the network in its sandbox.

The first time the assistant runs `drovio`, the app asks you to allow it.

## Install

In Codex:

```
codex plugin marketplace add DrovioHQ/ai-plugins
```

Then install Drovio from the plugin list.

## Use it

- **meeting**: ask the assistant to start a meeting, invite a contact, let a
  guest in, share your screen or end the session.
- **recap**: during or after a session, ask what was decided. Live captions
  must be on for the assistant to read what was said.

The assistant asks you before anything that calls someone, lets someone in,
shares your screen or ends something in your name.

## Data and privacy

The plugin only contains instructions. The `drovio` command runs on your
computer and communicates only with the Drovio app through a local connection:
it sends nothing elsewhere and stores nothing. What the assistant reads through it
(your account status, the session's participants, chat, live transcript,
contacts and the list of windows you could share) goes to the assistant as
part of your conversation, under your OpenAI account's terms. Participants
decide in their own Drovio app whether AI apps may read their captions and see
their screen.

- Drovio's privacy policy: https://www.drovio.com/privacy-policy/
- Questions about your data: privacy@drovio.com

## Support

- Help center, for using Drovio: https://help.drovio.com/
- Technical documentation: https://docs.drovio.com/latest/
- Support: support@drovio.com
