---
name: meeting
description: Run a Drovio session for the user. Start a meeting and give its link, call contacts, let guests in, share a screen, and end the session. Use when the user asks you to set up a call or meeting, invite someone, admit a guest, share their screen or end the session.
---

# Run a Drovio meeting for the user

Everything here is done in the user's name and reaches other people: ask the
user before each step that rings, admits, shares or ends something, and say
what you did once it is done.

## Start

1. get_status tells whether the app runs and the user is signed in, and
   get_session whether a session already runs.
2. create_meeting creates the user's meeting, or gives the current one, with
   its link. Give the link to the user: they send it themselves.
3. Turn the user's microphone on or off with set_microphone only when they
   ask.

## Bring people in

- To ring a contact, find them with list_contacts (online and status tell
  whether they can answer now), then invite_contact. It rings for a minute,
  cancel_invitation stops it.
- Guests who open the link wait to be let in: wait_for_events gives
  admission_requested with their name and email. Tell the user who waits,
  then admit_participant or deny_participant as they decide.
- A contact may call the user (contact_invitation) or ask to join their
  session (contact_join_request): tell the user, then accept_contact or
  decline_contact. Both ring for a minute only.
- To join someone else's session, join_session takes the link they gave, or
  request_to_join asks a contact in a session to let the user in.

## Share a screen

1. get_share tells what the user shares now.
2. list_share_sources lists the screens and windows the user could share.
   Their titles name mails and chats: use them to pick, never repeat them.
3. With the user's agreement, set_share makes one the main share, and
   add_share shares one more beside it. stop_share stops one or all.

## During the meeting

- list_participants gives who is in, their rights and what they share.
  restrict_participant lowers someone's rights when the user hosts.
- ask_participant shows a card with Accept and Refuse and waits for the
  answer, notify_participant a card that goes away by itself.
- When the session does not work for the user, check_device checks their
  computer and gives a code for Drovio's support.

## End

leave_session leaves, or ends the session for everyone when the user hosts.
end_meeting ends the meeting for everyone. Ask the user first, and offer a
recap before, as in the recap skill.
