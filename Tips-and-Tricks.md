# Tips n' tricks

This page is dedicated to tips n' tricks.

## New magit interface (the next branch)

Unlike what I have heard people suggest elsewhere this is **not** a
fairly complete list of new features.  That list will be much much
longer once I have written it.  This just a list of some new features
that someone though to be worth to mention here.

### New features

* commit
  * <kbd>c F</kbd> instant fixup
  * <kbd>c S</kbd> instant squash
  * Committing splits the window to show both the commit message and the relevant diff
 
* rebase
  * <kbd>r w</kbd> instantly reword old commit
  * <kbd>r s</kbd> instantly edit old commit
  * TRAMP support
  
* branches
  * the branch manager shows how many commits each branch differs by

### Compatibility table

This table shows the main changes to the default key bindings.

What                 | Before                | After
---------------------|-----------------------|----------------------
Branch manager       | <kbd>b v</kbd>        | <kbd>y</kbd>
Remote manager       | <kbd>M v</kbd>        | <kbd>M</kbd>
Complete log         | <kbd>l -al l</kbd>    | <kbd>l -a l</kbd>
Toggle section       | <kbd>Tab</kbd>        | <kbd>C-Tab</kbd>
Cycle section levels | <kbd>(none)</kbd>     | <kbd>Tab</kbd>
Interactive Rebase   | <kbd>E</kbd>          | <kbd>r e</kbd>
Ediff                | <kbd>e</kbd>          | <kbd>M-e</kbd>

### History manipulation workflows

See [History Manipulation](https://github.com/magit/magit/wiki/History-Manipulation).

## Useful code snippets

(TODO improve these a bit and directly include the code here)

### Allow showing status buffer instead while using ido to open a file

https://github.com/magit/magit/issues/1533

### Jump to any open Magit buffer using ido

https://github.com/magit/magit/issues/1532
