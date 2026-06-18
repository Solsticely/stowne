# STOWNE

**You will notice a lack of regular commits. This project is extremely minimal by
design.** Learn to read code and change it up! Hell,
[make an issue](https://github.com/Solsticely/stowne/issues/new) or [a pull
request](https://github.com/Solsticely/stowne/edit/trunk/stowne.py). I'd also be
glad to try implementing small features if I find them appropriate!

Other than bugfixes, since this project is intended to stay very minimal there won't
be many big changes to the codebase. I'm not egotistical enough to be able to
call this project 'feature complete and perfect' like some people do (*cough cough
wheeze* suckless.org *wheeeeeze*), because it's obviously not; but at the same time,
other than features for my usecases and basic improvements not much will be added.

## Usage

```terminal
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
