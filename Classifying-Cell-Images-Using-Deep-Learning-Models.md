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

## Methodology

The main technical methods used in the whole experiment are listed below:

### Python

Python is a cross-platform programming language, as well as a high-level scripting language that combines interpretation, compilation, interactivity and object-oriented, which was initially designed by shell coders. With the continuous update of the version and the addition of new language features, the more it is used for the development of independent and large-scale projects.

Python’s package management, which is a collection of modules, can provide us with functions written by others. For example, the API of the CSV module implements the reading and writing of form data in CSV format; its mean syntax is as follow:

```
import csv 
 with open('gt_training.csv',"rt", encoding="utf-8") as csvfile: 
    reader = csv.reader(csvfile)
    rows = [row for row in reader]
    for row in rows:
        ...
```

### Deep Learning

Deep learning is a sort of AI function that mimics the way the human brain worked when processing data used to detect objects, recognise speech, translate language and make decisions. Deep learning AI can learn unsupervised from unstructured and unlabelled data. The process of deep learning is equivalent to the operation of regression. A neural network is a model that contains a large number of undetermined parameters. The learning process is to fill in these uncertain parameters. This process needs to refer to the backpropagation algorithm.
 
The backpropagation algorithm works by calculating the gradient of the loss function for each weight through a chain rule, one slope at a time, iterating backwards from the last level to avoid redundant calculation of intermediate terms in the chain rule. The steps to perform a deep learning model is as follow:
 
1)	Design layer structures;
2)	Set up deep learning layers;
3)	Define loss function and optimiser;
4)  Train the model with training data;
5)  Predict the test data.

### CNN

The CNN stands for the convolutional neural network, which is a kind of feedforward neural network that includes convolution computing and has a fully connected system. As one of the usual methods in deep learning, CNN has representative learning capabilities and can do the shift-invariant classification of input information due to its hierarchical structure, so they are also named shift-invariant artificial neural networks.

<div align=center>
<img width="605" src="https://user-images.githubusercontent.com/20459298/233107716-956f513f-f866-4160-bf12-d8f7523451c3.png"/><br>
<b>Figure 2: The architecture of original CNN</b>
</div>

The training steps of CNN model are as below: 
 
1)	Input the training data into the model;
2)	Obtain the result from the current model;
3)	Calculate the loss with loss functions;
4)	Gain gradients by backpropagating the loss;
5)	Update model weights with gradient vectors and pre-defined learning rate.

### Pytorch

PyTorch is an open-source library for Python machine learning, based on Torch, C++ implements the bottom layer, and it plays an essential role in AI fields, such as natural language processing. It was initially developed by Facebook’s AI research team and used in Uber’s probabilistic programming software Pyro. PyTorch has two main features: Tensor calculation like NumPy, which can be accelerated by GPU;
 
To install it via pip, we can use the command line generator on Pytorch official index (https://pytorch.org/get-started/locally/) to automatically create the installation command line and copy it into the terminal of our system. Directly using ‘pip install pytorch’ or ‘pip3 install --upgrade alexnet_pytorch’ may cause pip to return errors.

<div align=center>
<img width="605" src="https://user-images.githubusercontent.com/20459298/233107811-bd66a2e9-ddc9-42d1-920d-810313250912.png"/><br>
<b>Figure 3: The command line generator on Pytorch official website</b>
</div>

### AlexNet

AlexNet took part in the ImageNet Large-Scale Visual Recognition Challenge on 30 September 2012. The network's top 5 errors were 15.3%, 10.8 percentage points lower than the second place. The main result of the original paper was that the depth of the model was critical to its high performance and that the model was computationally expensive but feasible due to the use of a GPU in the training process.

<div align=center>
<img width="605" src="https://user-images.githubusercontent.com/20459298/233107927-487cb63c-4895-44b8-9007-bda42ae1c661.png"/><br>
<b>Figure 4: The structure of the AlexNet</b>
</div>

The steps to finetune the pre-trained AlexNet on Pytorch are as follow: 
 
1)	Construct the cell image classification model; 
2)	Initialise the weights of the model from the pre-trained model; 
3)	Modify class number to six; 
4)	Train the model with preferred epochs; 
5)	Justify the accuracy of the model by test sets.

### Data Augmentation

Data augmentation is like an image pre-processing in the training phase. When our dataset is not enough for training, and we cannot find more images to supplement our dataset, data augmentation is a good way to expand our dataset. This process is like the practice questions for students are not enough, change the existing questions and continue to train the students. There are many data augmentation methods, such as:

1) Crop, rotation, flip, hue, saturation, exposure, aspect;
2) MixUp;
3)	CutMix;
4)	Mosaic;
5) Blur;

<div align=center>
<img width="605" src="https://user-images.githubusercontent.com/20459298/233108002-d4be2fe8-8bea-4e62-a1f8-c6accd52b3d0.png"/><br>
<b>Figure 5: All kinds of data augmentation methods</b>
</div>

But we need to pay attention to maintaining the correctness of the answer when performing data augmentation, or our model would learn the wrong knowledge.

