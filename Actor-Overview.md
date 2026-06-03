![alt](https://github.com/sunlao/py_sudoku_solver/blob/main/docs/ActorOverview.svg)

This is an opinionated way to operationalize an actor.

A pure actor needs the following:

- Address to receive messages
- A mailbox to sequentially process 
- Behaviors that are associated to every process
- Locally owned state that exclusive to the actor 

In this RI the actor is operationalized with an API service for to make the actor addressable. It provides a workflow to facilitate observability and solve common problems like retry logic. The behavior can change state in a in memory redis state and has the ability to call any actor including it self when done. 