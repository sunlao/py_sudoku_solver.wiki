## Summary
A multi-agent async event-driven Sudoku solver.

This provides a working reference implementation demonstrating FIFO queue-based actor patterns, with fully independent async agents that manage their own minimal state internally. It explores service composition with event-driven orchestration with stateless workers where actors are responsible for retry logic, re-enqueue and messaging other actors. Provides working examples of idempotent immutable monotonic propagation data distribution.

## Actors
### Game
![alt](https://github.com/sunlao/py_sudoku_solver/blob/main/docs/GameActor.svg)
#### Message Spec
- Initialize 
- Cell Update
- RBC Actor Status
#### Static information on startup
- map of board cells
- association between board cells, RBC sets and RBC Actors
- association of RBC Actors with addresses (api endpoints)
- association of Speciality Actors with addresses (api endpoints)
### RBC
![alt](https://github.com/sunlao/py_sudoku_solver/blob/main/docs/RBCActor.svg)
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
### Specialty
![alt](https://github.com/sunlao/py_sudoku_solver/blob/main/docs/SpecialtyActor.svg)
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

