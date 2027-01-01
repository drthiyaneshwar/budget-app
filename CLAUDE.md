# Working rules for this repository

This repository is **public**. It holds only the app's code and its general idea and logic.

## Never put personal data here

Nothing that belongs to the person using the app goes into any file, commit message, branch name, tag, test or log in this repository:

- names of their work types, employers, clients or services (use generic wording such as "daily-target type" or "other work"),
- rates, income, goals, targets, step or milestone numbers, balances or any real amounts,
- names of people, banks, accounts, insurance policies or subscriptions,
- tokens, passcodes, or any part of the encrypted budget data.

Personal settings are entered by the user inside the app and stored in their encrypted budget, never written into the code. Defaults in code must be generic (empty, or neutral example values).

## Tests and examples

- Use made-up data only (for example "Work A", "Bank A", round numbers).
- Keep test scripts and screenshots outside the repository.

## Before every commit and push

- Search the changes, including commit messages, for personal words and numbers, and remove any found.
- Do not push until the user explicitly says "push".
- Ask before deleting any repository, branch, tag or file.

## Phone layout (every page, section and window, now and later)

Nothing may ever be wider than a phone screen (320 px and up).

- Build with the guard rules in mind. Grid columns use `minmax(0, 1fr)` or `minmax(min(Npx, 100%), 1fr)`, never fixed pixel columns. Flex and grid children get `min-width: 0`. Long names wrap at spaces (or end with …), and money amounts stay whole on one line (`white-space: nowrap`), with words such as "a month" allowed to move to the next line.
- Rows that are meant to scroll sideways must have `overflow-x: auto` on their container. Anything that must never be changed by the guard gets `data-fit="off"`.
- The phone fit guard (`startFitGuard` in index.html) watches every page and open window on screens up to 760 px. If anything still reaches past the screen edge, it makes those parts wrap (`.fit-fix`), keeps amounts whole (`.fit-keep`), and turns a grid that still does not fit into one column (`.fit-one`). It logs a "Phone fit" warning in the console when it has to do this: treat that warning as a layout bug to fix properly in the CSS.
- Before each release, open every page, heading page and main window at 320, 360, 375, 390, 414 and 430 px wide with long made-up names and large round amounts. Check that the page is no wider than the screen, that no amount is cut, and that the guard made no changes (`window.fitStats.fixed` is 0). The computer layout must not change.
