# Experiment 2 – Implement a Lexical Analyzer using LEX Tool

## Aim
The goal is to create a program that reads a C source code file and identifies individual tokens such as identifiers, keywords, constants, operators, preprocessor directives, header files and delimiters, using FLEX and its built-in regular expression matching.

## Algorithm
1. Start by defining patterns (using regular expressions) for each type of token (keywords, identifiers, numbers, operators, delimiters, etc.).
2. Set up a FLEX (.l) file with three parts:
   - Definitions
   - Rules
   - C code (main function)
3. In the rules section, match each pattern with an action (e.g., print "Keyword" if a keyword is found). 
4. Compile the FLEX program using the flex and gcc commands.
5. Run the compiled program and give it some C code as input. 
6. The program will scan the input and print out each token type. 
7. Stop after all tokens are processed.

## Software Requirements
- Linux
- FLEX
- GCC

## Files
- `lexer.l`: The FLEX source code for the lexical analyzer.
- `iplex.c`: The sample C code provided as input.

## Compilation
```bash
flex lexer.l
gcc lex.yy.c -o lexer -lfl
```

## Execution
```bash
./lexer iplex.c
```

## Sample Input (`iplex.c`)
```c
#include<stdio.h>
void main()
{
    int x; 
    x = 10;
}
```

## Expected Output
```text
Preprocessor Directive : #include 
Header File            : <stdio.h>
Keyword                : void
Identifier             : main
Delimiter              : (
Delimiter              : )
Delimiter              : {
Keyword                : int
Identifier             : x
Delimiter              : ;
Identifier             : x
Operator               : =
Number                 : 10
Delimiter              : ;
Delimiter              : }

End of file
```

## Result
Thus, the FLEX program for implementation of a Lexical Analyzer was executed and verified successfully.
