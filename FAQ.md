* [I am having problems committing](#i-am-having-problems-committing)
* [Why is there no recent release?](#why-is-there-no-recent-release)
* [Is Magit in feature freeze?](#is-magit-in-feature-freeze)
* [Which version should I install?](#which-version-should-i-install)
* [How can I install the next version?](#how-can-i-install-the-next-version)
* [How can I show Git's output?](#how-can-i-show-gits-output)
* [What can I do about poor performance?](#what-can-i-do-about-poor-performance)
* [Can Magit be used as ediff-version-control-package?](#can-magit-be-used-as-ediff-version-control-package)
* [Diffs are not colorized and contain control characters!](#diffs-are-not-colorized-and-contain-control-characters)
* [Expanding a file to show the diff causes it to disappear!](#expanding-a-file-to-show-the-diff-causes-it-to-disappear)
* [magit-insert-diff-title: Wrong type argument: char-or-string-p, nil](#magit-insert-diff-title-wrong-type-argument-char-or-string-p-nil)
* [There is no Git repository in /ssh:host:/path/to/repository](#there-is-no-git-repository-in-sshhostpathtorepository)
* [(Windows) Cannot push via https](#windows-cannot-push-via-https)
* [(Windows) Cannot push with ssh passphrase](#windows-cannot-push-with-ssh-passphrase)

### I am having problems committing

That likely means that Magit is having problems finding an appropriate
emacsclient executable.  See [this](https://github.com/magit/magit/wiki/Emacsclient).

### Why is there no recent release?

The reason I am not making a release right now, even though the last
release is 18 months old, is that currently no releasable version
exists.  No release should be made from the `master` branch, because
it contains many deficits already fixed on `next`.  No release should
be made from the `next` branch because it contains unfinished features.

Also see issue [#1220](https://github.com/magit/magit/issues/1220).

Once I have released `2.1.0`, I will start making much more frequent
releases.  By the way, there will be no `2.0.0` release; we are
switching to a versioning scheme inspired by that of Emacs.

### Is Magit in feature freeze?

It's about time that `next` is merged and that a release is created.
For that reason I am not going to implement any new features being
proposed now, until after I have created a release.  Magit isn't in a
complete feature freeze yet, there are certain new features that I do
want to be part of the next release.

**No *completely* new features are going to be implemented until after
the next release.  However some "new" features are going to make it
into the release with replace existing but broken and/or misguided
features.**

This shouldn't keep you from making feature requests, but first
*please* check whether that feature already exists on `next` and don't
expect it to be implemented until after the release.  For instructions
on how to install the `next` version of Magit see
[this](https://github.com/magit/magit/tree/next#installation) and
[that](https://github.com/magit/magit/issues/1220).

### Which version should I install?

Different versions of Magit are available from different Elpa archive.
**Currently** the following versions are available from these
repositories:

* [Melpa](http://melpa.milkbox.net) features a snapshot of the
  `master` branch.  No new development currently happens on this
  branch, so this is not bleeding edge, at all.
* [Melpa-Stable](http://hiddencameras.milkbox.net) also features a
  snapshot of the `master` branch.  The "version' is the same as that
  in regular Melpa, but the name is different, e.g. `90140615` instead
  of `20140609.810`.  This scheme was chosen so that users would not
  have to fiddle with "pinning packages to a specific archive".
* [Marmalade](http://marmalade-repo.org) features the last actual
  release, `1.2.1`. This release is identical to `1.2.0`, released in
  2012, with the exception of a single commit.  So it's pretty old.

Once `2.1.0` is released, `Melpa-Stable` and `Marmalade` will always
feature the latest (bugfix or feature) release, while `Melpa` will
once more feature a bleeding edge development snapshot, not
recommended for casual users.

So then, which version should I use?

* If you are currently still using `1.2.*` then you might as well keep
  using that until `2.1.0` is releases. This includes a massive speedup
  when showing diffs.
* If you are getting Magit from the `Melpa` archive you might want to
  consider switching to `Melpa-Stable`.  But since many other packages
  are not yet available from there, you might want to delay that until
  `2.1.0` is released.  But once that does happen, you should switch,
  because the version from `Melpa` will then once more be a bleeding
  edge snapshot.
* If you think Magit would be so much better if only [some feature]
  were implemented, you should use the `next` branch.  The chances are
  there that I agree and have already implemented it - on `next`.  To
  do so you have to clone the `magit/git-modes` and `magit/magit`
  repositories, checkout the `next` branches and run `make`.  You might
  want to see issue [#1220](https://github.com/magit/magit/issues/1220)
  first.

### How can I install the next version?

See [this](https://github.com/magit/magit/tree/next#installation) and
[that](https://github.com/magit/magit/issues/1220).

### How can I show Git's output?

To show the output of recently run Git commands press <kbd>$</kbd>
(or, if that isn't available, <kbd>M-x magit-process-buffer</kbd>).
This will show a buffer containing a section per Git invocation; as
always press <kbd>TAB</kbd> to expand or collapse them.

### What can I do about poor performance?

There are a few things you can do to improve Magit's performance:

* Make sure all libraries are byte-compiled.  Thinking "package.el
  takes care of this" isn't the same as "making sure".
* Tell Git to ignore files not only by extension but, (also) by
  location.  E.g. if all generated files go into a dedicated
  directory, then ignoring that complete directory.  Git then doesn't
  have to individually check every single file in that directory.
* Disable optional diff refinements (see below).

The following performance improvements are automatically used:

* Call Git as `git -c core.preloadindex=true COMMAND ...`.  This
  really ought to be the default but still isn't.
* On Windows make sure `git.exe` is used, because `git.cmd` performs
  so poorly.  Also use the full path to the executable.

One (known) Git performance issue exists, which we cannot easily work
around:

* When showing logs, Magit limits the number of commits initially
  shown.  When using `--graph` this unfortunately does not have the
  desired effect for large histories.  Junio [on git@list](http://www.spinics.net/lists/git/msg232230.html):
  "--graph wants to compute the whole history and the max-count only
  affects the output phase after --graph does its computation".

There are two ways to fix that: (a) fix it in Git (b) draw (prettier)
graphs without the help of Git.  At least (b) has to wait until after
the next Magit release.

A few outstanding issues exist where Magit actually is to be blamed,
at least partially.  I intend to deal with at least some of these
issues before `2.1.0` is released.

* Some performance improvements exist in the `next` branch, which
  haven't made it into `master` (and therefor the Elpa packages) yet.
* Whenever "something changes" Magit "refreshes" the Magit-Status
  buffer and the current Magit buffer by recreating them from scratch.
  This is a old design decision which we couldn't depart from easily.
  And it has its benefits, most importantly it's *much* simpler and
  less errorprone to do it this way, than to only refreshing "what
  actually has changed" (that would basically be a huge collection of
  special cases).  So for now at least, we don't avoid recreating
  buffer contents and instead focus on making doing so faster.
* Magit-Blame mode insists on blaming complete files, synchronously.
  This can be improved by only blaming the visible portion and/or
  blaming asynchronously.  This will likley be addressed in `2.1.0`.
* Diffs are also parsed synchronously.  Except for rather large diffs
  the *basic* parsing should actually not cause annoying delays.  This
  could be further improved by parsing asynchronously, but that has to
  wait until after `2.1.0`.
* The sometimes considerable delays when showing diffs, are, for the
  most part, caused by additional and *optional* refinements.

Setting the following variable to nil disables optional and
potentially costly diff refinements.  If these features do more harm
than good by causing annoying delays, then you should disable them.

* `magit-highlight-whitespace`
* `magit-highlight-trailing-whitespace`
* `magit-highlight-indentation`
* `magit-diff-refine-hunk`

On the next branch a backup (a stash) is created whenever you "apply"
a change through Magit (stage, unstage, apply, revert, discard). In a
small repository that's cheap enough, but in big repositories it's
rather expensive. This can be disabled by turning of the global
`magit-backup-mode`.

### Can Magit be used as ediff-version-control-package?

(Most of this applies to the version on the `next` branch only, which
you probably are not using yet.)

No, it cannot.  For that to work the functions `ediff-magit-internal`
and `ediff-magit-merge-internal` would have to be implemented, and
they are not.  These two functions are only used by the three commands
`ediff-revision`, `ediff-merge-revisions-with-ancestor`, and
`ediff-merge-revisions`.

These commands only delegate the task of populating buffers with
certain revisions to the "internal" functions, the equally important
task of determining which revisions are to be compared/merged is not
delegated.  Instead this is done without any support whatsoever, from
the version control package/system - meaning that the user has to
enter the revisions explicitly.  Instead of implementing
`ediff-magit-internal` we provide `magit-ediff-compare`, which handles
both tasks like it is 2005.

The other commands `ediff-merge-revisions` and
`ediff-merge-revisions-with-ancestor` are normally not what you want,
when using a modern version control system like Git.  Instead of
letting the user resolve only those conflicts which Git could not
resolve on its own, they throw away all work done by Git and then
expect the user to manually merge all conflicts, including those that
had already been resolved.  That made sense back in the days when
version control systems couldn't merge (or so I have been told), but
not anymore.  Once in a blue moon you might actually want to see all
conflicts, in which case you *can* use these commands, which then use
`ediff-vc-merge-internal`.  So we don't actually have to implement
`ediff-magit-merge-internal`.  Instead we provide the more useful
command `magit-ediff-resolve` which only shows yet-to-be resolved
conflicts. (And yes it would probably be possible to get the best of
both worlds, but that would be a lot of work and I am not interested
in doing that now).

### Diffs are not colorized and contain control characters!

That likely means that you have set one of the Git variables
`color.ui` or `color.diff` to `always`.  You should instead set it to
`true` or `auto` (which are synonyms and the default) which causes Git
to use colors only then writing to a terminal.

### Expanding a file to show the diff causes it to disappear!

When expanding a file section to show the diff for that file causes
the section to disappear instead that usually means that one of the
Git variables `diff.noprefix`, `diff.mnemonicprefix`, or `diff.external`
has been set.

### magit-insert-diff-title: Wrong type argument: char-or-string-p, nil

Please unset the git variables `diff.noprefix` and
`diff.mnemonicprefix`.  If you only want to do that inside Magit use
then append e.g. `("-c" "diff.noprefix=")` to
`magit-git-standard-options`.  On the `next` branch we deal with the
first two variables being set

### There is no Git repository in /ssh:host:/path/to/repository

Magit requires at least version `1.7.2.5`.  When connecting to a
remote machine using Tramp it requires that same version on that
remote.

There are others reasons why Magit/Git might think that there is
no repository where there actually is one, but when this is being
reported then it's usually the above.

### (Windows) Cannot push via https

For at least some people pushing to a remote repository using https
fails because Git never writes the password prompt to stdout and Magit
therefore cannot forward it to the user.  This problem is not unique
to Magit and it is unknown how to fix it.

One workaround is to just never push using https. If you only ever
push to Github you should adjust your configuration to use ssh
instead, following [these instructions][sshp].
If you are forced to use https sometimes, then you can tell Git to use
a graphical popup to read the password. Unfortunately that means that
all passwords are read like this, so you might want to only evaluate
the following before pushing with https. If you have to do so often
add this to your init file instead.

```lisp
(setenv "GIT_ASKPASS" "git-gui--askpass")
```

You might also want to try [Password caching](https://help.github.com/articles/set-up-git#password-caching)
and [Using SSH over the HTTPS port](https://help.github.com/articles/using-ssh-over-the-https-port).
Please let as know if one of these options works for you, so that we
can update this point.

### (Windows) Cannot push with ssh passphrase

Github's "[Working with SSH key passphrases][sshp]" doesn't cover using `ssh-agent` from native Windows processes (eg Emacs). Add the following lines to Github's `agent_start` function:
```sh
sed -rn 's/^([^=]+)=([^;]+);.*/set \1=\2/p' "$env" > "$env".cmd
sed -rn 's/^([^=]+)=([^;]+);.*/(setenv "\1" "\2")/p' "$env" > "$env".el
```

Now you can run `%HOME%\.ssh\agent.env.cmd` from a regular Windows cmd.exe or `(load-file "~/.ssh/agent.env.el")` from Emacs to access ssh-agent loaded keys. Note: **you must start ssh-agent first** (you may close the git bash window after, ssh-agent continues to run).

[sshp]: https://help.github.com/articles/working-with-ssh-key-passphrases#platform-windows