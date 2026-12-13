# AI log

This file is part of your submission from week 5. Add one entry for each time AI helped you in a way that mattered: it wrote code you kept, it explained something you were stuck on, or it gave you an answer that turned out to be wrong.

Your teacher grades this log for honesty and for what you noticed, not for its length. "AI wrote this and I fixed two bugs" is a good entry. If you didn't use AI for a week's work, write that under the week's heading.

Copy the five lines below for each entry, and fill them in.

## Week 5

Entry 1 is required this week. Step 8 of the handout tells you what to do.

### Entry 1: two solutions, compared

- **The prompt (or a summary of it):** I gave Claude Code (Opus) the assignment PDF and my repo, and asked it for two different solutions to `sortEntries` (TODO 4), with how their steps grow and whether they change the list they are given.
- **What the AI produced:** Solution A copies the list with `[...entries]` and calls the built-in `sort` with a compare function chosen by a `switch` on the order: O(n log n), a little more than linear. Solution B copies the list with `List.of` and sorts it with an insertion sort, a loop inside a loop: O(n²), so 10 times the entries is about 100 times the steps. It said neither one changes the given list, because both sort a copy.
- **What was wrong or missing, and how I found it:** Nothing was wrong. Both were put in one at a time, and `flutter test test/entry_queries_test.dart` printed `+7: All tests passed!` for each, including "Sorting gives a new list and leaves the given list alone", which would fail with "Cannot modify an unmodifiable list" if the given list were sorted. The nested loops in B match its O(n²) claim.
- **What I changed:** I kept solution A: it passes all seven tests, it is shorter, it grows more slowly, and it is the same pattern as Example A in the lecture. I removed solution B.
- **One thing I learned:** `sort` changes the list it is called on, so a function that must leave its input alone has to sort a copy, and only the tests catch this, because the home screen's own list can be changed.

### Entry 2: the other six TODOs

- **The prompt (or a summary of it):** I asked Claude Code to complete all the TODOs of the week 5 assignment as the PDF describes, and to run the tests.
- **What the AI produced:** The code for TODO 1 (`ListView.builder`), TODO 2 (the card's `leading`, `subtitle` and `trailing`, and the `mood_icon.dart` import), TODO 3 (`where` + `contains` on the lower-case title), TODO 5 and TODO 6 (`Navigator.push` with a `MaterialPageRoute`, and the `onSave` callback that adds the entry inside `setState`), and TODO 7 (validate, build the `Entry`, call `widget.onSave`, then `Navigator.pop`).
- **What was wrong or missing, and how I found it:** Nothing failed. `flutter test` printed `+52: All tests passed!` and `flutter analyze` printed `No issues found!`. I also ran the app on my phone and added an entry of my own, which showed at the top of the list.
- **What I changed:** Nothing in the code. I read every line so that I can explain it at the viva.
- **One thing I learned:** Data goes forward through a screen's constructor (`EntryDetailScreen(entry: entry)`) and comes back through a callback (`onSave`), called before `Navigator.pop` closes the screen.
