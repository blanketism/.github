# Contributing

I appreciate your help with the solutions manuals. This guide covers all of them, and will be updated accordingly as new books are worked on:

- [Axler, *Linear Algebra Done Right*](https://github.com/blanketism/Axler-Solutions)
- [Dummit & Foote, *Abstract Algebra*](https://github.com/blanketism/Dummit-Foote-Solutions)
- [Folland, *Real Analysis: Modern Techniques and Their Applications*](https://github.com/blanketism/Folland-Solutions)

While knowing `LaTeX`, `git`, and the macros I use can help, it's not required to contribute corrections or alternate proofs. Simply report mistakes or suggest proofs using one of the methods below.

## How to contribute

This section details how to report mistakes and suggest alternate proofs for the solutions manuals. While I try to be flexible to all kinds of contributions, following these guidelines will help me review, understand, and integrate your suggestions more efficiently.

**IMPORTANT**: Always include the exercise number when reporting a mistake or suggesting a proof, in the style of the manual: `1A5` for Axler, `1.2.3` for Dummit & Foote.

**IMPORTANT**: for alternate solutions, I will personally determine if the change is an improvement over the current solution. There are three results following such a proposal:
- **Accepted:** the new solution replaces the old one in the manual, and the contributor gets credit for it.
- **Appendix:** the new solution is added to the appendix instead of replacing the old one, so the contributor still makes a mark in the manual, but the original solution remains unchanged.
- **Rejected:** the new solution is not an improvement, is missing necessary details, or is otherwise inadequate.

### Non-GitHub methods

**[Discord](https://discord.gg/qecQk37vfm)**: the more organized method. The server offers three distinct ways to report issues, depending on the type of issue:
- Ticket system: reserved for purely mathematical errors in the solutions that actively hurt the correctness of the manual.
- `#alternative-proofs`: for suggesting alternate solutions to exercises.
- `#typos`: for reporting minor errors, such as spelling or formatting issues.

 **[Reddit](https://www.reddit.com/user/ansv9a8fdh3/)**: a simple message with the exercise number and what you find wrong. If you do not provide an alternate solution, I will treat this as a report of a mistake or a typo.

### Pull requests

If you are more hands-on and want to do the correction yourself, fork the repository, edit the solution in its `.tex` file under `exercises/` and open a pull request. Write it however you're comfortable, and I will review and integrate it into the manual's macros and layout.

If you are writing an alternate solution rather than correcting an existing one, edit the appropriate file as follows:

- **Axler**: `exercises-alternate/`, next to the other entries for that chapter.
- **Dummit & Foote**: `\begin{altsol}[Your Name]{1.2.3}` ... `\end{altsol}`.

Say in the pull request under what name you'd like credited for your contribution.

## Building locally

You need a TeX distribution (TeX Live or MiKTeX) with `latexmk`, and a copy of base-tex-files inside the manual as `mytexmf/`.
As an example, the Axler manual can be set up with base-tex-files as follows:

```sh
git clone https://github.com/blanketism/Axler-Solutions
cd Axler-Solutions
git clone https://github.com/blanketism/base-tex-files mytexmf
```

Then build the main file. 

On Windows (PowerShell):

```powershell
$env:TEXINPUTS = ".;./mytexmf//;"
latexmk -pdf axler-ladr-solutions.tex
```

On macOS or Linux:

```sh
TEXINPUTS=".:./mytexmf//:" latexmk -pdf axler-ladr-solutions.tex
```

## Commits for the manual

Each manual has a `prepare-commit-msg` hook that drafts your commit message from the exercises you changed. Turn it on once per clone (it needs Python 3):

```sh
git config core.hooksPath .githooks
```

Messages start with a prefix that says what kind of change it is. I maintain atomic commits, so each commit should focus on a single type of change.

### Math specific commit prefixes

| Prefix | Use it for |
| --- | --- |
| `add:` | a new solution |
| `stub:` | a placeholder for a solution not written yet |
| `fix:` | correcting a mistake in a solution, keeping its argument |
| `rewrite:` | replacing a solution with a different argument |
| `typo:` | spelling, punctuation, or a wrong symbol, with no change to the math |
| `appendix:` | adding or editing alternate solutions in the appendix |

These commits are organized in a sort-of hierarchy: `fix:` > `rewrite:` > `typo:`. `fix:` is reserved for true mathematical errors; `rewrite:` is for when the present argument is correct, but substantial improvement to clarity is needed; `typo:` is for minor corrections that do not affect the math.

The hook automatically drafts the commit message with `fix:` for the exercises you changed and cannot differentiate between `fix:`, `rewrite:`, or `typo:`, so you should manually adjust the prefix if your change falls into one of the other categories.

### Non-math commit prefixes

| Prefix | Use it for |
| --- | --- |
| `macro:` | defining or changing macros or environments, or switching the source to a different macro |
| `format:` | source layout only: line breaks, indentation, spacing in the `.tex`. The PDF doesn't change |
| `refactor:` | moving, splitting, or renaming files |
| `docs:` | the README, the preface, licenses, contributor credits |
| `ci:` | the GitHub Actions workflows |
| `chore:` | everything else about the repository: the hooks, `.gitignore`, editor settings, helper scripts |

## License

By contributing to a manual, you agree that your solutions are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), like the rest of the manual.
