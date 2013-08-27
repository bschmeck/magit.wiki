## Rebase mode

## Commit mode and emacsclient
Magit recently switched to [git-commit-mode](https://github.com/magit/git-modes) to edit commits. This caused a few problems with emacsclient and these issues are being investigated:
* [805 - Magit cannot access Emacs server on Windows](https://github.com/magit/magit/issues/805)

## Marmalade package
If you are using the development version of Emacs you have to also use the development version of Magit by either using Melpa or installing Magit from git.  This is due to an incompatible change in `delete-directory` in Emacs-bzr.

* https://github.com/magit/magit/issues/684
* https://github.com/magit/magit/commit/ff24d86ef9ee5cb76e08b9ba115f6c92e8c5ec2e