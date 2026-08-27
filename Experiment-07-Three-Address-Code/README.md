# Experiment 7 – Generate three address code for a simple program using LEX and YACC.

## Aim
To write a program using FLEX and BISON to generate three-address code (TAC) for a simple arithmetic expression.

## Algorithm
### FLEX:
1. Include required headers and define tokens for identifiers, numbers, and operators. 
2. Use regular expressions to identify identifiers and numeric constants. 
3. Return appropriate tokens to BISON for parsing. 

### BISON:
1. Declare tokens and define associativity for operators. 
2. Use grammar rules to parse arithmetic expressions (e.g., `a = b + c * d`). 
3. Generate three-address code during the parsing actions. 
4. Maintain a temporary variable counter to represent intermediate results (e.g., `t1 = b * d`). 

## Software Requirements
- Linux
- FLEX
- BISON/YACC
- GCC

## Files
- `tac.l`: The FLEX source code for tokenizing input.
- `tac.y`: The BISON source code for parsing the expression and generating three address code.

## Compilation
```bash
flex tac.l 
bison -d tac.y
gcc tac.tab.c lex.yy.c -o tac -lfl
```

## Execution
```bash
./tac
```

## Sample Input / Output
```text
Enter the expression:
a = b + c * d 
t1 = c * d
t2 = b + t1 
a = t2
```

## Modifications for Modern Environment
Explicitly declared `int yylex(void);` and `void yyerror(const char *s);` in the `tac.y` file to prevent warnings/errors on modern Bison and GCC environments where implicit declarations are forbidden. Changed `yyerror()` signature to match Bison standard. Handled `%union` correctly.

## Result
Thus, the program to generate three-address code using FLEX and BISON was executed and verified successfully.
