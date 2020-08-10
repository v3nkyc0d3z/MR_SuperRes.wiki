# Week 1

## Dataset and DataLoader
The primary task of this project is to build the data loader class. We have chosen to handle IXI-T1 dataset and it has a bunch of 581 brain scans(volumetric data). The whole volume weighs about 4.5GB and it would be a ridiculous idea to hold the entire data into the memory before running the task. This is where pytorch's [custom datasets and data loaders](https://pytorch.org/tutorials/beginner/data_loading_tutorial.html) class comes into play. This [file](https://github.com/v3nkyc0d3z/MR_SuperRes/blob/master/MRIBrainData.py) has the custom dataset class. The dataset class reads the given nii file and alters the **affine matrix** to downsample the image. It also handles the image resizing. The given data set is of size 256x256xX(slices) for computational efficiency we have reduced the matrix size to 128x128x128. The data set class returns data as a list containing a pair of original data and the reduced data. An example of the original image and the reduced image can be seen in the figure below

![Actual and reduced](https://github.com/v3nkyc0d3z/MR_SuperRes/blob/master/Images/Input.PNG)

The images at the top represents the slices in all three directions of the original image and the images at the bottom represents the same perspectives of the reduced images. The images were downsampled by a factor of 2. The DataLoader class takes in the data from the dataset and batches them. These batches are then fed into the training loop.

## 3D UNet
