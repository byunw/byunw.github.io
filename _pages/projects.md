---
permalink: /projects/
layout: single
title: "Single-Lead ECG Classification"
author_profile: false
---


## Contributor

Woosuk Byun (변우석). I received a master in computer science (machine learning) from Rochester Institute of Technology. 

## Problem Statement

Classifying single-lead ECG recordings into four classes: Normal (N), Atrial Fibrillation (A), Other Rhythm (O), and Noisy (~). 

## System

My system has a 48GB memory, a SSD and a CPU and a GPU (on the same chip). 

## Dataset

every 8,528 mat file is 300 Hz but the length of each file differs. The longest is 18,286 samples and the shortest is 2,714 samples (each sample's unit is µV and each sample is stored as 2 bytes on the SSD) and each 1 lead ECG has a label (N,A,O,~) on the SSD too. 5,050 ECGs are labeled as N. 738 ECGs are labeled as A. 2,456 ECGs are labeled as O. 284 ECGs are labeled as ~. The training dataset had 5,969 samples and had approximately the same distribution of N,A,O,~ as that of the original dataset. The validation dataset had 1,279 data samples and had approximately the same distribution of N,A,O,~ of the original dataset. The test dataset had 1,280 data samples and had approximately the same distribution of N,A,O,~ of the original dataset. 

## Data Preprocessing
 5,977 of 8528 ecgs have the length of exactly 9000. 1,584 of 8528 ecgs have the length longer than 9000. 967 of 8,528 ecgs have the length shorter than 9000.
 Each sample of all the ecgs are represented as 2 bytes on the SSD. 
 The corresponding ecg will be loaded onto the CPU managed ram from the SSD and it will be converted into float32. Then, each ecg value will be normalized.
 
   
     
## Training

My GoogleColab consists of 4 cells. Let's talk about what each cell does in this section.
The code in the first cell copies 3 files and a folder to /content.
Similar to the first cell, the second cell does not have much code. The second cell only has the following code: !nvidia-smi.
By running the code, I can know which device was assigned. In my case, a NVIDIA A100-SXM4-80GB was assigned. 
I do not yet know the internal of NVIDIA A100-SXM4-80GB. 

Before the training happens, the training dataset is loaded onto the ram (not onto the GPU).
Since the GPU will be used, the value of device.type will be "cuda" (device.type value gets stored on the ram). 3047,1044 parameters are first loaded onto the ram and they are copied to the GPU. The learning rate is initially 3e-5 and the epoch is 20. epoch and learning rate are called hyperparameters. 

The loss is calculated for each epoch. Before the forward pass happens, the current batch of 1-lead ecgs are loaded onto the ram
and are copied to the GPU. The corresponding labels are also loaded onto the ram and are copied to the GPU. Now, Let's dive into the internal
of Hubert-ECG. The first layer of Hubert-ECG is the convolution layer and this convolution layer converts 1-lead ecg (a vector of size 9,000) into a matrix of size 512x2248. The next layer is GELUActivation layer and this layer's output has the same dimension as before 512x2248. The next layer (GroupNormalization) preserves the same dimension as before 512x2248. The output of the GroupNormalization layer is fed into the convolutional layer and the output of the convolution layer is 512x1123.
This 512x1123 matrix is fed into the GeluActivation layer whose output has the dimension of 512x1123 and this output is again fed into the conv layer and the conv layer produces a matrix of 512x1123. The second GeluActivation layer produces a matrix of 512x1123 and the third conv layer produces a matrix of 512x561 and the output of the third convolutional layer is fed into the third GeluActivation layer and this GeluActivation layer produces a matrix of 512x561 and the next conv layer produces a matrix of 512x280 and the next GeluActivation layer produces a matrix of 512x280. Then the LayerNormalization layer produces a matrix of 512x280 and each column of this matrix is fed into the fully-connected neural network which produces a vector of 512 elements, resulting in a matrix of 512x280. And this matrix stays the same even after the Dropout. The matrix after the Dropout layer will result in a matrix of 512x281 after the convolutional layer and the HubertSamePadLayer truncates the last column, resulting in a matrix of 512x280 and GeluActivation layer is applied on the 512x280 matrix, resulting in a matrix of 512x280. 

To be written more soon. 

## Evaluation

To be written soon.













