# How to contribute

This page holds for every repository of the foundation that has no such page of its own.

## Ways to help

- **Say what went wrong.** Open an issue in the repository of the tool: what you ran, what happened, what should have happened, and the versions of the tool, of Python and of your system. The smallest file or command that shows the problem helps most.
- **Say how a tool did on something real.** Reports from real use help more than new features, also when the tool found nothing or was wrong.
- **Correct a text.** A sentence that has to be read twice is a mistake too.
- **Send a change.** How to do that stands below.

Leave real personal data, keys and passwords out of issues, tests and sample files. A security problem does not belong in an issue: write to hello@lasthuman.today ([what to send](SECURITY.md)).

## Send a change

For anything larger than a small correction open an issue first, so that nobody works in vain. Then make a fork, and on your computer:

```bash
git clone https://github.com/<your name>/lasthuman-canary
cd lasthuman-canary
python -m pip install -e . pytest ruff
```

Make the change on a branch, with a test that fails without it. Before you open the pull request, run:

```bash
python -m pytest
ruff check src tests
```

In the pull request say what changes for the person who uses the tool. GitHub then runs the tests on Linux with six versions of Python, on Windows and on macOS.

## What a change has to keep

- **No other packages.** The tools need Python 3.10 or newer and nothing else, so that anybody can install and check them.
- **Honest results.** A result says what it rests on and what it does not show. When something could not be measured, the tool says so and does not call it good.
- **Documents that are true.** The examples in the documents are run by the tests, and what they print is compared with the text. A number in a text needs its source.
- **Plain words.** Write for somebody who sees the tool for the first time.

## Files that all tools share

The files `_html.py`, `_visual.py` and `_console.py` draw the pages, pictures and terminal output of every LastHuman tool. Each tool carries a copy, together with the tests in `tests/shared`, so that it can be installed alone. A change there belongs in all of them: open an issue before you begin.

## Licence

The tools are published under the Apache License 2.0. A contribution that you send in is published under the same licence.
