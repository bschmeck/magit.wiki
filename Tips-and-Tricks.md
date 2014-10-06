# Tips n' tricks

This page is dedicated to tips n' tricks.

## New magit interface (the next branch)

### New features

* commit
  * fixup
  * squash
  * reword
  * extend
* rebase
  * reword
  * edit
  * TRAMP support

### Compatibility table

Here is a table showing the new way of doing things.

What                 | Before                | After
---------------------|-----------------------|----------------------
Branch manager       | <kbd>b v</kbd>        | <kbd>y</kbd>
Remove manager       | <kbd>b v</kbd>        | <kbd>M</kbd>
Complete log         | <kbd>l -al l</kbd>    | <kbd>l -A l</kbd>
Toggle section       | <kbd>Tab</kbd>        | <kbd>C-Tab</kbd>
Cycle section        | <kbd>(none)</kbd>     | <kbd>Tab</kbd>
Toggle section level | <kbd>M-1 to M-4</kbd> | <kbd>1-4</kbd>
Interactive Rebase   | <kbd>E</kbd>          | <kbd>r e</kbd>