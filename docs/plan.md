# Plan for the first version of Flashcards

Nothing below is implemented yet. The plan targets plugin API 1, so it uses only
what the [plugin SDK](https://github.com/denote-io/denote-plugin-sdk) offers
today: commands without arguments, a plain-text sidebar view, note events that
carry a path without content, reads and writes of existing notes while a command
runs, HTTPS requests to declared hosts, and declared executables.

"Current note" means the note opened or edited last, tracked as in
[denote-templates](https://github.com/denote-io/denote-templates/blob/main/src/currentNote.ts).
Command titles read `Flashcards: <action>`, and results go to the sidebar view.
Whatever turns out to be impossible is dropped and listed in the README with the
host capability it needs. Tests use invented data.

## Specification

Cards in Markdown notes, outside code and frontmatter:
- `Question :: Answer` on one line; `Question ::: Answer` adds the reverse card;
- several lines: question lines, a line with only `?`, answer lines, ended by
  a blank line;
- cloze: a paragraph with `{{c1::text}}` gives one card per cloze number.
Card identity: hash of the note path and the normalised question, so editing
an answer keeps the schedule.

Commands: add or refresh the cards of the current note (new cards added,
missing ones removed, schedules kept); remove the deck of the current note;
start a review (due cards of all decks, oldest first, then up to `newPerDay`
new cards); review the deck of the current note; show the decks. While a
review runs, register dynamically: show the answer, then again, hard, good,
easy, and stop the review.

Scheduling (SM-2 variant, deterministic, local calendar days from the injected
clock): ease starts at 2.5 (minimum 1.3); again: back into this session,
lapse counted, ease -0.2; hard: interval x 1.2, ease -0.15; good: interval x
ease; easy: interval x ease x 1.3, ease +0.15; first intervals 1 and 3 days
(easy 4).
Sidebar during a review: position, deck, question; after "show the answer"
also the answer and the interval each grade would give. Status item
"Cards due: N". Deck overview: new, due, total, next due date, retention over
the last 30 days.
Storage: decks in shards by path hash, question and answer at most 1,000
characters, at most 3,000 cards, review counts per day for 60 days.
Settings: `newPerDay` (number, default 10), `reviewLimit` (number, default 100).
Permissions: commands, sidebar, status, note-events, workspace-read. Nothing
is ever written to notes.
Not yet possible: a review screen with buttons and keyboard grading, images
or audio on cards, finding decks without opening them, schedule sync between
devices.
