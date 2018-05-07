# Week 3: Simpler classifiers 

* Naive Bayes (Shateesh)  
I decided to use the Gaussian Naive Bayes classifier in Scikit Learn because the EEG data most likely fits a gaussian distribution. The features are not discrete, so multinomial NB wouldn't make sense to use. Similarly, the data is not binary, so Bernoulli NB was not used. 
    * The pipeline was: Stratified K Fold --> Vectorizer --> StandardScaler --> GaussianNB 
    * I ran this classifier on each file for each subject, each run. The average accuracy was 63.18% 

I also tried regrouping the data by slicing each epoch into two parts: 0-700ms, and 700-1401 ms, in order to have more epochs (and therefore more rows). 
    * The mean accuracy for this was 62.14% 

Another technique for regrouping the data was to only use 400-1000ms of the data. 
    * the mean accuracy for this was 63.07% 

Overall, regrouping the data had little to no affect on the average accuracy scores of the GaussianNB classifier. 