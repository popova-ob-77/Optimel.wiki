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

> It is possible to consider method ![](http://i.imgur.com/KT12sBE.png) better method, then the method ![](http://i.imgur.com/zSTeNip.png), if p1 error of the method, even for the most "bad" (for p1) functions from Q will be less error of the method p2 for the "bad" (for p2) functions from Q.

> Therefore, is introduced the magnitude ![](http://i.imgur.com/da7TSql.png) - error of the method p in minimizing the most "bad" (for p) function of the Q.

> Then there is a definition: the magnitude ![](http://i.imgur.com/ryTrogM.png) let's call the guaranteed accuracy of the method ![](http://i.imgur.com/onw4lNG.png) class functions on Q. Let us say that method of ![](http://i.imgur.com/vLWJiQ1.png) better then method ![](http://i.imgur.com/0FxdgPb.png) on the class Q, if ![](http://i.imgur.com/A1oZCcG.png). Method ![](http://i.imgur.com/dGzuaNn.png) let's call the optimal method on the class Q, if ![](http://i.imgur.com/ys2t2on.png), and value ![](http://i.imgur.com/IJcSe2N.png) - the best guaranteed accuracy of methods P in the class Q.

> If for the some method ![](http://i.imgur.com/uGdanou.png) the following inequality ![](http://i.imgur.com/r1u0czV.png), then the method ![](http://i.imgur.com/KwehH3J.png) let's call ![](http://i.imgur.com/yv52XEV.png) - the optimal in the class Q.

> Optimal and ![](http://i.imgur.com/yv52XEV.png) - optimal methods, their construction for different sets of the methods P, classes of functions Q and performances of optimization problems, and other approaches to the selection of the optimal method, see in literature.

# **700->**

> _**Method of difference approximations.**_ Used instead of the derivatives their difference approximations in the methods where the calculation of functions minimization laborious. Due to the approximation the calculation of the function is greatly simplified.

> The obtained modifications can be used to calculate the values of the functions in points is suitably chosen.

# **780->**

> _**A random search method without training.**_ Is used several variants of this method, if looking for a minimum of f (x) on the set ![](http://i.imgur.com/P8MheJp.png), assuming, that n approximation ![](http://i.imgur.com/9ylGKcz.png), it is already known
1)	Algorithm with return at unsuccessful step.
2)	Algorithm of the best sample. 

# **820->**

> _**Random search with training.**_ There are the following algorithms:
1) The algorithm coordinatewise learning.
2) The algorithm of continuous itself-learning.

# **900->**

> _**Other methods of searching for a global minimum.**_ Read about other ways to find a global minimum in the literature [1]. 

# **940->**

> _**The method of coating in multidimensional problems.**_ Modifications of this method of coatings on a class of functions
![](http://i.imgur.com/Ra8xOVk.png)
 
> Generalization to more complex area, than a parallelepiped, on the multi-criteria problems see in the literature [1].

# **980->**

> _**The method of feasible directions.**_ On each iteration is determined by the possible direction of decrease the function , along which happening the descent from a positive step.
On this idea the gradient methods also based.

> So, if ![](http://i.imgur.com/76wmHtw.png), then possible direction of decreasing - this is antigradient ![](http://i.imgur.com/a687N01.png). If the task is more complicated, then is necessary to use  projection of the original point the set X (for the methods of gradient projection and subgradient) or solve the problem of minimizing a linear function on the set X (the method of conditional gradient).

> To the method of feasible directions was more effective than the gradient methods, it is necessary to use methods of choosing the possible directions of decreasing more simple and fairly convenient for implementation on a computer than the gradient methods. [2].

# **1020->**

> _**linearization method.**_ It is necessary to note the following.
If X0 - a multifaceted set, then the solving problem relates to the problem of quadratic programming.
If Xk - this is a bounded set, then for solving the problem of linearization ![](http://i.imgur.com/YZfqvb0.png) is used the method of conditional gradient.
If in the original problem ![](http://i.imgur.com/0yCEMbR.png) are absent, ie m=0, and ![](http://i.imgur.com/cKiKl2J.png), then linearization method turns into a gradient projection method.
Different variants of the method of linearization are described and analyzed in the literature [3].

# **1060->**

> _**Proximal method.**_ The presence addend ![](http://i.imgur.com/qoRRhg5.png) in the function to be minimized, which is transformed through the proximal operator, provides the solvability of the problem, improves convergence, stability of this method towards errors. Various embodiments of the proximal method and computational features, see the literature [4].

# **1100->**

> _**The method of conjugate directions.**_ This method converges to the minimum point of smooth functions faster than gradient method, so as in the vicinity of the minimum point of a smooth function can be well approximated by a quadratic function.
The minimization problem is:
![](http://i.imgur.com/sp64jJs.png)
where A - the symmetric positive matrix, ![](http://i.imgur.com/Cs6vHwB.png).
To solve not quadratic minimization problem, it is necessary that the matrix f "(x) was calculated simply. And in order to method to converge, usually used the moments of updating of the method. Most often, in this case, the method of conjugate directions turning into a method of of steepest descent. To non-quadratic functions it is sensitive  to inaccuracies.
Various embodiments and the evaluation of the rate of convergence the method see in the literature [5].

# **1140->**

> _**Quadratic programming.**_ See in the literature [6, c. 288-292].
Minimizing function has the form 
![](http://i.imgur.com/JECEj8g.png)
Such problems often arise as an aid in describing the various minimization methods, so the helper methods in the quadratic programming should be simple. This can be found in [6, 7].
If minimized function polynomial, then used a cubical programming [8].

# **1260->**

> _**The method of penalty functions.**_ It is a simple and universal method. It has a wide choice of the penalty function that allows you to achieve a certain smoothness for ![](http://i.imgur.com/XIRsy5a.png), as well as its convexity. This will give the function convenient to calculate and its derivatives. There is sufficient freedom in the choice of the set ![](http://i.imgur.com/1CR8paq.png).

> It can be, for example, a ball or a parallelepiped ![](http://i.imgur.com/fXXo8lz.png). 

> And other restrictions issued in the form ![](http://i.imgur.com/hSdgEaM.png), which are accounted by using of penalty functions. Therefore, it is  possible to formulate  the auxiliary problem (1) a more simply and conveniently for application of known and complex methods than the initial problem.
Examples of using this method, see in the literature [9].

# **1300->**

> _**The method of barrier functions.**_ In implementing this method to change the amount of computing work and improve the convergence of the method, appropriately will prepared the barrier function near a given subset ![](http://i.imgur.com/Or4oNaG.png), which whould exclude possibility of hit the next approximation xk on ![](http://i.imgur.com/GTVoRQ9.png).

> Studies of this method described in the literature [10].

# **1340->**

> _**The gradient method.**_ Here the problem is solved ![](http://i.imgur.com/IvPXeam.png) - continuously differentiable function on ![](http://i.imgur.com/bBG5d5B.png).

> Then if ![](http://i.imgur.com/pBOBul4.png) the direction of most rapid increase of the function f (x) at a point x coincides with the direction of the gradient f "(x), and the direction of most rapid decrease - with the direction of the antigradient ![](http://i.imgur.com/0XPI8hd.png). 

> Then ![](http://i.imgur.com/IbGr0pR.png) - a step of the gradient method.

# **1380->**

> _**The gradient projection method.**_ If ![](http://i.imgur.com/yQJIeMJ.png) can not belong to X, then in this method the point ![](http://i.imgur.com/alLcPVP.png) is projected onto the set X, ie ![](http://i.imgur.com/tuDL9sV.png) - positive magnitude.

# **1420->**

> _**The method of subgradient projection.**_ Here the uses the following iterative method:
![](http://i.imgur.com/iT5VogA.png) 

> which represents a search a fixed point of the operator ![](http://i.imgur.com/IyazCF5.png). 

> If f (x) is differentiable at all points ![](http://i.imgur.com/0RsVTPn.png), then (1) becomes a method of the gradient projection. And if ![](http://i.imgur.com/dNsazfE.png) - in the gradient method.
Other methods for solving non-smooth problems [11].

# **1460->**

> _**Conditional gradient method.**_ If the initial problem ![](http://i.imgur.com/vil6vOu.png) - a convex closed bounded set from ![](http://i.imgur.com/RMIwzFo.png) transformed to the form 
![](http://i.imgur.com/IJjoNkr.png)
 
> then (1) becomes the linear programming problem.
 
# **1500->**

> _**Newton's method.**_ It has high rate of convergence (quadratic on the class of strongly convex problems). The complexity of each iteration of this method is higher than in the methods of the first order, but total amount of computational work required to solve the problem with the required precision, is less than when using simple methods [6, c. 300-307].

# **1540->**

> _**One of the continuous methods with variable metric.**_ These methods are the continuous analogue of Newton method and quasi-Newton methods [6, c. 308-310].

# **1580->**

> _**Make the calculation yourself.**_ At first select one of the methods, in which is easier to compute the function and make a rough calculation. And after verification the function of minimizing when it becomes much more difficult, need to choose a more complex methods, where the function of minimizing to compute more complex than its derivatives or their approximations.

# **1620->**

> _**Packages of minimizing and their examples.**_ The principle of constructing such a package of minimizing and the examples of them are shown in [1, 12].
Creation the effectively working and the enough universal the packages of minimizing - it is a possible and a large scientific and technical problem.

# **1660->**

> _**Methods for solving problems of minimization of large dimension.**_ More on methods for solving  of large-scale minimization problems, see in the literature [10].

# **1820->**

> _**Methods of linear programming with polynomial complexity.**_ The number of elementary operations for solving such a problem less, than some polynomial from dimension of the problem (see in [13]).

# **1900->**

> _**Pontryagin maximum principle.**_ For the optimal control problem
![](http://i.imgur.com/BcdUB03.png)

> will prepared boundary value problem of the Pontryagin maximum principle using Teoremy1.
Using Theorem 1, we obtain only necessary condition for optimality. To find the optimal control

> ![](http://i.imgur.com/iUX8Rf9.png)
for the problem (1) - (4), it is necessary to solve the obtained by Theorem 1 for it boundary-value problem of the Pontryagin maximum principle.
To do this, first try to determine the solution of the system

> ![](http://i.imgur.com/dUbJlGs.png)
on separate segments of time, within the which the control

> ![](http://i.imgur.com/vEEruiN.png)
is a continuous, and then from the obtained "pieces" make up the solution on the entire segment course of the process, ensuring satisfaction of the boundary conditions and the conditions on the parameters [6, p. 392].

> Detailed solution of various problems of optimal control analyzed in the book [6, p. 372-461].

# **1940->**

> _**Perhaps only a numerical solution.**_ At the moment, for higher complexity problems available (known the methods) only numerical solution. [6, p. 392]
Must either simplify the problem, either apply the decomposition, or to invent a way to solve.

# **1980->**

> _**Special methods taking into account the specifics.**_ (see. [14])

2020->

> Method of dynamical programming. The optimal control problem (1) - (4) is replaced by the discrete optimal control problem. For an approximate solution of this problem use the scheme of Bellman:

> ![](http://i.imgur.com/2XghwnT.png)

> For more accurate solution of and large variants of selection ways approximation of the problem (1) - (4), use the scheme of Moses:

> ![](http://i.imgur.com/fLd8ZDM.png)

> By means of dynamic programming, the original problem (5) - (8) or (38) - (40), or (9) - (12), is reduced to a sequence of auxiliary and simpler tasks function minimization smaller number of variables to determine ![](http://i.imgur.com/KZj6oz9.png)

> ![](http://i.imgur.com/IguGfkQ.png)

> If these auxiliary objects are solved with sufficient accuracy, then in the original problem the global minimum of the function will be found with high accuracy.

> Examples of solution of problems of optimal control with phase constraints of finite-dimensional problems of minimization of special type for presented schema; problems of determining ways to solve the problem of synthesis; and also the formulation of sufficient optimality conditions for problems of optimal control are given in the book [6, p. 463-492].

# **2060->**

> _**Newton's method.**_ It is used to solve the problems of the type:

> ![](http://i.imgur.com/CVcvDG3.png)

# **2100->**

> _**Method of feasible directions.**_ Here:

> ![](http://i.imgur.com/jezu0FG.png)

> ![](http://i.imgur.com/wKyxLIN.png)

# **2140->**

> _**The method of penalty functions.**_ An example of the penalty function of a set

> ![](http://i.imgur.com/Hkmw6JA.png)

# **2180->**

> _**The gradient method.**_ ![](http://i.imgur.com/2NZOXsn.png) 

# **2220->**

> _**The method of conjugate directions.**_ 

> ![](http://i.imgur.com/WZsfh3J.png)

# **2260->**

> _**The conditional gradient method.**_ It is used to solve the problems: 

> ![](http://i.imgur.com/PaKoaeD.png)  - 

> a convex closed bounded set from Hilbert space 

> ![](http://i.imgur.com/i1Xuiet.png). 

> The method remains in force also when U - a convex closed bounded set in a reflexive Banach space. 

# **2300->**

> _**The gradient projection method.**_ When U = H method goes into a gradient.

> ![](http://i.imgur.com/10ogDNf.png) - 

> a positive quantity convenient to use only in cases where there is a clear formula for the projection point to the set.
Examples: 

> 1) The projection of the point

> ![](http://i.imgur.com/Kz2vc0T.png) onto the ball; 

> 2) the projection onto the hyperplane;

> 3) if ![](http://i.imgur.com/DVUq9vh.png), operator  ![](http://i.imgur.com/H3d3Zjx.png) has an inverse.

# **2340->**

> _**The proximal method.**_ For differentiable functions J (u), this method turns into a gradient projection method in an implicit form.
If U = H, then the problem is equivalent the problem of determining solving the linear of operational management.

# **2380->**

> _**Gradient method, the method of gradient projection  or the method of the conditional gradient.**_ 
These methods are applicable to problems such as:

> 1) the optimal control with free right end [6, p. 554-564]:

> ![](http://i.imgur.com/XJ1njsN.png) 

> 2)	Optimal control with discrete time [6, p. 565-571]:
![](http://i.imgur.com/kgI87pi.png)

> 3)	Optimal control of processes describable parabolic equations (the study of controlled thermal conductivity, diffusion, filtration, etc. [6, p. 571-581]):

> ![](http://i.imgur.com/0IIMOSl.png)

> 4)	Optimal control of oscillatory processes (to them lead the problem of the quieting the pitching of the ship or arrow of a crane, of the vibrating conveyors, the organization of vibration protection, of algoritmizatsii and etc.е [6, c. 582-591]):

> ![](http://i.imgur.com/v0JF2hj.png)

> 5)	Optimal control of processes describable Goursat-Darboux (in the study of sorption processes, drying and other [6, p. 591-594]):

> ![](http://i.imgur.com/1FWopLX.png)

# **2420->**

> _**The mathematical apparatus for solving inverse problems.**_ This is possible because the problem of observation - is a subclass of inverse problems, and therefore, It includes and dual to them management tasks [6, p. 595-604].

# **2460->**

> _**The method of moments.**_ Dynamic problem of optimal type of reduces to the problem of the form:

> ![](http://i.imgur.com/7NOd1qH.png)

> This problem is - the problem of moments 

> ![](http://i.imgur.com/1aDlBad.png)

> Suitable modifications of the method of coating can be used to solve this problem. Application of the method of moments to the various management tasks, see in the literature [6, c. 11] 

# **2580->**

> _**Use the penalty functions.**_ 
![](http://i.imgur.com/nkNlFZ0.png)

# **2620->**

> _**A regularization method is based on expansion of sets.**_ 
![](http://i.imgur.com/ezWDv37.png)
![](http://i.imgur.com/jhh8oYE.png)

# **2660->**

> _**A regularization method.**_ Make up the auxiliary problem: 
![](http://i.imgur.com/ytEaV43.png)

# **2700->**

> _**One of the principal methods of regularization, modified at the expanded set.**_ One of the principal methods of regularization: stabilization [6, p. 663-665], the residual [6, p. 666-667] or quasi-solutions [6, p. 667-669]. The method is chosen, as well as for ordinary nonregularized tasks, taking into account the prior information about the original problem.

# **2740->**

> _**The one of the main optimization methods, wich was subjected to regularization.**_ One of the main methods of optimization: gradient projection method [6, p. 670-678], the method of conditional gradient [6, p. 678-684], proximal method [6, p. 685-690], Newton's method [6, p. 690-697], a continuous gradient projection method [6, p. 697-703]. Other options regularized methods can be found in [15].

# **2780->**

> _**The stabilization method.**_ This method is designed AN Tikhonov. It also called the method of stabilizing functionals.

# **2820->**

> _**Minimal residual method.**_ The problem solved approximated:
![](http://i.imgur.com/gb1OMd1.png)

# **2860->**

> _**The method of quasi-solutions.**_ It is necessary to solve the problem:
![](http://i.imgur.com/RsrtYKK.png)

# **2900->**

> _**The dynamic regularization method.**_ Theory and methods of inverse problems [16]. 

> **__________________________________________________________________________________________________**

# **References**

>**1.** ed. Moiseev N.N. (1979). The present state of the theory of operations research. Collected papers. Moskow: 'Nauka'.

>**2.**  Fedorenko R.P. (1978). Approximate solution of optimal control problems. Moskow: 'Nauka'.

>**3.** Aschepkov L.T., Belov B.I., Bulatov V.P., Vasiliev O.V., Srochko V.A., Tarasenko N.V. (1984). Methods for solving problems of mathematical programming and optimal control. Novosibirsk: 'Nauka'.

>**4.** Aschepkov L.T. (1987). Optimal control discontinuous systems. Novosibirsk: 'Nauka'.

>**5.** Vasilyev F.P., Obradovic D. (1993). Regularized proximal method for minimization problems with inexact initial data. Vychislychislitelnoy Journal of Mathematics and Mathematical Physics, 33(2), pp 179 - 188.

>**6.** Vasilyev F.P. (2002). Optimization methods. Moscow: 'Factorial Press' Publishing House.

>**7.** Batukhtin V.D., Mayboroda L.A. (1984). Optimization of discontinuous functions. Moscow: 'Nauka'.

>**8.** Vasilyev F.P., Kovacs M. (1984). Regularization of ill-posed extremal problems at inexact initial data set. Computational mathematics, 13. Warszawa:Ba-nach Center Publication, pp. 237-263.

>**9.** Aoki M. (1977). Introduction to optimization techniques. Moscow: 'Nauka'.

>**10.** Nedich A. (1994). Regularized continuous gradient projection method for minimization problems with inexact initial data. Bulletin of Moscow University, Computational Mathematics and Cybernetics, 15(1), pp 3 - 10.

>**11.** Vasilyev F.P., Solodkaya M.S., Yachimovich M.D. (1985) Regularizing-Wann linearization method in the presence of errors in the original data. Bulletin of Moscow University, Computational Mathematics and Cybernetics, 15(4), pp 1 - 8.

>**12.** Moiseev N.N., Ivanilov Y.P., Stolyarova E.M. (1978). Optimization methods. Moscow: 'Nauka'.

>**13.** Nesterov Y.E. (1989). Effective methods of nonlinear programming. Moscow: 'Radio and Communication'.

>**14.** Vasiliev O.V. (1994). Optimization methods Lectures. Irkutsk: Publishing House of Irkutsk, University Press.

>**15.** Vasilyev F.P. (1980 (1st edition), 1988 (2nd edition)). Numerical methods for solving extreme problems. Moscow: Nauka.

>**16.** Antipin A.S. (2000). Methods for solving variational inequalities with con-constraints-bound. Journal vychislvychislitelnoy matematematiki and matematematicheskoy Physics, 40(9), pp. 1291-1307.


