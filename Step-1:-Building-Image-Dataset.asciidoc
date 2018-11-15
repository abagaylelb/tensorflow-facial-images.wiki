The first step to utilizing Tensorflow is to get an image dataset you would like to use to train and test the model. 

There are several options for datasets: 
- You can take pictures yourself. 
If you do this, you will need to take several hundred and try your best to maintain similar lighting and background conditions.
- You can use a public dataset. 
For this tutorial, I am using the Color FERET database (https://www.nist.gov/itl/iad/image-group/color-feret-database). I requested permission and have been using this dataset for a research project. Other datasets are also available to use and are easier to get if you are not trying to use human faces. 
- You can scrape Google images.
Alternatively, you can gather images using a Google image search and build a dataset that way. However, it will be necessary to go through the images to make sure each fits what you want and that there are no duplicates. Also, because of copyright issues, you may not be able to use your results in any official capacity. 