###All languages

- Use Unix line endings (NL).

###C

- Follow [K&R style](http://en.wikipedia.org/wiki/Indent_style#K.26R_style).
- Use four spaces per indentation level.
- Use `warn()` or `warnx()` to print error messages. It's nonportable, but we don't care about portability, just readability.
- If a function can fail, ***always*** check for failure unless the program is about to terminate uncleanly anyway. "I'll fix it later" is not an excuse. You *will* forget to fix it. Get it right the first time.

###Python

- Follow [PEP8](https://www.python.org/dev/peps/pep-0008).
- Use four spaces per indentation level.
- Use the type of quotes that requires the least backslashes.
    - `'"Fine," she said.'`, not `"\"Fine,\", she said."`.
    - `"'Hello' is a strange word."`, not `'\'Hello\' is a strange word.'`.
- All else being equal, use single quotes.
- Use `from __future__ import unicode_literals`. Use `str` or `bytearray` objects to store bytestrings and `unicode` objects to store regular strings. If you don't know what this means, find out. It's important.

###Git commit messages

- Try to keep them 50 chars or shorter.
- Merge commit messages should look like "Merge drkitty-bugfix" or "Merge drkitty-bugfix (#13)" where "drkitty-bugfix" is the branch name and 13 is the pull request number.