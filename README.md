# Handwritten Character Recognition Using CNN
CodeAlpha Machine Learning Internship

## Objective
Recognise handwritten digits (0-9) and letters (A-Z), 36 classes in total.

## Datasets
- MNIST digits: 60,000 training and 10,000 test images
- EMNIST Letters: 124,800 training and 20,800 test images
  (capital and small letters share one class)

## Model
Conv2D(32), MaxPooling, Conv2D(64), MaxPooling, Flatten,
Dense(128), Dropout(0.3), Dense(36, softmax)

## Training
Adam optimiser, 10 epochs, batch size 64, 10% validation split

## Results
Test accuracy: 95.42%

Most common mistakes (actual → predicted):
L → I (194), I → L (143), G → Q (94), Q → G (62), V → U (42)

## What I observed
The model performs well overall, with 95.45% test accuracy across 36
classes. Digits are recognised more reliably than letters.

The biggest confusion is between I and L. Of 800 test images each, 194 L's
were predicted as I and 143 I's as L. This is likely because a capital I
and a small l are often written as a single vertical line, and the dataset
puts capital and small letters in one class.

G is also often predicted as Q (94 times), probably because small g and q
both have a round top with a tail going down. V is sometimes predicted as U
(42 times), likely when the bottom of the V is written in a rounded way.

To improve the model, I could try data augmentation (small rotations and
shifts) or a deeper network. For I and L, recognising whole words could
help, because the nearby letters give context that one image cannot.

## How to run
Open the notebook in Google Colab and run all cells in order.
