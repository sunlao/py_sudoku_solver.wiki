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
#### Additional Info
### RBC
![alt](https://github.com/sunlao/py_sudoku_solver/blob/main/docs/RBCActor.svg)
#### Message Spec
- Initialize 
- Cell Update
#### Additional Info
### Specialty
![alt](https://github.com/sunlao/py_sudoku_solver/blob/main/docs/SpecialtyActor.svg)
#### Message Spec
- Initialize
#### Additional Info