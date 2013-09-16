Also see the [FAQ](https://github.com/magit/magit/wiki/FAQ) and the [list](https://github.com/magit/magit/issues?labels=&milestone=&page=1&state=open) of all outstanding issues.

## There should be a new release

Definitely, soon. But the issues in the following milestones have to be addressed first: [a](https://github.com/magit/magit/issues?milestone=5&state=open), [b](https://github.com/magit/magit/issues?milestone=10&state=open). We will enter feature freeze soonish.

### Marmalade package

If you are using the development version of Emacs you have to also use the development version of Magit by either using Melpa or installing Magit from git.  This is due to an incompatible change in `delete-directory` in Emacs-bzr.

* [684 - Eager macro-expansion failure: (wrong-type-argument listp 128)](https://github.com/magit/magit/issues/684)

## New Commit Workflow

The main benefit of the new workflow is that we can avoid duplicating functionality available from git. But unfortunately it only works when Emacsclient knows how to connect to the Emacs server. Also some features of the old commit mode have not *yet* made their way to the new mode.

The old workflow might be partially restored by offering `vc-git-log-edit` as an option. Nothing decided yet.

* [830 - I am VERY SORRY to have caused this breakage and I am taking full responsibility](https://github.com/magit/magit/issues/830)

### Commit mode and emacsclient

Magit recently [switched](https://github.com/magit/magit/issues/675) from magit-log-edit-mode to [git-commit-mode](https://github.com/magit/git-modes) to edit commit messages. This caused a few problems (e.g. see [this thread](https://groups.google.com/d/msg/magit/ByE2qMC12hM/XgM5DWs0LlYJ)), and these issues are being investigated and addressed:

* In progress [801 - magit-commit-internal still has serious quirks](https://github.com/magit/magit/issues/801)
* fixed [805 - Magit cannot access Emacs server on Windows](https://github.com/magit/magit/issues/805)
* fixed [771 - Window management is awkward](https://github.com/magit/magit/issues/771)
* Full lists of related [open](https://github.com/magit/magit/issues?milestone=10&state=open) and [closed](https://github.com/magit/magit/issues?milestone=10&page=1&state=closed) issues.

### Commit popup

The command used to initiate a commit (`c`) is now a popup like other major commands. This was done for consistency with the rest of Magit and because it is no longer possible to turn on `--amend` while editing the message. Some people who have initially complained about this eventually come to prefer the new way; hang in there once you have unlearned the old key bindings you might like the change too.

* [766 - Committing always pops the options buffer](https://github.com/magit/magit/issues/766)

### Commit mechanism blocks *some* other operation

This will be fixed. Doing so involves addressing the oldest open issue, and there is a reason that has been open for so long. It is still possible to display a diff while editing the message but it is not possible to e.g. edit two commit messages in different repositories at the same time.

* [827 - git-commit-mode prevents magit from running any other git operations in any repo](https://github.com/magit/magit/issues/827)
* [24 - magit only supports one Git process at a time](https://github.com/magit/magit/issues/24)

### Toggling `--amend` on and off while editing message is no longer possible

This change will not be reverted. It makes little sense to do that while editing the commit message. One reason for that is that one doesn't get the old message when turning on amending while already in the message buffer.

Also doing so is actually impossible with the new commit workflow. `--amend` now has to be toggled in the commit popup or using a prefix argument to `magit-commit`.

### Commit popup key bindings

Unfortunately some bad key bindings were chosen in the key popup. `-a` was used to mean `--amend` but for consistency with git `-a` should mean `--all`. To avoid tears when someone presses `-a` and means `--amend` and not `--all` we have fixed this in two steps. The new bindings are `-r` for `--amend` and `-a` for `--all`, `-A` is unused.

* fixed [783 - commit popup key bindings](https://github.com/magit/magit/issues/783)

### Initial point is wrong in commit buffer

That isn't Magit's fault. The new commit workflow involves visiting a file so all the relevant hooks are run. You likely have some package installed that remembers point. We have a kludge that works around this for the built-in saveplace package, but we won't add similar kludges for other packages.

* wontfix [31@git-modes](https://github.com/magit/git-modes/issues/31)