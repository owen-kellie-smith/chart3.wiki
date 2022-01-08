# Magic words

By "magic words" I mead a [GET parameter](https://en.ryte.com/wiki/GET_Parameter#GET_request) which affects the output (because the code that generates the output recognises the GET parameter).

You can control whether some of the magic words appear via checkboxes.  But some you just have to know (if you felt really energetic you could write a checkbox for them.)

Source: search for "isset" in [Arrangement.php](https://github.com/owen-kellie-smith/chart3/blob/master/Arrangement.php) and [Gig.php](https://github.com/owen-kellie-smith/chart3/blob/master/Gig.php).

## byPart

(on the edit set list maintenance page after "GET PARTS") Put all the charts in one pdf per musician.

## filesuf

(after you click on a single instrument for a single chart i.e. for an &action=getChart url.) Add the value of filesuf as a prefix [sic] to the output filenames.

## noContents

(on the edit set list maintenance page after "GET PARTS") Excludes the chart list first page from the pdf.

## noNotes

(on the main page after "GET PDF OF WHOLE SET") Excludes notes from the pdf.

## noPad

(on the edit set list maintenance page after "GET PARTS") Excludes nearly-blank pages from the pdf.

## noTitle

(after you click on a single instrument for a single chart i.e. for an &action=getChart url.)  Excludes the contents page.

## orderAlpha

(on the main page after "GET PDF OF WHOLE SET") Output charts in a gig alphabetically i.e. not in playlist order.

## playAlong

(on the main page after "CHANGE GIG").  Turns the set list into a playalong links list e.g. ../chart3/?action=changeGig&gigID=322&playAlong.

## time

(after you click on a single instrument for a single chart i.e. for an &action=getChart url.) Add a hash of the time (i.e. a long apparently random string) to the output file names.

