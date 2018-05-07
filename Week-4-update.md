# Week 4: Further attempts at simple classification 

**Exploring in the Frequency Domain (Shateesh)**
* Discrete Wavelet Transform (DWT): I tried transforming the data using a DWT in order to better classify the data. According to [this related work](https://www.researchgate.net/publication/258238854_EEG_Signal_Classification_using_Frequency_Band_Analysis_towards_Epileptic_Seizure_Prediction), the 'db4' wavelet is commonly used specifically for EEG waves. Using this paper as a reference, I used DWT multiple times to create different classes, but was unsure about what to do with the results. I tried classifying the resulting coefficients directly, but got poor results (< 60% accuracy).   

* The next thing I tried was bypass filtering. I filtered for Beta waves (30 - 100 Hz), since Beta waves are associated with memory, and tried classifying. The average score with the GaussianNB classifier was 62.83% and the average score for the Logistic Regression classifier was 51.59%. 