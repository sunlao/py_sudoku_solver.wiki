## Overview

AI Agent Safety enforced through enforced through architecture invariants

![alt](https://github.com/sunlao/py_sudoku_solver/blob/main/docs/AIAgentActors.svg)

## RI changes for AI Agents

Controller Actor
  - issue control tokens for actor message delivery
  - associate actor behavior/process state with issued tokens
  - expose validation behavior for token checks
  - update token ledger as messages are issued, accepted, rejected, or expired

Side Effect Service
  - require valid Controller-issued tokens before executing side-effect behavior
  - reject/ignore messages without valid tokens
  - keep side effects mapped to approved actor behavior policy

Actor Container Boundary
  - enforce external constraints at the container/runtime level
  - receive only through assigned address
  - send only to approved actor addresses
  - no direct external state mutation
  - no arbitrary network/filesystem/database/API access