## 2024-06-06

### CR:

We talked previously about gathering enough sample data to train OCR well
enough to be accurate for any particular game. As I remember it so far, we've
only talked about doing this with live gameplay footage; playing through enough
of the game to get enough data.

`[??]` Did we discuss other ideas I don't remember?

I had another idea and want to discuss feasibility.

Assumptions:

- Text color, background color, and size are constant.
- Absolute character position on display and character positions relative to
  each other don't affect OCR result.

If those assumptions hold true, it seems to follow that rendering a game's
entire character set to a screen, or however many screens it takes to fit the
entire set, yields a complete test case for that game. Implementation would
require writing code to do that and then getting it onto the console, probably
with a flash cart. Then getting the data for a full test case is a matter of
capturing a long enough video sample for all the screens.

This seems like it would potentially be faster/more accurate than i.e. playing
through the entire game to capture all dialog used.

`[??]` Do we know if the assumptions above actually hold true, though?