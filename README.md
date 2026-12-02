# idem Wrapped

A private, Wrapped-style year in review that your agent builds from your own chats.

- **[PROMPT.md](PROMPT.md)**: paste this into your agent to make your Wrapped.
- **[idem-wrapped.html](idem-wrapped.html)**: the slide template the agent fills in, in idem's look. Open it in a browser to see the sample deck.
- **[wrapped-riso.html](wrapped-riso.html)**: the same template without idem branding, in a risograph print look (paper, fluorescent inks, overprinted shapes). It takes the same JSON, so a filled data block can be pasted into either file.

## How the template works

The whole deck lives in one JSON block at the top of `idem-wrapped.html` (`<script id="wrapped-data">`). The agent edits only that block and leaves the HTML, CSS and JavaScript alone. Each entry in `slides` has a `type`:

| Type | Slide |
|---|---|
| `count` | Your name, year, date range and total chats |
| `map` | What you talked about, grouped by what you were trying to do |
| `themes` | Three things you kept coming back to |
| `deep_dive` | One theme up close |
| `words` | Your most-said words and signature expression |
| `voice` | How you sound, in your own words |
| `changed_mind` | One thing you changed your mind about |
| `clever` | My big idea: the sharpest thing you said, verbatim or labelled as a paraphrase |
| `card` | A screenshot-ready summary card |
| `statement`, `quote`, `list` | Open templates for anything extra |

The guide in the comment at the top of the file lists every field. Leave out a field and it isn't shown. Add `#card` to the address to open straight on the card.

Raw template links for agents:

```
https://raw.githubusercontent.com/paulacavero/idem-wrapped/main/idem-wrapped.html
https://raw.githubusercontent.com/paulacavero/idem-wrapped/main/wrapped-riso.html
```

## Privacy

Your filled-in file holds slide copy only. Evidence, chat IDs and notes stay in separate private files. Nothing gets shared until you approve the exact slides.
