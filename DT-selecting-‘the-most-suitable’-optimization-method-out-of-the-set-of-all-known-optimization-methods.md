# The process of getting the DT

The suggested new way of constructing a DT approximated to the NI was approbated on doing a choice problem – selecting ‘the most suitable’ optimization method out of the set of all known optimization methods.

First, quality material on the main optimization methods has been selected. It is a book ‘Methods of Optimization’ published by one of the outstanding Russian Schools headed by Prof. F.P. Vassil’ev. This book gives a very detailed description of each method, providing a good basis for identifying common properties of optimization methods groups, as well as properties differentiating each method in its group.

In total, the resulting DT turned out to have 127 nodes (see Figs. 6 - 13). 64 leaves of which are optimization methods, i.e. solution options. The rest 63 nodes are intermediary nodes, giving their unique from root to leaf paths and showing the course of finding a solution – selecting the most suitable method (see Fig. 6).

To research and implement this DT in an intelligent DSS, the complete DT with questions at nodes was replaced by a simplified binary tree (Fig. 6). To be able to use this tree (рис. 6) for an efficient search for the best solution, as well as for the search with input without tree restructuring, it was transformed into the type with tagged nodes in increments of 20 (see Figs. 7-13).

![](http://i.imgur.com/SO2w2FO.png)
 
Figure 6: A simplified binary tree based on the complete DT to search for the optimization method out of all possible methods

![](http://i.imgur.com/xA8S6Xv.png)
 
Figure 7: A transformed DT. Leaf 1

![](http://i.imgur.com/GJlW7eR.png)
 
Figure 8: A transformed DT. Leaf 2

![](http://i.imgur.com/gVGGvNC.png)
 
Figure 9: A transformed DT. Leaf 3

![](http://i.imgur.com/RvWnUrL.png)
 
Figure 10: A transformed DT. Leaf 4

![](http://i.imgur.com/h87ejrY.png)
 
Figure 11: A transformed DT. Leaf 5

![](http://i.imgur.com/gkw1Fuz.png)
 
Figure 12: A transformed DT. Leaf 6

![](http://i.imgur.com/dntBNBU.png)
 
Figure 13: A transformed DT. Leaf 7

Such representation of the DT allows one to test it for errors in its structure and so avoid errors in making decisions. Especially, it will be important with increasing number of elements.

> _**It is obvious (Figs. 7-13) that the input of elements is connected with appearing new optimization methods, which can be added to their group of methods without breaking the structure of the whole tree. It is possible due to the structure of binary tree and the search with input. This solution can significantly increase the efficiency of intelligent decision support system and its maintenance.**_

_**This DT can be employed as an element of control at selecting a desired alternative **_(see Fig. 14), which was implemented in The Support System of Choice the Optimization Method ‘Optimel’ (see Fig. 14).

![](http://i.imgur.com/junYw6c.png)

Figure 14: The intelligent information system of choice ‘Optimel’

In Fig. 14, the suggested DT is block 11. Block 12 is a database of questions identifying properties. Block 13 is databases of answers and citations to the resources about the found solution methods and their applications to the problems of the given type.

> _**The derived intelligent DSS can be applied for choosing the most suitable optimization method without additional fitting and saturation by optimization methods, as the very tree represents a system of ideal knowledge renewable by new methods. These potential for adding methods have not been obtained or publicized yet. This is especially important for pilot studies which help explore the subject field, identify existing solution methods for the given problem and make a decision in the course of study.**_

> _**This principle of DT deriving can also be used for automating pilot studies that help identify the solution method for the problem of a definite scientific field. Here the DT represents all known solution methods for scientific problems of a definite scientific field applied for similar situations. **_

> _**To this end, for construction of the required DT the suggested rules of deriving root and intermediary nodes should be used. To construct an intelligent DSS, different implementation techniques that help structure knowledge in the above-mentioned way can be used.**_

This theory has been published in the article: _**Olga Popova 1, Dmitry Romanov2, Marina Evseeva 3 ,"A New Approximated To the Natural Intelligence Decision Tree", International Journal Of Engineering And Computer Science(IJECS), https://www.ijecs.in, Volume 5 Issue 8, August 2016, 17555-17561, DOI: 10.18535/ijecs/v5i8.22**_

### **Together we can continue to shape the tree adds the following components, which will clarify the subject area - optimization methods.**