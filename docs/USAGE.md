# Usage

APFAT is interactive. It first parses the files you name, then opens a menu for browsing the results.

## 1. Prepare an input list

The input is a plain text **list file** with one Ada source file name per line.

- Put the files in **compilation order**: a package spec before its body, and a unit before any unit that `with`s it.
- Each compilation unit must be in its own file.
- The list ends at the first **blank line** or at end of file.
- Paths are used exactly as written, so they are relative to the directory you run APFAT from. Names are limited to 132 characters.

Example (`examples/self-analysis.lst`, abbreviated):

```text
source/apfat_vdp_.a
source/adaptation_.a
source/lexical_.a
...
source/parse_cu.a
source/apfat.a
```

Input must be syntactically correct Ada 83. APFAT does not report syntax errors in a helpful way; see [KNOWN_ISSUES.md](KNOWN_ISSUES.md).

## 2. Start the program

```sh
./bin/apfat
```

Enter the list file name at the `APFAT>` prompt. APFAT prints `Parsing> <file>` for each file, then shows the main menu.

## 3. Menus

Commands are a single letter, case-insensitive. Only the first character is read. An unrecognized letter shows "Not implemented." in some submenus and silently returns to the main menu in others.

```text
[OBJECTS] A(PFAT, B(odies, E(xeptions, I(dentifiers, S(pecs>
```

| Main menu | Submenu | Report |
| --- | --- | --- |
| **A** APFAT | **R** Redirect output | Prompts for a file name; later reports go to that file |
| | **Q** Quit | Exits the program |
| **B** Bodies | **C** Call tree | Indented call tree |
| | **I** Invocations | Subprogram call report |
| | **R** References | Subprogram reference report |
| **E** Exceptions | **E** Exceptions | Exception usage summary |
| | **R** Raise statements | Which units raise which exceptions |
| **I** Identifiers | **A** All | Usage of every identifier |
| | **S** Select | Prompts for an identifier, then shows its usage |
| **S** Specs | **B** Booch-a-grams | Booch diagrams for compilation units |
| | **M** Metrics | Program metrics |

The menu labels are the ones the program prints. The exact contents of each report are described only by those labels and by the original documentation in `source/documentation.txt`.

## 4. Redirecting output

Choose **A**, then **R**, and enter a file name. It is created, or opened for writing if it already exists. Every report you run afterwards is written to that file instead of the screen. Choosing **R** again switches to a new file. The file is closed when you quit with **A**, **Q**, so quit that way rather than interrupting the program.

## 5. Example: metrics

```text
[APFAT]  PROGRAM METRICS

COMPONENTS:
    Number of packages in the system:       11
    Number of procedures in the system:    106
    Number of functions in the system:       5
    Number of tasks in the system:           0

COMPLEX OPERATIONS:
    Number of exceptions raised throughout the system:     1
    Number of rendezvous in the system:                    0

METRICS:
    Number of Ada source lines (semicolons) in the system:  1848
    Number of comments in the system:                       2071
    Total number of source lines in the system:             6415
```

This output is from the GNAT build analyzing its own source. "Ada source lines" is a count of semicolons, so it is an approximation, and it is affected by the based-literal bug described in [KNOWN_ISSUES.md](KNOWN_ISSUES.md).

## Tips

- Keep typed answers short. Menu commands are read into a 20-character buffer, and extra characters can leak into the next prompt.
- To run non-interactively, pipe the answers in: `printf 'examples/self-analysis.lst\ns\nm\na\nq\n' | ./bin/apfat`
