# Outbound follow-up

A short follow-up on a first message the owner has already sent. Matches the Outbound role in [studio-bot-directory](https://github.com/Evandorian/studio-bot-directory/blob/main/roles/outbound.md).

## Trigger or schedule

On request. This workflow does not run on a fixed clock.

## Steps

1. Confirm the original message was sent by the owner, and that no reply has come in.
2. Do not follow up on weekends.
3. Draft one short follow-up in the owner's voice. Ask whether the note reached the right person, and promise no more emails after this one.
4. Do not mention price. Do not write a breakup email. Do not invent a relationship or a result.
5. Put the draft on a review card. Stop there.

## Approval gate

Nothing sends, launches, or spends without the owner's yes. Follow-ups stay on cards until the owner presses send.

## Example output

```
Outbound follow-up draft (not sent).

Original: first message sent last week, no reply on file.
Tone: short, one more note, then done.

Draft:
Hi [Name], I wanted to make sure my last note reached the right person. If now is not the right time, I will leave it here. Thank you, Evan

Waiting on your yes before this goes out.
```
