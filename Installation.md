* [Which version should I install?](#which-version-should-i-install)
* [Updating to `1.4.0` for Melpa-Stable users](#updating-to-1.4.0-for-melpa-stable-users)
* [Using the development version](#using-the-development-version)
* [Installing from an Elpa archive](#installing-from-an-elpa-archive)
* [Installing from the `master` branch](#installing-from-the-master-branch)
* [Installing from the `next` branch](#installing-from-the-next-branch)

Which version should I install?
===============================

`1.4.0` was [released](https://raw.githubusercontent.com/magit/magit/next/Documentation/RelNotes/1.4.0.txt)
on 1th April 2015.  Its the first major release since `1.2.0`, which
was released in 2012.

`2.1.0` will be released later this spring.  It is fairly stable but
lacks documentation.  If you want to use it now, then you have to
install it directly from the Git repository.

If you are currently using `1.2.*` from **Marmalade** or your
distribution's package manager, then you might (or not) want skip this
version and just wait for `2.1.0`.

If you are currently using a snapshot from **Melpa**, then you are
already using the version which is now known as `1.4.0` (or a snapshot
which is some commits behind).  On Melpa however that release is known
as snapshot `20150401`.  Update as usual.

If you are currently using a snapshot from **Melpa-Stable**, then you
are using a snapshot like `90150321`.  You should update to `1.4.0`,
as described below.


Updating to `1.4.0` for Melpa-Stable users
==========================================

**Temporary note:** The latest version on Melpa-Stable isn't yet
`1.4.0`.  Wait until the technical difficulties are resolved before
proceeding as described below.

For a while we have created snapshot tags such as `90150321`.  We did
this because otherwise Melpa-Stable would have considered `1.2.2` to
be the latest stable version, but really that's an obsolete release
and there just wasn't a current release.

Now that there is a somewhat current release you have to "downgrade"
to `1.4.0`.  To do so, first uninstall `magit-9015****`, quit Emacs,
start a new Emacs instance, and only then re-install Magit.  To be on
the safe side also uninstall `git-commit-mode` and `git-rebase-mode`
at the same time as `magit`.

If you are using Melpa *and* Melpa-Stable and would like to install
Magit from Melpa-Stable, then you have to pin it to that archive, by
adding this to your init file:

```lisp
(add-to-list 'package-pinned-packages '(magit . "melpa-stable"))
```

1. uninstall `magit`, `git-commit-mode`, and `git-rebase-mode`
2. maybe pin `magit` to Melpa-Stable
3. quit Emacs
4. start Emacs
5. install `magit`


Using the development version
=============================

Currently Melpa does **not** track the development branch `next`.
So you have to [install it from the `next` branch](#installing-from-the-next-branch).


Installing from an Elpa archive
===============================

Beginning with version 24.1 Emacs has a package manager known as
`package.el` which can install Emacs Lisp packages from one of several
available Elpa archives.

If you haven't used `package.el` before, then it would probably be a
good idea to read the
[documentation](https://www.gnu.org/software/emacs/manual/html_node/emacs/Packages.html).

Out of the box `package.el` is only configured to use the official GNU
Elpa archive.  Because Magit isn't a GNU project, it isn't available
from that archive.  But it is available from all three popular
third-party Elpa archives, Melpa, Melpa-Stable, and Marmalade.

To be able to install Magit you first have to tell `package.el` about
one of these archives, by adding the following to you init file.

**to use Melpa**

```lisp
(require 'package)
(add-to-list 'package-archives
             '("melpa" . "http://melpa.org/packages/") t)
```

**to use Melpa-stable**

```lisp
(require 'package)
(add-to-list 'package-archives
             '("melpa-stable" . "http://stable.melpa.org/packages/") t)
```

**to use Marmalade**

```lisp
(require 'package)
(add-to-list 'package-archives
             '("marmalade" . "http://marmalade-repo.org/packages/") t)
```

You can use multiple of these package archives at the same time, but
then you should learn about
[package pinning](https://www.gnu.org/software/emacs/manual/html_node/emacs/Package-Installation.html).

Once you have added your preferred archive, you need to fetch the
package list using:

<kbd>M-x package-refresh-contents RET</kbd>

Once you have done that, you can finally install Magit and its
dependencies using:

<kbd>M-x package-install RET magit RET</kbd>

If you are using Melpa-Stable or Marmalade this should install
something like `magit-1.4.0`, if you are using Melpa then a snapshot
such as `magit-20150401` is installed.


Installing from the `master` branch
===================================

No development currently happens on `master`, so you probably don't
want to build the `master` version from the Git repository.  Instead
use `package.el` to install the current stable version, or install the
`next` version from the Git repository.

First install the dependencies, `git-commit-mode` and
`git-rebase-mode`.  You can do so by installing these packages using
`package.el` or by installing them from the [`magit/git-modes`]
repository.

VARIANT: To install `git-commit-mode` and `git-rebase-mode` from their
repository do this:

```sh
$ git clone --branch master git://github.com/magit/git-modes.git
$ cd git-modes
$ make lisp docs
```

To install `magit` from its repository, first clone it.  To make sure
you get the right branch, do it like this:

```sh
$ git clone --branch master git://github.com/magit/magit.git
```

Then you should byte compile the libraries and generate the
documentation, though that is not required:

```sh
$ make lisp docs
```

Unless all dependencies are installed at `../DEPENDENCY` you have to
tell `make` where to find them, e.g.:

```sh
$ EFLAGS="-L /path/to/git-modes" make lisp docs
```

Then add this to you init file:

```lisp
(add-to-list 'load-path "/path/to/git-modes")
(add-to-list 'load-path "/path/to/magit")
(eval-after-load 'info
  '(progn (info-initialize)
          (add-to-list 'Info-directory-list "/path/to/magit/")))
(require 'magit)
```

If you are using an Emacs version before 24.3, then you also have to
install `cl-lib` and tell `make` as well as Emacs where to find it.

To view available make targets use:

```sh
$ make help
```

To update use:

```sh
$ git pull
$ make lisp docs
```

Before creating a pull request always run:

```sh
$ make lisp test
```


Installing from the `next` branch
=================================

The version of Magit on the `next` branch, no longer requires the
external dependencies `git-commit-mode` and `git-rebase-mode` from the
`magit/git-modes` repository.  These libraries have been renamed to
just `git-commit` and `git-rebase` (without the `-mode` suffix) and
are now part of the Magit repository.

So start by uninstalling `git-commit-mode` and `git-rebase-mode`.

Then clone the repository.  To make sure you get the right branch, do
it like this:

```sh
$ git clone --branch next git://github.com/magit/magit.git
```

Then you should byte compile the libraries and generate the
documentation, though that is not required:

```sh
$ make lisp docs
```

Then add this to you init file:

```lisp
(add-to-list 'load-path "/path/to/magit")
(eval-after-load 'info
  '(progn (info-initialize)
          (add-to-list 'Info-directory-list "/path/to/magit/")))
(require 'magit)
```

To view available make targets use:

```sh
$ make help
```

To update use:

```sh
$ git pull
$ make lisp docs
```

Before creating a pull request always run:

```sh
$ make lisp test
```
