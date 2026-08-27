# Experiment 4 – Program to recognize a valid variable which starts with a letter followed by any number of letters or digits.

## Aim
To write a program to recognize a valid variable which starts with a letter followed by any number of letters or digits using FLEX and BISON.

## Algorithm
### FLEX
1. Declare the required header file and variable declaration with in `%{` and `%}`. 
2. FLEX requires regular expressions or patterns to identify token of lexemes for recognizing a valid variable. 
3. FLEX calls `yywrap()` function after input is over. It should return 1 when work is done or should return 0 when more processing is required.

### BISON
1. Declare the required header file and variable declaration within `%{` and `%}`. 
2. Define tokens in the first section and also define the associativity of the operations. 
3. Mention the grammar productions and the action for each production. 
4. `$$` refers to the top of the stack position while `$1` refers to the first value, `$2` for the second value in the stack. 
5. Call `yyparse()` to initiate the parsing process. 
6. `yyerror()` function is called when none of the productions in the grammar match the input statement. 

## Software Requirements
- Linux
- FLEX
- BISON/YACC
- GCC

## Files
- `valvar.l`: The FLEX source code for generating tokens (LET, DIG).
- `valvar.y`: The BISON source code for parsing a valid variable.

## Compilation
```bash
flex valvar.l
bison -d valvar.y
gcc lex.yy.c valvar.tab.c -o valvar -lfl 
```

## Execution
```bash
./valvar
```

## Sample Input / Output
```text
Enter the variable:
add
Valid variable 
```

```text
Enter the variable:
add1
Valid variable 
```

```text
Enter the variable:
1add
Invalid variable 
```

## Modifications for Modern Environment
Added `#include <stdlib.h>` and explicitly declared `int yylex(void);` and `void yyerror(const char *s);` in the `valvar.y` file. Changed `yyerror()` signature to match Bison standard. Added a fallback rule `. {return yytext[0];}` in `valvar.l` to handle invalid characters correctly instead of printing them.

## Result
Thus the program to recognize a valid variable which starts with a letter followed by any number of letters or digits using FLEX and BISON was executed and verified successfully.
