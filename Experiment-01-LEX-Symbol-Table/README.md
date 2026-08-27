# Experiment 1 – Using the LEX tool, develop a lexical analyzer to recognize a few patterns in C. Create a symbol table, while recognizing identifiers.

## Aim
To develop a lexical analyzer using FLEX to recognize tokens such as identifiers, constants, comments, and operators in a C program and to create a symbol table while recognizing identifiers.

## Algorithm
1. Start the program by including the necessary headers within the FLEX definitions section (`%{ ... %}`). 
2. Define regular expressions for:
   - Identifiers: `[a-zA-Z_][a-zA-Z0-9_]*`
   - Constants: `[0-9]+`
   - Comments: `//.*` and `/* ... */`
   - Operators: `+ - * / = < >`
3. Declare a symbol table array (structure with name and type fields) in the definitions section. 
4. Write rules in the rules section of the FLEX (.l) file:
   - When an identifier is recognized, call `insert()` to add it to the symbol table if not already present. 
   - Print or categorize constants, operators, and comments as they are matched. 
5. Use `yylex()` actions to print matched tokens and perform symbol table insertion. 
6. In `main()`, open the input file, call `yylex()`, then print the symbol table.
7. Compile the FLEX file using flex and gcc. Execute the program with a sample C code input file. 
8. Stop.

## Software Requirements
- Linux
- FLEX
- GCC

## Files
- `symtab.l`: The FLEX source code for the lexical analyzer and symbol table.
- `input.c`: The sample C code provided as input to the analyzer.

## Compilation
```bash
flex symtab.l
gcc lex.yy.c -o symtab -lfl 
```

## Execution
```bash
./symtab input.c
```

## Sample Input (`input.c`)
```c
int a = 10; // sum variable 
b = a + 5;
```

## Expected Output
```text
Comment    : // sum variable 
Identifier : int
Identifier : a 
Constant   : 10 
Operator   : = 
Identifier : b 
Identifier : a 
Operator   : +
Constant   : 5

SYMBOL TABLE
S.No    Name
1       int
2       a
3       b
```

## Result
Thus the FLEX program to develop a lexical analyzer recognizing identifiers, constants, comments and operators, and to build a symbol table, was executed and verified successfully.
