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

> The rapidly converging method for the determination the proximal operator in the required points (x, a).
To calculate the proximal operator for determine 
![](http://i.imgur.com/nFzrUhR.png) 
need to solve the optimization problem [1, c. 278-284]
![](http://i.imgur.com/TFZs8bZ.png)
at
![](http://i.imgur.com/FT3yIO8.png)            
If the initial function f (x) is differentiable on X, then xk will be a solution, if
![](http://i.imgur.com/HPpMZjd.png).
If you use the characteristic property of projection, then
![](http://i.imgur.com/7sdhpHA.png)
hence, for determining ![](http://i.imgur.com/KiEyico.png) there is a gradient projection method in an implicit form, when ![](http://i.imgur.com/KiEyico.png) not explicitly expressed by the previous approximation xk and is defined as solution of this equation (3).
To get the function (2), will be necessary to fix the point ![](http://i.imgur.com/aP9IjF4.png) and number ![](http://i.imgur.com/Flu9DWG.png) and enter a variable ![](http://i.imgur.com/OkfMEIS.png). The entered operator should each point ![](http://i.imgur.com/otwB3ZL.png) and number ![](http://i.imgur.com/ZRPNNZj.png) put into conformity the solution of the problem ![](http://i.imgur.com/85dqQqF.png) (1).
If the proximal operator harder to get than to make the function
![](http://i.imgur.com/J8sJu2J.png), for which the point was determined ![](http://i.imgur.com/g5mAxeR.png) from condition
![](http://i.imgur.com/b7uMlXd.png)
and would not require a large volume of calculations, then will be made the such calculations.
After the linear approximation the function of minimizing and functions, that define the limits, should get the function:
![](http://i.imgur.com/LSp90TD.png)
 and the set
![](http://i.imgur.com/BQIytpz.png)
The optimization problem 
![](http://i.imgur.com/9Yx9fZk.png) 
not necessarily solve precisely, sufficiently determine the point ![](http://i.imgur.com/mOJYeyA.png) of the above condition [1, c. 284-287].

# **1080->**

> Not quadratic, but with the proviso that the matrix f "(x) is calculated simply.

# **1120->**

> Sometimes is searched point until a polyhedral set or projection onto a set.

# **1160->**

> Replace in the problem of minimizing the set on a more "simple" structure at the expense of properties of the auxiliary problems, and the objective function will made a more 'complex', adding summands, taking into account the limitations that define the set of the initial problem.

# **1200->**

> The easiest way to find the minimal solution (root) of an equation than a saddle point of the modified Lagrange function.
To determine the saddle point of the Lagrange function, the original problem of minimizing replaced by the following:
![](http://i.imgur.com/Z40bgqr.png)

> where ![](http://i.imgur.com/2Tcf02y.png) - 

> modified Lagrange function;
А – positive and an arbitrary fixed constant.

> Here ![](http://i.imgur.com/60Opxdx.png) - a saddle point of the Lagrange function. For its definition is first searched
![](http://i.imgur.com/A0zh4zo.png).
![](http://i.imgur.com/QglrvDC.png)

> To find the minimal root of the initial function
![](http://i.imgur.com/w8W7Dv8.png) 

> fixed and are the method parameters.
If ![](http://i.imgur.com/ES5Jkja.png) then the minimization problem is reduced to finding the minimal root of the equation p(t)=0.

# **1240->**

> The minimization problem is replaced with auxiliary functions and designs to produce a minimization of with a new objective function.
Otherwise, instead of the minimization problem solved other search tasks.

# **1280->**

> It is necessary to solve the problem of minimizing the task sequences ![](http://i.imgur.com/3Ko5h5k.png), have any additional properties.

> An example would be being built a sequence ![](http://i.imgur.com/WbQG0IK.png) each member of which belongs to the set X, but is outside of a certain given "forbidden" a subset ![](http://i.imgur.com/DpclTnx.png).

> As a "forbidden" the set ![](http://i.imgur.com/PPhADS6.png) can be and the border ![](http://i.imgur.com/l2XZjxD.png) set x and any part of the border.

# **1360->**

> The task 3 - is the problem of optimization 

> ![](http://i.imgur.com/WBwEFYE.png), 

> where x does not necessarily coincide with the whole space ![](http://i.imgur.com/7uLMHli.png).

# **1400->**

> The task 2 - is the problem of optimization

> ![](http://i.imgur.com/jqD4mjF.png), where possible, and a case ![](http://i.imgur.com/Ld55MDp.png), 
and it can be a good implementation on a computer.

# **1440->**

> The task 1 - is the problem of optimization
 
> ![](http://i.imgur.com/DssEKtS.png) - it is a convex closed bounded set from

> ![](http://i.imgur.com/SwWq1gb.png).

# **1560->**

> Sometimes the initial version of the problem does not make sense to solve too sure. Therefore choose a more simple methods, with little outlay computer time. This will, of course, rough preliminary results that need to be analyzed together with the customer. With this simplified analysis identifies limitations that must be considered, and that previously seemed not essential. And also determined not really significant limitations, which can be omitted.

# **1600->**

> 
minimizing package consists of software libraries, including a lot of minimization methods, as well as managers and support programs. The package can be operated in two modes. In interactive mode scientist receives information about the current results, promptly intervene in the process of solving the optimization problem, moving from one method to another optimization, change the parameters of the methods and programs. True interactive mode with the package requires a minimization of the experience and intuition of the researcher, as well as a high professional expertise in solving problems of extreme methods. If the researcher is not competent in this, we have to rely on the subjective choice of possible optimization package, operating in automatic mode. According to the preset algorithm in the control program is most suitable choice of the sequence of the methods, their parameters, depending on the type of problem being solved.

# **1640->**

> Such problems include a large number of variables and can not be resolved by conventional methods optimization by computer.

# **1680->**

> If you solve them, you can get an approximate solution of the initial problem.

# **1840->**

> In order to solve large problems (large complex system) used methods of linear programming.
Examples application tasks that can be solved by methods of linear programming:

> 1) The problem of optimal production planning. The company manufactures n products from s raw materials. In the production of one unit of output j-th type of raw material needed aij units of the i-th species. The company receives profits Cj units, each unit of output j-th species. Need to determine how many units of x1, x2, ..., xn of each type of product need to make the company, to give yourself the maximum profit.

> 2) The problem of the optimal use of the cultivated area. By planting p crops  allocated land area r of B1, ..., Br hectares. The average yield of the i-th culture j-th site is aij quintals per hectare, and the profit for per hundredweight i-th culture will be cost money - ci. Determine what area at each site should be given by each of the cultures, to get the maximum profit, if the plan should be collected at least in volume di quintals for the i-th cultures;

> 3) Transportation problem. There are r quarry, where sand is extracted, and the river sand of consumers (factories for the production of bricks). In the i-th career ai daily extracted tons of sand, and for the j-th user is required Vj tons of sand every day. If Sij - the cost of transporting tons of sand from the i-th career j-th user, then you need to create a transportation plan ton of sand so that the entire cost of traffic was minimal.

> Эти примеры являются приближённой или упрощённой математической моделью реальных задач.
Если упрощение математической модели не смогло охватить существенные стороны исследуемого явления, и был получен результат, существенно расходящийся с реальностью, то математическая модель дорабатывается, изменяется, с учётом вновь поступившей информации после первого решения задачи. Полученные после анализа усовершенствованной модели данные сопоставляются с реальными.

> И лишь при высокой степени адекватности к моделируемому явлению математическая модель может быть использована для более глубокого анализа явления и проникновения в его сущность, для выработки целенаправленного управления.

> Линейные модели, приводящие к задачам вида
![](http://i.imgur.com/V9CD1tL.png)
![](http://i.imgur.com/zwgoEBr.png)
 заданные числа, причём не все из чисел ![](http://i.imgur.com/E3i10jK.png) и не все из ![](http://i.imgur.com/6pb7ebS.png) равны 0;
![](http://i.imgur.com/M3eOWW6.png) - заданное подмножество индексов из множества {1, 2, …, n}, вполне пригодны для исследования многих реальных явлений или для их анализа могут быть использованы теория и методы линейного программирования.

> Линейное программирование (ЛП) обладает богатым арсеналом методов.
Основным и наиболее эффективным методом решения линейных практических задач большого размера является симплекс-метод.

> Чтобы реализовать симплекс-метод на компьютере, необходимо выбрать подходящую модификацию метода, изучить влияние погрешности на симплекс-процесс, организовать хранение информации исходной и текущей (см. в [116, 516, 586, 620]).
Кроме симплекс-метода существуют другие конечные, итерационные методы ЛП (см. в [52]).
Чтобы лучше учесть определённые особенности транспортных задач, используются другие методы ЛП (см. в [52]).
Чтобы изучить множество существующих методов ЛП читай в книге [586].
Симплекс-метод не применим, если задача вырождена. Например, искусственно придуманная задача линейного программирования.

1880->

> Задача оптимального управления заключена в том, чтобы минимизировать или максимизировать функцию:
![](http://i.imgur.com/paBsisI.png).
Примеры таких задач:
1)	Попасть в заданную точку или область космического пространства за минимальное время;
2)	К заданному моменту времени попасть в заданную область пространства с заданной скоростью (совершить мягкую посадку) и с максимальным весом аппарата или с минимальной затратой энергии;
3)	Достичь определённой скорости за минимальное время [1, стр. 378];
4)	Механика полёта летательных аппаратов в космосе и атмосфере;
5)	Работа электроприводов;
6)	Работа химических и ядерных реакторов;
7)	Виброзащита и амортизация;
8)	Математическая экономика.

# **1920->**

> Задача считается повышенной сложности, если выполняется одно из перечисленных условий:
1)	Нелинейность управляемой системы по фазовым переменным;
2)	Большая или очень большая размерность задачи;
Сложные ограничения на управление и так далее.

# **2000->**

> Три вида задач:
1)	Оптимальное управление при наличии фазовых ограничений ко-нечномерных задач минимизации специального вида;
2)	Определения пути решения проблемы синтеза;
3)	Сформулировать достаточные условия оптимальности для задач оптимального управления.
Такая задача оптимального управления может иметь вид:
![](http://i.imgur.com/chOKo6U.png)

# **2120->**

> ![](http://i.imgur.com/48QbcO5.png)

# **2200->**

> ![](http://i.imgur.com/upDIUUU.png)

# **2400->**

> Здесь задачу управления можно записать в виде операторного уравнения:
 ![](http://i.imgur.com/VDKjb8k.png)  
- линейный непрерывный оператор, действующий из гильбертового пространства в гильбертово пространство F, то есть
 ![](http://i.imgur.com/BmzIR6c.png). 

> Описание оператора A содержит информацию о начально-краевой задаче, характеризующей динамическую систему, элемент f связан с начальным и конечным состоянием системы.
С каждой задачей управления (1) тесно связана двойственная задача наблюдения.

> Пусть за системой A ведётся наблюдение и с помощью измерительной аппаратуры определяется элемент
![](http://i.imgur.com/sf78fPK.png) 
называемый сигналом. Здесь ![](http://i.imgur.com/LJToCb6.png) - оператор, сопряжённый к A из (1). Предполагается, что элемент ![](http://i.imgur.com/0DlB2Gk.png) мы не можем наблюдать напрямую, и мы желаем по сигналу (2) определить проекцию неизвестного нам элемента c на заданный элемент ![](http://i.imgur.com/DpqzCyP.png), точнее, скалярное произведение ![](http://i.imgur.com/JsaLxON.png). Будем искать такой элемент ![](http://i.imgur.com/C0ezyJn.png), называемый восстанавливающим величину ![](http://i.imgur.com/rSwgyL6.png), чтобы скалярное произведение элемента u на наблюдаемый сигнал g в точности равнялось искомой величине ![](http://i.imgur.com/40Uv2Ek.png), каким бы ни был неизвестный элемент c, порождающий сигнал (2), то есть выполнялось равенство ![](http://i.imgur.com/d2ww2hH.png).

> Сформулированная задача наблюдения (2), (3) называется двойственной к задаче управления.

# **2440->**

> ![](http://i.imgur.com/OIoArYH.png)
- ограниченная измеримая функция, почти всюду на отрезке [0, T] удовлетворяющая неравенству
![](http://i.imgur.com/ysMeNti.png),  
Пусть задана точка 
![](http://i.imgur.com/pcob9yp.png). 

> Будем искать такое допустимое управление, что
![](http://i.imgur.com/cT5xHls.png) 
- траектория системы, соответствующая управлению u.

# **2480->**

> Это невозможно без использования методов приближённого решения начально-краевых задач и приближённого вычисления встречающихся интегралов [74, 89, 480, 481, 630-635]. Поэтому исходная задача оптимального управления заменяется на последовательность вспомогательных аппроксимирующих экстремальных задач. Аппроксимация различных классов экстремальных задач [2-4, 111, 114, 120, 129, 140, 141, 152, 153, 170, 184, 303, 339, 340, 360, 362, 363, 402, 461, 462, 464, 467, 501, 502, 504, 593-599, 607, 700, 720].

# **2520->**

> Она так же может относиться к одному из видов задач:
1)	квадратичная задача оптимального управления [1, c. 710-719]:
![](http://i.imgur.com/zT9gusd.png)
2) квадратичная задача с фазовыми ограничениями [1, c. 726-732]:
![](http://i.imgur.com/IAVrhtx.png)
3) квадратичная задача с переменной областью управления [1, c. 742-749]: 
![](http://i.imgur.com/36DKjjW.png)
4) задача быстродействия [1, c. 750-757]:
![](http://i.imgur.com/Ax7JGbE.png)
5) задача об оптимальном нагреве стержня [1, c. 757]:
![](http://i.imgur.com/zmEnUuG.png)
6) максиминная задача (возникают в теории игр, теории исследования операций, в вопросах приближения функций, при исследовании влияния погрешности исходных данных на решение задачи минимизации и так далее) [1, c. 775-787, 2-4, 26, 30, 153, 218-220, 310-313, 340, 392, 399, 402, 419, 431, 432, 479, 501, 532, 537, 551-554, 569-571, 594, 595, 650, 687, 689, 720, 754, 755, 801]:
![](http://i.imgur.com/Q2C325o.png)

# **2560->**

> Приближённое решение задачи, которое соответствует неточным входным данным, может, как угодно сильно отличаться от искомого точного решения при сколь угодно малых погрешностях входных данных.

# **2600->**

> ![](http://i.imgur.com/HohdM13.png)

# **2640->**

> Conditions1:
![](http://i.imgur.com/Ctpk9q5.png)

# **2680->**

> _**The problem of the first type
:**_ 

> ![](http://i.imgur.com/uvvbLKZ.png)
![](http://i.imgur.com/WJ7apRC.png)

> where the value is searched ![](http://i.imgur.com/PUHLuf9.png)

> Multiple (2) a non-empty,U0 it is known, and instead functions
![](http://i.imgur.com/zmoJHl5.png)

> known their approximations, satisfying the conditions
![](http://i.imgur.com/466eyEQ.png)

> Methods for solving problems of the first type [445, 501, 507, 697, 817]. Instability by function.

> _**The problem of the second type:**_

> ![](http://i.imgur.com/QwPQvAY.png)

> There is searched value close to
![](http://i.imgur.com/0R3joyX.png)

> close in the metric U to the set
![](http://i.imgur.com/JlBBvIK.png)

> It is assumed that
![](http://i.imgur.com/0PUAVzV.png)

> Instability in the argument.

# **2760->**

> _**Properties 1:**_ 

> ![](http://i.imgur.com/WlNZEg2.png)
there is a stabilizer in the desired metric and makes conditions:

> ![](http://i.imgur.com/wnEepvt.png)

> scalar parameter error.

> When selecting the stabilizer ![](http://i.imgur.com/tnrJHDD.png) it is necessary to verify ownership of at least one solution ![](http://i.imgur.com/c4eSKIi.png) of the initial problem the field of determining ![](http://i.imgur.com/Lsj6ShT.png).

> There ![](http://i.imgur.com/r9a82s4.png) means that the solution ![](http://i.imgur.com/c4eSKIi.png) has additional properties of "smoothness" (continuity, Holder continuity, availability of derivatives and etc.).

# **2800->**

> ![](http://i.imgur.com/cvLaPzb.png)

# **2840->**

> Data 2 - when it is known evaluation values stabilizer on any element:
![](http://i.imgur.com/aXHRkag.png)

> stabilizer of the original problem in the metric of M; 

> set ![](http://i.imgur.com/0x2Mxy2.png)
non-empty.