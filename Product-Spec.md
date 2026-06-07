## Summary
A multi-actor async event-driven Sudoku solver.

This provides a working reference implementation demonstrating FIFO queue-based actor patterns, with fully independent async actors that manage their own minimal state internally. It explores service composition with event-driven orchestration where actors are responsible for retry logic, re-enqueue and messaging other actors. Provides working examples of idempotent immutable monotonic propagation and data distribution.

## Actors
### Controller
![alt](https://github.com/sunlao/py_sudoku_solver/blob/main/docs/ControllerActor.svg)
#### Description
The Controller manages the sudoku solver actor's lifecycle.
#### Message Spec
- Startup
- RBC Actor Status
- Process update
#### Static information on startup
association between actors and address
association between actors, processes and healthy state
### Game
![alt](https://github.com/sunlao/py_sudoku_solver/blob/main/docs/GameActor.svg)
#### Description
The Game actor manages the game lifecycle and initializes RBC and Board actors.
#### Message Spec
- Start Gagem 
- Cell Update
#### Static information on startup
- controller address
### RBC
![alt](https://github.com/sunlao/py_sudoku_solver/blob/main/docs/RBCActor.svg)
#### Description
The RBC actor manages one row, box, or column set.
#### Message Spec
- Initialize 
- Cell Update
#### Algorithms
- Naked Single
- Hidden Single
- Naked Pair
- Hidden Pair
- Naked Triple
- Hidden Triple
#### Static information on startup
- association of RBC set to shared cells with other RBC Actors
- controller address
### Board
![alt](https://github.com/sunlao/py_sudoku_solver/blob/main/docs/BoardActor.svg)
#### Description
The Board actor manages the board and runs algorithms that require board-level visibility.
#### Message Spec
- Initialize
#### Algorithms
- X-Wing
- Swordfish
- Jellyfish
- YWing
- XYZ-Wing
- Simple Coloring
- Multi-Coloring
- XY-Chain
- Forcing Chains
- Unique Rectangle
- Pointing Pair / Pointing Triple
- Box-Line Reduction
#### Static information on startup
- controller address

