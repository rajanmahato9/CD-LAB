# Experiment 3 – Program to recognize a valid arithmetic expression that uses operator +, -, * and /

## Aim
To write a program to recognize a valid arithmetic expression that uses operator +, - , * and / using FLEX and BISON.

## Algorithm
### FLEX
1. Declare the required header file and variable declaration within `%{` and `%}`.
2. FLEX requires regular expressions to identify valid arithmetic expression token of lexemes. 
3. FLEX calls `yywrap()` function after input is over. It should return 1 when work is done or should return 0 when more processing is required.

### BISON
1. Declare the required header file and variable declaration within `%{` and `%}`.
2. Define tokens in the first section and also define the associativity of the operations. 
3. Mention the grammar productions and the action for each production. 
4. `$$` refers to the top of the stack position while `$1`, `$2` refer to respective values in the stack. 
5. Call `yyparse()` to initiate the parsing process. 
6. `yyerror()` function is called when no productions in the grammar match the input statement. 

## Software Requirements
- Linux
- FLEX
- BISON/YACC
- GCC

## Files
- `art_expr.l`: The FLEX source code for generating tokens (ID, DIG, operators).
- `art_expr.y`: The BISON source code for parsing valid arithmetic expressions.

## Compilation
```bash
flex art_expr.l
bison -d art_expr.y
gcc lex.yy.c art_expr.tab.c -o art_expr -lfl
```

## Execution
```bash
./art_expr
```

## Sample Input / Output
```text
Enter the Expression 
a+b*c-d/e
valid Expression 
```

```text
Enter the Expression
a=b
Invalid Expression 
```

## Modifications for Modern Environment
Added `#include <stdlib.h>` and explicitly declared `int yylex(void);` and `void yyerror(const char *s);` in the `art_expr.y` file to prevent warnings/errors on modern Bison and GCC environments where implicit declarations are forbidden. Changed `yyerror()` signature to match Bison standard.

## Result
Thus the program to recognize a valid arithmetic expression that uses operator +, - , * and / using FLEX and BISON was executed and verified successfully.
