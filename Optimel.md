We used for building Optimel software product the freely available **Lazarus 1.6.0** - free cross-platform IDE, using a free compiler Free Pascal. The development environment is very similar and supports Delphi projects. Is used under license - GNU General Public License, GNU Lesser General Public License.

![](http://i.imgur.com/3uIfv1h.png)

The tree structure is described in the code as follows:

![](http://i.imgur.com/3PA4AMY.png)

![](http://i.imgur.com/lcOn4Cx.png)

First, click the button "**Load binary tree of questions-answer system**" .

After that,  will be loaded in the block of management the structure of decision-making tree received by Popova, Popov and Romanov.

![](http://i.imgur.com/D5gTmeV.png)

...

![](http://i.imgur.com/mobeYmR.png)

After this will appear a **block of working part of dialog 2** (RadioGroup1 - answer choise option & ToggleBox2 - Ok; Memo3), that make the move by a tree, in response to the current question.

![](http://i.imgur.com/1RcBFGo.png)

The program code of button "**Ok**" (ToggleBox2), manage the transition of the tree:

![](http://i.imgur.com/GmNFFo1.png)

TogglBox4 button (**Back to the first question**) appears after finish the current search "most appropriate" method of optimization. It helps to go to the root of the question, which start the search anew.

![](http://i.imgur.com/FiDZADC.png)

See the program code for this button below:

![](http://i.imgur.com/u79JpRp.png)

In the Edit3 reflected all the questions and method for each new solutions. We are performed two series of solutions.

![](http://i.imgur.com/rFXlCQ8.png)

