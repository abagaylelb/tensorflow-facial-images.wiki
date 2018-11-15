The first step to utilizing Tensorflow is to get an image dataset you would like to use to train and test the model. This is the lengthiest step in the tutorial (hopefully) and may take several hours to accomplish labeling and sorting the data.

# a. Getting Images

There are several options for datasets: 
- **You can take pictures yourself.** 
If you do this, you will need to take several hundred and try your best to maintain similar lighting and background conditions.
- ***You can use a public dataset.***
For this tutorial, I am using the Color FERET database (https://www.nist.gov/itl/iad/image-group/color-feret-database). I requested permission and have been using this dataset for a research project. Other datasets are also available to use and are easier to get if you are not trying to use human faces. 
- **You can scrape Google images.**
Alternatively, you can gather images using a Google image search and build a dataset that way. However, it will be necessary to go through the images to make sure each fits what you want and that there are no duplicates. Also, because of copyright issues, you may not be able to use your results in any official capacity. 
A plugin you can use for this: https://chrome.google.com/webstore/detail/fatkun-batch-download-ima/nnjjahlikiabnchcpehcpkdeckfgnohf?hl=en

# b. Labeling Images
Once you have your image set, which may come in different forms, you will want to label your images to fit the categories you want to train your model to recognize. As a good goal, you should try to have several hundred images per category and aim to have a couple thousand images total if possible. 

For this example, I have an image set that contains images of men and women. The FARET database has a text file for each image that has the person's gender and other demographic information. I have roughly 1500 total usable images that are using a front-facing angle that I will need to separate for this example.

I want the model to recognize the difference between men and women, so I have created two folders - one called male and one called female - that I will separate the images into. After this is done, I have two folders that contain roughly the same amount of photos.

![Image of Folders](https://github.com/abagaylelb/tensorflow-facial-images/blob/master/image.png)

# c. Sorting Images
The thing about machine learning is that if you test the model with an image that the model was trained with, it will likely do a good job of classifying it. So, I am going to take between 10-20% of the images I have and put remove them from the folders to use for testing later. The best way to do this is just to do it randomly so as not to create image bias by selecting certain photos to test on. I will ensure that there is demographic diversity in the test set, however. 


 