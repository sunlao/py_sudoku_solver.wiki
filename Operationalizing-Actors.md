![alt](https://github.com/sunlao/py_sudoku_solver/blob/main/docs/Operationalizing.svg)

This RI introduces opinions about how to operationalized an Actor-Model by creating a hierarchy for actors and introducing an actor like shape to administer the platform that a support engineer can interact with.

## Domain Actor Hierarchy

- Controller - Actor Lifespan
- Actors - Task implementation 

## Administrator

- Internally it follows a similar pattern to an actor
- Behaviors are strictly focused on aggregating actor health and support information
  - Does Not participate in domain logic
  - reusable across any actor domain 
- Violates actor purity by being providing API's and visualizations to Support engineers.
