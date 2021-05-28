### Linear Regression
* **Linear Regression tends to establish a relationship between a dependent variable(Y) and one or more independent variable(X) by finding the best fit of the straight line.**
* The equation for the Linear model is **Y = mX+c**, where m is the slope and c is the intercept
![](<img src="https://latex.codecogs.com/svg.image?Y=a&plus;bX" title="Y=a+bX" />)
* There is no straight line that runs through all the data points. 
* So, the objective here is to fit the best fit of a straight line that will try to minimize the error between the expected and actual value.

### Where to use Linear Regression?
Where -  
1) data will be free from outliers.
2) data should not having null values for all features.
3) outcomes will be in linear relationship with all features.
4) there will be no collinearity
---
### why not Outliers
* Suppose we have made a model and the testing data contains outliers then the best fit line are not in the place where it supposed to be, So we need to re allocate the best fit line in order to get a optimum result. 
### Collinearity
#### High Collinearity between features is a scenario when output features/variables are/is dependent on two different features. This Multicollinearity effects on the model performance coz we are doing reputative things. 

#### Solving Multicollinearity problem:

*  **Dataset with small number of features-**  Programmatically make a correlation hit map - find which features more than 90% correlated and drop the features. Drawback is loss of information.
*  **Dataset with high number of features-** Ridge and lasso Regression
---