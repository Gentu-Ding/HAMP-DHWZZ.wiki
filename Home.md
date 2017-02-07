Welcome to the HAMP-DHWZZ wiki!

Backlog:
#WEEK 1
## Phase 1
###Exploratory Data Analysis
###Outliers + plotting 
###Scatter 
###Histogram

###Github ( I’m currently working on the GitHub part -Weilun)
###Problem - Attribute same name but different values

everyone shall get familiar with data (or at least try to plot/stats)

everyone suggest at least one algorithm to reduce feature (with explanation)

##Phase 2
###Modeling
feature selection -- a combination of RFECV, Random Forest, and Greedy Method is developed to pick out the most important features. Features have been successfully picked out, and they are column [[52, 202, 559, 516, 69]]. The fit model with these features achieves an accuracy of 0.84 on testing dataset. (Ning Zhang)
#WEEK 2

Reference (introduction): Roger

Confusion matrix and Viz: Ning

Confusion matrix codes done.

Description feature select: Weilun

**Business, meaning of selected features:**  

Li Hsin 
**Analysis and Results:**
  We are trying to classify 6 different scenarios, namely walking, walking upstairs, walking downstairs, sitting, standing and laying, we want to find the most important factors that can discern the six actions. Accelerator and gyroscope have similar purpose of measuring position and action of an identity, however, they tract different physical signals. Accelerator tracks the sudden movement of a subject while gyroscope indicates the rotational status. It can be clear that the six movements (walking, walking downstairs, walking upstairs, sitting, standing and laying) have little to do with gravitation and rotation, so the gyroscope records produce little contribution to this classification problem. Only the accelerator results would be considered.

  The most related features that relates to the six scenarios is jerk signal, the rate of change of acceleration, that characterizes the body movement. For example, when you stand, there is a precursor signal of change of acceleration to z direction followed by no change if acceleration. Some combination of jerk signal and movement signal can approximately classify the six classes. For example, some quick change in acceleration in z direction (jerk signal) followed by no movement (some movement signal) can characterize ‘standing’, and same for the rest of the classes.

  I use RandomForestRegressor(n_estimators=100) on test data to test the hypothesis explained above. 

1.	Using **fBodyAccJerkMag-std()**(jerk signal) + **tBodyAccMag-mad()** (movement signal) can get 0.818 accuracy. For more precision, we add extra xyz position signal to gain accuracy. The two more extra features: tGravityAcc-min(), angle(Y,gravityMean) yield overall accuracy on test set=0.933 accuracy.

2.	Using **tBodyAccJerkMag-sma()** (jerk signal) + **tBodyAcc-max()** (movement signal) can get 0.83 accuracy. Additional features: tGravityAcc-min()-X, tGravityAcc-min()-Y, angle(Z,gravityMean) added to give the overall accuracy 0.933.

3.	sing **fBodyAccJerk-bandsEnergy()-1,24** (jerk signal) + **fBodyAccMag-std()** can get 0.82 accuracy. Additional features: tGravityAcc-min()-X, angle(Y,gravityMean), tBodyAccJerk-max()-X added to give the overall accuracy 0.94.

--By **Li Hsin Cheng**

EDA visualization, data analysis report template: Sam

Conclusion: Toby  



