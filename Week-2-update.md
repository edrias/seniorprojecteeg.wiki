# What we did in week 2

**Classify using SVM (Shateesh)**
* Used MNE example: [Decoding in Sensor Space data using the Common Spatial Pattern (CSP) ](https://www.martinos.org/mne/stable/auto_examples/decoding/plot_decoding_csp_space.html?highlight=decoding%20sensor%20space)
* The example used the following pipeline: Monte Carlo CV --> CSP --> SVM
* I ran this on subj1_run1 of the Memory data provided by Dr. Ellmore's lab. 
* The average accuracy was < 60%.  

**EDA (Junchen)**
 * Exploring different EDA to visualize our data
 * Our data are three-dimensional composed of [Epoch, Frequency, Time]
 * Each Epoch has an event associated with it.
 * There are in total four events in our data: New Scramble Before After
 * We are only considering the New and Scramble

**Classifying Using Logistic Regression (Emmanuil)** 
* Used MNE-Python to create a pipeline for classification which includes:
    * Xdawn - A spatial filter that uses n components
    * Vectorizer - reshapes EEG samples into n_sample * n_feature array.
    * MinMaxScaler - transforms features by scaling each feature to a given range. i.e the range from 0 to 1.
    * LogisticRegression - The classifier
* Also used StratifiedKfold cross-validation for training and testing data.
* Results with L1 penalty was .66 while l2 was .62 on average.