![alt](https://github.com/sunlao/py_sudoku_solver/blob/main/docs/ActorOverview.svg)

## Overview 

This is an opinionated way to operationalize an actor. A pure actor needs the following:

- An address used to receive messages
- A mailbox used to process messages sequentially
- Behaviors that define how messages are handled
- Locally owned state that is exclusive to the actor

In this RI, an actor is operationalized with an API service that makes the actor addressable. It also provides a workflow for observability and solves common operational concerns such as retry logic.

Behaviors can change actor-owned state stored in Redis. When processing is complete, an actor can send messages to any actor, including itself.

## Actor Address

- One API per unique message that takes a semantically defined and validated immutable data transport object (DTO).
- puts message in the mailbox by enqueuing DTO onto queue
- emits structured logs to observability service 

## Mailbox

- Async non blocking fifo message queue
- DTO is enqueued by API   
- DTO is dequeued by handler

## Handler

- Dequeues DTO from Mailbox
- responsible for routing valid DTO's to appropriate task
- manages retry logic for any failed task
- emits structured logs to observability service 

## Tasks

### Controller 

- receives and validates DTO 
- orchestrates behavior actions
- send response to handler

### Behavior

Behaviors allow the following actions that are orchestrated by Controller as needed by the individual actor

- Get static data 
- Get actor state
- Set actor state
- Transform DTO
  - Receives and validates a DTO
  - Creates a new DTO
- Call API's to send DTO 
  - May call API owned by Actor
  - May call API owned by different Actor  

## State Transformer

Manages Actor State and caching

- Set Actor State by Caching a validated DTO
- Get Actor State by returning Cached DTO