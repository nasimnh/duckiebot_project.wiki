# Lane Following

The parameters that were changed in the provided lane following code were the mask threshold values which would support the color of the lane lines used. Factors that depend on these values are the color of the lines, lighting as well as positioning of the duckiebot. The source codes can be found in https://github.com/nasimnh/duckiebot_project/tree/master/duckiebot_lane_following/src/duckiebot_lane_following

```python
# Mask thresholds (HSV)
mask_lower_threshold = np.array([82, 44, 139])
mask_upper_threshold = np.array([96, 92, 187])
```
Furthermore, the stop() method in the LaneFollowing class was changed so that when it is called, `cmd_vel` is set to `0` both linear and angular.

```python
    def stop(self):
        cmd_vel = Twist()
	cmd_vel.linear.x = 0
	cmd_vel.angular.z = 0
        self.cmd_vel_pub.publish(cmd_vel)
```

Another node was created called `junction_following.py`. To start off in this, the publishers and subscribers were set as such

```python
        # Publisers
        self.cmd_vel_pub = rospy.Publisher('/cmd_vel', Twist, queue_size=1)
	self.direction_pub = rospy.Publisher('/junction_direction', String, queue_size=1)

        # Image subscriber
        #self.image_sub = rospy.Subscriber('/darknet_ros/detection_image', Image, self.image_callback)
	self.bound_sub = rospy.Subscriber('/darknet_ros/bounding_boxes', BoundingBoxes, self.bounding_callback)
```

This node calls the `lane_follower` node during initializing.
