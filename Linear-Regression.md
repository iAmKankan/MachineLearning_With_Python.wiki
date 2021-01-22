### Linear Regression
* **Linear Regression tends to establish a relationship between a dependent variable(Y) and one or more independent variable(X) by finding the best fit of the straight line.**
* The equation for the Linear model is **Y = mX+c**, where m is the slope and c is the intercept
* There is no straight line that runs through all the data points. 
* So, the objective here is to fit the best fit of a straight line that will try to minimize the error between the expected and actual value.

### Where to use Linear Regression?
Where -  
1) data will be free from outliers.
2) data should not having null values for all features.
3) outcomes will be in linear relationship with all features.
4) there will be no collinearity
---
### Collinearity
#### High Collinearity between features is a scenario when output features/variables are/is dependent on two different features. This Multicollinearity effects on the model performance coz we are doing reputative things. 

#### Solving Multicollinearity problem:

1. **Dataset with less number of features-**  Programmatically find which feature is more than 90% correlated and drop the feature. 
*  **High number of features-**
---