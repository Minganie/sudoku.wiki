##Basic Data Structures (done)
Classes:
* grid  
  A sudoku grid mostly contains a vector of squares. It also contains three vectors of pointers to all the squares in each row, column and "nonadrant" (3x3 blocks, but 3x3 is not a valid variable name... Since there are nine 'quadrants', I called them nonadrants).
* square  
  A square represents a square in the sudoku grid. It can hold one or more value (will be useful later for user-made "pencil marks"), a set of numbers between 1 and 9 inclusively.
* nonasquare  
  A nonasquare is a vector of nine square pointers representing either a row, a column or a nonadrant. This was only to simplify code logic when the frequent need to iterate through either of these things arose.

##Compatible (done)
The backtracking algorithm requires a way to check that a sudoku grid is valid, i.e. all the constraints are satisfied. This means that each row, column and nonadrant contains each digit [1-9] at most once.
##Choosing the next variable (working on this)
One of the general heuristics of the backtracking algorithm consists of choosing the next variable to assign judiciously.
###Minimum remaining value (working on this)
The first criteria to choose which square to assign a value to is to pick the one with the smallest number of remaining possibilities.
###Degree heuristic (done)
The second criteria, used if the previous criteria yields more than one square with an equal score, is to pick the one sharing the most constraints with unassigned squares. In our case, the square with the most unassigned squares amongst his 'neighbours' (squares on the same row, column or nonadrant).
##Value heuristic (not started)
Once the next square to assign has been chosen, the digit to assign must be chosen as well. The best value is the one that invalidates the less possibilities for the square's neighbours.
##Inference heuristic: AC3 (not started)
Once a value is assigned, this has consequences on the square's neighbours. The arc consistency heuristic is a way to eliminate as many possible digits as it can to simplify the problem and detect impossible assignations as early as possible.
##Backtrack (not started)
The backtracking algorithm uses all the previous functions to assign a digit to a square, then simplify the problem, and so on, until either an invalid grid is obtained, or a solution is found. In the first case, the algorithm _backtracks_ one assignation, scratching that possibility, and tries again with another.