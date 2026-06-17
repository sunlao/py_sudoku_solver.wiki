![alt](https://github.com/sunlao/py_sudoku_solver/blob/main/docs/ActorOverview.svg)

## Overview

This is an opinionated way to operationalize an actor. A pure actor needs the following:

- An address used to receive messages
- A mailbox used to process messages sequentially
- Behaviors that define how messages are handled
- Locally owned state that is exclusive to the actor
- Static Data helper provides read only yml config data to Handler and Tasks

## Actor Address

- Each actor:behavior has exactly one address that is associated to exactly one API and receives exactly one message.
- A Messages is a semantically defined and validated immutable data transport object (DTO) that contains metadata and composable immutable content.
- API's are responsible for delivering messages to the mailbox by enqueuing a DTO onto the queue
- The API emits structured logs to observability service

## Mailbox

- A mailbox is operationalized by an Async non blocking fifo message queue
- Messages are enqueued by the API
- Messages are dequeued by the handler

## Handler

- Dequeue DTO's from Mailbox
- Responsible for dynamically routing valid DTO's to appropriate task
- Manages retry logic for any failed task
- Emits structured logs to observability service

## Tasks

### Director

- receives and validates DTO
- orchestrates behavior actions
- send behavior response to handler

### Behavior

Behaviors perform the following actions that are orchestrated by Controller as needed by the individual actor

- Get static data
- Get actor state
- Set actor state
- Transform DTO
  - DTO's Are immutable
  - Function Receives and validates a DTO on input
  - Creates a new DTO on output
- Send DTO to Actor API's
  - May send to API that owns behavior being processed
  - May send to API owned by different Actor  

## State Transformer

Manages ephemeral Actor State and caching

- Set Actor State by Caching a validated DTO
- Get Actor State by returning Cached DTO
