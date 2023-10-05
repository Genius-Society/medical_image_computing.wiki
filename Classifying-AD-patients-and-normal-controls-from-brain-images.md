Welcome to the AD-prediction wiki!

## Purpose

This project is for AD prediction. Students are expected to be applying what they have learnt in Lab 1 about brain image processing and in Lab 2 about medical image classification to complete this project. 
This is a group-work based project. 

## Data

There are 40 subjects (being either AD patients or normal controls) in the training set and 10 subjects in the test set. The T1-weighted MR brain images for all subjects are provided. In addition, the template images, and the brain AAL atlas could be found under the “Packages” directory.

## Tasks

Predict whether each of the 10 subjects in the test is an AD patient or not. This includes extracting the feature representation from each subject’s MR brain image and classifying these feature vectors using Support Vector Machines.  
For feature extraction, students have practiced how to measure the grey matter volume in a single ROI in Lab 1. Now you need to extend the measurement to the first 90 ROIs in AAL atlas for each subject. Therefore, you may do this by using unix shell programming to process these data in batch. A very simple tutorial about unix shell programming is provided in Canvas. Please follow the links in that document for further reading if you need.  The feature extraction process includes four sub-tasks: skullstripping, tissue segmentation (for grey matter), registration, and measurement. To make the tasks easier, we have provided templates of shell scripts to conduct these four sub-tasks, with main steps removed. Please complete those shell scripts for your tasks. It is worth noting that, in those templates, the files are assumed to be organized in a specific directory structure. Be careful to change the directories in the code if you want to use a different directory structure.

<div align=center>    
    <img width="50%" src="https://user-images.githubusercontent.com/20459298/233102075-16faff15-afa4-4a2f-b47a-0441d76ac156.PNG"/><br>
    <b>Figure 1: Folder Arrangement</b>
</div>

After feature extraction, each subject is represented by a 90-D feature vector. Please use Support Vector Machine for the classification. You may find the components in the feature vectors have large values and they change largely from feature to feature. You can conduct feature normalization before you apply SVM. For example, you can normalize each feature (across all training samples) to have a zero mean and a unit standard deviation. This may help your classification.

## Aims & Background

### Aims

This project is for AD prediction: using knowledge of brain image processing and medical image classification to classify AD patients and normal controls from brain images. 
 
There are 40 subjects (AD or normal controls) in the training set and ten issues in the testing set. What we need to do is to pre-process these 50 subjects into a format friendly to medical image classification. Then we need to use the 40 issues processed from the training set to train a classifier and test the performance of the classifier by the ten subjects processed from the testing set.

### Background

AD stands for Alzheimer's disease. It is a progressive, irreversible brain disorder that slowly destroys memory and thinking skills, and eventually the capability to perform the simplest tasks. Compared with a normal brain, the AD brain has many characteristics in shape, such as extreme shrinkage of the cerebral cortex, severely enlarged ventricles and severe shrinkage of the hippocampus. These features can be embodied in brain images so that we can achieve classifications of AD patients and normal controls from them by machine learning.

<div align=center>
<img width="605" src="https://user-images.githubusercontent.com/20459298/233102345-9b89a2bb-e91f-42cc-9164-ef4de7383b2d.png"/><br>
<b>Figure 1: Comparison between normal brain and brain affected by AD</b>
</div>

Brain image processing performs some operations on a brain image to get an enhanced image or to extract some useful information from it. Most common operations in brain image processing are brain extraction, brain image alignment, brain parcellation and brain tissue segmentation. In this project, brain image processing plays a role of pre-processing for the forward image classification.

## Discussion

There are some different choices that we faced during this project, and we can discuss these several problems.

### How to improve the results of skull stripping

In the skull stripping step, we have found that the initial results of skull stripping are not satisfied. Then we tried two different strategies to deal with this issue. Firstly, we tried to set the central position manually. Then, we used one shell command to finish this process. The advantage of manual operation is of high accuracy. However, it will cost more time to finish this part. The shell command can finish this improvement more quickly with satisfying results.

### Grey matter or grey matter mask

In the measurement step, we use the grey matter mask to calculate the area with the different AAL mask. However, in our first lab, we use the brain area calculated with two AAL masks. Then we think about this issue and try both grey matters and grey matter masks. Finally, we find that the volume result is the same. Therefore, we can use grey matter masks directly to calculate with different AAL masks.

However, the grey matter is not equal to the grey matter mask; this is because the mask only has position information.

### Volume or voxel

In the measurement step, we need to save the area information about different cases and AAL atlas. Here we face a choice of collecting volume values of voxel values. We choose voxel values because different patients may have different brain sizes, which may lead to a massive difference in different brain areas. When we use voxel, we mainly focus on image size, which can receive accurate results.

### Future improvement

During the registration process, we find that the calculation speed is relatively slow, maybe in the future, we can use GPU to help the calculation process FSL to increase the speed.
