# Nodes

In sciplex, nodes are equivalent to python functions. If you copy the following function into the flow editor

```
def f(x, y):
    return x*y
```

you will see a node with two input sockets (the dots on the left side of a node) and one output socket (to the right). This is what we call an inline node, or **script node**. This is different from nodes appearing in the library sidebar on the left. Those nodes are defined in .py library files (see workspace / libraries).

# Edges

Nodes are functions, and the edges connecting them are function calls connecting outputs of some nodes to inputs of other nodes. 