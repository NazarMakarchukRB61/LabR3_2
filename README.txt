LABORATORY WORK 3, PART 2
Nonlinear equation solving

FILES
main.c  - menu, input and selection of the method
funcs.c - assigned function, derivatives, interval checks and numerical methods
funcs.h - function prototypes with Doxygen documentation

ASSIGNED EQUATION
f(x) = 4 * (x/10 - 2)^3 - 15*x + 12 = 0

HOW TO RUN
1. Open LR3_part2.cbp in Code::Blocks.
2. Build and run the project.
3. Select 1 (bisection), 2 (chords), or 3 (compare both methods).
4. Enter the isolation interval established in Part 1.
5. Enter epsilon and the maximum number of iterations in one block.

WHEN THE ITERATION LIMIT IS REACHED
1 - Continue for another block of the same size.
2 - Continue until the required accuracy is reached.
3 - Stop and display the intermediate result.

POINTERS AND DEBUG MODE
No pointer variables or pointer parameters are used.
The debug mode and per-iteration output have been removed.
The & operator is used in scanf() calls because scanf() needs
variable addresses to store entered values.

KNOWN-ROOT TEST
The program no longer has a built-in test mode.
To test the algorithms using g(x) = x^2 - 4, temporarily replace
math_function(), derivative_function() and second_derivative_function()
in funcs.c with the corresponding expressions:
    g(x)   = x*x - 4
    g'(x)  = 2*x
    g''(x) = 2
Then run the program using interval [1; 3]. The known root is x = 2.
After testing, restore the assigned expressions above.

NOTE
The debug-mode requirement from the manual is intentionally omitted
at the user's request.
The interval [-30; -25] is only a demonstration interval. Use the
isolation interval found in Part 1 for the final work.
