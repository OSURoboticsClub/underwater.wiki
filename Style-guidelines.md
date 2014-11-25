###All languages

- Use Unix line endings (NL).

###Python

- Follow [PEP8](https://www.python.org/dev/peps/pep-0008).
- Use four spaces per indentation level.
- Use the type of quotes that requires the smallest number of backslashes.
    - `'"Fine," she said.'`, not `"\"Fine,\", she said."`
    - `"'Hello' is a strange word."`, not `'\'Hello\' is a strange word.'`.
- All else being equal, use single quotes.
- Use `from __future__ import unicode_literals`. Use `str` or `bytearray` objects to store bytestrings and `unicode` objects to store regular strings. If you don't know what this means, find out. It's important.