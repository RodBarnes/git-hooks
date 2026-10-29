# Library of git hook code
Other code repos can symlink to a hook in this library.

## pre-commit
Updates the `VERSION` variable in any staged script file that contains a `VERSION="YYYYMMDD"` line to the current date (`YYYYMMDD`) at commit time.  Used by ts-tools, fs-tools, docker-tools and tools.

Install, from the top of the repo using it:
```bash
ln -s ~/src/mine/git-hooks/pre-commit .git/hooks/pre-commit
```

The hook must stay executable in this repo: git checks the permissions of the file the symlink points to.
