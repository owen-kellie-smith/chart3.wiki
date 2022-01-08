# Magic words

By "magic words" I mead a [GET parameter](https://en.ryte.com/wiki/GET_Parameter#GET_request) which affects the output (because the code that generates the output recognises the GET parameter).

You can control whether some of the magic words appear via checkboxes.  But some you just have to know (if you felt really energetic you could write a checkbox for them.)

## includeMusic

(on the main page after you click on "GET CHART LIST".) Includes the music (so you get more than just a list).

## includeFiller

(on the main page after you click on "GET CHART LIST".) Pads out the pdf with nearly-blank pages -- annoying for anyone reading the pdf but useful for anyone printing double-sided A3.

## noNotes

(where?) Excludes notes from the the pdf.

## noPad

(where?) Excludes nearly-blank pages from the pdf -- opposite of includeFiller - I don't know which takes precedence.

## playAlong

(on the main page).  Turns the set list into a playalong links list e.g. ../chart3/?action=changeGig&gigID=322&playAlong.
