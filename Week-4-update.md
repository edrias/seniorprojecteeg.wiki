# Week 4: Further attempts at simple classification 

**Exploring in the Frequency Domain (Shateesh)**
* Discrete Wavelet Transform (DWT): I tried transforming the data using a DWT in order to better classify the data. According to [this related work](https://www.researchgate.net/publication/258238854_EEG_Signal_Classification_using_Frequency_Band_Analysis_towards_Epileptic_Seizure_Prediction), the 'db4' wavelet is commonly used specifically for EEG waves. Using this paper as a reference, I used DWT multiple times to create different classes, but was unsure about what to do with the results. I tried classifying the resulting coefficients directly, but got poor results (< 60% accuracy).   

* The next thing I tried was bypass filtering. I filtered for Beta waves (30 - 100 Hz), since Beta waves are associated with memory, and tried classifying. The average score with the GaussianNB classifier was 62.83% and the average score for the Logistic Regression classifier was 51.59%. 

**Exploring only specific run of the data files (Junchen)**
* Data selection: Select only the run 1 files and remove from those files with epochs less than 200 or the differences between “new” and “scramble” are larger than 5.And then I tried to use both the KNN and Logistical Regression classifiers to classify those selected data to see if it gave a higher accuracy.
* The average accuracy for the selected data is very close to the average accuracy for all data. However, the standard deviation of the accuracy of the selected data is much lower than all data. This might be due to the removal of data with many artifacts and noise.
* Average Logistical accuracy: 69%  Average KNN accuracy: 61%
* Overall, Logistical regression gave better accuracy than KNN.