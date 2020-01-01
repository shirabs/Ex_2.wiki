## **[DGraph ](https://github.com/shirabs/Ex_2/blob/5e2279994e2aa3a696ba9c809f4aa72489118f24/src/dataStructure/DGraph.java#L9)**
**DGraph is calass that represents the connetions between EdgeData to DataNode.** 
![](https://upload.wikimedia.org/wikipedia/commons/e/ec/Chinespostman_1.png)
DGraph Defined like this : 
* private String type="DGraph";
* private HashMap<Integer,node_data> DataMap;
* private HashMap<Integer, HashMap<Integer, edge_data>> EdgeMap;
* private int countEdge=0;
* private int mc;
***
## Constructors

[public DGraph()](https://github.com/shirabs/Ex_2/blob/5e2279994e2aa3a696ba9c809f4aa72489118f24/src/dataStructure/DGraph.java#L17)

Empty Constructor.
***
## **Methods**
* [public node_data getNode(int key)](https://github.com/shirabs/Ex_2/blob/5e2279994e2aa3a696ba9c809f4aa72489118f24/src/dataStructure/DGraph.java#L26)

get key and return node.
* [public edge_data getEdge(int src, int dest)](https://github.com/shirabs/Ex_2/blob/5e2279994e2aa3a696ba9c809f4aa72489118f24/src/dataStructure/DGraph.java#L35)

get start and end , return EdgeData.

[public void addNode(node_data n)](https://github.com/shirabs/Ex_2/blob/5e2279994e2aa3a696ba9c809f4aa72489118f24/src/dataStructure/DGraph.java#L45)

method that add node.
* [public void connect(int src, int dest, double w)](https://github.com/shirabs/Ex_2/blob/5e2279994e2aa3a696ba9c809f4aa72489118f24/src/dataStructure/DGraph.java#L53)

This method get Src and Dest that represented by the key of the desired nodes and Weight of the edge and make a new edge in the graph.
* [public Collection<node_data> getV()](https://github.com/shirabs/Ex_2/blob/5e2279994e2aa3a696ba9c809f4aa72489118f24/src/dataStructure/DGraph.java#L77)

 This method bring the nodes collection of the graph.
* [public Collection<edge_data> getE(int node_id)](https://github.com/shirabs/Ex_2/blob/5e2279994e2aa3a696ba9c809f4aa72489118f24/src/dataStructure/DGraph.java#L83)

This method get a key of node and bring the edges collection tha connect to this node.
* [public node_data removeNode(int key)](https://github.com/shirabs/Ex_2/blob/5e2279994e2aa3a696ba9c809f4aa72489118f24/src/dataStructure/DGraph.java#L94)

This method get a key of node and delete the node and all the edges that connected it.
* [public edge_data removeEdge(int src, int dest)](https://github.com/shirabs/Ex_2/blob/5e2279994e2aa3a696ba9c809f4aa72489118f24/src/dataStructure/DGraph.java#L119)

This method get Src and Dest that represented by the key of the desired nodes and delete the edge from the graph.
* [public int nodeSize()](https://github.com/shirabs/Ex_2/blob/5e2279994e2aa3a696ba9c809f4aa72489118f24/src/dataStructure/DGraph.java#L130)

Return node size.
* [public int edgeSize()](https://github.com/shirabs/Ex_2/blob/5e2279994e2aa3a696ba9c809f4aa72489118f24/src/dataStructure/DGraph.java#L136)

Return Edge size.
* [public int getMC()](https://github.com/shirabs/Ex_2/blob/5e2279994e2aa3a696ba9c809f4aa72489118f24/src/dataStructure/DGraph.java#L141)

Return mc (number of changes on the graph).