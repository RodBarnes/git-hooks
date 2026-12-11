# Library of git hook code
Other code repos can symlink to a hook in this library.

## pre-commit
A Git pre-commit hook automatically updates the `VERSION` variable, or a prefixed one such as `COMMON_DISPLAY_VERSION` (leading spaces allowed), in any staged script file to the current date and time (`YYYYMMDDHHMMSS`) at commit time.  The hook is kept in the `git-hooks` repository and shared with other repos.

After a fresh clone, link it manually (requires `git-hooks` cloned to `~/src/mine/git-hooks`):
```bash
ln -s ~/src/mine/git-hooks/pre-commit .git/hooks/pre-commit
```

The hook must stay executable in this repo: git checks the permissions of the file the symlink points to.
