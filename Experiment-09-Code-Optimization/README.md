# Experiment 9 – Implement simple code optimization techniques (Constant folding, Strength reduction and Algebraic transformation)

## Aim
To write a program using FLEX and BISON to implement simple code optimization techniques such as constant folding, strength reduction and algebraic simplification, applied while parsing three-address code style assignment statements.

## Algorithm
1. Use FLEX to tokenize the input statements into identifiers, numbers and operators, passing them to BISON. 
2. In BISON, define a grammar for assignment statements of the form `id = expr ;`
3. While reducing an expr production:
   - **Constant Folding**: if both operands are numeric constants, evaluate the operation immediately and replace it with the result.
   - **Algebraic Simplification**: apply rules such as `x + 0 -> x`, `x - 0 -> x`, `x * 1 -> x`, `x / 1 -> x`. 
   - **Strength Reduction**: replace `x * 2` with `x + x`. 
4. Print the optimized right-hand side once the statement is fully reduced. 
5. Repeat for every statement until the input ends.

## Software Requirements
- Linux
- FLEX
- BISON/YACC
- GCC

## Files
- `optimize.l`: The FLEX source code for generating tokens.
- `optimize.y`: The BISON source code implementing the optimizations during AST reduction.

## Compilation
```bash
flex optimize.l
bison -d optimize.y
gcc lex.yy.c optimize.tab.c -o optimize -lfl
```

## Execution
```bash
./optimize
```

## Sample Input / Output
```text
Enter Three Address Code statements (end with Ctrl+D):
a = 2 + 4;
// Constant Folding: 2 + 4 -> 6
a = 6
b = d * 1;
// Algebraic Simplification: x * 1 -> x
b = d
c = s * 2;
// Strength Reduction: x * 2 -> x + x 
c = s + s
```

## Modifications for Modern Environment
Explicitly declared `int yylex(void);` and `void yyerror(const char *s);` in the `optimize.y` file to prevent warnings/errors on modern Bison and GCC environments where implicit declarations are forbidden. Changed `yyerror()` signature to match Bison standard.

## Result
Thus, the FLEX and BISON program for simple code optimization techniques - constant folding, strength reduction, and algebraic simplification - was successfully implemented and tested with various inputs.
