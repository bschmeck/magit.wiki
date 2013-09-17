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

The optimal workaround is to just never push using https. If you only ever push to Github you should adjust your configuration to use ssh instead, following [these instructions](). If you are forced to use https sometimes, then you can tell Git to use a graphical popup to read the password. Unfortunately that means that all passwords are read like this, so you might want to only evaluate the following before pushing with https. If you have to do so often add this to your init file instead.

```lisp
(setenv "GIT_ASKPASS" "git-gui--askpass")
```


