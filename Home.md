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
* Created a Pipeline for preprocessing, and 

### SVM 
* Attempted to create an SVM classifier to detect New vs. Scrambled images. 
* Pipeline: 10-fold Cross-validation --> Common Spatial Pattern (CSP) --> SVM 
* Average accuracy: 51%