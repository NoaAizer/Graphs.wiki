We implemented the graph interface in Dgraph:

The graph is a collection of nodes and edges.
We implemented the nodes and edges by the data structure – HashMap. 

DGraph function:
* Constructors: creates an empty graph and new graph all the parameters.

countE - counts the amount of edges in the graph.
countMc - counts the amount of actions taken on the graph.
_graph - HashTable with key as Integer value represents the key of a vertex and value is the pointer to the actual vertex.
edge - HashTable with node_data as key and value is a HashTable of edges with destination as key and edge_data representing the edge as value.

Methods:

getNode(int key) - return the node_data by the node_id
getEdge(int src, int dest) - return the data of the edge (src,dest), null if none
addNode(node_data n) - add a new node to the graph with the given node_data.
connect(int src, int dest, double w) - Connect an edge with weight w between node src to node dest
Collection<node_data> getV() - his method return a pointer (shallow copy) for the collection representing all the nodes in the graph
Collection<edge_data> getE(int node_id) - This method return a pointer (shallow copy) for the collection representing all the edges getting out of the given node (all the edges starting (source) at the given node).
node_data removeNode(int key) - Delete the node (with the given ID) from the graph - and removes all edges which starts or ends at this node.
removeEdge(int src, int dest) - Delete the edge from the graph.
nodeSize() - return the number of vertices (nodes) in the graph.
edgeSize() - return the number of edges (assume directional graph).
getMC() - return the Mode Count - for testing changes in the graph.
 Pages 6

Find a Page…
Home
DGraph
EdgeData
Graph_Algo
GRAPH_GUI
NodeData
Clone this wiki locally

https://github.com/ShirelIsr/Ex2_oop.wiki.git
