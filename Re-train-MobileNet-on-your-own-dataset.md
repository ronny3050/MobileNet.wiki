To use MobileNet for fine-tuning on your own dataset, the following steps must be taken:

1. Organize your dataset folder
2. Run `retrain.py` with flags
3. Extract features or predict labels

# 1. Organizing dataset
The dataset has to be organized such that the root folder contains sub-folders for each class, and each sub-folder contains sample images from that class. The sub-folder names correspond to the class labels. For example,
 
```~/flower_photos/daisy/photo1.jpg
~/flower_photos/daisy/photo2.jpg
...
~/flower_photos/rose/anotherphoto77.jpg
...
~/flower_photos/sunflower/somepicture.jpg
```
# 2. Running retraining script
The retrain can be run by `python retrain.py --FLAGS`. There are many supported flag parameters, all of them are detailed below.




