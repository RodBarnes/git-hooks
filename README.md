# Library of git hook code
Other code repos can symlink to a hook in this library.

## pre-commit
Updates the version in each staged file that contains a line such as `VERSION="20260101120000"`, setting it to the current date and time (`YYYYMMDDHHMMSS`) at commit time and staging the result.  A prefixed name such as `COMMON_DISPLAY_VERSION`, leading spaces, and a single space on either side of the `=` are all accepted.  The value must be 14 digits in double quotes; any other line is left as is.

To use it in another repository, clone this repository, then run this from the top of the other one, replacing `/path/to/git-hooks` with the absolute path of the clone:
```bash
ln -s /path/to/git-hooks/pre-commit .git/hooks/pre-commit
```

Git does not copy hooks when a repository is cloned, so the link is needed in each clone.  `pre-commit` must stay executable: git checks the permissions of the file the symlink points to.
