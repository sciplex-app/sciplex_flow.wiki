The primary goal of sciplex-flow is to provide a way for non-coders to access Python functionalities in the simplest way.

# Three ways to interact with Python

## Libraries

As already described in the section on [Library Nodes](https://github.com/sciplex-app/sciplex_flow/wiki/Key-concepts), you can make use of functions defined in `*.py` files—simply upload them into `workspace/libraries`. You can also define helper files, starting with an underscore. You can import functions from helper files to call them in your library nodes, but those helper files are not selectable as library for the library sidebar. Use helper libraries to define e.g. custom classes called from your libraries (as is done in the default library).

## Scripts

You can paste code (see [here](https://github.com/sciplex-app/sciplex_flow/wiki/Key-concepts)) into the flow editor or add it using the **Build from Python Code** button in the toolbar. Different functions will be parsed into individual nodes.

## Flow export to Python (beta)

The **Export Graph as Python** button in the toolbar lets you export the flow as Python code. This feature is currently still in beta, but it works in many cases.

# Convert Script Nodes to Libraries

When you right-click on a script node, you can add it to a library. You can also create a new library. Once added, you will see the Python function in a `*.py` file in `workspace/libraries`.

Note that the names of nodes in libraries must remain unique. For example, if you try to save a new "LoadCSV" node, it will not allow it unless you deactivate the default `data.py` library in your workspace (checkbox).