
Plainion.GraphViz provides a MVVM graph visualiztion library.

Plainion.GraphViz.Viewer uses this library and additional Prism modules to allow browsing of 
complex directed graphs. As graph rendering engine http://www.graphviz.org/ is used.


## Installation

Just download the release and unzip. Then either copy Plainion.GraphViz.Viewer.xaml to the location where you have your graph files or edit the one from the release and adjust the "DotToolsPath" to the bin directory of your local GraphViz installation.
 (if you dont have GraphViz installed yet - download it from: http://www.graphviz.org/)

## Usage

- open a graph file (supported formats are selectable from open dialog) 
- use search edit box to fast navigate to nodes 
- use mouse wheel and right mouse button drag for zoom 
- use left mouse button for pan 
- use context menu on nodes to hide certain nodes or visualize only sub graphs 
- use "filter" dialog to filter the graph based on regex


![](/ronin4net/Plainion.GraphViz/wiki/Screenshots/Viewer-main.png)

![](/ronin4net/Plainion.GraphViz/wiki/Screenshots/Viewer-filter.png)

![](/ronin4net/Plainion.GraphViz/wiki/Screenshots/Viewer-context.png)



