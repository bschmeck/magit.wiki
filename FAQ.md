Also see [Known Issues](https://github.com/magit/magit/wiki/Known-issues)

## Common

### How do I get raw error messages from git?

If a command goes wrong, you can hit <kbd>$</kbd> to access the git
process buffer.  There, the entire trace for the latest operation is
available.

This key binding is only available inside Magit buffers.  If you have
invoked a Magit command from elsewhere you can use <kbd>M-x
magit-display-process RET</kbd>

## Windows

### Cannot push via https

For at least some people pushing to a remote repository using https fails because Git never writes the password prompt to stdout and Magit therefore cannot forward it to the user. This problem is not unique to Magit and it is unknown how to fix it.

The optimal workaround is to just never push using https. If you only ever push to Github you should adjust your configuration to use ssh instead, following [these instructions](https://help.github.com/articles/working-with-ssh-key-passphrases#platform-windows). If you are forced to use https sometimes, then you can tell Git to use a graphical popup to read the password. Unfortunately that means that all passwords are read like this, so you might want to only evaluate the following before pushing with https. If you have to do so often add this to your init file instead.

```lisp
(setenv "GIT_ASKPASS" "git-gui--askpass")
```

You might also want to try [Password caching](https://help.github.com/articles/set-up-git#password-caching) and [Using SSH over the HTTPS port](https://help.github.com/articles/using-ssh-over-the-https-port). Please let as know if one of these options works for you, so that we can update this point.


