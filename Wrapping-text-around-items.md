### Join items with strings and/or wrap them

Mutli-item paste is configurable so you can choose a string to join
between the items, and you can also wrap a pair of strings around the
start and end.

For example, if I wanted to collect a list of numbers from various different place to paste into a piece of code, usually I'd need to edit them after copy pasting them one by one.

With CutBox I don't have to do that.  Now I can just do this:

1. Set CutBox search mode to regexp
1. Set my join and wraping strings up in CutBox preferences
1. e.g. my target is JavaScript code, I want to use an array of decimal numbers
    1. Set my join string to `, `
    1. Set wrapping on
        1. Set my start string to `[`
        1. Set my end string to `]`
    1. close preferences
1. Copy each item, from wherever they are until I've copied them all
1. Switch to my code editor
1. Open CutBox search and enter `^\d+\.\d+$` (i.e. match all floating point numbers)
1. Select the items with the mouse / keyboard
1. Press enter to paste all the items.
1. (Assuming you copied these numbers: 93.13 44.52 52.21 32.14)
1. You'll have something like...

        [32.14, 52.21, 44.52, 93.13]

![](https://raw.githubusercontent.com/cutbox/CutBox/master/CutBox/CutBox/GraphicAssets/cutbox-multiple.gif)

Note: at the moment the sort order of the items will be in the reverse order you copied the items.  For example, I copy 1, then 2, then 3, When I paste them back... I get `3 2 1`.

You can use wrapping and joining to do a bunch of things.  I'm interested to hear what you use it for. Tweet me at [@ocodo](https://twitter.com/ocodo)
