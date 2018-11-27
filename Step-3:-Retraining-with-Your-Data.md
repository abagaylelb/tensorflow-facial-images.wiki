Using Tensorflow with your data requires running a couple of scripts. 

# a. Setting Up Folders

The scripts require for your images in your datasets to be in certain places within the folder structure. Navigate to ```tf_files``` and copy your dataset folders into there. So, you should have a structure that is ```tf_files/male``` and ```tf_files/female``` with any other folders that are already there. 

# b. Retraining the model

Tensorflow has ready-made models you can retrain with your data. There are several parameters we will leave as their defaults, but you can mess around with how many bottlenecks you want and how much data should be saved for testing as well.

Use the following script to create an initial model using your data: 

```python -m scripts.retrain \  --bottleneck_dir=tf_files/bottlenecks \  --model_dir=tf_files/models/"${ARCHITECTURE}" \  --summaries_dir=tf_files/training_summaries/"${ARCHITECTURE}" \  --output_graph=tf_files/retrained_graph.pb \  --output_labels=tf_files/retrained_labels.txt \  --architecture="mobilenet_0.50_224" \  --image_dir=tf_files```

If everything goes as it should, it will take several minutes for this process to complete and several messages should run through your command window.