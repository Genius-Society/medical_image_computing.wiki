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

## Methodology

### FSL

FSL stands for FMRIB Software Library, which is a comprehensive library of analysis tools for FMRI, MRI and DTI brain imaging data. Most of the tools in FSL can be run both from the command line and as GUIs. For example, the FSLeyes, we can browse and process brain images by UI operations on FSLeyes rather than typing command lines. This function is good because we are likely to type wrong commands into a terminal when we want to do some operations, and it helps us avoid boring typing behaviours. In this project, we are using this library to conduct brain image preprocessing, because all the wanted functions among the steps to achieve our goal are integrated into this library. With the combination of Unix Shell commands, we can process brain images in batches. 

### Shell & Python

#### Shell Script

A Shell provides an interface to the Unix system. It gathers input and executes computer programs based on the input. As a program finishes executing, it displays that program's output.

The base concept of a shell script is a list of commands, which are in the order of execution. In this project, the shell script plays an essential role in brain image preprocessing. The batch commands of brain extraction, tissue segmentation, registration and measurement all rely on the shell script. 
 
Shell Script can also define variables; this function not only decreases the error rate of programming but also turns code briefer and more precise. In this project, using variables to replace many prolix file paths is a good option. 

#### Python

Python is a cross-platform programming language, which is a high-level scripting language that combines interpretation, compilation, interactivity and object-oriented. It was initially for writing shells. With the continuous update of the version and the addition of new language features, the more it is used for the development of independent and large-scale projects. 

Besides, Python’s package management, which is a collection of modules, can provide us with functions written by others. For example, the API of the SVM training module is from the third-party group called “sklearn”, and its installation depends on “pip”, which is a syntax from the package management. 

### SVM

SVM stands for Support Vector Machine, it is a generalized linear classifier that performs binary classification of data according to supervised learning, and its decision boundary is the maximum margin for solving the maximum-margin hyperplane. SVMs belong to supervised learning machine learning models widely used for classification and regression tasks.

<div align=center>
<img width="605" src="https://user-images.githubusercontent.com/20459298/233102584-ea468900-ec27-4130-860c-f10559b12303.png"/><br>
<b>Figure 2: Schematic diagram of SVM</b>
</div>

### Steps to achieve the goal

#### Skull Stripping

This step aims to extract the brain from raw MRI images because AD features embody in brain shapes. We can use the “bet” command in the FSL environment to achieve brain extraction and browse the result using FSLeyes. The argument “-c” leads the location parameters; if the location is not ideal for view, we will use that argument to refine brain extraction results. 
 
In this project, we need to insert related command lines into the assigned position of the Unix Shell, because the data contains many subjects, which requires batch addressing.

#### Tissue Segmentation

This step aims to segment the brain into grey matters. We can use the “fast” command in the FSL environment to achieve tissue segmentation. Here we need to generate the mask excluding CSF mask and white mask. The related batch commands integrate into Shell Script. The segmentation step will generate many mid products, so using the “rm” command to clean temp files is necessary. The most time cost of one single segmentation operation mainly comes from “fast” command.

#### Registration

This step aims to register the common space to native space, so it is usually called brain image alignment. This procedure can align different brain image slices and find locations of slices with the most similar orientation to each other. It contains two sorts of registration: affine registration and deformable registration. Affine registration is a linear transform, while deformable registration is a non-linear transform. Here shows the difference between the two types of registration: 

<div align=center><b>Table 1: Comparison between affine and deformable registration</b><br>

| Registration type | FSL command | Trandform type | Time cost for single(min) | Generate coeff |
| --- | --- | --- | --- | --- |
| Affine | reg_aladin | Linear | 15 | no |
| Deformable | reg_f3d | Non-Linear | 22 | yes |

</div>

Then transform atlas with the “coeff” file generated by deformable registration, to achieve that, we should use the “reg_resample” command in FSL. This procedure also takes a relatively long time. 

#### Measurement

This step aims to measure the volumes of ROIs with the generated masks(transformed atlas). Currently, the command “fslstats” is useful; the inputs of this command are image and mask, respectively. The image awaits to calculate overlay volumes of transformed altas for ROI volumes; these volumes carry shape and position information of the brain, which can reflect the physical status of the tested brain image. Then the volume data formed as a “.csv” file will be used for training the classifier, which is the preparation for AD prediction. From now on, all the shell script works are over. 

#### Classification

This step is to train the SVM classifier and use the trained SVM to make AD predictions, which depends on Python. The grey matter of AD patients has lesions at the designated location. Its classification condition is to learn many AD lesion features at the lesions, and then give a new MRI image to determine whether there are AD lesions at multiple locations of lesions. The whole process is like a regression of a mathematical model, which embodies the essence of machine learning. The computation of accuracy is required to test the performance of a trained classifier.

