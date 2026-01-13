## Quickstart

### 1️ **Install**

- Run `pip install sciplex-flow` in your python environment (Python 3.11+ is required)
- Execute `sciplex-flow` → starts the backend (Uvicorn)

**Open the UI**
- If it does not open automatically, visit `http://localhost:8000` in your browser

---

### 2️ **Add data**

- Upload a file (e.g. CSV) to `workspace/data-files`

---

### 3️ **Create your first flow**

- Drag in a **LoadCSV** node and select your file in the properties panel (click the gear icon when hovering over the node)
- Click **Execute** (play button)
- The node should turn **green**, indicating successful execution

---

### 4️ **Visualize**

- Right-click on the node’s output socket and select **View data** → you should see the loaded table
- Drag in a **Line Plot** node from the **Visuals** library  
- Select the columns you want to plot in the properties panel and execute the node
- Use **View data** again to see the plot

---

### 5️ **Save & reload**

- Save the project to the workspace  
- Reopen it later to continue working
