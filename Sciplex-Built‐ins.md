sciplex-flow allows you to control how function arguments are converted to parameters in the properties panel of nodes.

# The nodify decorator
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

The second argument in the decorator, `path=Attribute("filepath")`, tells nodify to convert the `path` argument of LoadCSV into a 'filepath' widget, containing a dropdown and direct access to workspace / files. `delimiter=Attribute("combobox", value = ',', options=[";", ","])` tells nodify taht `delimiter` shall be a dropdown with two options, etc.

# Attributes


# Workspace / global variables


tbd
