# Week 3: Simpler classifiers 

**Naive Bayes (Shateesh)**
I decided to use the Gaussian Naive Bayes classifier in Scikit Learn because the EEG data most likely fits a gaussian distribution. The features are not discrete, so multinomial NB wouldn't make sense to use. Similarly, the data is not binary, so Bernoulli NB was not used. 
* The pipeline was: Stratified K Fold --> Vectorizer --> StandardScaler --> GaussianNB 
* I ran this classifier on each file for each subject, each run. The average accuracy was 63.18% 

I also tried regrouping the data by slicing each epoch into two parts: 0-700ms, and 700-1401 ms, in order to have more epochs (and therefore more rows). 
* The mean accuracy for this was 62.14% 

Another technique for regrouping the data was to only use 400-1000ms of the data. 
* the mean accuracy for this was 63.07% 

Overall, regrouping the data had little to no affect on the average accuracy scores of the GaussianNB classifier. 


**KNN (Junchen)**
I tried to use the KNN classifier in Scikit Learn to classify our data, I didn't include the standard scalar in my pipeline because it actually leads to a lower accuracy.
* The pipeline was: Stratified K Fold --> Vectorizer --> KNN
* The KNN classifier was run on each file of each run for each subject. The average accuracy was 62.78% when K-neighbor=7
* The average accuracy for KNN was 63.40% when I set the K-neighbor=11.

I also tried to do a comparison for the accuracies between K-neighbor=7 and k-neighbor=11. However, the results are not generalized. K-neighbor=7 might give a higher accuracy for one subject file but a lower accuracy for another file.

**Logistic Regression (Emmanuil)**
* Continuing with last weeks effort to classify, I classified all runs of all subjects.
* When plotting a histogram, there were outliers that had scores above 80% and 90%
    * Upon investigation, outlier files lacked a epochs or had artifacts. 
* I tried classifying by splitting EEG data in half to double number of samples. However classification was not any more successful than using all the data.
* Another method used was using a slice of EEG data where subjects were most likely to recognize the image they were staring at. Despite this effort, classification scores did not increase.