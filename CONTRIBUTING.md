# Contributing

I appreciate your help with the solutions manuals. This guide covers all of them, and will be updated accordingly as new books are worked on:

- [Axler, *Linear Algebra Done Right*](https://github.com/blanketism/Axler-Solutions)
- [Dummit & Foote, *Abstract Algebra*](https://github.com/blanketism/Dummit-Foote-Solutions)
- [base-tex-files](https://github.com/blanketism/base-tex-files), the class and packages they're built with

While knowing LaTeX, git, and the macros I use can help, it's not required to contribute corrections or alternate proofs. Simply report mistakes or suggest proofs using one of the methods below.

## Mistakes & alternate proofs

Pick whichever is easiest:

- **[Discord](https://discord.gg/qecQk37vfm)**: open a ticket if the error is mathematical, #alternative-proofs for suggesting alternate solutions, and #typos for minor corrections.
- **[Reddit](https://www.reddit.com/user/ansv9a8fdh3/)**: a simple message with the exercise number and what's wrong, and include a corrected argument if you have one.
- **GitHub issue** on the manual's repository: put the exercise number in the title. In the body, say what's wrong with the argument, and include a corrected one if you have it.

**Important**: Always include the exercise number when reporting a mistake or suggesting a proof, in the style of the manual: `1A5` for Axler, `1.2.3` for Dummit & Foote.

## Pull requests

If you are suggesting a correction to an existing solution, edit the solution in its `.tex` file under `exercises/` and open a pull request. Write it however you're comfortable, and I will review and integrate it into the manual's macros and layout.

If you are writing an alternate solution rather than correcting an existing one, use the following conventions:

- **Axler**: `exercises-alternate/`, next to the other entries for that chapter.
- **Dummit & Foote**: `\begin{altsol}[Your Name]{1.2.3}` ... `\end{altsol}`.

Say in the pull request under what name you'd like credited for your contribution.

## Building locally

You need a TeX distribution (TeX Live or MiKTeX) with `latexmk`, and a copy of base-tex-files inside the manual as `mytexmf/`:

```sh
git clone https://github.com/blanketism/Axler-Solutions
cd Axler-Solutions
git clone https://github.com/blanketism/base-tex-files mytexmf
```

Then build the main file. 

On Windows (PowerShell):

```powershell
$env:TEXINPUTS = ".;./mytexmf//;"
latexmk -pdf axler-ladr-exercises.tex
```

On macOS or Linux:

```sh
TEXINPUTS=".:./mytexmf//:" latexmk -pdf axler-ladr-exercises.tex
```

My naming conventions for the main TeX files are `bookauthor-booktitle-exercises.tex`. For example, Axler's Linear Algebra Done Right is `axler-ladr-exercises.tex`, and Dummit & Foote's Abstract Algebra is `dummit-foote-aa-exercises.tex`.

Every push to `main` and every pull request is also built on GitHub.
If a build succeeds, a PDF is build and is linked from each manual's `README.md`. A build fails on undefined references, duplicate labels, or warnings from the manual's own packages.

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

**Important:** for `rewrite:`, I will personally determine if the change is an improvement over the current solution. There are three results following a `rewrite:` proposal:
- **Accepted:** the new solution replaces the old one in the manual, and the contributor gets credit for it.
- **Appendix:** the new solution is added to the appendix instead of replacing the old one, so the contributor still makes a mark in the manual, but the original solution remains unchanged.
- **Rejected:** the new solution is not an improvement, is missing necessary details, or is otherwise inadequate.

### Non-math commit prefixes

| Prefix | Use it for |
| --- | --- |
| `macro:` | defining or changing macros or environments, or switching the source to a different macro |
| `format:` | source layout only: line breaks, indentation, spacing in the `.tex`. The PDF doesn't change |
| `refactor:` | moving, splitting, or renaming files |
| `docs:` | the README, the preface, licenses, contributor credits |
| `ci:` | the GitHub Actions workflows |
| `chore:` | everything else about the repository: the hooks, `.gitignore`, editor settings, helper scripts |

## base-tex-files

Commits for the `base-tex-files` repository use prefixes that name the part you changed, such as `general:` for the shared files, `external:` for borrowed packages, or the book a theme belongs to (`dummit:`). I don't imagine many of you reading this will need to contribute to `base-tex-files` directly, but if you spot any bugs or have improvements, feel free to submit them.

## Writing style

While you don't have to follow these strictly, they reflect the style used in the manuals and help keep the source consistent (and may help reviewers understand your changes).

- In math, put a space between letters you're multiplying: `T v`, `g x g\inv`. The manuals turn runs of letters into commands, so `Tv` could become a macro named `\Tv` someday.
- Function colons are `\colon`: `T \colon V \to W`.
- Sets are `\set{...}`. The separator is `\mid` in Dummit & Foote and `:` in Axler, matching each book.
- In displayed equations, put each `=`, `\leq`, `\cong`, ... on its own line, so changes show up clearly in diffs.

## License

By contributing to a manual, you agree that your solutions are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), like the rest of the manual. Contributions to base-tex-files are under the [LPPL 1.3c](https://github.com/blanketism/base-tex-files/blob/main/LICENSE).
