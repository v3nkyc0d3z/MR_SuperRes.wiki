# Literature Drafts

This page has the observations from all the literature that we went through, we will update this page throughout the project.

### [Brain MRI Super Resolution Using 3D Deep Densely Connected Neural Networks](https://arxiv.org/abs/1801.02728)

* The paper deals with the Super Resolution on MR Images which is similar to the task in out hand. The work achieves super-resolution on the Low Resolution Image(LR) using 3D Deep Convolution Neural Network, specifically using a DenseNet like architecture. 
* DenseNet architecture is a popular State of the Art image classification architecture that was presented in 2016. It has different levels of Dense blocks with bottleneck layers in between each dense blocks. The significance of this architecture is that each of the dense blocks has a residual connection between each of the previous dense blocks. The author modified this architecture for 3D inputs.
* The author also justifies the fact that performing 3D super resolution is better than a Single Image Super Resolution(SISR) on each of the slices, since a 2D image does not capture the structural informations of blood vessels.

#### LR image generation
In this work, the low-resolution images were created by truncating k-space instead of downsampling in the image domain, which more realistically represents the acquisition of low-resolution MRI scans.

#### Training
The images are sent into the model as patches of size 64x64x64. During the testing, the patches generated from the LR inputs are merged and the output SR image is generated. The training is done by optimizing the MSE Loss using an Adam optimizer with a learning rate of 10<sup>-5</sup>. SSIM and PSNR is used as evaluation metrics.

### [Deep Back-Projection Networks for Single Image Super-resolution](https://arxiv.org/pdf/1904.05677v2.pdf)

* The paper deals with the Single Image Super-Resolution, achieving the conversion of Low Resolution(LR) Images to High Resolution(HR) Images. Generally the feed forward architectures learn the features of low resolution inputs and the non linear mapping from those to a high resolution output. But, this approach uses a Deep Back Projection Network (DBPN) architecture which uses a iterative up and down sampling of the layers so that it can capture
features at each resolution that are helpful in recovering features at other resolution in a single framework. Each layer accomplishes the data augmentation to represent a certain features at LR and HR resolution.

* Adversarial training using the Generative Adversarial Network has been applied. PSNR and SSIM were used to evaluate the proposed method. The DBPN model is optimized by MSE loss only, then fine-tuned with the perceptual loss. In the adversarial setting, there are two blocks i.e., Generator and Discriminator. In this paper, the generator is a DBPN network, and the discriminator is a network with five hidden layers with batch normalization. The generator loss in this experiment is composed of four loss MSE, VGG, Style, and Adversarial loss.