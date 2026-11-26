# 411fe: ILOC Compiler Front-End

A compiler front-end for a subset of **ILOC**, the intermediate assembly language from *Engineering a Compiler* (Cooper & Torczon). It scans ILOC source into tokens, parses it with line-numbered error messages, and builds and prints an intermediate representation.

Written in Python 3 with no dependencies. Built for ICT411 (Compilers & Translators) at Ghana Communication Technology University.

## Pipeline

```
source.iloc ──▶ Scanner ──▶ tokens ──▶ Parser ──▶ errors / OK ──▶ IR builder ──▶ IR listing
                 (-s)                    (-p)                        (-r)
```

| Flag | Stage | Output |
| --- | --- | --- |
| `-s` | Scan | One token per line: line number, category, lexeme |
| `-p` | Scan + parse (default) | Syntax errors with line numbers, or success |
| `-r` | Scan + parse + IR | The intermediate representation, one operation per line |
| `-h` | | Help |

## Supported operations

| Kind | Opcodes | Form |
| --- | --- | --- |
| Arithmetic | `add`, `sub`, `mult`, `lshift`, `rshift` | `op r1 , r2 => r3` |
| Load immediate | `loadI` | `loadI 10 => r1` |
| Memory | `load`, `store` | `load r1 => r2` |
| Output | `output` | `output 1024` |
| No-op | `nop` | `nop` |

Token categories: `OPCODE`, `REGISTER`, `CONSTANT`, `COMMA`, `ASSIGN_ARROW`.

## Usage

```bash
python3 411fe.py -h
python3 411fe.py -s tests/valid.iloc
python3 411fe.py -p tests/invalid.iloc
python3 411fe.py -r tests/valid.iloc
```

Or use the wrapper script: `chmod +x 411fe.sh && ./411fe.sh -r tests/valid.iloc`.

### Example

Input (`tests/valid.iloc`):

```
loadI 10       => r1
loadI 2025     => r2
add   r1 , r2  => r3
sub   r3 , 3   => r4
```

`-r` output:

```
Line 1: loadI — op1: 10 — dest: r1
Line 2: loadI — op1: 2025 — dest: r2
Line 3: add — r1, r2 => r3
Line 4: sub — r3, 3 => r4
```

`-p` on `tests/invalid.iloc`:

```
Error on line 1: 'add' expects 6 tokens (opcode, operand1, ',', operand2, '=>', destination register)
Error on line 2: 'load' expects a source and destination register
Error on line 3: Missing operand after 'output'
Error on line 4: Invalid operand for 'nop'
```

## Test files

- `tests/valid.iloc`: every supported operation, well formed
- `tests/invalid.iloc`: one syntax error per line
- `tests/sample.iloc`: a mixed example
