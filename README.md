# Break It

Bug hunting for competitive programming. You see a C++ solution that may hide a bug, and you find the input that breaks it, or say it is correct.

**To run it:** double-click `Break-It.html`. Nothing to install.

- 24 puzzles. 4 of them are correct.
- Ctrl+Enter runs your test.
- New puzzles come first, then the ones you got wrong.
- Your record is saved in the browser you play in.

## How it is built
Everything is in the one HTML file.

- `ROUNDS` holds the puzzles. `cpp` is the code you see, `run` is the same logic in JavaScript, and `ref` is the right answer.
- `parse()` checks your input against the limits.
- `randomRate()` measures how often a random tester would find the bug.

To add a puzzle, copy an entry in `ROUNDS` and change it. Make sure `run` does exactly what `cpp` does. The 24 here were compiled and compared on 4,000 random inputs each.
