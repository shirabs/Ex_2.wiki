# **[NodeData](https://github.com/shirabs/Ex_2/blob/5e2279994e2aa3a696ba9c809f4aa72489118f24/src/dataStructure/NodeData.java#L7)**
**Represents node in graph :**
![](https://i0.wp.com/ai-blog.co.il/wp-content/uploads/2019/03/1-5.png?resize=300%2C354&ssl=1)
***

* private String type="NodeData"
* private Point3D location;
* private int key;
* private double weight;
* private int tag;
* private String info;
* public static int id=1;
***
## **Constructors**
* [public NodeData()](https://github.com/shirabs/Ex_2/blob/1c01a1d5fe1aefea94934e3b47532f6d63387013/src/dataStructure/NodeData.java#L17)

Empty Constructor.
* [public NodeData(Point3D locat)](https://github.com/shirabs/Ex_2/blob/1c01a1d5fe1aefea94934e3b47532f6d63387013/src/dataStructure/NodeData.java#L26)

Constructor that get Point 3D(X,Y,Z).
***
## **Methods**
* [public int getKey()](https://github.com/shirabs/Ex_2/blob/1c01a1d5fe1aefea94934e3b47532f6d63387013/src/dataStructure/NodeData.java#L38)

Return key
* [public Point3D getLocation() ](https://github.com/shirabs/Ex_2/blob/1c01a1d5fe1aefea94934e3b47532f6d63387013/src/dataStructure/NodeData.java#L43)

Return Location of Point 3D.
* [public void setLocation(Point3D p)](https://github.com/shirabs/Ex_2/blob/1c01a1d5fe1aefea94934e3b47532f6d63387013/src/dataStructure/NodeData.java#L48)

Create new 3D Point.
* [public double getWeight()](https://github.com/shirabs/Ex_2/blob/1c01a1d5fe1aefea94934e3b47532f6d63387013/src/dataStructure/NodeData.java#L53)

Return the wight of node.
* [public void setWeight(double w)](https://github.com/shirabs/Ex_2/blob/5e2279994e2aa3a696ba9c809f4aa72489118f24/src/dataStructure/NodeData.java#L58)

Set the wight of node.
* [public String getInfo()](https://github.com/shirabs/Ex_2/blob/5e2279994e2aa3a696ba9c809f4aa72489118f24/src/dataStructure/NodeData.java#L63)

Return String of node. 
* [public void setInfo(String s)](https://github.com/shirabs/Ex_2/blob/5e2279994e2aa3a696ba9c809f4aa72489118f24/src/dataStructure/NodeData.java#L68)

Set string of node.
* [public int getTag()](https://github.com/shirabs/Ex_2/blob/5e2279994e2aa3a696ba9c809f4aa72489118f24/src/dataStructure/NodeData.java#L73)

Return the color of the node.
* [public void setTag(int t) ](https://github.com/shirabs/Ex_2/blob/5e2279994e2aa3a696ba9c809f4aa72489118f24/src/dataStructure/NodeData.java#L78)

Set the color of the node.
* [public String toString()](https://github.com/shirabs/Ex_2/blob/5e2279994e2aa3a696ba9c809f4aa72489118f24/src/dataStructure/NodeData.java#L84)

Return String of key , location , tag , whight.
***
