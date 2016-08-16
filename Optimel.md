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

Questions that are downloaded into a binary  tree of question-answer system, appropriately selected from the block of database dictionaries, which is represented by fields Edit1 and Edit2 (database of questions and database of optimization methods).

![](http://i.imgur.com/tvPmI6Z.png)

Each new question and method of optimization is in their line, which has its own number in the fields Edit1 and Edit2. This allows the program to retrieve information from these fields by line. If you want to add new items to the tree is sufficient to determine the place of adding elements to the tree, to get right numbers for this nodes (nodes without disrupting the sorted tree) and add them by editing the code in the field Edit1 and Edit2.

You need to select a field Edit1 with the mouse. Later in "inspector of events" in the "Properties" select Lines (TStrings). Press the right button in this field with three points. Then appeares  edit box where you can add questions to add to the tree. Example see below.

![](http://i.imgur.com/yVBWCIr.png)

Similar manner the addition is made in field Edit2 of optimization methods.

> _**In determining the properties and description of the solution methods of optimization progress is necessary to use complex formulas to be displayed on the screen to the user. Because of this, makiing the software becomes complicated. Therefore, software authors have simplified formulation the property in question, and their more detailed deciphering with formulas placed in the user guide. It is published here in the wiki.**_

For example, **1360->Is your task - _a task 3_ ?**

You need in the "user guide" in the section "questions" to find question at number 1360.

Same way you can view a description of the method under the number 500 (The method of tangents).

![](http://i.imgur.com/SZ8xV6m.png)