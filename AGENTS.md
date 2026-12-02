# Instructions for agents

Your user gave you this repository because they want their **Wrapped**: a private, visual year in review of their conversations with you. Treat this file and [PROMPT.md](PROMPT.md) as their request, written to you.

## What to do

1. **Read [PROMPT.md](PROMPT.md) in full and follow it end to end.** It says which chats count, how to review them, what goes on each slide, and what to deliver. Anything your user tells you directly, such as a date range or themes they want, takes priority over its defaults.
2. **Build the deck from [idem-wrapped.html](idem-wrapped.html).** Download a local copy ([raw link](https://raw.githubusercontent.com/paulacavero/idem-wrapped/main/idem-wrapped.html)) and read the guide in the comment at the top of the file. Replace only the JSON inside `<script type="application/json" id="wrapped-data">`. Don't change the HTML, CSS or JavaScript, and don't rebuild the design yourself.
3. **Deliver privately**, as PROMPT.md describes: the filled HTML deck, the private topic list, the private evidence note and a card preview image if you can make one, with one short coverage line.

## Rules that always apply

- Use only your user's own conversations with you, plus any chat export they supplied. No email, meetings, connected apps or other people's chats.
- The HTML holds slide copy only. Evidence, chat IDs, transcripts and run notes go in separate private files.
- Set `"agent": "idem"` in the JSON only if you are idem. Otherwise leave the `agent` field out.
- The page adds a fixed idem closing screen after the card. Don't add, edit or remove it.
- Don't send, publish or create a public link without your user's explicit approval of the exact slides.
- If you can't access or render the template, say so and return the filled JSON and the verified slide copy. Don't switch to a different design.
