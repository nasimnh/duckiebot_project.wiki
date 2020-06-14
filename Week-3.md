# Functionality

Once the lane following and object detection is running, make the duckiebot decide which direction to move to. To do this, we subscribe to the topic `/darknet_ros/boundingboxes` and use the variable `xmin` under the `darknet_ros_msgs/BoundingBoxes` message to determine the location of an object. There are three other variables available such as `ymin` `xmax` `ymax`. However, using just the `xmin` value would be more than enough for the task.

Set the range of `xmin` for each position of the road signs by checking the lowest and highest values of `xmin` around an imaginary box on each lane as shown below

