# LALR to Earley Grammar Converter

Converts ambiguous expression grammars with **operator precedence and associativity** (as used in LALR parsers) into unambiguous **Earley-compatible grammars**, then parses expressions using the [Earley parsing algorithm](https://en.wikipedia.org/wiki/Earley_parser).

## Problem

[LALR parsers](https://en.wikipedia.org/wiki/LALR_parser) handle operator precedence and associativity through parse table construction. Earley parsers, on the other hand, work with context-free grammars directly and have no built-in mechanism for precedence. Given an ambiguous grammar like:

```
E -> E + E
E -> E * E
E -> NUM
```

An Earley parser would produce multiple parse trees for `2 + 3 * 4`. This project solves that by transforming the grammar so that precedence and associativity are encoded directly in the nonterminal structure.

## How It Works

The converter takes:
1. An ambiguous grammar (e.g. `E -> E + E | E * E | NUM`)
2. A precedence/associativity table (e.g. `*` binds tighter than `+`, both left-associative)

And produces an Earley grammar with **leveled nonterminals** (e.g. `E10`, `E30`, `E40`) where each precedence level gets its own nonterminal, and linking rules connect adjacent levels. This ensures the Earley parser produces exactly one parse tree that respects the intended precedence and associativity.

For example, with `+` at level 40 (left-associative) and `*` at level 30:
```
E -> E40          (start rule)
E40 -> E40 + E30  (left-associative addition)
E40 -> E30        (link to next level)
E30 -> E30 * E10  (left-associative multiplication)
E30 -> E10        (link to next level)
E0 -> NUM         (base case)
```

## Project Structure

```
src/
├── main/java/
│   ├── converter/          # The LALR-to-Earley conversion logic
│   │   ├── Generate.java       # Core conversion algorithm
│   │   ├── MyRule.java          # Rule parsing and classification
│   │   ├── EarleyOutput.java    # Holds the generated Earley grammar
│   │   └── LalrInput.java      # Sample grammars and test programs
│   └── earley/             # Earley parser (from PEN Parser project)
│       ├── EarleyParser.java    # Chart-based Earley parsing
│       ├── Grammar.java         # Grammar representation
│       ├── Chart.java           # Earley chart
│       ├── ChartRow.java        # Chart state/row
│       ├── Tree.java            # Parse tree node
│       └── ...                  # Supporting classes
├── test/java/
│   └── converter/
│       └── Test_Lalr_2_Earley.java  # Regression tests
└── examples/               # Human-readable grammar examples
    ├── calc_grammar.txt
    └── logic_grammar.txt
```

## Building & Running

Compile from the project root:

```bash
# Compile all sources
javac -d out -sourcepath src/main/java:src/test/java src/test/java/converter/Test_Lalr_2_Earley.java

# Run tests
java -cp out converter.Test_Lalr_2_Earley
```

## Examples

The project includes two example grammars:

- **Arithmetic** (`calc_grammar.txt`): `+`, `-`, `*`, `/`, `^` with standard precedence
- **Logic** (`logic_grammar.txt`): `∧`, `∨`, `->`, `<->`, `∈`, `::`, etc. for logical and set-theoretic expressions

## Credits

The Earley parser implementation in `src/main/java/earley/` is based on the **PEN Parser** by Nuno Seco and Hugo Gonçalo Oliveira (CISUC, 2002-2009).
