In order to use your newly created image dataset, you will need to install Tensorflow and set up the correct directories on your computer. Tensorflow has an in-depth tutorial of how to do this (https://www.tensorflow.org/install/), but the basics are below.

# a. Install Python 3
Link to the latest version: https://www.python.org/downloads/
Tensorflow for Windows only works with Python 3.3-3.6. Other operating systems work with Python 2.7 and Python 3 versions. 

Make sure when you install Python you also install **pip**. This will allow you to download Tensorflow.

# b. Install Tensorflow
Using pip, you can install Tensorflow.

To install the current release for CPU-only (adequate for small models):

```pip install tensorflow```

Use the GPU package for CUDA-enabled GPU cards (better for larger projects):

```pip install tensorflow-gpu```

Next, verify the install worked properly:

```python3 -c "import tensorflow as tf; tf.enable_eager_execution(); print(tf.reduce_sum(tf.random_normal([1000, 1000])))"```