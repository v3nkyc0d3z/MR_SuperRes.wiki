Update for the week:

We worked on the feedback provided about reducing the size of data. Now, we have trained the model for the actual matrix size(256x256x160), for now, we have handled the memory overflow by reducing the batch size. On further training, we have observed that the logits that are generated have dark patches in them we suspect that this might be due to bad weight initialization since the patches seem to follow the same pattern throughout a series of epochs. We will try to rectify that by using a different weight initializer.

![Actual and Predicted](https://github.com/v3nkyc0d3z/MR_SuperRes/blob/master/Images/Input1.jpeg)

Also based on the outputs that we have got so far we observed that the intricate details in the images are being compromised this could be because of the loss function. We will also try to come up with a better loss function implementation before the final submission next week. 