# User data

When you run sciplex-flow for the first time, a directory is created in **user/sciplex/workspace**. This folder contains four subfolders:

* **files**: the data files you uploaded via the UI.
* **libraries**: library files (see [[here](https://github.com/sciplex-app/sciplex_flow/wiki/Flow-%E2%86%94-Python-Integration)](https://github.com/sciplex-app/sciplex_flow/wiki/Flow-%E2%86%94-Python-Integration))
* **icons**: icons used in libraries
* **projects**: to store flows as JSON

## Files

Here you can upload files for analysis in the workflow. For example, upload a CSV file to have it accessible in the **LoadCSV** node. In that node, however, you can always also specify absolute paths to files outside of the workspace directory.

## Libraries

Contains library files (see [[here](https://github.com/sciplex-app/sciplex_flow/wiki/Flow-%E2%86%94-Python-Integration)](https://github.com/sciplex-app/sciplex_flow/wiki/Flow-%E2%86%94-Python-Integration) and [[here](https://github.com/sciplex-app/sciplex_flow/wiki/Sciplex-Built%E2%80%90ins)](https://github.com/sciplex-app/sciplex_flow/wiki/Sciplex-Built%E2%80%90ins)). Note that default libraries are restored when you delete them upon restarting the app.

## Icons

Icons to be displayed in the nodes in the workflow. This folder allows you to upload your own icons to design custom libraries. As with libraries, icons for default libraries are restored upon restarting the app if you delete them.

## Projects

Location to save workflows as JSON files. Workflows can be saved via the toolbar in the Flow Editor.