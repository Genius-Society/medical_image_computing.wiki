Welcome to the HEp-2_cell_classification wiki!

## Purpose

This project is to exercise how to use deep CNN models to classify cell images. Efficient Human Epithelial-2 (HEp-2) cell image classification can facilitate the diagnosis of many autoimmune diseases.

## Data

The HEp-2 cell images are from the international competition on cell image classification hosted by International Conference on Pattern Recognition in 2014. The images have been pre-partitioned into training set (8701 images), validation set (2175 images), and test set (2720 images). In addition, a .csv file is enclosed. It contains the category of each image. This file consists of two columns: the first column is the image IDs of all the 13,596 images, and the IDs are consistent with the names of the images in the three sets; and the second column is the category of the cell image.

## Tasks

Please finetune the pretrained AlexNet model for the cell image classification task. Specifically, you need to:

(1) use the architecture of AlexNet to construct the cell image classification model;

(2) use the weights in the pretrained AlexNet to initialize the weights of the model;

(3) change the number of neurons in the output layer (i.e., number of classes) in the model from 1000 (used by imageNet)  to 6 classes (used in the task);

(4) Train the model for a few epochs;

(5) Use the finetuned model to classify the test cell images.

## Aims & Background

### Aims

This project aims to classify cell images using deep CNN models.
 
Our task consists of five steps: 
1)	Construct our cell image classification model using AlexNet framework; 
2)	Initialise the weights in the pre-trained AlexNet for our model; 
3)	Modify the number of neurons in the output layer in our model into six classes; 
4)	Train our model for a few epochs; 
5)	Classify the test cell images using the fine-tuned model.
 
The training set contains 8,701 images, the validation set includes 2,175 cell images, and the test set contains 2,720 cell images. Besides, there is a label file containing ID and category of the overall 13,596 cell images. These are all our experiment materials from the international competition on cell image classification hosted by the International Conference on Pattern Recognition in 2014 (ICPR2014).

<div align=center><b>Table 1: The usage of three sorts of dataset</b><br></div>

| Dataset type | Usage |
| --- | --- |
| Training set | They are data samples used for model fitting; |
| Validation set | It is a set of samples set aside separately during model training used to adjust the hyperparameters of the model and to conduct a preliminary evaluation of the model's capabilities; |
| Test set | It can evaluate the generalization ability of the final model but not as a basis for algorithm-related selection such as parameter tuning and feature selection. |

### Background

The human epithelial 2 (HEp-2) cells are epithelial cells of carcinoma of the larynx human. They are used for laboratory diagnostics for the detection of autoimmune antibodies and antinuclear antibodies. This specific type of cells represents the substrate of choice for the search for autoimmune antibodies with the indirect immunofluorescence technique due to their tumour nature.

<div align=center>
<img width="605" src="https://user-images.githubusercontent.com/20459298/233107373-c7518fcd-2fae-4e6d-9979-1679345df4cd.png"/><br>
<b>Figure 1: HEp-2 example cell images of ICPR2014 dataset</b>
</div>

Efficient image classification of HEp-2 cells can facilitate the diagnosis of many autoimmune diseases. That is why we make a classification for HEp-2 cells. However, image classification is a heavy workload and requires high accuracy. Manual search is unrealistic; traditional image segmentation algorithms are not enough to meet the demand. Therefore, the use of a deep CNN-based image segmentation algorithm is more appropriate.

## Discussion & Conclusion

### Discussion

Transfer learning: we can use the pretrained model and change some part of it to improve the training performance. This is because this pretrained model has trained in large dataset such as ImageNet. Therefore, this model has a stronger learning ability. In addition, we need to save the model parameters within the training process in order to evaluate it and retrain this task.
 
Overfitting: due to the small dataset of our input images, the overfitting problem will become the most effective issue. The best way to decrease the influence of overfitting is using the “Dropout” function during the fully connected layer.
 
Learning rate: according to our experiment, the large learning will study fast in the beginning. However, the large learning rate will easily lead training accuracy to not change too much after several epochs. In addition, too small a learning rate still cannot receive better performance. Therefore, we can use schedule function to change learning from large to small to receive better performance.

### Conclusion

In conclusion, we finish the dataset establishing process, model establishing process and model training and evaluating process. We finally received a test accuracy of 92% using the following parameters:

<div align=center><b>Table 2: Experiment parameters</b><br>

| Parameter | epoch | iteration | batch_size |
| :---: | :---: | :---: | :---: |
| Value | 40 | 10 | 4 |

</div>

### Future work

We need to fine-tune the topology structure of AlexNet network to find more accurate parameters for the application scenario of HEp-2 cell image classification but finding the network structure most adaptive for this application scenario requires a lot of experiments. It is a task requiring a considerable workload. To improve search efficiency, using auto-machine learning to explore more optimised network structure is an efficient option. That is to use a small part of the data set to test the network performance under a specific topological structure, convolution kernel size and other parameters. When we obtain the locally optimal solution after multiple trials, then we can use the extensive data set for training.
 
We can also try other CNN frameworks as the base network to fine-tune structure and look for a more accurate method for HEp-2 cell image classification. No matter from the aspect of accuracy or time cost, any small optimisation is an improvement. The brief orientations for labour focus on the classifier, activation functions, loss functions, topology structure of convolutional layers, etc. For example, we can change the FC layer into SVM as the classifier and compare the performance of the two kinds of the classifier. We can also change Cross-entropy loss function into smooth L1 loss and make a comparison. Besides, we can change the current activation function into Mish function and make a comparison.