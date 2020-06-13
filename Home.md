# Road sign detection

Once the lane following is successfully done, we move onto the object detection. Using YOLO object detection, the road sign needs to be trained and tested.

Firstly using the labelImg package, we need to label each image based on the class, in this case there is only one class called no_entry.

## Label Images
To create the dataset with labels, we will use the following repository which can be cloned and used.

`git clone https://github.com/tzutalin/labelImg.git`

Instructions on how to use this tool can be found in the following link:

https://github.com/tzutalin/labelImg

Create a ROS bag and record the duckiebot image topic and then convert the bag into images.

`rosbag record /duckiebot/camera_node/image/rect`

Instructions on how to convert a ROS bag into images can be found in the following link:

http://wiki.ros.org/rosbag/Tutorials/Exporting%20image%20and%20video%20data

The object that needs to be trained is a road sign that says No Entry and has been defined as a class called `no_entry`.

<img src="https://github.com/nasimnh/duckiebot_project/blob/master/image.png" alt="No Entry road sign" width="200" height="300">

## Training
The training of these labelled images are done on google colab while following the instructions step by step in the following link:

https://github.com/lasithaya/Robotics-Studio-2/wiki/Week6-:-Train-the-YOLO-object-detector

Once it has been trained using YOLO, using the weights we can then run the YOLO object detection as mentioned in https://github.com/lasithaya/darknet_ros/blob/master/README.md

The output was as follows

<img src="https://github.com/nasimnh/duckiebot_project/blob/master/Screenshot%20from%202020-06-13%2019-14-19.png" alt="Object Detection output" width="500" height="400">


