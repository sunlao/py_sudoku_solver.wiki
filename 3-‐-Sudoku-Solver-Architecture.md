# Overview

This is a pragmatic Pythonic actor implementation that makes an intentional deployment compromise to run all actors in one containerized API service.

The same actor model could be deployed as one container per actor, or subset of actors in a container, depending on deployment preference.

Messages and state are always logically partitioned by actor:behavior even when the actors are co-located.

![alt](https://github.com/sunlao/py_sudoku_solver/blob/main/docs/diagrams/PythonArchitecture.svg)
