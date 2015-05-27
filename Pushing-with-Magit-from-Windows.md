<!-- markdown-toc start - Don't edit this section. Run M-x markdown-toc/generate-toc again -->
**Table of Contents**

- [git-gui--askpass](#git-gui--askpass)
- [Passphrase-less OpenSSH key](#passphrase-less-openssh-key)
- [OpenSSH passphrase caching, via ssh-agent](#openssh-passphrase-caching-via-ssh-agent)
- [Using SSH keys with PuTTY](#using-ssh-keys-with-putty)

<!-- markdown-toc end -->

Under Windows, Magit is unable to intercept the password prompt from
git, so operations requiring a password will hang indefinitely. It's
possible to work around this by configuring git so that Magit doesn't
need to send it a password, there are several methods to do this.

The following assumes native Emacs and [Git for Windows][wgit].

[wgit]: https://msysgit.github.io/

# git-gui--askpass

If you access the remote over https, the `GIT_ASKPASS` environment
variable can be used to tell git to use a gui prompt for the password.
Add the following to your init file:

    (setenv "GIT_ASKPASS" "git-gui--askpass")

It will be quite annoying to enter your username and password every
time, so you should also use password caching: run `git config
--global credential.helper wincred` to enable it (requires Git for
Windows 1.8.1 or greater)

Pros:
- No additional installation needed: the "git-gui--askpass" program
comes builtin with git.

Cons:
- If you press cancel at the prompt Magit will still hang.

**Troubleshooting**

Check that your remote is using an https url.

This should work from cmd.exe (assuming you have git.exe in `%PATH%`).
First run `set GIT_ASKPASS=git-gui--askpass` to simulate the Emacs
setup given above.

# Passphrase-less OpenSSH key

If git uses a passphrase-less SSH key, then there is no need to type
in anything. The procedure for installing keys depends the remote, for
Github see https://help.github.com/articles/generating-ssh-keys/.

Pros:
- No additional installation needed: OpenSSH comes installed with Git
for Windows.
- Don't need to type anything after the 1 time setup.

Cons:
- It's not secure to use a passphrase-less key: read access to the
  private key file on your dev machine now gives write access to any
  remotes!

**Troubleshooting**

Check that your remote is using an SSH url.

Check that you can run `git push` from the command line without
entering any password/passphrase.

# OpenSSH passphrase caching, via ssh-agent

If an OpenSSH key is protected by a passphrase, it can be used with
Magit by caching the passphrase with ssh-agent. Github's
["Working with SSH key passphrases"][ssh-agent] explains how to setup
ssh-agent, but a few tweaks are required to allow native Windows
process (e.g. Emacs) to access the running ssh-agent.

Add the following lines to Github's `agent_start` function:

    sed -rn 's/^([^=]+)=([^;]+);.*/set \1=\2/p' "$env" > "$env".cmd
    sed -rn 's/^([^=]+)=([^;]+);.*/(setenv "\1" "\2")/p' "$env" > "$env".el

Now you can run `%HOME%\.ssh\agent.env.cmd` from a regular Windows
cmd.exe or `(load-file "~/.ssh/agent.env.el")` from Emacs to access
ssh-agent loaded keys. Note: you must start ssh-agent first (you may
close the git bash window after, ssh-agent continues to run).

Pros:
- No additional installation needed: OpenSSH comes installed with Git
for Windows.
- Don't need to type anything after entering the passphrase on
startup.
- Secure: your SSH keys cannot be used without entering the
passphrase.

Cons:
- A bit tricky to setup: you have to ensure everything is started in
the right order.

[ssh-agent]: https://help.github.com/articles/working-with-ssh-key-passphrases/#platform-windows

Note: in theory it should be possible to use `SSH_ASKPASS` to get a
GUI prompt similar to `GIT_ASKPASS`, but it requires passing the
`DETACHED_PROCESS` flag to CreateProcess (see
http://stackoverflow.com/questions/10960269/git-ssh-askpass-on-windows),
which Emacs does not do.

**Troubleshooting**

Check that your remote is using an SSH url.

Make sure you have started ssh-agent by running a git bash shell
first. Only *after* that should you execute `(load-file
"~/.ssh/agent.env.el")` in Emacs.

Confirm you have the right keys by doing `git push` from the git bash
shell. You should only have to enter your passphrase once. Try it from
cmd.exe after executing `%HOME%\.ssh\agent.env.cmd`, you shouldn't
have to enter any passphrase at all.

# Using SSH keys with PuTTY

It's possible to use PuTTY to manage SSH keys instead of OpenSSH. This
is similar to using ssh-agent, the main difference is that PuTTY's
pagent (its ssh-agent equivalent) is GUI based, and is accessible from
an icon in the system tray.

1. Download plink.exe, pagent.exe, and puttygen.exe from
http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html.
2. Set the `GIT_SSH` variable to the full path of plink.exe.
3. Generate (or import an existing OpenSSH) private key using puttygen.exe.
4. Install the public key on the remote (as for OpenSSH the exact
procedure here depends on the server).
5. Start pagent.exe and add the key.
6. 1st time connecting to a host only: execute `"plink
   <user>@<hostname>` and answer yes to add the host's key to the list
   of known hosts.

See also: http://gitolite.com/gitolite/putty.html - general
instructions for using PuTTY with git.

Pros:
- Don't need to type anything after entering the passphrase on
startup.
- Secure: your SSH keys cannot be used without entering the
passphrase.

Cons:
- Need to install additional software.

**Troubleshooting**

Check that your remote is using an SSH url.

Check the output from running `plink <user>@<hostname>` from cmd.exe.
