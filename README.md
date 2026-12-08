# APFAT: Ada Program Flow Analysis Tool

![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)
![Language: Ada 83](https://img.shields.io/badge/language-Ada%2083-lightgrey.svg)

A cross-reference and call-flow analyzer for Ada source code, originally written in 1989 for the DARPA STARS program. APFAT parses a set of Ada compilation units, builds a global symbol table, and lets you browse call trees, identifier usage, exception flow, Booch diagrams, and simple metrics from a menu-driven prompt.

This repository preserves the original source and adds a GNAT project file so it builds with a modern toolchain.

## Contents

- [Features](#features)
- [Quick start](#quick-start)
- [Example session](#example-session)
- [Documentation](#documentation)
- [Project layout](#project-layout)
- [Status and limitations](#status-and-limitations)
- [History and credits](#history-and-credits)
- [License](#license)

## Features

- Indented call trees for the analyzed program
- Subprogram invocation and reference reports
- Exception declaration and `raise` reports
- Identifier usage reports, for all identifiers or a selected one
- Booch diagram output for compilation units
- Program metrics: packages, procedures, functions, tasks, lines, comments
- Output can be redirected to a file from the menu
- No dependencies beyond a GNAT Ada compiler; it uses only `Text_IO`

## Quick start

You need GNAT and `gprbuild`, from your OS packages or from [Alire](https://alire.ada.dev/).

```sh
git clone https://github.com/parttimehacker/apfat.git
cd apfat
gprbuild -P apfat.gpr
./bin/apfat
```

At the first prompt, enter the name of a **list file** naming the Ada files to analyze, one per line, in compilation order (specs before bodies). The repository includes one that analyzes APFAT itself:

```text
Enter the file name of the input files.
APFAT> examples/self-analysis.lst
```

Run the program from the repository root, because the paths in the example list are relative to it.

Verified with GNAT 13 (GCC 13.3) on Ubuntu 24.04, x86-64. It should build anywhere GNAT does, but other platforms have not been tested.

## Example session

After parsing, you land in a one-letter menu. Case does not matter.

```text
[OBJECTS] A(PFAT, B(odies, E(xeptions, I(dentifiers, S(pecs>  s
[OPERATIONS] B(ooch-a-grams, M(etrics> m

[APFAT]  PROGRAM METRICS
COMPONENTS:
    Number of packages in the system:       11
    Number of procedures in the system:    106
    Number of functions in the system:       5
...
```

See [docs/USAGE.md](docs/USAGE.md) for every menu and the input rules.

## Documentation

| Document | What it covers |
| --- | --- |
| [docs/USAGE.md](docs/USAGE.md) | Input list format, the full menu tree, redirecting output |
| [docs/BUILDING.md](docs/BUILDING.md) | The project file, building without it, original Verdix steps |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Packages, data flow, parsing strategy, the symbol table |
| [docs/KNOWN_ISSUES.md](docs/KNOWN_ISSUES.md) | Confirmed and suspected bugs, limitations, fix ideas |

## Project layout

```text
.
├── apfat.gpr              GNAT project file (maps the original file names)
├── source/                Ada sources, original file names
│   ├── *_.a               package specifications
│   ├── *.a                package bodies and the main program (apfat.a)
│   ├── parse_cu.a         subunit: Ada_Parser.Parse_Compilation_Unit
│   ├── documentation.txt  original version description package
│   └── apfat_metrics_report.output   sample output from the 1989 release
├── examples/
│   └── self-analysis.lst  input list that analyzes APFAT's own source
├── docs/
└── LICENSE
```

## Status and limitations

APFAT is a historical tool and works as a heuristic scanner, not a compiler. It assumes syntactically correct Ada 83 input with one compilation unit per file, in compilation order. It does not resolve overloading, and it does not support operator functions or generics fully. Several lexer bugs affect numeric literals (ranges such as `1..10`, real exponents, based literals), which can distort results on code that uses them. Details and reproductions are in [docs/KNOWN_ISSUES.md](docs/KNOWN_ISSUES.md).

## History and credits

Written by David Wilson and Kathryn Lockyear at Boeing Aerospace as part of the DARPA STARS program, version 1.0, March 17, 1989, on Apollo workstations under BSD 4.2 UNIX with the Verdix Ada compiler. The original sources carry a public-domain release notice in their headers.

## License

The repository's [LICENSE](LICENSE) is MIT. Note that the original 1989 source headers separately state a public-domain release; see the headers in `source/` for that text.
