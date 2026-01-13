# Nodes

## Script Nodes
In sciplex, nodes are equivalent to python functions. If you copy-paste the following function into the flow editor

```
def function_1(x, y):
    return x*y
```

you will see a node with two **input sockets** (the circles on the left side of a node) and one output socket (to the right). sciplex-flow automatically detects the number of inputs and outputs and represents them as sockets. Sockets represent data flows and can be connected with each other. In some cases, you want function-inputs to be represented as adjustable parameters rather than socket. Try pasting this:

```
def function_2(x, y: int=0):
    return x*y
```

The new node has only one input socket. The value of `y` can be set in the properties panel. To open that, hover over the node and click the small gear icon. As `y` had type `int`, it is now represented there with a spinbox, default value equal to the function default `0`.

Check out the code-button when hovering over the node. A code editor opens, showing you the function you just pasted. Here you can still modify it. 

## Library Nodes

The nodes we discussed so far is what we call **Script Nodes**. Those are like functions that you define within your code, i.e. you don't import them from a library. Opposite to that there are library nodes. Check out workspace / libraries, where you can see a couple of **default libraries** (data, math, machine learning, transformation, visuals). The functions present in a library are loaded, when checked, to the flow-sidebar. 

To try it, create a new file in workspace / libraries "MyLib.py" and paste the code below.

```
def SetValue(x: float=0.0):
    return x

def ComputePower(x, n: float=1.0):
    return x**n
```

when your library is checked, you will find a new section in the left sidebar of the flow editor called "MyLib". These nodes are now called **library Nodes**. You cannot modify the code of a library node within the flow, as it is defined in the librariy *.py files.

Node definitions in libraries can be made more granular using the in-built nodify decorator, which is discussed [here](https://github.com/sciplex-app/sciplex_flow/wiki/Sciplex-Built%E2%80%90ins).

# Edges

Nodes are functions, which when executed correspond to function calls. Edges connecting nodes represent data flowing from one operation to the other. To understand this, paste the code below again into your workflow.

```
def SetValue(x: float=0.0):
    return x

def ComputePower(x, n: float=1.0):
    return x**n

a = SetValue()
b = ComputePower(a)

```

Sciplex-flow now detects that `a`, the result of SetValue(), is used in the function call of ComputePower. Therefore there is an edge between the nodes.

# Flows and Python Code

## Key idea
We see above that any flow in sciplex corresponds to Python code made of function definitions, library imports and function calls. This is the key concept of sciplex. This allows you to
- Export or import python code
- Use LLM's to generate python code which you can transform directly into a flow

## Limitations
There are, however, limitations (as of Version 0). Direct assignments like `x = 42` are not transformed to a node currently in sciplex. Handling global variables requires you to use workspace variables, see this [section](https://github.com/sciplex-app/sciplex_flow/wiki/Sciplex-Built%E2%80%90ins).





