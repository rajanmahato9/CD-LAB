# Experiment 5 – Program to recognize a valid control structures syntax of C language (For loop, while loop, if-else, if-else-if, switch-case, etc.).

## Aim
To write a program to recognize a valid control structure syntax of C language (such as for loop, while loop, if-else, if-else-if, switch-case, etc.) using FLEX and BISON.

## Algorithm
### FLEX:
1. Start the FLEX program with required header files and token declarations. 
2. Define regular expressions for control keywords such as `if`, `else`, `for`, `while`, `switch`, `case`, etc. 
3. Return appropriate tokens for each keyword to BISON. 

### BISON:
1. Include header files and token declarations. 
2. Define grammar rules to match valid syntax for:
   - `if` statement
   - `if-else` and `if-else-if` ladder
   - `while` and `for` loops
   - `switch-case` structure
3. Implement `yyparse()` to start parsing and `yyerror()` for invalid inputs. 

## Software Requirements
- Linux
- FLEX
- BISON/YACC
- GCC

## Files
- `control.l`: The FLEX source code for generating tokens for keywords and symbols.
- `control.y`: The BISON source code for parsing control structures.

## Compilation
```bash
flex control.l
bison -d control.y
gcc lex.yy.c control.tab.c -o control -lfl
```

## Execution
```bash
./control
```

## Sample Input / Output
```text
Enter a C control structure syntax: 
if (x < 5) { y = 10; }
Valid control structure syntax.
```

## Modifications for Modern Environment
Added `#include <stdlib.h>` and explicitly declared `int yylex(void);` and `void yyerror(const char *s);` in the `control.y` file. Changed `yyerror()` signature to match Bison standard.

## Result
Thus the program to recognize a valid control structure syntax of C language (For loop, while loop, if-else, if-else-if, switch-case, etc.) using FLEX and BISON was executed and verified successfully.
