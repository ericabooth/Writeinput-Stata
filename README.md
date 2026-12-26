# writeinput for Stata

**Writes the data in memory as an `input` command that another person can run.**

[![Stata Version](https://img.shields.io/badge/Stata-16+-blue.svg)](https://www.stata.com)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

---

## Overview

`writeinput` converts your current Stata data (or a filtered subset) into a self-contained, reproducible `input` command block. An `input` block is the usual way to share Minimum Working Examples (MWEs) on forums like [Statalist](https://www.statalist.org), Stack Overflow, or in technical support requests.

`writeinput` v3.0.7 writes strings so that quotes, `$`, and backticks are kept, and it writes numbers so that they read back exactly. It writes values and variable names; value labels, display formats, and notes are not written.

---

## Key Features

- **High Precision:** Integers, floats, and doubles read back exactly. `precision(hex)` writes every numeric variable in hexadecimal (`%21x`), which shows every bit.
- **Extended Missings:** Automatically detects and preserves Stata's extended missing values (`.a` through `.z`).
- **Safe Strings:** Uses compound double quotes (`` `" "' ``) to wrap all string data, so internal quotes, `$`, and backticks survive. The few values `input` cannot read even then (line breaks, tabs and other control characters, a trailing backtick, a `` `" `` or `"'` pair inside, text that is not valid UTF-8, or `/*` or `//` after a value that starts with an apostrophe) are restored by `replace` lines after `end`.
- **Workflow Integration:** Full support for Stata **Frames**, `if/in` qualifiers, and random `sample` drawing.
- **Metadata Preservation:** Optionally embed variable labels as comments and decode value labels into the example.
- **Output Targets:** Write to a `.do` file, the results window (`dryrun`), or as a fenced code block for GitHub/Markdown (`markdown`).

---

## Installation

Requires Stata 16 or later.

```stata
ssc install writeinput
```

To install the development version from this repository instead:

```stata
net install writeinput, from("https://raw.githubusercontent.com/ericabooth/Writeinput-Stata/main/") replace
discard
which writeinput
help writeinput
```

To install by hand instead, copy `writeinput.ado`
and `writeinput.sthlp` into your `personal/w/` folder.

---

## Usage Examples

### 1. The "Statalist Snippet"
Print a reproducible snippet in the Results window, with value labels written as text:
```stata
sysuse auto, clear
writeinput make mpg price foreign in 1/5, labels dryrun markdown
```

### 2. The "Technical Support" Export
Export high-precision data with extended missings to a shared `.do` file:
```stata
* Assume 'inc' has extended missing values
writeinput id year inc using "support_example.do", precision(hex) replace
```

### 3. Anonymized Random Sample
Create an anonymized, sorted random sample for a public issue report:
```stata
webuse nlswork, clear
writeinput age ln_wage race, sample(20) seed(123) sort(age) generic markdown
```

---

## Options Summary

| Option | Description |
| :--- | :--- |
| `using` | Path to the output `.do` file (`.do` is added if missing). Goes before the comma. |
| `replace` | Overwrite an existing file. |
| `append` | Add to the end of an existing file. Each block keeps its own `clear` line unless `noclear` is given. |
| `noclear` | Leave out the `clear` line before `input` (abbreviation `nocl`). |
| `dryrun` | Print output to the results window. |
| `markdown` | Wrap output in a GitHub-flavored code block. |
| `header(text)` | First line of the generated code; start it with `*` to make it a comment. Outer quotes are removed. |
| `note(text)` | A `**` comment written after `end`. Outer quotes are removed. |
| `labels` | Decode value labels into strings; values without a label keep their code. |
| `dates` | Format date/time variables as strings. |
| `precision(hex)` or `precision(%fmt)` | Hexadecimal (`%21x`) for every numeric variable, or a numeric format of your choice. |
| `maxobs(#)` | Cap the number of rows (default 500; 0 removes the cap). A note says when rows are left out. |
| `sort(varlist)` | Sort the rows before writing. Tied rows stay in their order in the data. |
| `sample(#)` / `seed(#)` | Write a reproducible random subset of # rows. |
| `varlab` | Embed variable labels as comments. |
| `generic` | Anonymize variables as v1, v2, ... (with `varlab`, the real labels are still written). |
| `frame(name)` | Pull data from another Stata frame. The varlist, `if`, `in`, and `sort()` refer to that frame, and you stay in your current frame, even if the command fails. |

---

## Changes

- **3.0.7** (December 2026): `labels` writes codes without label text with all their digits, and variables whose value label is not defined stay numeric. `append` starts its block on a new line. File names may contain a dollar sign. `seed()` accepts positive numbers only.
- **3.0.6** (December 2026): Text that is not valid UTF-8 is restored exactly. `varlab` and `note()` accept text that contains comment marks or line breaks.
- **3.0.5** (December 2026): Text with tabs, control characters, or many lines is restored exactly. `precision()` accepts only formats that `input` can read. `seed()` restores the state of the random-number generator.
- **3.0.4** (December 2026): A `double` of any size is written so that it reads back exactly. A note says how many rows `maxobs()` leaves out. `sort()` keeps tied rows in their order in the data.
- **3.0.3** (November 2026): `header()` and `note()` accept quoted text. String values with line breaks or quotation marks are restored exactly. `labels` keeps codes that have no label text. `generic` works with data that already contain `v1`, `v2`, and so on.
- **3.0.2** (November 2026): `frame(name)` reads its variables from the named frame and returns you to your own frame.

---

## Companion book

`writeinput` is used in Chapters 2 and 15 of:

Booth, E. A., and E. Teas. January 2027. *Applied Program Evaluation Using Stata:
A Practical Workflow from Data to Deliverables*. Austin, TX: Applied Evidence Press.
<https://ericabooth.github.io/applied-evaluation-stata/>

## Author

**Eric A. Booth**
- 🏛️ Sr Researcher, Texas 2036
- 📧 [eric.a.booth@gmail.com](mailto:eric.a.booth@gmail.com)
- 🌐 [www.eric-booth.com](http://www.eric-booth.com)
- 💼 [GitHub Profile](https://github.com/ericabooth)

## License
This project is licensed under the MIT License; see the [LICENSE](LICENSE) file for details.
