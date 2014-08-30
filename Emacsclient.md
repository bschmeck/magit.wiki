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

Please make sure you are using the latest Magit version.  Please
double check.  Then restart Emacs and try again.

If that doesn't help, then put the following code in an Emacs buffer
put the cursor after the last parenthesis and type `C-x C-e`.  Then
post the output in the [support thread](https://github.com/magit/magit/issues/1405).

```lisp
(with-current-buffer (get-buffer-create "*debug-emacsclient*")
  (pop-to-buffer (current-buffer))
  (erase-buffer)
  (require 'magit)
  (magit-with-emacsclient) ; start server
  (insert (format "system:\n")
          (format "  system-type:                   %s\n" system-type)
          (format "  system-configuration:          %s\n"
                  system-configuration)
          (format "  system-configuration-options:  %s\n"
                  system-configuration-options)
          (format "magit:        %s  (%s)\n"
          (locate-library "magit.el") (magit-version))
          (format "git:          %s  (%s)\n"
                  magit-git-executable
                  (nth 2 (split-string
                          (car (process-lines magit-git-executable
                                              "version")))))
          (format "emacs:        %s  (%s)\n"
                  (expand-file-name invocation-name invocation-directory)
                  emacs-version)
      "server:\n"
      (format "  server-running-p:  %s\n" (server-running-p))
      (format "  server-process:    %S\n" server-process)
      (format "  server-use-tcp:    %s\n" server-use-tcp)
      (format "  server-name:       %s\n" server-name))
  (insert (format "  server-socket-dir: %s\n" server-socket-dir))
  (when (file-directory-p server-socket-dir)
    (dolist (file (directory-files server-socket-dir nil "^[^.]"))
      (insert (format "    %s\n" file))))
  (insert (format "  server-auth-dir:   %s\n" server-auth-dir))
  (when (file-directory-p server-auth-dir)
    (dolist (file (directory-files server-auth-dir nil "^[^.]"))
      (insert (format "    %s\n" file))))
  (let* ((val magit-emacsclient-executable)
         (def (default-value 'magit-emacsclient-executable))
         (warning-minimum-level :error)
         (warning-minimum-log-level :error)
         (fun (magit-locate-emacsclient)))
    (insert "magit-emacsclient-executable:\n"
            (format "  value:   %s  (%s)\n" val
                    (and val (magit-emacsclient-version val)))
            (format "  default: %s  (%s)\n" def
                    (and def (magit-emacsclient-version def)))
            (format "  funcall: %s  (%s)\n" fun
                    (and fun (magit-emacsclient-version fun)))))
  (insert "path:\n"
          (format "  $PATH:     %S\n" (getenv "PATH"))
          (format "  exec-path: %s\n" exec-path)
          (format "  used path:\n"))
  (let ((path (cons (directory-file-name invocation-directory)
                    (cl-copy-list exec-path)))
        fixup)
    (when (eq system-type 'darwin)
      (setq fixup (expand-file-name "bin" invocation-directory))
      (when (file-directory-p fixup)
        (push fixup path))
      (when (string-match-p "Cellar" invocation-directory)
        (setq fixup (expand-file-name "../../../bin" invocation-directory))
        (when (file-directory-p fixup)
          (push fixup path))))
    (setq path (delete-dups path))
    (dolist (dir path)
      (insert (format "    %s (%s)\n" dir (car (file-attributes dir))))
      (when (file-directory-p dir)
        (dolist (exec (directory-files dir nil "emacsclient"))
          (insert (format "      %s (%s)\n" exec
                          (ignore-errors
                            (magit-emacsclient-version
                             (expand-file-name exec dir))))))))))
```

rev4