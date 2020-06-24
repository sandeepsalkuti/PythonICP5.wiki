**PythonICP5**

In this ICP we dealt with linear and multiple regression on different datasets and evaluated models based on performances like RMSE, R2 score. Also dealt with deleting outliers data from dataset.

***

**Problem 1: Delete all the outlier data for the GarageArea field (for the same data set in the use case: House Prices).for this task you need to plot GaurageArea field and SalePrice in scatter plot, then check which numbers are anomalies.**

**Solution:**
Imported required libraries like pandas and matplotlib then read csv file using pandas. Plotted scatter plot between two columns namely garage area and saleprice then deleted outliers data from garagearea column using quantile method in python. Given some basic lower and upper bound values and applied quantile method on garagearea values are selected based on condition given then selected those values.This is how outliers are deleted and scatter plot is shown with this new data. Below figure denotes images for scatter plot.

**Plot before outliers deletion:**

![](https://github.com/sandeepsalkuti/PythonICP5/blob/master/screenshots/scatter1.JPG)

**Plot after outliers deletion:**

![](https://github.com/sandeepsalkuti/PythonICP5/blob/master/screenshots/scatter2.JPG)

***

**Problem 2: Create Multiple Regression for the “wine quality” dataset. In this data set “quality” is the target label.Evaluate the model using RMSE and R2 score. You need to delete the null values in the data set. You need to find the top 3 most correlated features to the target label(quality).**

**Solution:**
Imported necessary libraries and read csv file. Then handled missing values and found top3 correlated columns using corr() method on dataset.Then used cleaned data and applied train_test_split on that with test size of 0.20 then applied regression model and at the end evaluated performance using R2 score which is relationship difference between dependent and independent variables as well as root mean square error(RMSE) which denotes standard deviation of difference between actual and predicted values. Below screenshot denotes top3 correlated columns and evaluation performance results.

![](https://github.com/sandeepsalkuti/PythonICP5/blob/master/screenshots/task2.JPG)