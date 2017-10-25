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
The retrain can be run by `python retrain.py --FLAGS`. There are many supported flag parameters, all of them are detailed ![here](https://github.com/ronny3050/MobileNet/wiki/Supported-Flags-for-Retraining). For example,

```
python retrain.py --image_dir Flowers
                  --how_many_training_steps 600
                  --architecture mobilenet_1.0_224
```
# 3. Inference
The trained graph in 2 can be used for inference in two ways - extracting the features from the last hidden layer before classification or by predicting label, given an input query image.
## 3a. Extracting features (bottleneck values)
Features can be extracted by `python extractFeatures.py --FLAGS`. There are three required flags:

FLAGS | Help
------|----|
image_dir | Directory where the testing images are located |
model | Path to the frozen trained graph (.pb) |
feat_name | Mat filename to save the extracted features and corresponding labels (.mat)

## 3b. Predicting labels
The trained graph can also be used for labeling an image. To do so, run `python label_image.py --FLAGS`. The following flags are supported:

FLAGS | Help
------|-----|
image | Path to the testing image for inference. |
num_top_predictions | Number of predictions to display (Default 5) |
graph | Absolute path to graph (.pb) |
labels | Absolute path to the labels file (.txt) 
output_layer | Name of the result operation (Default 'final_result:0') |
input_layer | Name of the input operation (Default 'DecodeJpeg/contents:0') |