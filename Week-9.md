# Week 9

We continued the training from the last week. We restored the checkpoints and ran the training for 40 more epochs. The training ran for around 60 hours and the plots for training loss and validation loss can be found below.

![Training Loss](https://github.com/v3nkyc0d3z/MR_SuperRes/blob/master/Images/week%209/Training%20loss.PNG) ![Validation loss](https://github.com/v3nkyc0d3z/MR_SuperRes/blob/master/Images/week%209/Validation%20Loss.PNG)

The training results can be seen below.

![result](https://github.com/v3nkyc0d3z/MR_SuperRes/blob/master/Images/week%209/result.png)

It can be observed from the above results that the squared artifacts which we got on 10 epochs disappeared. The model has also improved in reducing the noise present on regions outside the Region Of Interest(ROI). These artifacts were generated while performing the lossy compression on the ground truth images while generating the LR images.