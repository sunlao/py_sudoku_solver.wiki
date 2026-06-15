# Overview

This is a pragmatic Pythonic actor implementation that makes an intentional deployment compromise to runs all actors in one containerized API service.

The same actor model could be deployed as one container per actor, or as a collection of actors per container, depending on deployment preference.

In the current PSS topology, actor behavior remains logically partitioned by message type and actor behavior address even though the runtime is co-located.

![alt](https://github.com/sunlao/py_sudoku_solver/blob/main/docs/PythonArchitecture.svg)

