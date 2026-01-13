1) **Install**
* `pip install sciplex-flow` in your environemnt
* Execute `sciplex-flow`  ->  starts the backend (Uvicorn)2) Open the UI  
* If it does not open automatically, visit `http://localhost:8000` in your browser.


2) **Add data**
* Upload a file (e.g. csv) to workspace / data files. 


3) **Create your first flow**
* Drag in a LoadCSV flow and select your file in the properties panel (gear button on hovering over node). 
* Click execute (play button). The node should be green now - executed successfully.


4) **Visualize**
* Right-click on the node output socket and select "view data". You should see the loaded table. 
* Drag in a line plot from the visuals libraries and select what you want to plot. Execute that node and "view data" again. You should see a plot.


5) **Save & reload  **
* Save the project to the workspace; reopen it later to continue.