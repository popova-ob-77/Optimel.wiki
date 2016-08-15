Nowadays, information collecting, processing and storing methods are rapidly developing enabling collecting and storing huge data massifs. The volumes of such data massifs are enormous; therefore, automated methods of data studying – Data Mining – have become so topical. One of such methods is a well-known Decision Tree (DT). It is easy to understand and interpret, does not require a special data preparation, is reliable and manages huge massifs with no special preparation procedures.

However, this method has a number of disadvantages failing to solve some today’s tasks which are still handled manually, or are not settled efficiently or precisely enough. Among them is the exploratory research task of finding the optimal solution method for a problem in the given scientific field.

Here are some major disadvantages of this decision method:
* the task of finding the optimal DT even for a simple problem is NP-complete, where the only optimal decision exists only locally at each node, therefore modern algorithms of DTs cannot ensure optimality of the whole tree;
* due to possible ‘overfitting’ the method of tree depth control has to be used;
* if the description of concept is complex, then the DT will be extremely large; consequently, additional approaches with their algorithms have to be used to solve the problem;
* for different data special techniques of attribute information value distribution have to be applied;
* today there are no heuristic rules that would be of a greater practical value, as many of them are only applicable in some special cases;
* all existing rules for growing a DT are designed for numerical sets with further application of criterion method or binary method to obtain the value of choice function, but they are completely unsuitable for non-numerical sets [13, 17-20];
* one DT is grown for all cases of one situation, therefore as many DTs have to be grown as many situations there are, which prevents from solving problems optimally with finding optimal solutions in the end.

The above-mentioned disadvantages are connected with the traditional way of growing a DT. Thus, a data set is written as follows: 

 ![](http://i.imgur.com/omAUngw.png)

where Y is a target variable to analyze, classify and generalize. This variable depends on vector   which comprises input variables ![](http://i.imgur.com/trPgME0.png) . Obviously, the solution to this situation will be the case with its set of input data that presents the most suitable solution Y. Among the given data, this may be the right solution but not perfect, as such data set corresponds to certain experience which may be incomplete and require further training/fitting.

Popova, Popov, Romanov suggests a new way of constructing a DT which is approximated to the natural intelligence (NI) and based on the new intelligence enhancement method (IEM) suggested by authors. This does not include the whole path of NI training required for the experience acquisition. Into account is only taken the way the NI structures perfect knowledge so as to arrive at the most optimal decision.
