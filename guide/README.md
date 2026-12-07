# guide/ — the ☰ Quick Guide videos and the Auction Slide Deck (build 591, DECISIONS §671–§672)

One copy serves the MD, CRNA and testing pages (a copy's `_GUIDE_DIR` is `../guide/`, set by crna-stamp.mjs).

- `alerts`, `split-weeks`, `web-app`, `bids`, `board`: each `.mp4` (the video) and `.jpg` (its still). Made by `record.mjs` and
  `web-app-edit.py` (tests repo, docs/quick-guide-video/quick-guide-scripts.zip).
- The walkthrough, `deck-N/Auction-Slide-Deck.pdf`, picked by the staff page from the auction's rules (`_deckFile`). The folder names
  carry no rule-set word, because staff see the address (START-HERE rule 28):
  `deck-1` Strict · `deck-2` Strict + split weeks · `deck-3` Loose · `deck-4` Loose + split weeks.
- [592 · §673] Each deck's slides as pictures, for the web app's slide box: `deck-N/slides/01.jpg …` (1600 × 900 JPEG). Made from the PDFs by
  `tests/docs/build592-guide-deck/make-slides.sh` (run from this repo's folder); the staff page's `_DECK_SLIDES` holds each deck's count
  (deck-1 40, deck-2 43, deck-3 41, deck-4 44) — a changed deck: re-run the script, set the counts, release.
