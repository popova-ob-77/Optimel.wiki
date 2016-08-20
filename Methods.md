# **200->**

> _**Methods for solving multicriterial problems.**_ 
Methods for solving multiobjective tasks - this is when multiple objective functions, their arguments are connected to each other and need to find some kind of optimum by these criteria. The optimum in multicriteria problems is introduced on a new basis, where there is a compromise between conflicting criteria that create conflicts (antagonistic, the coalition, the hierarchical and etc.).

> Today, the following are known optimality principles in multicriterial problems (Pareto optimality, Nash and so on). Methods for solving multiobjective problems related to the theory of operations research, game theory, decision theory, equilibrium theory and programming methods.

> The theory and methods of solution of multicriteria tasks are experiencing a time of formation and will develop rapidly.

# **420->**

> _**The classic method.**_ 
Used if f (x) is piecewise continuous and piecewise smooth on [a, b] .That is, you can simply identify all suspicious point on the extremum and apply selection algorithm developed extreme points.

# **460->**

> _**The method of polygonal lines.**_ Is used  for obtaining the global minimum  for not necessarily unimodaly f (x). At [a, b] can be present a lot of local extreme points. Converges for any choice of the initial point.

> The disadvantage: with increasing the number of steps n increases the required scope the computer memory for storing coordinates of vertices of the polygonal line. Using over estimation for L decreases the speed of convergence of the method and brings to a large number of calculations of values function, which is ought to be minimized. If you use a lower estimate for L, then it will lead to the wrong determination of the minimum value of approximation.

# **500->**

> _**The method of tangents.**_ If f '(x) is calculated simpler than f (x), it is more profitable to use the method of  bisection segment for smooth convex functions.

# **540->**

> _**The golden section method.**_ When implemented on a computer can not be applied without the necessary modification, as its accuracy is reduced due to error in the implementation of the golden section, where there is

> ![](http://i.imgur.com/ghzuuab.png)

# **580->**

> _**The method of coverings.**_ This method have a low requirements for volume memory and is more convenient for implementation on a computer.

>Used to solve problems such as: 

> ![](http://i.imgur.com/1sYG6Pq.png) where  ![](http://i.imgur.com/14O8zh6.png) – given accuracy.

> In each of these elements is constructed a system of segments covering defined segment [a, b] and calculated values of the function in a suitably selected points of these segments:

> If all points ![](http://i.imgur.com/EMfGJGX.png) are given all at once before the start of the calculation f(x), is used a passive method - uniform enumeration method; if the choice of the point xi for each i> 2 is made in view of the calculation of function values in previous points ![](http://i.imgur.com/6Bt3zcT.png), then problem can be solved at a smaller number of the calculation the function values using a consistent method - the method of successive sorting.

# **620->**

> _**The line segment division method in half.**_ This method does not require the calculation f '(x). In solving problems with unimodal f (x) accuracy of the method

> ![](http://i.imgur.com/1qu84cM.png),

> and if not unimodal f (x) is worse and there is no guarantee that the decision will be a sufficiently good approximation to the global minimum.

# **660->**

> _**Optimal methods.**_ If specified a certain class of functions of the Q, of which is taken one of the statements of minimization problems, given a variety of methods P, which can solve the minimization problem, then

> ![](http://i.imgur.com/mkYCbnB.png) - error of the solution of the problem of minimizing for the function ![](http://i.imgur.com/HhZfkRy.png) using the method ![](http://i.imgur.com/KFPnLAL.png).

> It is possible to consider method ![](http://i.imgur.com/KT12sBE.png) better method, then the method ![](http://i.imgur.com/zSTeNip.png), if p1 error of the method, even for the most "bad" (for p1) functions from Q будет меньше погрешности метода p2 для «плохих» (для p2) функций из Q. Поэтому вводят величину ![](http://i.imgur.com/da7TSql.png) - погрешность метода p при минимизации самой «плохой» (для p) функции из Q.

> Тогда имеет место определение: величину ![](http://i.imgur.com/ryTrogM.png) назовём гарантированной точностью метода ![](http://i.imgur.com/onw4lNG.png) на классе функций Q. Скажем, что метод ![](http://i.imgur.com/vLWJiQ1.png) лучше метода ![](http://i.imgur.com/0FxdgPb.png) на классе Q, если ![](http://i.imgur.com/A1oZCcG.png). Метод ![](http://i.imgur.com/dGzuaNn.png) назовём оптимальным методом на классе Q, если ![](http://i.imgur.com/ys2t2on.png), а величину ![](http://i.imgur.com/IJcSe2N.png) - наилучшей гарантированной точностью методов P на классе Q.

> Если для некоторого метода ![](http://i.imgur.com/uGdanou.png) выполняется неравенство ![](http://i.imgur.com/r1u0czV.png), то метод ![](http://i.imgur.com/KwehH3J.png) назовём ![](http://i.imgur.com/yv52XEV.png) - оптимальным на классе Q.

> Оптимальные и ![](http://i.imgur.com/yv52XEV.png) - оптимальные методы, их построение для различных множеств методов P, классов функций Q и постановок задач оптимизации, и другие подходы к выбору оптимального метода смотри в литературе.

# **700->**

> _**Method of difference approximations.**_ Использовать вместо производных их разностные аппроксимации в методах, где расчёт функций минимизации трудоёмок. За счёт аппроксимации расчёт функции значительно упрощается.

> Полученные модификации можно использовать для вычисления значений функций в подходяще выбранных точках.

# **780->**

> _**A random search method without training.**_ Используют несколько вариантов данного метода, если ищется минимум функции f(x) на множестве ![](http://i.imgur.com/P8MheJp.png), предполагая, что k – ое приближение ![](http://i.imgur.com/9ylGKcz.png), уже известно:
1)	Алгоритм с возвратом при неудачном шаге.
2)	Алгоритм наилучшей пробы. 

# **820->**

> _**Random search with training.**_ Имеются следующие алгоритмы:
1)	Алгоритм покоординатного обучения.
2)	Алгоритм непрерывного самообучения. 

# **900->**

> _**Other methods of searching for a global minimum.**_ Читай о других методах поиска глобального минимума в литературе [286, 509]. 

# **940->**

> _**The method of coating in multidimensional problems.**_ Модификации данного метода покрытий на классе функций
![](http://i.imgur.com/Ra8xOVk.png),
 обобщения на более сложные области, чем параллелепипед, на многокритериальные задачи смотри в литературе [286].

# **980->**

> _**The method of feasible directions.**_ На каждой итерации определяется возможное направление убы-вания функции, по которому осуществляется спуск с положительным шагом.
На этой идее так же основаны градиентные методы.

> Так, если ![](http://i.imgur.com/76wmHtw.png), то возможное направление убывания – это антиградиент ![](http://i.imgur.com/a687N01.png). Если задача более сложная, то необходимо использовать проекцию точки на исходное множество X (для методов проекции градиента и субградиента) или решать задачу минимизации линейной функции на множестве X (метод условного градиента).

> Чтобы метод возможных направлений был более эффективен, чем градиентные методы, в нём необходимо использовать способы выбора возможных направлений убывания более простые и достаточно удобные для реализации на ЭВМ, чем градиентные методы.
Один из самых простых способов – это выделение вспомогательной задачи из начальной оптимизации. Вспомогательная задача представляется как задача линейного программирования, к которой можно применить соответствующие методы.
Более подробно о способах нормировки этого метода, о сходимости разных вариантов данного метода и его аспектах смотри в литературе [319].

# **1020->**

> _**linearization method.**_ Необходимо учесть следующее.
Если X0 - это многогранное множество, то решаемая задача относится к задаче квадратичного программирования.
Если Xk - это ограниченное множество, то для решения задачи линеаризации ![](http://i.imgur.com/YZfqvb0.png) используется метод условного градиента.
Если в исходной задаче ![](http://i.imgur.com/0yCEMbR.png) отсутствуют, то есть m=0, и ![](http://i.imgur.com/cKiKl2J.png), то метод линеаризации превращается в метод проекции градиента.
Разные варианты метода линеаризации описаны и исследованы в литературе [24].

# **1060->**

> _**Proximal method.**_ Наличие слагаемого ![](http://i.imgur.com/qoRRhg5.png) в минимизируемой функции, которая преобразована через проксимальный оператор, обеспечивает разрешимость задачи, улучшает сходимость, устойчивость к погрешностям этого метода. Различные варианты проксимального метода и вычислительные особенности смотри в литературе [25].

# **1100->**

> _**The method of conjugate directions.**_ Данный метод сходится к точке минимума гладких функций быстрее градиентного метода, так как в окрестности точки минимума гладкая функция может хорошо аппроксимироваться квадратичной функцией.
Задача минимизации имеет вид:
![](http://i.imgur.com/sp64jJs.png)
где A – симметричная положительная матрица, ![](http://i.imgur.com/Cs6vHwB.png).
Чтобы решить не квадратичную задачу минимизации, необходимо чтобы матрица f"(x) вычислялась достаточно просто. А чтобы метод сходился, используют моменты обновления метода. Чаще всего в данном случае, метод сопряжённых направлений перерождается в метод скорейшего спуска. Для неквадратичных функций он чувствителен к погрешностям.
Различные варианты этого метода и оценки скорости сходимости метода смотри в литературе [74].

# **1140->**

> _**Quadratic programming.**_ Квадратичное программирование [1, c. 288-292].
Минимизируемая функция имеет вид 
![](http://i.imgur.com/JECEj8g.png)
Такие задачи часто возникают как вспомогательные при описании различных методов минимизации, поэтому вспомогательные методы в квадратичном программировании должны быть простыми. Об этом можно прочитать в [1+1, 33].
Если минимизируемая функция многочлен, то используется кубическое программирование [70].

# **1260->**

> _**The method of penalty functions.**_ Является простым и универсальным методом. Имеет богатый выбор штрафных функций, что позволяет добиться определённой гладкости для ![](http://i.imgur.com/XIRsy5a.png), а так же её выпуклости. Это позволит получить удобно вычисляемую функцию и её производные. Имеется достаточная свобода в выборе множества ![](http://i.imgur.com/1CR8paq.png).
Оно может быть, например, шаром или параллелепипедом в ![](http://i.imgur.com/fXXo8lz.png). А остальные ограничения оформляются в виде ![](http://i.imgur.com/hSdgEaM.png), которые учитываются с помощью штрафных функций. Поэтому вспомогательные задачи (1) удаётся сформулировать более простыми и удобными для применения известных и сложных методов, чем исходная задача.
Примеры использования данного метода смотри в литературе [18].

# **1300->**

> _**The method of barrier functions.**_ При реализации данного метода, чтобы изменить объём вычислительной работы и улучшить сходимость метода, соответствующим образом составляется барьерная функция вблизи заданного подмножества ![](http://i.imgur.com/Or4oNaG.png), который исключал бы возможность попадания очередного приближения xk на ![](http://i.imgur.com/GTVoRQ9.png).

> Исследования данного метода изложены в литературе [222].

# **1340->**

> _**The gradient method.**_ Здесь решается задача ![](http://i.imgur.com/IvPXeam.png) - непрерывно дифференцируемая функция на ![](http://i.imgur.com/bBG5d5B.png).
Тогда при ![](http://i.imgur.com/pBOBul4.png) направление наибыстрейшего возрастания функции f(x) в точке x совпадает с направлением градиента f"(x), а направление наибыстрейшего убывания – с направлением антиградиента ![](http://i.imgur.com/0XPI8hd.png). Тогда ![](http://i.imgur.com/IbGr0pR.png) - шаг градиентного метода.

# **1380->**

> _**The gradient projection method.**_ В том случае, если ![](http://i.imgur.com/yQJIeMJ.png) может не принадлежать X. Поэтому в этом методе точку ![](http://i.imgur.com/alLcPVP.png) проектируют на множество X, то есть ![](http://i.imgur.com/tuDL9sV.png) - положительная величина.

# **1420->**

> _**The method of subgradient projection.**_ Тут используется следующий итерационный метод:
![](http://i.imgur.com/iT5VogA.png) 
который представляет из себя поиск неподвижной точки оператора ![](http://i.imgur.com/IyazCF5.png). Если f(x) дифференцируема во всех точках ![](http://i.imgur.com/0RsVTPn.png), то (1) превращается в метод проекции градиента. А при ![](http://i.imgur.com/dNsazfE.png) - в градиентный метод.
Другие методы решения негладких задач [73].

# **1460->**

> _**Conditional gradient method.**_ Если исходную задачу ![](http://i.imgur.com/vil6vOu.png) - выпуклое замкнутое ограниченное множество из ![](http://i.imgur.com/RMIwzFo.png) преобразовать к виду 
![](http://i.imgur.com/IJjoNkr.png)
 то задача (1) превращается в задачу линейного программирования.
 
# **1500->**

> _**Newton's method.**_ Он имеет высокую скорость сходимости (квадратичную на классе сильновыпуклых задач). Трудоёмкость каждой итерации данного метода выше, чем в методах первого порядка, зато общий объём вычислительной работы, необходимой для решения задачи с требуемой точностью, оказывается меньше, чем при использовании простых методов [1, c. 300-307].

# **1540->**

> _**One of the continuous methods with variable metric.**_ Эти методы являются непрерывными аналогами метода Ньютона и квазиньютоновских методов [1, c. 308-310].

# **1580->**

> _**Make the calculation yourself.**_ Сначала выбрать один из методов, в которых проще вычислить функцию и произвести грубый расчёт. А после уточнения минимизи-руемой функции, когда она станет намного сложнее, выбрать более сложные методы, где минимизирующую функцию вычислить сложнее, чем её производные или их аппроксимации.

# **1620->**

> _**Packages of minimizing and their examples.**_ Принцип построения таких пакетов минимизации и их примеры приведены в [286, 499].
Создание эффективно действующих и достаточно универсальных пакетов минимизации – это возможная и большая научно-техническая задача.

# **1660->**

> _**Methods for solving problems of minimization of large dimension.**_ Ещё о методах решения задач минимизации большой размерности смотри в литературе [222].

# **1820->**

> _**Methods of linear programming with polynomial complexity.**_ Число элементарных операций для решения такой задачи меньше некоторого полинома от размерности задачи (см. в [525]).

# **1900->**

> _**Pontryagin maximum principle.**_ Для задачи оптимального управления
![](http://i.imgur.com/BcdUB03.png)
составляется краевая задача принципа максимума Понтрягина при помощи Теоремы1.
При помощи Теоремы 1 получается лишь необходимое условие оптимальности. Чтобы найти оптимальное управление
![](http://i.imgur.com/iUX8Rf9.png)
для задачи (1) – (4), необходимо решить полученную по Теореме 1 для неё краевую задачу принципа максимума Понтрягина.
Для этого сначала пытаются определить решение системы
![](http://i.imgur.com/dUbJlGs.png)
на отдельных отрезках времени, в пределах которых управление
![](http://i.imgur.com/vEEruiN.png)
является непрерывным, затем из полученных «кусков» составляют решение на всём отрезке протекания процесса, добиваясь удовлетворения краевых условий и условий на параметры [1, с. 392].
Подробное решение различных задач оптимального управления разобрано в книге [1, c. 372-461].

# **1940->**

> _**Perhaps only a numerical solution.**_ На данный момент для задач повышенной сложности возможно (известны способы) лишь численное решение. [1, с. 392]
Необходимо либо упростить задачу, либо применить декомпозицию, либо придумать свой способ решения.

# **1980->**

> _**Special methods taking into account the specifics.**_ (см. [56])

2020->

> Method of dynamical programming. Задача оптимального управления (1) - (4) заменяется дискретной задачей оптимального управления. Для приближённого решения этой задачи используется схема Беллмана:
![](http://i.imgur.com/2XghwnT.png)
Для более точного решения и больших вариантов выбора способа аппроксимации задачи (1) – (4), используется схема Моисеева:
![](http://i.imgur.com/fLd8ZDM.png)
При помощи динамического программирования, исходная задача (5) – (8), или (38) – (40), или (9) – (12), сводится к последовательности вспомогательных и более простых задач минимизации функций меньшего числа переменных для определения ![](http://i.imgur.com/KZj6oz9.png)
![](http://i.imgur.com/IguGfkQ.png)

> Если эти вспомогательные задачи решены с достаточной точно-стью, то и в исходной задаче глобальный минимум функции будет найден с высокой точностью.

> Примеры решения задач оптимального управления при наличии фазовых ограничений конечномерных задач минимизации специального типа для приведённых схем; задач определения пути решения проблемы синтеза; а так же задач формулировки достаточных условий оптимальности для задач оптимального управления приведены в книге [1, c. 463-492].

# **2060->**

> _**Newton's method.**_ Используется для решения задач типа:
![](http://i.imgur.com/lfNoHeG.png)

# **2100->**

> _**Method of feasible directions.**_ ![](http://i.imgur.com/mELcoOH.png)

# **2140->**

> _**The method of penalty functions.**_ An example of the penalty function of a set
![](http://i.imgur.com/Hkmw6JA.png)

# **2180->**

> _**The gradient method.**_ ![](http://i.imgur.com/2NZOXsn.png) 

# **2220->**

> _**The method of conjugate directions.**_ 
![](http://i.imgur.com/WZsfh3J.png)

# **2260->**

> _**The conditional gradient method.**_ Используется для решения задач: 
![](http://i.imgur.com/PaKoaeD.png)  - 
выпуклое замкнутое ограниченное множество из гильбертово пространства 
![](http://i.imgur.com/i1Xuiet.png). 
Метод сохраняет силу и когда U - выпуклое замкнутое ограниченное множество из рефлексивного банахова пространства. 

# **2300->**

> _**The gradient projection method.**_ При U=H метод переходит в градиентный.
Этим методом:
![](http://i.imgur.com/10ogDNf.png) - 
положительная величина, удобно пользоваться лишь в тех случаях, когда имеется явная формула для проекции точки на множество.
Примеры: 1) проекция точки ![](http://i.imgur.com/Kz2vc0T.png) на шар; 2) проекция на гиперплоскость; 3) если ![](http://i.imgur.com/DVUq9vh.png), оператор ![](http://i.imgur.com/H3d3Zjx.png) имеет обратный.

# **2340->**

> _**The proximal method.**_ Для дифференцируемых функций J(u) данный метод превращается в метод проекции градиента в неявной форме.
Если U=H, то задача равносильна задаче определения решения линейного оперативного управления.

# **2380->**

> _**Gradient method, the method of gradient projection  or the method of the conditional gradient.**_ 
Данные методы применимы к задачам типа:
1)	оптимальное управление со свободным правым концом [1, c. 554-564]:
![](http://i.imgur.com/XJ1njsN.png) 
2)	Оптимальное управление с дискретным временем [1, c. 565-571]:
![](http://i.imgur.com/kgI87pi.png)
3)	Оптимальное управление процессами, описываемыми параболическими уравнениями (изучение управляемых процессов теплопроводности, диффузии, фильтрации и тому подобное [1, c. 571-581, 107, 122-124, 228, 287, 289, 467, 504, 779]):
![](http://i.imgur.com/0IIMOSl.png)
4)	Оптимальное управление колебательными процессами (к ним приводят задачи об успокоении качки судна или стрелы подъёмного крана, о работе вибротранспортёров, об организации виброзащиты, алгоритмизации и тому подобное [1, c. 582-591, 122-124, 354, 355, 395, 557, 596, 599, 641, 698, 706, 802, 812]):
![](http://i.imgur.com/v0JF2hj.png)
5)	Оптимальное управление процессами, описываемыми уравнением Гурса-Дарбу (при исследовании процессов сорбции, сушки и другое [1, c. 591-594, 51, 104, 135, 136, 268, 540, 575, 664, 698]):
![](http://i.imgur.com/1FWopLX.png)

# **2420->**

> _**The mathematical apparatus for solving inverse problems.**_ Это возможно, так как задачи наблюдения – это подкласс обратных задач, а, следовательно, к нему относятся и двойственные к ним задачи управления [1, c. 595-604].

# **2460->**

> _**The method of moments.**_ Динамическая задача оптимального вида сводится к задаче вида:
![](http://i.imgur.com/7NOd1qH.png)
Эта задача представляет собой  -проблему моментов 
![](http://i.imgur.com/1aDlBad.png)
Для решения этой задачи можно использовать подходящие модификации метода покрытий. Применение метода момента к различным задачам управления смотри в литературе [1, c. 11] 

# **2580->**

> _**Use the penalty functions.**_ 
![](http://i.imgur.com/nkNlFZ0.png)

# **2620->**

> _**A regularization method is based on expansion of sets.**_ 
![](http://i.imgur.com/ezWDv37.png)
![](http://i.imgur.com/jhh8oYE.png)

# **2660->**

> _**A regularization method.**_ Составляется вспомогательная задача: 
![](http://i.imgur.com/ytEaV43.png)

# **2700->**

> _**One of the principal methods of regularization, modified at the expanded set.**_ Один из основных методов регуляризации: стабилизации [1, c. 663-665], невязки [1, c. 666-667] или квазирешений [1, c. 667-669]. Метод выбирается, так же как и для обычных нерегуляризованных задач, учитывая априорную информацию об исходной задаче.

# **2740->**

> _**The one of the main optimization methods, wich was subjected to regularization.**_ Один из основных методов оптимизации: метод проекции градиента [1, c. 670-678], метод условного градиента [1, c. 678-684], проксимальный метод [1, c. 685-690], метод Ньютона [1, c. 690-697], непрерывный метод проекции градиента [1, c. 697-703]. Другие варианты регуляризованных методов можно посмотреть в [62-64, 147, 149-153, 155-159, 168, 171-174, 176-178, 185, 389, 522, 537].

# **2780->**

> _**The stabilization method.**_ This method is designed AN Tikhonov. It also called the method of stabilizing functionals.

# **2820->**

> _**Minimal residual method.**_ The problem solved approximated:
![](http://i.imgur.com/gb1OMd1.png)

# **2860->**

> _**The method of quasi-solutions.**_ It is necessary to solve the problem:
![](http://i.imgur.com/RsrtYKK.png)

# **2900->**

> _**The dynamic regularization method.**_ Theory and methods of inverse problems [17]. 