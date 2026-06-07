## Welcome to the Sudoku Solver wiki!

A pythonic multi-actor async event-driven Sudoku solver as a RI for actor patterns.

This provides a working reference implementation demonstrating FIFO queue-based actor patterns, with fully independent async actors that manage their own minimal state internally. It explores service composition with event-driven orchestration where actors are responsible for retry logic, re-enqueue and messaging other actors. It provides working examples of idempotent immutable monotonic propagation and data distribution. Orchestration happens via service startup and actor events. This demonstrates functionality via event-driven orchestration with no finite state machine, orchestration state or third party scheduling

Review the [Getting Started](https://github.com/sunlao/py_sudoku_solver/wiki/Getting-Started) for more info for Mac setup and virtual environment details.

## Why Actor Models

Discussions of actor models often start with scale mythology: millions of actors, massive concurrency, distributed runtimes, and telecom war stories.

This RI takes a different path.

It focuses on why systems become hard to operationalize:

- complexity
- composition
- state
- ownership

Actor patterns matter because they force these concerns into explicit boundaries. State has an owner. Communication happens through messages. Behavior is isolated. Coordination emerges from well-defined participants rather than hidden orchestration state.