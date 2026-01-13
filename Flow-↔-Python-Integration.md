The primary goal of sciplex-flow is to have a way that let's non-coders access Python functionalities in the most simple way. 

# Three ways to interact with Python
## Libraries
As was already described in the section on [library nodes](https://github.com/sciplex-app/sciplex_flow/wiki/Key-concepts), you can make use of functions defined in *.py files - just upload them into workspace / librares.

## Scripts
You can paste code (see [here](https://github.com/sciplex-app/sciplex_flow/wiki/Key-concepts)) into the flow or add it with the "Build from Python Code" button in the toolbar. Different functions will be parsed to individual nodes.

## Flow export to Python (beta)
The button "Export Graph as Python" in the toolbar lets you eport the flow as Python code. This is currently still in beta, but works for many cases already.

# Convert script nodes to libraries
When you right-click on a script node, you can add it to a library. You can also create a new library. When added, you will see the python function in a *.py file in workspace / libraries. Note that the names of nodes in the libraries has to stay unique. If you for example try to save a new "LoadCSV" node, it will not let you unless you deactivate the default `data.py` library in your workspace (checkbox). 