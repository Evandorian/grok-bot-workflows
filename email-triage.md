# Email triage

A pass over the work inbox, with draft replies for threads waiting on the owner. Matches the Email role in [studio-bot-directory](https://github.com/Evandorian/studio-bot-directory/blob/main/roles/email.md).

## Trigger or schedule

On request. This workflow does not run on a fixed clock.

## Steps

1. Read the work inbox.
2. Skip cold sales pitches.
3. Skip threads where the owner already sent the last reply.
4. For threads waiting on the owner, draft a reply in their voice: warm, direct, and short. Open with Hi and the first name. Use contractions. Sign off with Thank you, Talk soon, or Best, then the owner's name.
5. If a decision or a fact is something only the owner knows, put it in [brackets] and leave it for them.
6. Do not use hype words, emoji, or Dear.
7. Put each draft on a review card. Stop there.

## Approval gate

Nothing sends, forwards, or replies without the owner's yes. If the owner discards a card, do not send it and do not try it again unless they ask.

## Example output

```
Inbox pass (not sent). 2 threads waiting on you. 4 skipped (2 pitches, 2 already answered).

1. Website update, waiting since last week.
Draft: Hi [Name], thanks for your patience. I will have an update to you by [day you want to promise]. Talk soon, Evan

2. Discovery call times.
Draft: Hi [Name], Thursday or Friday morning both work on my side. Which is better for you? Thank you, Evan

Waiting on your yes before anything goes out.
```
