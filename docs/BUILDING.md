# Building

## With the project file (recommended)

`apfat.gpr` maps each original file name to its Ada unit, so the sources build without being renamed.

```sh
gprbuild -P apfat.gpr
```

This produces `bin/apfat`, with intermediate files in `obj/`. Both are listed in `.gitignore`.

Requirements: GNAT with Ada 83 mode support and `gprbuild`. Install them from your OS package manager, or get a toolchain with [Alire](https://alire.ada.dev/) (`alr toolchain --select`).

The project compiles with `-gnat83` (the language the code was written in) and `-gnatwa` (all warnings). Expect many warnings about unused variables, unused `with` clauses and objects that could be constants. They come from the original code and do not stop the build.

Verified with GNAT 13 on Ubuntu 24.04 x86-64.

## File naming

The original sources use the Verdix convention, which GNAT does not recognize by default:

| Pattern | Contents | Example |
| --- | --- | --- |
| `name_.a` | package specification | `lexical_.a` is `Lexical_Analyzer` |
| `name.a` | package body or main program | `lexical.a`, `apfat.a` |
| `parse_cu.a` | subunit `Ada_Parser.Parse_Compilation_Unit` | |

Several file names are shortened forms of the unit names (`adaptation` is `Adaptation_Data`, `symbol_man` is `Symbol_Manipulations`, `symbol_def_` is `Symbol_Definitions`, `report` is `Report_Generator`, `apfat_vdp_` is `Apfat_Version_Description`). The `Naming` package in `apfat.gpr` records all of these.

## Without the project file

Copy the sources and rename them to GNAT's default convention (`.ads` for specs, `.adb` for bodies, `parent-child.adb` for subunits), then run `gnatmake -gnat83 apfat.adb`. The renames are:

| Original | GNAT name |
| --- | --- |
| `apfat_vdp_.a` | `apfat_version_description.ads` |
| `adaptation_.a`, `adaptation.a` | `adaptation_data.ads`, `adaptation_data.adb` |
| `lexical_.a`, `lexical.a` | `lexical_analyzer.ads`, `lexical_analyzer.adb` |
| `report_.a`, `report.a` | `report_generator.ads`, `report_generator.adb` |
| `symbol_def_.a` | `symbol_definitions.ads` |
| `symbol_man_.a`, `symbol_man.a` | `symbol_manipulations.ads`, `symbol_manipulations.adb` |
| `parse_cu.a` | `ada_parser-parse_compilation_unit.adb` |
| `ada_parser`, `ada_scanner`, `symbol_ui`, `user_interface` | same name, `_.a` becomes `.ads`, `.a` becomes `.adb` |
| `apfat.a` | `apfat.adb` |

## Original Verdix build

Recorded in `source/documentation.txt`, for reference. It assumes the Verdix Ada Development System on Unix:

```text
a.mklib
ada -e apfat_vdp_.a       (then each spec, then each body, in this order:)
  adaptation_.a lexical_.a ada_scanner_.a symbol_def_.a ada_parser_.a
  user_interface_.a symbol_man_.a report_.a symbol_ui_.a
  adaptation.a lexical.a ada_scanner.a user_interface.a symbol_man.a
  report.a symbol_ui.a ada_parser.a parse_cu.a apfat.a
a.ld apfat -o apfat
```

The documentation also records a lesson learned: the Verdix compiler rejected file names longer than 24 characters, which explains the terse names.

## Troubleshooting

- **`file name error or file not found` at the `Parsing>` stage:** the path in the list file does not exist relative to your current directory.
- **Odd NUL characters after file names in the `Parsing>` lines:** cosmetic; the file name buffer is printed with its padding. See [KNOWN_ISSUES.md](KNOWN_ISSUES.md).
