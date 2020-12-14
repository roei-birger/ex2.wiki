**Node:**<br />
*The node_data interface is implemented in NodeData class:*<br />
This class represents the set of operations applicable on a  node (vertex) in a (directional) weighted graph.<br />
Each node has a unique id number and location in the graph. <br />

**Edge:**<br />
*The edge_data interface is implemented in EdgeNode class:*<br />
This class represents the set of operations applicable on a directional edge with source and destination nodes in a (directional) weighted graph.<br />
Each edge has a source and destenation nodes and weight.<br />
The edge weight represents the cost of arrival from the source vertex to the destination vertex.<br />
*There is no option to have a negative edge weight and an edge from a vertex to itself.*


**Graph:**<br />
*The directed_weighted_graph interface is implemented in DWGraph_DS:*<br />
 This class represents a directional weighted graph.<br />

 The nodes and edges are implemented in a data structure - HashMap.<br />
 There are functions for adding/removing nodes and edges, obtaining lists of nodes and edges, <br />
 obtaining the amount of nodes/edges that are in the diagram and obtaining the amount of actions done on the graph (saved as MC).
  
 **myWay:**<br />
  This class represents a support object for the "shortestPath" method,
  at the "shortestPathDist" method the graph is tested to find the shortest
  path between vertices.<br />
 Each vertex found in this way is preserved
  by this object in order to know which vertex was "his parent"
  on the way and what is the weight of the edge between them.
 
 