#!/usr/bin/env python3
import pathlib
import tomllib
import dataclasses
import glob
import argparse
import sys


@dataclasses.dataclass
class Config:
    args: object  # I don't know the type :<
    config_path: pathlib.Path | None
    exclude: list = dataclasses.field(
        default_factory=lambda: [
            ".git",
            ".gitignore",
            ".hg",
            ".hgignore",
        ]
    )

    def __post_init__(self):
        self.source = self.args.source.resolve()
        self.target = self.args.target.resolve()


CONF_PATH = pathlib.Path(".stowne.toml")
exit_code = 0


def keyprint(ansi, name, *args, **kwargs):
    print("\033[%s;1m%s\033[0m" % (ansi, name), *args, **kwargs, file=sys.stderr)


def err(err_inx, *args, **kwargs):
    global exit_code
    exit_code |= 1 << err_inx
    keyprint(31, "ERROR", *args, **kwargs)


def hint(*args, **kwargs):
    keyprint(33, "HINT", *args, end="\n\n", **kwargs)


def dry(*args, **kwargs):
    keyprint(34, "DRY RUN", *args, **kwargs)


def warn(*args, **kwargs):
    keyprint(35, "WARNING", *args, **kwargs)


def _browse_source_abs(path: pathlib.Path, hidden_files: list[pathlib.Path]):
    dirs, links = [path], []
    for i in path.iterdir():
        # Check if path is symlinked
        if i.is_symlink():
            warn("Path %s is a symlink, ignoring" % i)

        # Check if path is excluded
        elif any([i.samefile(j) for j in hidden_files]):
            continue

        elif i.is_dir():
            newdirs, newlinks = _browse_source_abs(i, hidden_files)
            dirs += newdirs
            links += newlinks

        else:
            links.append(i)

    return dirs, links


def browse_source(config: Config):
    # TODO: use pathlib.Path.full_match instead of pre-globbing all hidden files
    # when python 3.13 is in debian oldstable
    hidden_files = [
        config.source / j
        for i in config.exclude
        for j in glob.glob(i, root_dir=config.source, include_hidden=True)
    ]
    if config.config_path is not None:
        hidden_files.append(config.config_path)
    assert all([i.is_absolute() for i in hidden_files])

    dirs, links = _browse_source_abs(config.source, hidden_files)
    dirs = [i.relative_to(config.source) for i in dirs]
    links = [i.relative_to(config.source) for i in links]

    return dirs, links


def create_dirs(dest: pathlib.Path, dirs: list[pathlib.Path], dry_run: bool):
    count = 0
    for i in dirs:
        path = dest / i
        if path.is_dir():
            continue  # Path already exists
        elif path.exists():
            err(
                3,
                f"{path} is not a directory! Expect more errors. Maybe you need to run `rm '{path}'`?",
            )
            continue

        if dry_run:
            dry(f"Make directory {path}")
        else:
            try:
                path.mkdir()
                count += 1
            except NotADirectoryError:
                err(4, f"Could not create directory at {path}")

    return count


def process_links(
    dest: pathlib.Path,
    source: pathlib.Path,
    links: list[pathlib.Path],
    delete_mode: bool,
    dry_run: bool,
):
    count = 0
    need_p_hint = False
    for i in links:
        path = dest / i
        target = source / i
        # Case 0: File's parent doesn't exist or isn't a directory (only checked if not on delete mode)
        if not path.parent.is_dir() and not delete_mode:
            err(0, f"{path} does not have a valid parent directory, ignoring...")
            need_p_hint = True

        # Case 1: File doesn't exist, but it's parent exists
        elif not path.exists():
            if delete_mode:
                pass
            elif dry_run:
                dry(f"Create link at \033[2m{path}\033[0m")
            else:
                path.symlink_to(target)
                count += 1

        # Case 2: File exists but isn't a symlink or is a symlink to an unexpected path
        elif not path.is_symlink():
            err(1, f"{path} is not a symlink. Ignoring...")

        elif not path.readlink().samefile(target):
            err(2, f"{path} is a symlink to an unexpected location. Ignoring...")

        # Case 3: File is a symlink to an expected path
        else:
            if not delete_mode:
                pass
            elif dry_run:
                dry(f"Remove link \033[2m{path}\033[0m")
            else:
                path.unlink()
                count += 1

    if need_p_hint:
        hint(
            "if you want to create parent directories, run stowne with --create-dirs/-p"
        )

    return count


def read_conf(args):
    path = args.source / CONF_PATH
    if not path.exists():
        warn(f"Config file at {path.resolve()} not found, using defaults")
        return Config(args=args, config_path=None)

    return Config(
        args=args, config_path=path.resolve(), **tomllib.load(open(path, "rb"))
    )


def main():
    parser = argparse.ArgumentParser(
        prog="stn",
        description="Stowne is a minimal, python-based mass auto-symlinking tool, akin to GNU stow.",
    )
    parser.add_argument(
        "-t",
        "--target",
        help="directory to make symlinks in",
        type=pathlib.Path,
        required=True,
    )
    parser.add_argument(
        "-s",
        "--source",
        help="directory to symlink from",
        type=pathlib.Path,
        required=True,
    )
    parser.add_argument(
        "-n",
        "--simulate",
        action="store_true",
        help="don't make any changes to disk",
        dest="dry_run",
    )
    parser.add_argument(
        "-p",
        "--create-dirs",
        action="store_true",
        help="create nonexistent directories in the target path",
    )

    parser.add_argument("-D", "--delete", action="store_true", help="delete symlinks")

    args = parser.parse_args()
    config = read_conf(args)
    assert (args.create_dirs and not args.delete) or not args.create_dirs, (
        "-p/--create-dirs should not be present in command line when using -D/--delete"
    )

    source_dirs, source_links = browse_source(config)
    dir_stats, link_stats = 0, 0

    if args.create_dirs:
        dir_stats += create_dirs(config.target, source_dirs, args.dry_run)

    link_stats += process_links(
        config.target, config.source, source_links, args.delete, args.dry_run
    )

    print(
        "%s %d symlinks and %d directories"
        % ("Removed" if args.delete else "Created", link_stats, dir_stats),
        file=sys.stderr,
    )

    sys.exit(exit_code)


if __name__ == "__main__":
    main()
