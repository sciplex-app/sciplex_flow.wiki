sciplex-flow allows you to control how function arguments are converted to parameters in the properties panel of nodes.

# The nodify decorator and Attributes
You can import the nodify decorator in your libraries with `from sciplex import nodify`. The decorator takes the arguments:
- **icon**: filename of an icon in workspace / icons (upload new icons if you want).
- **Attributes**: an arbitrary number of Attributes. If the name of an attribute matches the name of an input argument of the function you decorate, that attribute is converted to a parameter in the properties panel.

For example, as you can see in the data.py library, the LoadCSV function is defined in this way:

```

@nodify(
    icon="csv",
    path=Attribute("filepath"),
    delimiter=Attribute("combobox", value = ',', options=[";", ","]),
    encoding = Attribute("combobox", options = ['utf-8', 'utf-8-sig', 'latin1', 'ISO-8859-1', 'cp1252', 'utf-16']),
    has_index = Attribute("combobox", value="False", options=["False", "True"])
)
def LoadCSV(
    path: str,
    delimiter: str = ",",
    encoding: str = "utf-8",
    has_index: str = "False",
) -> pd.DataFrame:
    """
    Load a CSV file.

    Args:
        path (str): The path to the CSV file.
        delimiter (str): Delimiter of the CSV file.
        encoding (str): Encoding for reading the file.
        has_index (bool): If True, the first column of your data is treated as index column.

    Returns:
        table: The loaded data.
    """
    if has_index=="True":
        index_col=0
    else:
        index_col=None
    return pd.read_csv(path, delimiter=delimiter, encoding=encoding, index_col=index_col)

```

The second argument in the decorator, `path=Attribute("filepath")`, tells nodify to convert the `path` argument of LoadCSV into a 'filepath' widget, containing a dropdown and direct access to workspace / files. `delimiter=Attribute("combobox", value = ',', options=[";", ","])` tells nodify taht `delimiter` shall be a dropdown with two options, etc. We recommend you to scan through the nodes defined in the default libraries, all possible Attributes (as of version 0) are contained there. 


## Currently available attribute types

The following is a complete list of Attributes as of version 0:
- `lineedit`: text input
- `pylineedit`: Python-style input (lists, expressions, access to globals)
- `spinbox`: integer input
- `doublespinbox`: float input
- `combobox`: dropdown
- `checkable-combobox`: dropdown with multiple selections
- `filepath`: file chooser input
- `filesave`: file chooser output
- `colorpicker`: color picker widget

## Data-dependent extractors
In some cases, you want to have e.g. a dropdown menu that depends on input data - most common column names of input data. This can be achieved with `extractors`. For example, in visuals.py in the default library:

```
@nodify(icon="barchart",
        title=Attribute("lineedit", value="Bar Plot"),
        x=Attribute("combobox", source="data", extractor="dataframe_columns_with_index"),
        y=Attribute("checkable-combobox", source="data", extractor="dataframe_columns"),
        stacked=Attribute("combobox", options=["True", "False"]),
        orientation=Attribute("combobox", options=["Vertical", "Horizontal"]),
        color=Attribute("colorpicker", value="#06E4A8")
)
def Bar(data, title: str="Bar Plot", color: str="#06E4A8", x: str=None, y: list=[], stacked: str="True", orientation: str="Vertical") -> go.Figure:
   ...
```
The two extractors of the parameters `x` and `y` are the only extractors implemented for Version 0. For example, for `x` this means that you are able to select one of the column names of the input data `data`. Node that the use of extractors requires the previous node to be executed, otherwise the widgets cannot load the options.


# Workspace / global variables
As of version 0, global variables can be set via a global disctionary, accessible through the `workspace` keyword which you can import via `from sciplex import workspace`. For example, a function

```
def set_globals():
    workspace["n"] = 20
```

defines a variable `a` accessible in all other nodes. In `pylineedit` widgets you can even access these variables in their plain form. For example, you can pass "n" as input for the `bins` attribute in the `Histogram` Node (see visuals default library). Existing global variables are accessible via the toolbar (show global variables).
