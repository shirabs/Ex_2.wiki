## [EdgeData](https://github.com/shirabs/Ex_2/blob/1c01a1d5fe1aefea94934e3b47532f6d63387013/src/dataStructure/EdgeData.java#L5)

![](http://jwilson.coe.uga.edu/EMAT6680Su07/Gilbert/EMAT%206690/Viviani%27s%20Theorem/Pic1.gif)

This class represents edge wihth:
* private int src - start
* private int dest - end
* private String info - string
* private double weight- wight
* private int tag- color (white , grey , black)

***

# **Constructors**
* [public EdgeData(int start,int end,double w)](https://github.com/shirabs/Ex_2/blob/1c01a1d5fe1aefea94934e3b47532f6d63387013/src/dataStructure/EdgeData.java#L17)

Regulr constructor that get start , end , wight.

* [public EdgeData(EdgeData e)](https://github.com/shirabs/Ex_2/blob/1c01a1d5fe1aefea94934e3b47532f6d63387013/src/dataStructure/EdgeData.java#L26)

Copy constructor.

* [public EdgeData(int start,int end,double w,String s)](https://github.com/shirabs/Ex_2/blob/1c01a1d5fe1aefea94934e3b47532f6d63387013/src/dataStructure/EdgeData.java#L35)

Constructor that get string.

# **Methods**

* [public int getSrc()](https://github.com/shirabs/Ex_2/blob/1c01a1d5fe1aefea94934e3b47532f6d63387013/src/dataStructure/EdgeData.java#L47) 

Return the start of the edge.

* [public int getDest() ](https://github.com/shirabs/Ex_2/blob/1c01a1d5fe1aefea94934e3b47532f6d63387013/src/dataStructure/EdgeData.java#L53)

Return the end of the edge.

* [public double getWeight()](https://github.com/shirabs/Ex_2/blob/1c01a1d5fe1aefea94934e3b47532f6d63387013/src/dataStructure/EdgeData.java#L59)

Return the wight of the edge.

* [public String getInfo()](https://github.com/shirabs/Ex_2/blob/1c01a1d5fe1aefea94934e3b47532f6d63387013/src/dataStructure/EdgeData.java#L65)

Return string info.

* [public void setInfo(String s)](https://github.com/shirabs/Ex_2/blob/1c01a1d5fe1aefea94934e3b47532f6d63387013/src/dataStructure/EdgeData.java#L70) 

Set the String info.

* [public int getTag()](https://github.com/shirabs/Ex_2/blob/1c01a1d5fe1aefea94934e3b47532f6d63387013/src/dataStructure/EdgeData.java#L75)

Return the color. 

* [public void setTag(int t)](https://github.com/shirabs/Ex_2/blob/1c01a1d5fe1aefea94934e3b47532f6d63387013/src/dataStructure/EdgeData.java#L80) 

Set the color.
* [public String toString()](https://github.com/shirabs/Ex_2/blob/1c01a1d5fe1aefea94934e3b47532f6d63387013/src/dataStructure/EdgeData.java#L84) 

Return string of start , and , wight.


	
