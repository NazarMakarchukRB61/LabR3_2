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
