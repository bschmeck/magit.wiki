### Why is the Emacsclient used in the first place?

Magit uses the Emacsclient when editing commit messages.  More
precisely Magit calls `git commit` without any other arguments,
effectively telling Git to "create a commit message template, and
then open that in the editor specified by the environment variable
`$GIT_EDITOR`".  The `$GIT_EDITOR` can be any reasonable editor, e.g.
`emacs` but Magit arranges for an Emacsclient executable to be used.
In other words Magit makes sure "Git knows how to call home".

The alternative would be to prepare a commit message and then provide
that message to Git upfront, as in `git commit -m "the message"`.
This has the considerable drawback that Git cannot prepare the commit
message, for the user to edit.  The user then always has to write the
message from scratch.  This is especially annoying when amending to an
existing commit, or when merging.  Never-the-less this is what we used
to do until mid-2013.

### Why is it problematic to use the Emacsclient?

Magit has to determine an Emacsclient executable which is compatible
with the running Emacs instance, and that is problematic for two
reasons.  (1) On some platforms installing Emacs does not cause its
executables to be placed on `$PATH`.  We work around this by also
looking in some other directories likely to contain the executable.
(2) We cannot just use the first executable found, instead we have
to determine the versions of the found executables and then pick the
one whose version matches that of the running Emacs instance as
closely as possible.

In the past we did not do so properly; now that we do, there should
be no more problems.

But one issue remains: the Emacsclient cannot be used over Tramp.
Well theoretically it could, but that would be too complicated to
setup and also insecure.  So for now committing over Tramp works
the same way it used to do before we started using the Emacsclient
locally: messages have to be written from scratch.

Actually on the development branch this issue has already been taken
care of.  There we use a "looping editor", which communicates with
Emacs using standard output instead of a socket.  When the user is
done editing the message the editor is terminated by sending it a
signal.  This works over Tramp without any further setup.  And it can
also be used locally, which is useful if we should ever fail to find
a suitable Emacsclient executable.

### Still doesn't work for me!

Magit tries very hard to locate a suitable emacsclient executable.
When it fails, then the reason most likely is that someone found yet
another way to package Emacs without putting the executable on
`$PATH`, and we have to add another kludge to find it anyway.

You can (but should not) work around this issue by fixing it locally.
Determine the location of the appropriate executable and adjust
`magit-emacsclient-excecutable` accordingly.  This has two
disadvantages: (1) it's only fixed for you, so others will likely run
into the same issue, and (2) once you update Emacs you have to do it
all over again.

To find the appropriate executable, put
[this script](https://gist.github.com/tarsius/3ab613a7b1182611b396)
in an Emacs buffer put the cursor after the last parenthesis and type
`C-x C-e`.  Maybe you can figure out what the appropriate executable
is based on that information - maybe you can't, in which case we will
help you.  In either case, open a new issue and post the script's
output, possibly accompanied with your own conclusions.  Also explain
how you installed Emacs and where you got it from.
