###All languages

- Use Unix line endings (NL).
- Be professional. Avoid profanity.

###C

- Follow [K&R style](http://en.wikipedia.org/wiki/Indent_style#K.26R_style).
- Use four spaces per indentation level.
- Keep the contents of header and source files in the following order:
    1. feature test macro definitions
    2. local includes
    3. system includes
    4. code

    This order keeps feature test macro definitions at the top of every translation unit, which is where they're supposed to be.
- Use `warn()` or `warnx()` to print error messages. It's not very portable, but at this point we're not concerned with portability.
- `goto` is not forbidden, but consider other options first.
- If a function can fail, ***always*** check for failure unless the program is about to terminate uncleanly anyway. "I'll fix it later" is not an excuse. You *will* forget to fix it. Get it right the first time.
- Indent `switch` statements like this:

    ```c
    switch (x) {
    case A:
        thing1();
    case B:
        thing2();
        break;
    default:
        thing3();
    }
    ```

###Python 2

- Follow [PEP8](https://www.python.org/dev/peps/pep-0008).
- Use four spaces per indentation level.
- Use the type of quotes that requires the fewest backslashes.
    - `'a "b" c'`, not `"a \"b\" c"`.
    - `"d 'e' f"`, not `'d \'e\' f'`.
- All else being equal, use single quotes.
- Use `from __future__ import unicode_literals`. Use `str` or `bytearray` objects to store bytestrings and `unicode` objects to store regular strings. If you don't know what this means, find out. It's important.

###Git

- A branch name should look like "drkitty-bugfix", where "drkitty" is your username and "bugfix" is the topic or purpose of your branch.
- Commit messages should be 50 chars or shorter. This is not a hard limit.
- A merge commit message should look like "Merge drkitty-bugfix" or "Merge drkitty-bugfix (#13)" where "drkitty-bugfix" is the branch name and 13 is the pull request number.