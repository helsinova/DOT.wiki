# Repository structure and rules

*(This project should be an aspiring CM's wet dream...)*

## Fundamental structure

This section is applicable for official repositories (Github e.t.c.)
The `DOT` repository consists of the following branches:

### master
Only helper-scripts, `wiki` and generic stuff goes here

### OS

I.e. `linux`,`cygwin` e.t.c.

These are `gold-standard` base-machine configurations as root-branches from
which your own configurations are branched. Besides `master` they are easily
recognized by not having a `@` in it's name.

You don't use these branches yourself, instead

* Let scripts create a suitable branch-off (see
  [Structure build-up](## Structure build-up) below).
* `Admin` cherry-picks any good contribution to originating root-branch (or
  all root-branches if generic enough).

**NOTE:** These branches have nothing in common with `master`.

## Structure build-up

### Personal configurations

* These are `branches` *in the same repo*
* Naming convention is `user@host`
* They are created and added as git *sub-modules* in your root-directory

You typically don't upload (`git push`) your personal changes to public
servers. If you want to have them not only in local repository, set up a
personal `git-server`, and use the remap feature to manage this.

### Branches from master

* These are `branches` *in the same repo*
* Naming convention is `user`

Reason this exists at all is to not clobber `master` with sub-modules. It's
i.e. purely a administrative convenience branch.

**Note:**

* Naming convention is in conflict with (OS)[### OS] which is
unfortunate (*TBD*).
* This type may be obsolete in future
