# Nodes

## Script Nodes

In sciplex, nodes are equivalent to Python functions. If you copy and paste the following function into the flow editor:

```python
def function_1(x, y):
    return x*y
```

you will see a node with two **input sockets** (the circles on the left side of a node) and one output socket (on the right).
sciplex-flow automatically detects the number of inputs and outputs and represents them as sockets.

Sockets represent data flows and can be connected with each other. In some cases, you may want function inputs to be represented as adjustable parameters rather than sockets. Try pasting this instead:

```python
def function_2(x, y: int = 0):
    return x*y
```

The new node has only one input socket. The value of `y` can be set in the properties panel. To open it, hover over the node and click the small gear icon. Since `y` has type `int`, it is represented with a spinbox, with a default value equal to the function default (`0`).

Check out the **code button** when hovering over the node. A code editor opens, showing the function you just pasted. You can still modify it there.

---

## Library Nodes

The nodes discussed so far are what we call **Script Nodes**. These are functions that you define directly in the flow editor, i.e. they are not imported from a library.

In contrast, there are **Library Nodes**. Check out `workspace/libraries`, where you can see several **default libraries** (`data`, `math`, `machine learning`, `transformation`, `visuals`).
The functions contained in a library are loaded into the flow sidebar when the library is checked.

To try this, create a new file in `workspace/libraries` called `MyLib.py` and paste the following code:

```python
def SetValue(x: float = 0.0):
    return x

def ComputePower(x, n: float = 1.0):
    return x**n
```

When your library is checked, you will find a new section in the left sidebar of the flow editor called **MyLib**. The nodes defined there are now **Library Nodes**.

You cannot modify the code of a library node within the flow editor, as it is defined in the library `.py` files.

Node definitions in libraries can be made more granular using the built-in `nodify` decorator, which is discussed [[here](https://github.com/sciplex-app/sciplex_flow/wiki/Sciplex-Built%E2%80%90ins)](https://github.com/sciplex-app/sciplex_flow/wiki/Sciplex-Built%E2%80%90ins).

---

# Edges

Nodes are functions, which, when executed, correspond to function calls.
Edges connecting nodes represent data flowing from one operation to another.

To see this in action, paste the following code into your workflow:

```python
def SetValue(x: float = 0.0):
    return x

def ComputePower(x, n: float = 1.0):
    return x**n

a = SetValue()
b = ComputePower(a)
```

sciplex-flow detects that `a`, the result of `SetValue()`, is used as an argument in the call to `ComputePower()`. Therefore, an edge is created between the corresponding nodes.

---

# Flows and Python Code

## Key idea

As shown above, any flow in sciplex corresponds to Python code consisting of function definitions, library imports, and function calls. This is the key concept of sciplex.

This allows you to:

* Export or import Python code
* Use LLMs to generate Python code that can be transformed directly into a flow

## Limitations

There are, however, some limitations (as of version 0).
Direct assignments such as `x = 42` are currently not transformed into nodes. Handling global variables requires the use of workspace variables; see this [[section](https://github.com/sciplex-app/sciplex_flow/wiki/Sciplex-Built%E2%80%90ins)](https://github.com/sciplex-app/sciplex_flow/wiki/Sciplex-Built%E2%80%90ins).