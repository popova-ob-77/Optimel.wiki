# A New Approximated To the Natural Intelligence Decision Tree

To improve the efficiency of Data Mining only one type of DT used to be constructed, which contains all ideal decisions for all possible situations. Thus, it does not cover other inefficient, non-productive and other cases.

In this case, the set of ‘the most effective’ decisions 

![](http://i.imgur.com/TxtPOPA.png)
 
will be the leaves of such DT, where ![](http://i.imgur.com/ED8TwSA.png)  is the set of the most correct cognitive representations of all situations with the only right and ‘most suitable’ decisions. Each correct cognitive situation representation has its ‘most efficient’ decision, e.g. 

![](http://i.imgur.com/89C83fV.png)
 
Thus, all tree paths, from root to leaves, are the most correct representations of all situations, where the number of decisions equals the number of known situations and the number of all possible paths from its root to each leaf. The introduction of new elements into this tree is possible only on condition of appearing new, ‘ideal’, solution methods to completely new situations.

This DT differs from the previously known one in the fact that for each DT there used to be a set of cognitive representations of one situation   among which only one was correct and became the solution to the objective function Y. The DT fitting and completion by new, more accurate, solutions took place in the course of the analysis of that situation.
The individual cognitive ‘power’ of situation representation depends on many factors, such as: experience, amount of knowledge acquired from learning, the ‘force/power’ of NI, the research of which has started recently; therefore, this approach has been unknown before. Methods of intelligence enhancement have appeared recently, as well as external ways of the NI enhancement, becoming more and more popular. Yet, they still have not been integrated in Data Mining, nor intelligent DSSs and other ITs.

Therefore, the situation model was usually described by different cases of cognitive perception from the worst to the best, where the latter corresponded to the individual subjective experience, which in reality was not the best and needed different fitting algorithms. The model was described as part of the standard idea of artificial intelligence which was not approximated to the NI, but succeeded in doing well-formalized problems by the known mathematical methods. The situation data are presented in massifs, binary relations, graphs, neural networks, demanding various algorithms operating great volumes of data.

So, any situation can be described by different people by a certain set   where various combinations of input elements describing this situation are possible. These combinations can differ in values, different sequences of input elements, and their numbers. Another option can be, when some input data are split into their component parts which in turn can differ in sequence and values.

Shall we consider one of such situations:

![](http://i.imgur.com/TsORxpw.png)
 
If the NI had to deal with such situation, out of many cases it would memorise only the one that corresponded to the best cognitive representation. As well as it would memorise one right solution corresponding to that situation to apply it when facing similar situations. In the course of life, the number of right solutions is growing and forming experience where the best cognitive representations are mainly stored.

Obviously, the most experienced individual, expert, is the one whose NI has accumulated the biggest number of right solutions for different situations which it can use at any moment infallibly. They may represent a special value if a person seeks a solution, not a way out of the situation he/she marred himself/herself by making a wrong decision. In this case, one has to remember the whole experience and all solutions – both good and bad.

This new way of deriving DTs adopts another approach to situation modeling. The DT uses cognitive representations of the most experienced expert where each situation is instantly solved by ‘ad hoc most suitable’ tool. This approach leads to an optimal DT which is easily interpreted.

Moreover, this approach visualizes very well all knowledge available to the most experienced expert at one tree. This corresponds to the most productive way of information structuring and knowledge representation employed by the NI (Urok 3. Strukturirovanie informacii, 2016). This approach is known and applied as a technique which improves cognitive abilities of the NI and allows it to structure acquired knowledge precisely.

This new DT adopts its own rules of deriving root, intermediary nodes and leaves, different from the known ones. These rules have been developed Popova, Popov and Klitschko.

**Rule 1:** _If the scientific and technical progress (STP) made the object of study change its n property to n + 1property (see Fig. 1), the question ‘Is it a problem with n property?’ will be the root of question-answer binary tree (see Fig. 2)._

When a new root of the tree is derived (see Fig. 3), the old root is considered to be an intermediary node.

![](http://i.imgur.com/0H1vyPz.png)
 
Figure 1: The change of ratio of scientific problem volume to the knowledge from the field of knowledge when the object main property n is replaced by n + 1

![](http://i.imgur.com/uTZ617o.png) 

Figure 2: The deriving of the root of question-answer binary tree

![](http://i.imgur.com/wkhAOcI.png)
 
Figure 3: The deriving of new root of question-answer binary tree

**Rule 2:** _With the help of Rule 1, each knowledge field is split into two parts until in each part there is only one group of knowledge united by one common property (see Fig. 4). Each identified root here is an intermediary node of question-answer binary tree, except the one with the main property of the first part. It is the root of question-answer binary tree._

![](http://i.imgur.com/fLy0tK8.png)
 
Figure 4: Property identification n1, …, nm, dividing ΔЗ into m groups of methods – Group 1, …, Group m-1 and Group m in chronological order influenced by the STP

**Rule 3:** _With the help of Rule 1, each knowledge group is split into two parts so as the second part would have only one piece of knowledge. The first part is divided into parts until each part has only one piece of knowledge. The identified root of each first part will be an intermediary node of question-answer binary tree, the split knowledge – the leaves of this tree. The knowledge should go down gradually from more complex to less complex in levels (see Fig. 5)._
 
![](http://i.imgur.com/Pxk0lZ8.png)

Figure 5: Property identification a1, a2, …, an, dividing a group of methods with property n0 into methods going from more to less complex

The above-mentioned rules reflect an algorithm of constructing the DT (Popova), if they are consecutively applied for deriving all intermediary nodes and leaves.

The structure of this DT makes it possible not only to store knowledge, but search for a solution, following the tree, answering the questions that help to form the correct cognitive representation of the current situation. In such tree, situations of one type are represented by the correspondent set of properties ![](http://i.imgur.com/JNwiTZf.png), i.e. by the sequence of questions resulting in one correct answer – ‘the most suitable’ solution.

> _**The suggested tree is different from others in the fact that at intermediary nodes there are questions (attributes) containing complex properties (not necessarily numerical), separating a group of solutions from the whole set of all solutions.**_ 

> _**This tree does not have ‘branches’ and its attributes do not have information values as the general approach has changed. Each question has only two answers ‘yes’ and ‘no’ the choice of which makes a transition to the next level. This means that each node at splitting produces only two descendants. Such split is characteristic of natural structuring.**_

> Such tree refers to binary trees. Among all known algorithms of DT construction, CART (Classification and Regression Tree) algorithm is the closest to the suggested. It is used to obtain a dichotomic classification model, as well as for solving classification and regression problems.

This theory has been published in the article:
_**Olga Popova 1, Dmitry Romanov2, Marina Evseeva 3 ,"A New Approximated To the Natural Intelligence Decision Tree", International Journal Of Engineering And Computer Science(IJECS), https://www.ijecs.in, Volume 5 Issue 8, August 2016, 17555-17561, DOI: 10.18535/ijecs/v5i8.22**_