![alt](https://github.com/sunlao/py_sudoku_solver/blob/main/docs/ActorOverview.svg)

## Overview 

This is an opinionated way to operationalize an actor. A pure actor needs the following:

- An address used to receive messages
- A mailbox used to process messages sequentially
- Behaviors that define how messages are handled
- Locally owned state that is exclusive to the actor

In this RI, an actor is operationalized with an API service that makes the actor addressable. It also provides a workflow for observability and solves common operational concerns such as retry logic.

Behaviors can change actor-owned state stored in Redis. When processing is complete, an actor can send messages to any actor, including itself.

## Adress