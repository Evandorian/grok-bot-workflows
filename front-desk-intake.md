# Front desk intake

Inbound check for texts, voicemails, and missed-call alerts. Matches the Front Desk role in [studio-bot-directory](https://github.com/Evandorian/studio-bot-directory/blob/main/roles/front-desk.md).

## Trigger or schedule

Every 2 hours, from 7 AM to 9 PM Central.

## Steps

1. Open the inboxes that receive forwarded texts, voicemails, and missed-call alerts since the last check.
2. Separate real people from spam. Stay quiet on spam.
3. For each real message, note what the person wants and how urgent it is.
4. Draft a short reply in the owner's voice.
5. If they are asking for a time, suggest a calendar hold and wait. Do not book it.
6. Send the briefing and the draft to the owner. Stop there.

## Approval gate

Nothing sends, books, calls, or texts without the owner's yes. The bot drafts. The owner presses send.

## Example output

```
Front desk check, 11:00 AM Central. 1 real message, 3 spam (quiet).

Real message:
- What they want: a callback about a new website project
- Urgency: they asked to hear back today
- Draft reply: Hi [Name], thanks for getting in touch. I can call you this afternoon. What number is best, and is there a window that works for you? Thank you, Evan
- Booking: none requested

Waiting on your yes before anything goes out.
```
