---
name: anki-flashcards
description: Makes Anki flashcards for spaced repetition from notes, textbooks, vocabulary lists or lecture slides, writing atomic question-and-answer and cloze cards, and packages them for import as a tab-separated text file with Anki file headers or as an .apkg deck built with the genanki Python library. Use when a user asks to make Anki cards, turn notes into flashcards, create a CSV or TSV for Anki import, build an .apkg file, add cloze deletions, or tag and organize decks.
---

# Anki Flashcards

Write cards that are quick to review and easy to remember, and deliver them in a file Anki imports cleanly.

## When to use
- Turning study material into cards.
- Converting an existing list or spreadsheet into an Anki import file.
- Building a shareable .apkg deck with media.

## When not to use
- The user wants a quiz or practice test, not long-term review. Write the quiz directly.
- Copying a copyrighted textbook or paid deck wholesale for sharing. Cards for personal study from the user's own notes are fine.

## Before you start
1. Source material and scope (chapter, word list, lecture).
2. Card types wanted: Basic, Basic and reversed, Cloze.
3. Deck name and tags (for example chapter or topic).
4. Delivery: text file to import, or .apkg. Media (images, audio) needs .apkg or copying files into Anki's media folder.
5. The user's Anki version. Import file headers need a recent desktop version; check the Anki manual section "Importing" for text files if unsure.

## Workflow
1. Write cards with these rules:
   - One fact per card. Split lists into several cards or use clozes.
   - Short questions with one clear answer.
   - Add context so the question is not ambiguous ("In cell biology, ...").
   - Prefer "why" and "how" cards for concepts, not only definitions.
   - For vocabulary: word on one side, meaning plus an example sentence on the other; add a reversed card if production matters.
   - Cloze: `The mitochondrion produces {{c1::ATP}} through {{c2::oxidative phosphorylation}}.` Use separate numbers for separate cards, the same number to hide parts together.
2. Text import file (UTF-8, tab-separated) with headers:

```
#separator:tab
#html:true
#notetype:Basic
#deck:Biology::Cell
#tags column:3
What organelle produces most ATP in eukaryotic cells?	Mitochondrion	bio ch3
What is the function of ribosomes?	Protein synthesis	bio ch3
```
   For cloze cards set `#notetype:Cloze`, put the cloze text in column 1 and an optional extra field in column 2. Escape or quote fields that contain tabs or line breaks; with `#html:true`, use `<br>` for line breaks.
   Import in Anki desktop with File > Import, then check the field mapping in the dialog.
3. .apkg with genanki:

```python
import random, genanki

model = genanki.Model(
    random.randrange(1 << 30, 1 << 31), "Simple QA",
    fields=[{"name": "Question"}, {"name": "Answer"}],
    templates=[{"name": "Card 1",
                "qfmt": "{{Question}}",
                "afmt": "{{FrontSide}}<hr id=answer>{{Answer}}"}])
deck = genanki.Deck(random.randrange(1 << 30, 1 << 31), "Biology::Cell")
deck.add_note(genanki.Note(model=model, fields=["What produces ATP?", "Mitochondrion"], tags=["ch3"]))
pkg = genanki.Package(deck)
# pkg.media_files = ["cell.png"]   # reference in a field as <img src="cell.png">
pkg.write_to_file("biology-cell.apkg")
```
   Keep the model and deck IDs fixed once chosen, so re-imports update instead of duplicating. For clozes, genanki ships a built-in cloze model; check the genanki README for its name.
4. Spot-check: open the file, count cards, read ten at random for accuracy and ambiguity.

## Checks / Common mistakes
- Facts are correct and match the source. Do not invent answers; flag anything uncertain.
- No card asks for a whole list ("Name the 8 ...").
- The file is UTF-8 and the separator matches the header.
- Reversed cards only where both directions make sense.
- HTML in fields is valid, or `#html:false` is set.
- Deck names use `::` for subdecks.

## Output
- The import file (.txt or .tsv) or .apkg, with deck name and card count.
- Import steps for the user's Anki version.
- A short list of items left out or flagged for checking.
