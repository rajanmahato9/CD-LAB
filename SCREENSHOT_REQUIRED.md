# Screenshot Requirements

Because this system (Windows) lacks a native `flex` and `bison` installation, and WSL is not configured, the compiler code could not be automatically tested and captured.

You must run the following commands on your Linux environment and capture a screenshot for each experiment as `output.png` and save it inside the respective experiment folder.

## Experiment 1: LEX Symbol Table
```bash
cd Experiment-01-LEX-Symbol-Table
flex symtab.l
gcc lex.yy.c -o symtab -lfl
./symtab input.c
```
*(Screenshot should show the compilation commands and the token / symbol table output)*

## Experiment 2: Lexical Analyzer
```bash
cd Experiment-02-Lexical-Analyzer
flex lexer.l
gcc lex.yy.c -o lexer -lfl
./lexer iplex.c
```

## Experiment 3: Arithmetic Expression
```bash
cd Experiment-03-Arithmetic-Expression
flex art_expr.l
bison -d art_expr.y
gcc lex.yy.c art_expr.tab.c -o art_expr -lfl
./art_expr
# Provide input: a+b*c-d/e
```

## Experiment 4: Valid Variable
```bash
cd Experiment-04-Valid-Variable
flex valvar.l
bison -d valvar.y
gcc lex.yy.c valvar.tab.c -o valvar -lfl
./valvar
# Provide input: add
```

## Experiment 5: Control Structures
```bash
cd Experiment-05-Control-Structures
flex control.l
bison -d control.y
gcc lex.yy.c control.tab.c -o control -lfl
./control
# Provide input: if (x < 5) { y = 10; }
```

## Experiment 6: Calculator
```bash
cd Experiment-06-Calculator
flex cal.l
bison -d cal.y
gcc lex.yy.c cal.tab.c -o calc -lfl
./calc
# Provide input: 2+2
```

## Experiment 7: Three Address Code
```bash
cd Experiment-07-Three-Address-Code
flex tac.l
bison -d tac.y
gcc tac.tab.c lex.yy.c -o tac -lfl
./tac
# Provide input: a = b + c * d
```

## Experiment 8: Type Checking
```bash
cd Experiment-08-Type-Checking
flex typecheck.l
bison -d typecheck.y
gcc lex.yy.c typecheck.tab.c -o typecheck -lfl
./typecheck
# Provide input: int a; int b; int c; a = b * c;
```

## Experiment 9: Code Optimization
```bash
cd Experiment-09-Code-Optimization
flex optimize.l
bison -d optimize.y
gcc lex.yy.c optimize.tab.c -o optimize -lfl
./optimize
# Provide inputs: a = 2 + 4; b = d * 1; c = s * 2; (Press Ctrl+D)
```

## Experiment 10: 8086 Backend
```bash
cd Experiment-10-8086-Backend
flex backend.l
bison -d backend.y
gcc lex.yy.c backend.tab.c -o backend -lfl
./backend
# Provide inputs: t1 = a + b; t2 = t1 - c; t3 = t2 * d; t4 = t3 / e; x = t4; (Press Ctrl+D)
```
