### Boosting


* Boosting (originally called hypothesis boosting) refers to any Ensemble method that can combine several weak learners into a strong learner. 
* **The general idea of most boosting methods is to train predictors(base learnears) sequentially, each trying to correct its predecessor.**
* There are many boosting methods available, but by far the most popular are **AdaBoost** (short for Adaptive Boosting) and **Gradient Boosting**.

![boosting.png](boosting.png)


### AdaBoost

* It consistes of Random Forest having Decision Trees with depth one (**one root with two leaves nodes**) 
* which is called **Stumps**(**Forest of Stumps**)

* The formula of **Sample Weight** is $W=\frac {1}{n}$; Here $W=\frac {1}{7}$               
* Where  $n$ is the number of record

Step 2=
$$
\begin{array}
  &f1& f2& f3 & O/p&Sample Weights& \\
  \hline
  0&...&...&...&Yes&1/7\\
  1&...&...&...&No&1/7\\
  2&...&...&...&Yes&1/7\\
  3&...&...&...&No&1/7\\
  4&...&...&...&No&1/7\\
  5&...&...&...&+&1/7\\
  6&...&...&...&+&1/7\\ 
 \end{array}
$$

* Suppose record no 3 has been wrongly classified. 4 records result was correct and 1 was wrong.
* $Total Error(TE)= \frac {1}{7}$ 
* $Total Error(TE)= \frac {Number Of Errors}{Total Sample Weights}$ 

Step 3=
* **Performence of the Stump** = $\frac{1}{2}\log_e \Big( \frac {1-TE}{TE}\Big)$

$=$ $\frac{1}{2}\log_e \Big( \frac {1-\frac{1}{7}}{\frac{1}{7}}\Big)$

$=$ $\frac{1}{2}\log_e \Big(6\Big)$

$\therefore$ Performence Say =$0.895$ 



* **New Sample Weight**=
$Weight\times  e^{Perf Say}$

$=\frac{1}{7}\times e^{0.895}$

$\therefore The Output=0.349$


* In this point we need to update the weights and the formula like - $Weight\times  e^{-Pref Say}$

\begin{array}
  &&f1& f2& f3 & O/p&Sample Weights&Updated Weights&\\
  \hline
  0&...&...&...&Yes&1/7&0.05\\
  1&...&...&...&No&1/7&0.05\\
  2&...&...&...&Yes&1/7&0.05\\
  3&...&...&...&No&1/7&0.349\\
  4&...&...&...&No&1/7&0.05\\
  5&...&...&...&+&1/7&0.05\\
  6&...&...&...&+&1/7&0.05\\ 
 \end{array}

