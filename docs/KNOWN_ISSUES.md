# Known issues and limitations

Findings come from reading the source and from building it with GNAT 13 (`-gnat83`) and running it. Each item says which. "Confirmed" means it was reproduced by dumping the token stream the lexer produces; "suspected" means it comes from reading the code and has not been run.

## Confirmed lexer bugs

All three are in `Get_Numeric_Literal` in `source/lexical.a`. Test input:

```ada
X := 1..10;
Y := 1.0E5;
Z := 2.5e3;
W := 16#FF#;
```

Tokens produced:

| Source | Expected | Actual |
| --- | --- | --- |
| `1..10` | `1`, `..`, `10` | `1.`, `.`, `10` |
| `1.0E5` | `1.0E5` | `1.0`, then identifier `e5` |
| `2.5e3` | `2.5e3` | `2.5`, then identifier `e3` |
| `16#FF#;` | `16#FF#`, `;` | one token `16#ff#;` that includes the semicolon |

**1. Ranges.** After the digits, the code sees `.` and consumes it as a decimal point without checking whether the next character is also `.`. Fix: peek at `Input_Line(Line_Pointer)` before consuming the `.`; if it is `.`, end the literal.

**2. Real exponents.** `NextCh` lowercases every character, but the exponent test compares against `'E'`, which never matches. Integer exponents such as `1e5` are not handled at all. Fix: compare against `'e'`, and only treat it as an exponent when followed by a digit, `+` or `-`.

**3. Based literals.** After the closing `#`, `Get_Exponent` is called unconditionally, and its first action is to save one character. That character is whatever follows the literal, often `;`. Besides corrupting the token stream, this undercounts semicolons in the "Ada lines" metric. Fix: call `Get_Exponent` only if the current character is `e`.

The parser skips expressions and ranges, so these bugs often do not change the call tree, but any code that depends on the next token after a literal can be affected.

## Confirmed cosmetic issue

The `Parsing> <file>` lines print the whole 132-character file name buffer, including its NUL padding. The original Verdix compiler apparently treated these strings as NUL-terminated. Fix: print only the part before the first NUL, or track the name's length.

## Suspected bugs (from reading the code)

**Task body registered under the wrong name.** In `Parse_Task_Symbol` (`source/parse_cu.a`), a task body is declared with `AS.Get_Current_Lexicon` after `is` has been accepted. That is the next token, not the task name. The variable `Current_Lexicon`, which holds the name, is assigned but never read there. GNAT's `-gnatwa` warning ("assigned but never read") supports this. Package bodies use `Current_Lexicon` correctly.

**Possible double scope pop for tasks.** `Parse_Task_Specification` calls `SM.Exit_Scope` when it reaches `end`, and calls it again after the `if` block. For a task specification with `is ... end`, the scope for the task is popped twice.

**Unset `out` parameters.** `Find_Compilation_Unit` in `source/symbol_man.a` declares `Symbol` and `Found` as `out` and assigns them only when a match is found. When nothing matches, the caller receives indeterminate values. The caller in the `With_Entry` case passes `New_Entry.With_Unit`, an access value, so the copy-back could overwrite it.

**Errors are swallowed.** Nearly every routine in `parse_cu.a` ends with a `when others` handler that prints a `<DBG>` line and continues. Several skip `SM.Exit_Scope` when they fail, so one bad token can put the scope stack out of step, and everything after it is attributed to the wrong scope.

**Unbounded input.**

- `Prompt_User` writes `Answer(Chars+1) := ASCII.NUL`, which raises `Constraint_Error` if the typed name fills all 132 characters.
- Menu commands are read into a 20-character buffer, so extra typed characters carry over to the next prompt.
- An unterminated string literal looks as if it would loop at end of file, because `Get_String` only exits on a closing quote. This has not been run.

## Performance

- The identifier table is an unbalanced binary search tree. Names arriving in alphabetical order degrade it to a linked list.
- Reserved words are found by a linear scan of about 62 entries for every identifier.

Neither matters for small inputs. They would for a large code base.

## Language and design limits

- Ada 83 only. No child units (`Parent.Child`), `protected` types, `limited with`, interfaces, or Ada 95 and later syntax.
- Operator functions and generics are listed as unsupported in the program's own banner. The parser contains some generic handling, but treat generic results as unreliable.
- Overloaded identifiers and operators are not resolved. Task objects and their cross-reference trees are not maintained.
- Input must be syntactically correct, in compilation order, one compilation unit per file.
- Dead code: unused types, variables and `with` clauses are common (GNAT reports dozens). `Tab` in `lexical.a` is defined as a space; it is harmless only because control characters are mapped to spaces anyway.

## Suggested order of work

1. Fix the three lexer bugs and add a small test input like the one above.
2. Fix the task body name and the double `Exit_Scope`; set `Found` and `Symbol` in `Find_Compilation_Unit`.
3. Replace the blanket `when others` handlers with recovery that keeps the scope stack consistent, or at least reports the file and line.
4. Bounds-check the prompt routines.
5. Add a regression run: analyze `examples/self-analysis.lst`, capture the reports, and compare after each change.
