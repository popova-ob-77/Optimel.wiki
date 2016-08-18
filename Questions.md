# **440->**

> It is said that the function f (x) satisfies a Lipschitz condition on the interval [a,b], if there is a constant L> 0 such, that ![](http://i.imgur.com/9KIY06g.png), where L - Lipschitz constant a function f (x) on [a, b].

# **520->**

> In such cases, cherished by each calculating f (x) - is the number n. Therefore, in some problems n rigidly defined and exceeding its unacceptable.

# **600->**

> Condition 1 - precision in n=2*k, where ![](http://i.imgur.com/d15wirP.png), it was no better, than ![](http://i.imgur.com/Z1y40Cf.png)

# **640->**

> Optimal Method for the familyfunctions with given constraints on the method of setting functions and tasks of the study.

# **760->**

> In implementing the these methods on a computer used the sensors (standard programs that are available in the libraries of subprograms on the computer). These sensors help to generate the n - dimensional random vector ![](http://i.imgur.com/2hwMTpI.png) with a given distribution law, which is used for constructing a sequence of ![](http://i.imgur.com/xJS3Fsm.png) according to the rule: ![](http://i.imgur.com/z8YDNPG.png), where ![](http://i.imgur.com/esyxAJV.png) - some positive value.

# **800->**

> At various stages of the research needed deal with the realization of the random vectors ![](http://i.imgur.com/kynhrhX.png) with different laws of distribution, that is, ![](http://i.imgur.com/piuF9gh.png), where ![](http://i.imgur.com/cZxmyVG.png) depends on k.

# **840->**

> Noise - a random error in the solution of the minimization problem, which are superimposed on the values of the function f (x) at each point x. 

# **880->**

> The function can have a lot of local extrema, but which of them global need to define .

# **920->**

> For example, if the task of minimizing on parallelepiped, then  
![](http://i.imgur.com/yDGpCoI.png)

> where ![](http://i.imgur.com/vzrQFFb.png) - given numbers, 
![](http://i.imgur.com/exVqjOc.png), and the function f (x) satisfies the condition 
![](http://i.imgur.com/Kf6iMjL.png)

> where ![](http://i.imgur.com/6dXhoMM.png).

> When the implementation of the Lipschitz conditions is required from the function or for its derivative can put one of norms ![](http://i.imgur.com/aEVBLay.png),for example, the Euclidean norm ![](http://i.imgur.com/C16w51L.png). With the help of such norms is convenient to describe such sets as parallelepiped, cube.

> The compiled set
![](http://i.imgur.com/KIwjkyV.png) - is a cube with center at x0, with an edge of length L and edges parallel to coordinate axes 

>   A parallelepiped will be covered by these cubes.

# **960->**

> On this depends the time it takes on the decision the optimization problem.

# **1040->**

> Быстросходящийся метод для определения значений проксимального оператора в требуемых точках (x,a).
Чтобы вычислить проксимальный оператор для определения 
![](http://i.imgur.com/nFzrUhR.png) 
нужно решить задачу оптимизации [1, c. 278-284]
![](http://i.imgur.com/TFZs8bZ.png)
при
![](http://i.imgur.com/FT3yIO8.png)            
Если исходная функция f(x) дифференцируема на X, то xk будет решением, если 
![](http://i.imgur.com/HPpMZjd.png).
Если использовать характеристическое свойство проекции, то
![](http://i.imgur.com/7sdhpHA.png)
следовательно, для определения ![](http://i.imgur.com/KiEyico.png) имеет место метод проекции градиента в неявной форме, когда ![](http://i.imgur.com/KiEyico.png) явно не выражено через предыдущее приближение xk и определяется как решение указанного уравнения (3).
Чтобы получить функцию (2), необходимо будет зафиксировать точку ![](http://i.imgur.com/aP9IjF4.png) и число ![](http://i.imgur.com/Flu9DWG.png) и ввести переменную ![](http://i.imgur.com/OkfMEIS.png). Вводимый оператор должен будет каждой точке ![](http://i.imgur.com/otwB3ZL.png) и числу ![](http://i.imgur.com/ZRPNNZj.png) ставить в соответствие решение ![](http://i.imgur.com/85dqQqF.png) задачи (1).
Если проксимальный оператор сложнее получить, чем составить функцию ![](http://i.imgur.com/J8sJu2J.png), для которой определялась точка ![](http://i.imgur.com/g5mAxeR.png) из условия
![](http://i.imgur.com/b7uMlXd.png)
и не требовалось бы большого объёма вычислений, то производятся такие вычисления.
После линейной аппроксимации минимизируемой функции и функций, задающих ограничения, должна получиться функция:
![](http://i.imgur.com/LSp90TD.png)
 и множество
![](http://i.imgur.com/BQIytpz.png)
Задачу минимизации 
![](http://i.imgur.com/9Yx9fZk.png) 
необязательно решать точно, достаточно определить точку ![](http://i.imgur.com/mOJYeyA.png) из указанного выше условия [1, c. 284-287].

# **1080->**

> Не квадратичная, но с условием, что матрица f"(x) вычисляется достаточно просто.

# **1120->**

> Иногда ищется точка до многогранного множества или проекция на такое множество.

# **1160->**

> Заменить в задаче минимизации множество на более «простую» структуру за счёт свойств вспомогательных задач, а целевую функцию сделать более «сложной», добавив слагаемые, учитывающие ограничения, задающие множество исходной задачи.

# **1200->**

> Проще отыскать минимальное решение (корня) некоторого уравнения нежели седловую точку модифицированной функции Лагранжа.
Для определения седловой точки функции Лагранжа, исходная задача минимизации заменяется на такую:
![](http://i.imgur.com/Z40bgqr.png)
где ![](http://i.imgur.com/2Tcf02y.png) - модифицированная функция Лагранжа;
А – положительная произвольная фиксированная константа.
Здесь ![](http://i.imgur.com/60Opxdx.png) - седловая точка функции Лагранжа. Для её определения сначала ищется ![](http://i.imgur.com/A0zh4zo.png).
![](http://i.imgur.com/QglrvDC.png)
Чтобы найти минимальный корень уравнения исходная функция
![](http://i.imgur.com/w8W7Dv8.png) 
фиксированы и являются параметрами метода.
Если ![](http://i.imgur.com/ES5Jkja.png) то задача минимизации сводится к поиску минимального корня уравнения p(t)=0.

# **1240->**

> Задача минимизации заменяется вспомогательными функциями и конструкциями, чтобы произвести минимизацию с новой целевой функцией.
В противном случае вместо задачи минимизации решаются другие задачи поиска.

1280->

> Необходимо решить задачу минимизации последовательности задач ![](http://i.imgur.com/3Ko5h5k.png), обладающих какими-либо дополнительными свойствами.

> Примером может быть выстраиваемая последовательность ![](http://i.imgur.com/WbQG0IK.png) каждый член которой принадлежит множеству X, но находится вне некоторого заданного «запрещённого» подмножества ![](http://i.imgur.com/DpclTnx.png).

> В качестве «запрещённого» множества ![](http://i.imgur.com/PPhADS6.png) может быть и граница ![](http://i.imgur.com/l2XZjxD.png) множества x, и какая-либо часть границы.

1360->

> Задача3 – это задача оптимизации ![](http://i.imgur.com/WBwEFYE.png), где x не обязательно совпадает со всем пространством ![](http://i.imgur.com/7uLMHli.png).

# **1400->**

> Задача2 – это задача оптимизации ![](http://i.imgur.com/jqD4mjF.png), где возможен и такой случай ![](http://i.imgur.com/Ld55MDp.png), а так же возможна хорошая реализация на ЭВМ.

1440->

> Задача1 – это задача оптимизации ![](http://i.imgur.com/DssEKtS.png) - это выпуклое замкнутое ограниченное множество из ![](http://i.imgur.com/SwWq1gb.png).

1460->

> mmm

1480->

> mmm

1500->

> mmm

1520->

> mmm

1540->

> mmm

1560->

> mmm

1580->

> mmm

1600->

> mmm

1620->

> mmm

1640->

> mmm

1680->

> mmm

1700->

> mmm

1720->

> mmm

1740->

> mmm

1760->

> mmm

1780->

> mmm

1800->

> mmm

1820->

> mmm