![Screenshot 2024-04-29 024235](https://github.com/lukkn/rocket_gui/assets/70594133/e432c979-6572-44b5-91d5-9b4ced92d00d)
Displays sensor data at 20Hz. Table and graphs scroll independently. Raw data from MoTE is processed based on units before display.

DATA IN IMAGE IS MEANT FOR ILLUSTRATION PURPOSES ONLY, DO NOT USE AS INDICATOR FOR REASONABLE DATA RANGE. 

## Buttons
![sensor_page_buttons](https://github.com/lukkn/rocket_gui/assets/70594133/553654e2-9db0-4b9a-b613-c214d94f4cc9)
Use the table button (top) to hide or display the table (may be helpful when splitting windows). 
Use the '+' button to add a new empty graph to the page. Newer graphs are displayed lower on the page.

## Data Table
![sensor_table](https://github.com/lukkn/rocket_gui/assets/70594133/30b9904c-d8ce-4805-a4cd-87557dba6037)
Displays sensor data. The 'tare' button sets the most recent data point as 0, and will be reflected on the graph.  

## Graphs
![sensor_graph](https://github.com/lukkn/rocket_gui/assets/70594133/4e07c215-e991-40db-9f83-f324de47cb43)
Use the checkboxes to control which sensor data are plotted. Different graphs operate independently from each other, and the same sensor data can be plotted on multiple graphs. Plots up to 15 seconds of most recent data (300 data points). The scale auto-adjusts based on current displayed data (ranges between 110% of max value and 90% of min value). There are 20 pre-defined colors available for different lines, and colors will repeat if number of sensors exceed 20. Use the 'x' button on the top right to remove unwanted graphs. 



