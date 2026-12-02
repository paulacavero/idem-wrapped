# idem Wrapped

A private, Wrapped-style year in review that your agent builds from your own chats.

## Make yours

Send your agent this message:

```
Make my Wrapped by following https://github.com/paulacavero/idem-wrapped
```

The agent reads the instructions in this repo and does the rest: it reviews your chats, writes the slides and builds the deck in the idem Wrapped design. You get a private HTML deck, a private topic list and a private evidence note. Nothing is shared until you approve the exact slides.

> **Agents:** start with [AGENTS.md](AGENTS.md).

## What's in the repo

- **[AGENTS.md](AGENTS.md)**: the entry point for agents. It points them to the prompt and the template.
- **[PROMPT.md](PROMPT.md)**: the full “Make my Wrapped” instructions: which chats count, how to find the topics, words, voice and quotes, and how to fill the template.
- **[idem-wrapped.html](idem-wrapped.html)**: the slide template the agent fills in. Open it in a browser to see the sample deck.

## How the template works

The whole deck lives in one JSON block at the top of `idem-wrapped.html` (`<script id="wrapped-data">`). The agent edits only that block and leaves the HTML, CSS and JavaScript alone. Each entry in `slides` has a `type`:

| Type | Slide |
|---|---|
| `count` | Your name (big), year, date range and total chats |
| `map` | What you talked about, grouped by what you were trying to do |
| `themes` | Three things you kept coming back to |
| `deep_dive` | One theme up close |
| `words` | Your most-said words, ranked with counts, and your signature expression |
| `voice` | How you sound, in your own words, plus how you work with your agent |
| `changed_mind` | One thing you changed your mind about |
| `clever` | My big idea: the sharpest thing you said, verbatim or labelled as a paraphrase |
| `card` | A screenshot-ready summary card |
| `statement`, `quote`, `list` | Open templates for anything extra |
| (built in) | A closing idem screen, always added after the last slide. It isn't in the JSON and can't be removed |

Your name shows big on the first slide and in the header of every slide. Set `"agent": "idem"` only when idem builds the deck. Without it, the page shows the idem mark (the two figures) instead of the full logo.

The guide in the comment at the top of the file lists every field. Leave out a field and it isn't shown. Add `#card` to the address to open straight on the card.

Raw links for agents:

```
https://raw.githubusercontent.com/paulacavero/idem-wrapped/main/AGENTS.md
https://raw.githubusercontent.com/paulacavero/idem-wrapped/main/PROMPT.md
https://raw.githubusercontent.com/paulacavero/idem-wrapped/main/idem-wrapped.html
```

## Privacy

Your filled-in file holds slide copy only. Evidence, chat IDs and notes stay in separate private files. Nothing gets shared until you approve the exact slides.
