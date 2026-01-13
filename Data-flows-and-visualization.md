# Data Viewer

In many cases, you want to see the results of your computations, for example of a table you loaded, KPIs, or figures. Sciplex has automatic handlers for different data types in the frontend, accessible via the output sockets (right-click → View data). If you load tabular data with the default **LoadCSV** node, you can view the data this way to see a table. Viewing figures works similarly, but make sure your functions return the figures. Currently, Sciplex supports **Plotly** figures for viewing. To try, paste this code generating a custom monomial plot:

```python
def plot_power(p: int=1):
    import numpy as np
    import plotly.graph_objects as go
    """
    Returns a Plotly figure of f(x) = x^p for x in [-4, 4].
    """
    # x values
    x = np.linspace(-4, 4, 500)
    # y values
    y = x**p

    # Create figure
    fig = go.Figure()

    fig.add_trace(go.Scatter(
        x=x,
        y=y,
        mode='lines',
        name='f(x) = x^p',
        line=dict(color='blue', width=3)
    ))

    # Layout
    fig.update_layout(
        title=f'Plot of f(x) = x^{p}',
        xaxis_title='x',
        yaxis_title='f(x)',
        template='plotly_white'
    )

    return fig
```

When you click on **View data**, Sciplex detects the datatype and renders the result accordingly. You can also view other objects (scalars, lists, etc.).

---

# Display Nodes

If you want results embedded in your flow, you can use **display nodes**. Click on "Embed output" in the output socket context menu. A new node is created (which must be executed) to show the data within the scene. This creates thumbnails for figures and **is currently still in beta**.
