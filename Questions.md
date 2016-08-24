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
need to solve the optimization problem [1, pp. 278-284]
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
not necessarily solve precisely, sufficiently determine the point ![](http://i.imgur.com/mOJYeyA.png) of the above condition [1, pp. 284-287].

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

> These examples are approximate or simplified mathematical model of real-world problems.
If simplification of mathematical models could not cover the essential aspects of investigated phenomenon, and the result was obtained, significantly diverges with reality, then the mathematical model is is being finalized, changes, taking into account the new information received after the first solution to the problem. Obtained after analysis of an improved model data are compared with the real.

> And only with a high degree of adequacy to the simulated phenomenon the mathematical model can be used for more in-depth analysis of the phenomenon and penetration into its essence, for generating of purposeful management.

> Linear models, leading to the problems of the form

> ![](http://i.imgur.com/V9CD1tL.png)

> ![](http://i.imgur.com/zwgoEBr.png)
 
> given numbers, and not all from the numbers ![](http://i.imgur.com/E3i10jK.png) and not all from ![](http://i.imgur.com/6pb7ebS.png) equel 0;
![](http://i.imgur.com/M3eOWW6.png) - specified subset from index set {1, 2, ..., n}, are quite suitable for the investigation of many real-world phenomena or to analyze them can be used by the theory and methods of linear programming.

> Linear Programming (LP) has a rich arsenal of techniques.
The main and most effective method of solving linear practical problems of large size is the simplex method.

> To implement the simplex method on a computer, you must choose a suitable modification of the method to study the influence of errors on the simplex process, organize store information initial and current (in [2], see.).In addition to the simplex method, there are other finite, iterative methods LP (see Ref. [3]).
In order to better take into account the certain characteristics of transport problems, other methods are used LP (see Ref. [3]).
To explore the many existing methods PL read about them in the book [4].
Simplex method is not applicable, if the problem is degenerate. For example, an artificially dreamed up linear programming problem.

# **1880->**

> The optimal control problem is concluded in minimize or maximize the function:
![](http://i.imgur.com/paBsisI.png).
Examples of such tasks:
1) Get into a given point or region of outer space in minimum time;
2) For a given moment of time to get in a given region of space at a given speed (make a soft landing) and with a maximum weight of the machine or with a minimum expenditure of energy;
3) To achieve a certain speed in a minimum of time [1, p. 378.]
4) The mechanics of flight of aircraft in space and atmosphere;
5) drive operation;
6) The work of chemical and nuclear reactors;
7) vibration protection and amortization;
8) Mathematical Economics.

# **1920->**

> The problem is considered of high complexity, if there is one of the following conditions:
1) The non-linearity of the control system in the phase variables;
2) large or very large dimension of the problem;
3) complex restrictions on the management and so on.

# **2000->**

> Three types of tasks:
1) Optimal control with phase constraints of finite-dimensional problems of minimization of a special type;
2) Definitions of ways of solving problem of synthesis;
3) formulate sufficient optimality conditions for optimal control problems.
This optimal control problem can be of the form

> ![](http://i.imgur.com/chOKo6U.png)

# **2120->**

> ![](http://i.imgur.com/48QbcO5.png)

# **2200->**

> ![](http://i.imgur.com/upDIUUU.png)

# **2400->**

> Here, the control problem can be written as the operator equation:
 
> ![](http://i.imgur.com/VDKjb8k.png) - 

> a continuous linear operator acting from a Hilbert space into a Hilbert space F, i.e

> ![](http://i.imgur.com/BmzIR6c.png). 

> Description of the operator A contains information about the the initial boundary value problem characterizing the dynamic system, the element f is associated with the initial and final state of the system.
With each control task (1) it is closely related to the dual problem of observation.

> Let behind the system A is carried out the observation and with the help of the instrumentation defined an element

> ![](http://i.imgur.com/sf78fPK.png) 
called signal. Here ![](http://i.imgur.com/LJToCb6.png) - operator conjugate to A (1). It is assumed that the element ![](http://i.imgur.com/0DlB2Gk.png) we can not observe are directly, and we wish at a signal (2) determine the projection of not known to us element c to a given an element  ![](http://i.imgur.com/DpqzCyP.png), more precisely, the scalar product ![](http://i.imgur.com/JsaLxON.png). We will seek such an element ![](http://i.imgur.com/C0ezyJn.png), is called the restored the magnitude ![](http://i.imgur.com/rSwgyL6.png), so that the scalar product of the element u onto the observed signal g exactly was equal the desired value ![](http://i.imgur.com/40Uv2Ek.png), for any c, the generating a signal (2), ie following equality holds ![](http://i.imgur.com/d2ww2hH.png).

> The formulated problem of observation (2), (3) is called the dual control problem.

# **2440->**

> ![](http://i.imgur.com/OIoArYH.png) -
bounded measurable function almost everywhere on the interval [0, T] satisfying the inequality
![](http://i.imgur.com/ysMeNti.png),  
Given a point 
![](http://i.imgur.com/pcob9yp.png). 

> Let us seek an admissible control that the
![](http://i.imgur.com/cT5xHls.png) - 
trajectory of system which corresponding the management u.

# **2480->**

> This is impossible without the use of methods of approximate solutions of boundary value problems and approximate calculation of the occurring integrals  [5-7]. Therefore, the initial problem of optimal control is replaced by a sequence of approximating auxiliary extreme problems. Approximation of the various classes of extremum problems [8-10].

# **2520->**

> It can also refer to one of the types of tasks:
1) quadratic optimal control problem [1, pp. 710-719]:

> ![](http://i.imgur.com/zT9gusd.png)

> 2) the quadratic problem with phase constraints [1, pp. 726-732]:

> ![](http://i.imgur.com/IAVrhtx.png)

> 3) the quadratic problem with the variable management area [1, pp. 742-749]: 

> ![](http://i.imgur.com/36DKjjW.png)

> 4) the problem of fast action [1, pp. 750-757]:

> ![](http://i.imgur.com/Ax7JGbE.png)

> 5) problem of optimal heating of the rod [1, pp. 757]:

> ![](http://i.imgur.com/zmEnUuG.png)

> 6) maximin problem (there are in game theory, theory of operations research in matters of approximation of functions, the study of the influence of errors of initial data to solve the problem of minimizing, and so on) [1, pp. 775-787, 7]:

> ![](http://i.imgur.com/Q2C325o.png)

# **2560->**

> The approximate solution of the problem, which corresponds to inaccurate input data, can an arbitrarily be very different from the desired exact solution for arbitrarily small error in the input data.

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

> Methods for solving problems of the first type [11]. Instability by function.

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

> **__________________________________________________________________________________**

# **References**

> **1.** Vasilyev F.P. (2002). Optimization methods. Moscow: 'Factorial Press' Publishing House.

> **2.** Dambrauskas A.P. (1879). Simplex Search. Moscow: Energia 1979.

> **3.** Bukhgeim A.L. (1988). Introduction to the theory of inverse problems. Novosibirsk: 'Science'.

> **4.**  Polyak B.T. (1983). Introduction to optimization. Moscow: 'Science'. 

> **5.** Vasilyev F.P., Obradovic D. (1993). Regularized proximal method for minimization problems with inexact initial data. Vychislychislitelnoy Journal of Mathematics and Mathematical Physics, 33(2), pp 179 - 188.

> **6.** Gabasov R.F., Kirillova F.M. (1977 part 1, 2, 1980 part 3). Methods of linear programming. Minsk: BSU Publisher.

> **7.** Marchuk G.I., Shaidurov V.V. (1979). Improving the accuracy of difference schemes. Moscow: 'Science'.

> **8.** Abramov L.M., Kapustin V.F. (1981). Mathematical programming. Leningrad: Publisher LSU.

> **9.** Grossman K., Kaplan A. (1981). Nonlinear Programming with unconstrained optimization. Novosibirsk: 'Science'.

> **10.** Gurman V.I. (1997). The principle of expansion control problems. Moskow: FIZMATLIT.

> **11.** Levin A.M. (1984). The regularization of calculating lower bounds of functionals. Journal of Computational Mathematics and Mathematical Physics, 24, (8), pp. 1123-1128.