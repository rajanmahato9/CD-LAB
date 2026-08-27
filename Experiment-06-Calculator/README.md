# Experiment 6 – Implementation of calculator using LEX and YACC

## Aim
To write a program to implement a Calculator using FLEX and BISON.

## Algorithm
1. Start the program. 
2. In the definitions part of the FLEX file, include the regular definition for a digit. 
3. In the rules part of the FLEX file, specify the pattern for a number and its action (return NUM with the numeric value in `yylval`) in `cal.l`.
4. In the BISON program, define grammar rules so that all the arithmetic operations +, -, *, / are evaluated using operator precedence.
5. Display error if the input does not match the grammar. 
6. Provide the input.
7. Verify the output. 
8. End.

## Software Requirements
- Linux
- FLEX
- BISON/YACC
- GCC

## Files
- `cal.l`: The FLEX source code for generating tokens and extracting values.
- `cal.y`: The BISON source code for parsing the arithmetic expression and calculating the result.

## Compilation
```bash
flex cal.l
bison -d cal.y
gcc lex.yy.c cal.tab.c -o calc -lfl 
```

## Execution
```bash
./calc
```

## Sample Input / Output
```text
Enter the expression:
2+2
Answer: 4 
```

## Modifications for Modern Environment
Added `#include <stdlib.h>` and explicitly declared `int yylex(void);` and `void yyerror(const char *s);` in the `cal.y` file. Also added `#include <stdlib.h>` to `cal.l` since `atof()` is used. Changed `yyerror()` signature to match Bison standard. Handled program termination gracefully using `exit(0)` on error.

## Result
Thus the program for implementing a calculator using FLEX and BISON was executed and verified successfully.
