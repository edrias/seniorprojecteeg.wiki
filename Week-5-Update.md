# Week 5: Back to the Drawing Board  
After meeting with Dr. Ellmore's lab, we've had to reconsider our project. We've narrowed down our possible data sets to two domains (images, audio samples) that relate to EEG data. This week, we researched these two domains, as well as look for any deep learning network that generates audio/images from a different data source (e.g., text) in which we can hopefully replace the input data with EEG data. Our findings are listed below. 

**Potential New data sets**  
(Shateesh) After last week's meeting with Dr. Ellmore,  we've been looking for alternative data sets. Our options are as follows:
* DEAP Dataset: Emotional analysis using EEG, physiological and video signals 
    * Contains Preprocessed EEG data of the subjects when viewing music videos on youtube + the videos that were shown 
* EEG Signals from an RSVP task
    * EEG data from subjects that were labeling satellite images of London vs satellite images of London with an airplane in it. 
* UCI Machine Learning Repository: EEG Database set 
    * Open data set of EEG data from healthy (control) subjects and alcoholic subjects when identifying objects in an image. 
    * We probably won't use this data because the EEG waves are not labeled with the corresponding images being shown. 
* Ellmore's Data 
    * We were able to get the photos and a file that documents which image was shown at the beginning of each epoch. We can use this to manually annotate the EEG data with the image that was shown. 
