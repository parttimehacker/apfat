# Architecture

APFAT is a single-threaded program of ten packages, one subunit and a main procedure. It has two phases: parse every input file into a global symbol table, then browse that table from a menu.

```text
Apfat (main)
  1. Ada_Parser.Parse_Ada_Source_Files    parse phase
  2. User_Interface.Process_User_Commands browse phase
```

## Packages

| Unit | Files | Role |
| --- | --- | --- |
| `Apfat` | `apfat.a` | Main procedure; calls the parse phase, then the menu |
| `Apfat_Version_Description` | `apfat_vdp_.a`, `documentation.txt` | Empty package whose comments hold the release notes |
| `Adaptation_Data` | `adaptation_.a`, `adaptation.a` | Size limits and the linked-list `Name_Type` used for dotted names |
| `Lexical_Analyzer` | `lexical_.a`, `lexical.a` | Reads source lines, lowercases them, returns tokens; counts lines |
| `Ada_Scanner` | `ada_scanner_.a`, `ada_scanner.a` | Classifies tokens (reserved words, delimiters), provides one-symbol lookahead |
| `Ada_Parser` | `ada_parser_.a`, `ada_parser.a` | Context clauses and the per-file loop |
| `Ada_Parser.Parse_Compilation_Unit` | `parse_cu.a` | Subunit with the body of the recursive-descent parser |
| `Symbol_Definitions` | `symbol_def_.a` | Types for the symbol table and the metrics record |
| `Symbol_Manipulations` | `symbol_man_.a`, `symbol_man.a` | Declare, look up and reference identifiers; scope stack |
| `Symbol_UI` | `symbol_ui_.a`, `symbol_ui.a` | Formats and displays the reports |
| `Report_Generator` | `report_.a`, `report.a` | Paginated output with a report header on each page; stands in for `Text_IO` in reports |
| `User_Interface` | `user_interface_.a`, `user_interface.a` | Prompts, file list handling, menus |

Compilation order (specs first, then bodies) is recorded in `source/documentation.txt`.

## Data flow

```text
source file --> Lexical_Analyzer --> Ada_Scanner --> Ada_Parser / parse_cu
  (text)          Token_Type          Ada_Symbol_Type   Declare / Reference calls
                                                              |
                                                              v
                                                    Symbol_Manipulations
                                                    (identifier tree + scope stack)
                                                              |
                          User_Interface --> Symbol_UI <------+
                              (menu)         (reports, metrics)
```

1. **Lexing.** `Lexical_Analyzer.Get_Token` reads one line at a time into a 132-character buffer, folds it to lowercase, and returns identifiers, numeric and character literals, strings, delimiters and comments. It also counts source lines, comment lines and semicolons in `Symbol_Definitions.Metrics`.
2. **Scanning.** `Ada_Scanner` looks identifiers up in a table of reserved words and delimiters in a table of operators, returning an `Ada_Symbol_Type`. It skips comments and `pragma` statements. The parser pulls symbols through `Get_Current_Symbol`, `Accept_Symbol` (which raises `Syntax_Error` on mismatch), and `Skip_Symbols_Until_Terminator_Found`.
3. **Parsing.** See below.
4. **Symbol table.** The parser calls `Declare_Identifier`, `Reference_Name`, `Create_Alias`, `Declare_Separate` and `Exit_Scope`. Each file also registers a compilation unit through `Create_File_Reference`.
5. **Reporting.** `Symbol_UI` walks the structures to produce each report.

## Parsing strategy

The parser is deliberately not a full Ada grammar. It follows declarations of packages, subprograms, tasks, entries and accepts, and skips most other syntax with *terminator sets*: constant boolean arrays indexed by symbol, such as `Body_Starters` and `Package_Spec_Starters`, that say where to stop skipping.

Inside a body, `Parse_Body` loops over `Body_Starters`. It counts nesting for `case`, `record`, `loop`, `if`, `select` and `begin`, recurses for nested subprograms, packages and tasks, records `raise` statements, and treats any other identifier as a name to resolve. When the nesting count returns to zero, the body is done.

Consequences of this design:

- It is small and tolerant of Ada syntax it does not care about (expressions, ranges, type definitions).
- It tracks `end` nesting by counting keywords, so code the counting rules do not anticipate can leave it out of step.
- Almost every parse routine has a `when others` handler that prints a `<DBG>` message and continues. After a parse error the scope stack can become unbalanced.

## Symbol table

Defined in `symbol_def_.a`.

- **Identifier tree.** `Symbol_Identifier_Type` nodes form an unbalanced binary search tree keyed by the identifier's 48-character name. Each node carries a chain of every use of that name.
- **Symbol uses.** `Symbol_Use_Type` is a variant record discriminated by `Symbol_Table_Entry_Type` (accept, alias, function/procedure/package/task declaration and body, entry, exception, use, with). Variants hold the lists a report needs: what the unit declares, who invokes it, what it calls, what it raises, plus traversal flags.
- **Scope stack.** `Symbol_Manipulations` keeps a stack of open scopes linked through `Declared_In`. Name resolution walks outward from the innermost scope, then through the context clause (`with` and `use` units).
- **Compilation units.** A linked list of `Compilation_Unit_Type`, one per input file, with its `with` and `use` chains.
- **Line numbers.** `Symbol_Line_Type` lists record every line where an identifier is used, so reports can show them.
- **Metrics.** A single `Metrics_Type` record updated while lexing and declaring.

## Fixed limits

| Limit | Value | Where |
| --- | --- | --- |
| Source line length | 132 characters | `Lexical_Analyzer` |
| File name length | 132 characters | `Adaptation_Data` |
| Significant identifier length | 48 characters | `Adaptation_Data` |
| Menu command buffer | 20 characters | `User_Interface` |

## Notes for modernizing

- The unit names and file names are separate concerns. A GNAT-style rename (see [BUILDING.md](BUILDING.md)) would remove the need for a `Naming` package.
- The `with`/`use`/`renames` style (`package AS renames Ada_Scanner;`) is used everywhere, and the `Symbol_Manipulations` spec includes a `use` clause the authors call a kludge to make `=` visible. Ada 95 and later `use type` would remove it.
- The access-type forward declarations and manual list management could be replaced with containers in a modern Ada port.
