# C Lab: Lists & Stacks ADT

## Project Overview
This is a C programming lab assignment focused on implementing Abstract Data Types (ADTs) — specifically Lists and Stacks. Students implement functions in `exercises.c` and run `bash test.sh` to compile and test their work.

## Project Structure
- `exercises.c` — Student implementation file (main file to edit)
- `arraylist.h` / `arraylist.c` — List ADT implementation
- `stack.h` — Stack ADT (wrapper around List)
- `test.c` — Test suite
- `test.sh` — Build and test script (compiles with gcc, runs tests, logs results, handles git commits)
- `log` — Records compilation results and scores

## Build & Run
- Compile: `gcc -g test.c -Wall -Werror -o a.out`
- Run tests: `bash test.sh`
- Or use the "Run Tests" workflow in Replit

## Exercises (in exercises.c)
1. `crea_lista()` — Create a list populated with integers 1–10
2. `sumaLista(List *L)` — Return the sum of all elements in a list
3. `eliminaElementos(List *L, int elem)` — Remove all instances of an integer from a list
4. `copia_pila(Stack *P1, Stack *P2)` — Copy elements from one stack to another preserving order
5. `parentesisBalanceados(char *cadena)` — Check if a string has balanced parentheses/brackets/braces

## Language & Tools
- Language: C
- Compiler: gcc (GCC 14.3.0)
- No package manager or external dependencies
