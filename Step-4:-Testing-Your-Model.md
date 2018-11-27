Now that you have a trained model, you should test to see how it works. 

# a. Get Test Data

You should have saved images from your dataset that you did not use for training the model. Select some of those. 

Additionally, gather similar images from a different dataset with possibly different lighting conditions or angles to test the sensitivity of your model.

# b. Test Images

Use the following script to have your model label a test image. It will give you a guess of what the image is based on your labels and folders.

```python -m scripts.label_image  --graph=tf_files/retrained_graph.pb  --image=tf_files/photo_name_here.jpg```

If you supplied the model with enough testing data, tests you make from your original dataset should perform well. 

If the model performs poorly on images outside of the original dataset, your model may be overfitting to the dataset and not useful for labeling images outside of it. 