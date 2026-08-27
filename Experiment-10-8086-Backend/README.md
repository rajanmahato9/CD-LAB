# Experiment 10 – Implement back-end of the compiler for which the three-address code is given as input and the 8086-assembly language code is produced as output.

## Aim
To write a program using FLEX and BISON to implement the back-end of a compiler which takes three-address code (TAC) as input and generates equivalent 8086 assembly language code.

## Algorithm
1. Use FLEX to tokenize each TAC line into identifiers and the operators `= + - * / ;` passing tokens to BISON. 
2. In BISON, define a grammar for assignment statements: `id = expr ;`
3. While reducing expr:
   - On the first operand, emit `MOV AX, operand`. 
   - On '+', emit `ADD AX, operand`; on '-', emit `SUB AX, operand`. 
   - On '*', emit `MUL operand`; on '/', emit `MOV DX,0` / `MOV BX,operand` / `DIV BX`. 
4. When the full statement is reduced, emit `MOV result, AX`.
5. Repeat for every TAC statement in the input and print all generated instructions. 
6. End.

## Software Requirements
- Linux
- FLEX
- BISON/YACC
- GCC

## Files
- `backend.l`: The FLEX source code for tokenizing TAC statements.
- `backend.y`: The BISON source code implementing the 8086 assembly instructions generation.

## Compilation
```bash
flex backend.l 
bison -d backend.y
gcc lex.yy.c backend.tab.c -o backend -lfl
```

## Execution
```bash
./backend
```

## Sample Input / Output
```text
Enter TAC statements (end with Ctrl+D):
t1 = a + b; 
t2 = t1 - c; 
t3 = t2 * d; 
t4 = t3 / e; 
x = t4;

MOV AX, a 
ADD AX, b 
MOV t1, AX

MOV AX, t1 
SUB AX, c 
MOV t2, AX

MOV AX, t2 
MUL d
MOV t3, AX

MOV AX, t3 
MOV DX, 0 
MOV BX, e 
DIV BX
MOV t4, AX

MOV AX, t4 
MOV x, AX
```

## Modifications for Modern Environment
Explicitly declared `int yylex(void);` and `void yyerror(const char *s);` in the `backend.y` file to prevent warnings/errors on modern Bison and GCC environments where implicit declarations are forbidden. Changed `yyerror()` signature to match Bison standard.

## Result
Thus, the back-end of the compiler was successfully implemented using FLEX and BISON to translate three-address code into equivalent 8086 assembly language code.
