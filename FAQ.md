Also see [Known Issues](https://github.com/magit/magit/wiki/Known-issues) ![Straight from the 90s a gif that seems to be useful after all. Every week 70 people visit FAQ, while only 20 visit Known Issues.](look.gif)

## Common

### Is it the 90s again?

No, but less than a third of the users who visit this page also visit [Known Issues](https://github.com/magit/magit/wiki/Known-issues), which actually is more useful at this point. And that calls for drastic actions :-)

### How do I get raw error messages from git?

If a command goes wrong, you can hit <kbd>$</kbd> to access the git
process buffer.  There, the entire trace for the latest operation is
available.

This key binding is only available inside Magit buffers.  If you have
invoked a Magit command from elsewhere you can use <kbd>M-x
magit-display-process RET</kbd>

### Jumping into a file might ends up in an invisible region.

This happens when e.g. when typing <kbd>RET</kbd> on a hunk to visit the respective file at the respective position. The solution is to use `global-reveal-mode`. It makes sure that text around point is always visible.

### What can I do about poor performance?

Magit has a few issues that can make it slow in big or unusual repositories. We are slowly (no pun intended) working on such issues, but there are also a few things that you can do without any code having to change:

* Setup proper `.gitignore` rules. See [this](https://github.com/magit/magit/issues/670#issuecomment-25455677) (and the other comments in that issue).
* On windows using `git.exe` instead of `git.cmd` and generally optimizing PATH, has been [reported](http://stackoverflow.com/questions/16884377/magit-is-very-slow-when-committing-on-windows) to result in a big speed up. 
* (I just started with this list, but I am sure there is more.)

## Windows

### Cannot push via https

For at least some people pushing to a remote repository using https fails because Git never writes the password prompt to stdout and Magit therefore cannot forward it to the user. This problem is not unique to Magit and it is unknown how to fix it.

The optimal workaround is to just never push using https. If you only ever push to Github you should adjust your configuration to use ssh instead, following [these instructions](https://help.github.com/articles/working-with-ssh-key-passphrases#platform-windows). If you are forced to use https sometimes, then you can tell Git to use a graphical popup to read the password. Unfortunately that means that all passwords are read like this, so you might want to only evaluate the following before pushing with https. If you have to do so often add this to your init file instead.

```lisp
(setenv "GIT_ASKPASS" "git-gui--askpass")
```

You might also want to try [Password caching](https://help.github.com/articles/set-up-git#password-caching) and [Using SSH over the HTTPS port](https://help.github.com/articles/using-ssh-over-the-https-port). Please let as know if one of these options works for you, so that we can update this point.


