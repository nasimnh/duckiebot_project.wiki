# Functionality

Once the lane following and object detection is running, make the duckiebot decide which direction to move to. To do this, we subscribe to the topic `/darknet_ros/boundingboxes` and use the variable `xmin` under the `darknet_ros_msgs/BoundingBoxes` message to determine the location of an object. There are three other variables available such as `ymin` `xmax` `ymax`. However, using just the `xmin` value would be more than enough for the task.

Set the range of `xmin` for each position of the road signs by checking the lowest and highest values of `xmin` around an imaginary box on each lane as shown below

<img src="https://github.com/nasimnh/duckiebot_project/blob/master/Screenshot%20from%202020-06-14%2018-51-24.png" alt="xmin range" width="500" height="400">

Using the xmin ranges found the following logic is added to the `junction_following` node

```python
if bounding_msg.bounding_boxes[0].xmin in range(380, 505) and bounding_msg.bounding_boxes[1].xmin in range(0, 100):
    lane_follower.LaneFollower().stop
    direction = "Go straight"
    self.direction_pub.publish(direction)
if bounding_msg.bounding_boxes[1].xmin in range(380, 505) and bounding_msg.bounding_boxes[0].xmin in range(0, 100):
    lane_follower.LaneFollower().stop
    direction = "Go straight"
    self.direction_pub.publish(direction)
```

Since we cannot determine which object is being detected first, two if conditions are included for either order of detection.

We get the xmin vlaue of each object by using `bounding_msg.bounding_boxes[i].xmin` where `bounding_msg` is the msg `darknet_ros_msgs/BoundingBoxes` and `i` is just the index of the object being detected. `range(380, 505)` is the xmin range for the road sign present on the right side of the duckiebot and `range(0, 100)` is the xmin range for the road sign present on the left of the duckiebot.Once the duckiebot knows the location of the road signs, it stops the `LaneFollower` node and then it publishes the string `Go straight`. The same logic is then used for the other two directions

```python
if bounding_msg.bounding_boxes[1].xmin in range(380, 505) and bounding_msg.bounding_boxes[0].xmin in range(225, 365):
    lane_follower.LaneFollower().stop
    direction = "Go left"
    self.direction_pub.publish(direction)
if bounding_msg.bounding_boxes[0].xmin in range(380, 505) and bounding_msg.bounding_boxes[1].xmin in range(225, 365):
    lane_follower.LaneFollower().stop
    direction = "Go left"
    self.direction_pub.publish(direction)
if bounding_msg.bounding_boxes[1].xmin in range(0, 100) and bounding_msg.bounding_boxes[0].xmin in range(225, 365):
    lane_follower.LaneFollower().stop
    direction = "Go right"
    self.direction_pub.publish(direction)
if bounding_msg.bounding_boxes[0].xmin in range(0, 100) and bounding_msg.bounding_boxes[1].xmin in range(225, 365):
    lane_follower.LaneFollower().stop
    direction = "Go right"
    self.direction_pub.publish(direction)
```

## Final Output

### Road blocked on the left and right

<img src="https://github.com/nasimnh/duckiebot_project/blob/master/Screenshot%20from%202020-06-14%2019-21-26.png" alt="Go straight" width="600" height="400">

### Road blocked on the left and ahead

<img src="https://github.com/nasimnh/duckiebot_project/blob/master/Screenshot%20from%202020-06-14%2019-21-38.png" alt="Go right" width="600" height="400">

### Road blocked on the right and ahead

<img src="https://github.com/nasimnh/duckiebot_project/blob/master/Screenshot%20from%202020-06-14%2019-21-49.png" alt="Go left" width="600" height="400">