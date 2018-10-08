# This Wiki will explain the meaning behind the event codes 1 - 24 that were previously unknown. 

# Overview
* Each stim-code is described by the following three values: condition, position, and stimulus. The dissertation gives a description in terms of blocks. Each block is 20 trails. 

### **condition**
* Is defined by two values
    1. _Baseline_ - All distractors are identical. For an Auditory baseline the trail would have a spoken word (AL) or sound (AN). For a visual baseline the trail would have spelled word (VL) or picture (VN). f    
    2. _Filtering_ - Both distractors and targets are randomly varied. For Auditory filtering they varied between AN and AL. Visual filtering varies between VN and VL. 

### **Position**
* Defined by three values, these are self explanatory.
    1. flanker 1
    2. target
    3. flanker 3

### **Stimulus**
* defined by four values
    1. word
    2. spoken
    3. picture
    4. sound

## Examples
* A trail will be described by three of these stim-codes. 
* A an example is {2 : {con:b/0 pos:f1/1 stim:wrd/0}}, {3 : {con:b/0 pos:tg/2 stim:wrd/0}}, {1: {con:b/0 pos:f2/0 stim:wrd/0}} 
    * The first dictionary has a stim-code value of 2 and is described by a baseline condition, position as flanker 1, and stimulus as a word. All three dictionaries will have a baseline condition. The second dictionary's position is target and stimulus is also a word. The last dictionary has a position as flanker 2 and stimulus as word. These combinations of stim-codes means the following: A modality of visual (V) , lexical status of lexical (L, a word) and a stimulus type of spelled word (VL). Another way to signify this is V-VL-L. 