# STOWNE

A minimal, shebang-&-python based mass auto-symlinking tool, akin to GNU stow.

**You will notice a lack of regular commits. This project is extremely minimal by
design.** Learn to read code and change it up! Hell,
[make an issue](https://github.com/Solsticely/stowne/issues/new) or [a pull
request](https://github.com/Solsticely/stowne/edit/trunk/stn). I'd also be
glad to try implementing small features if I find them appropriate!

Other than bugfixes, since this project is intended to stay very minimal there won't
be many big changes to the codebase. I'm not egotistical enough to be able to
call this project 'feature complete and perfect' like some people do (*cough cough
wheeze* suckless.org *wheeeeeze*), because it's obviously not; but at the same time,
other than features for my usecases and basic improvements not much will be added.

Some possible future additions include:

1. Use of simple async code.

2. Generic source directory browsing code, so we can reuse code to search a *target
   directory* to track new files. Keep this minimal though, or maybe even as a
   separate code module. To keep it simple we might need TODO 8.

   See also TODO 8

3. Use of easy glob-based file tracking, by specifying globs in the configuration
   file and running something like `stn --track -s ~/Projets/x/dotfiles` to get a
   list of files to track.

   Depends on TODO 2

4. Renaming 'source' and 'target' directories to 'blueprint' and 'deployment' paths.
   Or whatever confusing terminology Stow uses.

5. Provide a method of packaging the project so it can be used as a python file and
   we can import stowne as a library.

   Co-depends on TODO 6

6. Rename [stn](stn) to [stowne.py](stowne.py), and change the 'make a PR' link in
   the readme to point to the new file.

   Co-depends on TODO 5

7. Write tests (HINT: Convert the tests in this readme to pytest. You can check
   errors using global exit_code)

8. Separate the `Config` class from the CLI functionality.

   See also TODO 2

## Usage

```text
usage: stn [-h] -t TARGET -s SOURCE [-n] [-p] [-D]

Stowne is a minimal, python-based mass auto-symlinking tool, akin to GNU stow.

options:
  -h, --help            show this help message and exit
  -t TARGET, --target TARGET
                        directory to make symlinks in
  -s SOURCE, --source SOURCE
                        directory to symlink from
  -n, --simulate        don't make any changes to disk
  -p, --create-dirs     create nonexistent directories in the target path
  -D, --delete          delete symlinks
```

## Testing scripts

Use these scripts to test basic functionality during development.

```terminal
$ rm -rf /tmp/stn{src,dst} ; mkdir /tmp/stnsrc ; echo 'exclude=[]' >/tmp/stnsrc/.stowne.toml ; cp -r ./* ./.* /tmp/stnsrc ; touch /tmp/stnsrc/a ; ln -s /tmp/stnsrc/{a,b}
$ ./stn -h
# Should output help
$ ./stn -t /tmp/stndst -s /tmp/stnsrc -n
# Should complain about directories not existing
# Should complain about not following symlinks
$ touch /tmp/stndst
$ ./stn -t /tmp/stndst -s /tmp/stnsrc -np
# Should complain about parent directories not being directories
# Should complain about not following symlinks
$ rm /tmp/stndst
$ ./stn -t /tmp/stndst -s /tmp/stnsrc -p
# Should work. Should copy over git files
# Should complain about not following symlinks
$ ./stn -t /tmp/stndst -s /tmp/stnsrc -p
# Shouldn't change ANY files
# Should complain about not following symlinks
$ find /tmp/stndst -type l | grep objects
# Should include git folders
$ ./stn -t /tmp/stndst -s /tmp/stnsrc -Dn
# Should work. Should dry-run remove directories
# Should complain about not following symlinks
$ ./stn -t /tmp/stndst -s /tmp/stnsrc -D
# Should work. Should remove directories
$ echo 'exclude=[".git", "stn"]' >/tmp/stnsrc/.stowne.toml
$ ./stn -t /tmp/stndst -s /tmp/stnsrc
# Should work. Should not add .git directory, should only add 3 files
# Should complain about not following symlinks
$ ls /tmp/stndst -AR
# Should not include .git/objects/??/*, b, stn
$ find /tmp/stndst -type l
# Should include LICENSE, README.md, a
$ rm -rf /tmp/stn{src,dst}
```
