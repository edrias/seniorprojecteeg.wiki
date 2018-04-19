Welcome to the seniorprojecteeg wiki!

# The First Status Update (Scheduled April 11th)

ToDo for Each Individual: 
* Research 2-3 papers on EEG and machine learning. Explore and Summarize one research paper that you find relevant.
* Download Anaconda and MNE Python for python 2.7.
  - Link to MNE installation guide: https://www.martinos.org/mne/stable/install_mne_python.html#install-dependencies-and-mne
* Download some data from Tim Elmore's research on Nap EEG. link: https://osf.io/chav7/   
      (For the Nap EEG data, you will need to download .eeg, .vhdr, and .vmrk for each subject/test.)
* Figure out how to read the data, and perform some EDA on it. Refer to professors doc shown in class. 
***
# The Second Status Update (Scheduled April 18th
## Explore various machine learning classification techniques for classifying real image versus scrambled
* Each epoch in the preprocessed data has an event associated with it.
     * before
     * after 
     * new - New images seen by subject
     * scramble - Scrambled images seen by subject
* These events correspond to what is happening during the 1.4 seconds of an epoch. 

## Classification of data
### Logistic Regression
* Sampled 5 random files of epoched data.
     * Filtered each of the five epoch objects for events *new* and *scrambled*.
     * Concatenated each filtered epoch into one object.
* Created a Pipeline for preprocessing
     * Xdawn: A spatial filter that reduces noise within signals
     * Vectorizer: Converts data into a n_sample * n_feature array
     * MinMaxScaler: scales features into a range of (0,1).
     * Logistic Regression: The classifier 
* Cross-Validation
     * Stratified k-fold cross validation
          *  Ensures that each class (target value) is more or less equally represented when splitting the data into train/test.
### SVM 
* Attempted to create an SVM classifier to detect New vs. Scrambled images. 
* Pipeline: 10-fold Cross-validation --> Common Spatial Pattern (CSP) --> SVM 
* Average accuracy: 51%

### Issues: 
* Lack of understanding of data.
     * What were the rows and columns of the data when being fed into the classifier? Answering this gives insight as to how we can adjust the data to improve our scores. 
* Why were our results the way they were? 
     * Question all results!
***
# Week Three Status Update