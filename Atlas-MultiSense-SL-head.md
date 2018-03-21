# Overview

이번 장에서는 rviz 사용해 시뮬레이션된 [MultiSense SL](http://files.carnegierobotics.com/products/MultiSense_SL/MultiSense_SL_brochure.pdf) 센서로 부터 기본적인 센서 스트림 시각화에 대해 소개한다.

Atlas robot simulation을 시작하여라:

    roslaunch drcsim_gazebo atlas.launch

the Gazebo gui should appear:

![](https://bitbucket.org/osrf/gazebo_tutorials/raw/default/drcsim_multisense/files/Atlas_launch.png)

## Using RVIZ for Visualization of Sensor Data

[rviz](http://ros.org/wiki/rviz)를 시작하여라.

    rosrun rviz rviz

그리고 [this tutorial](http://gazebosim.org/tutorials?tut=drcsim_visualization&cat=drcsim)를 통해 적절하게 rviz를 구성하여라.

More importantly, repeat the steps to setup camera and laser visualization but substitute ROS topics in the original instructions with following ROS topics:

  - camera image streams: `/multisense_sl/camera/left/image_raw` and `/multisense_sl/camera/right/image_raw` for left and right eye.
  - LIDAR data stream: `/multisense_sl/laser/scan`

**For drcsim >= 4.1.0**: If you are using atlas versions >= v3 (e.g. atlas\_v3.launch), the camera and laser topics have changed:

  - camera image streams: `/multisense/camera/left/image_raw` and `/multisense/camera/right/image_raw` for left and right eye.
  - LIDAR data stream: `/multisense/lidar_scan`

In addition to visualizing camera images and laser data, to visualize stereo point cloud, click `Add` button under the rviz *Displays* panel, select `PointCloud2` then click `OK`.  Set the Topic for the newly added PointCloud2 visual as `/multisense_sl/camera/points2`.  Now drop a box in front of the robot to see the point cloud visualization in rviz.

[[file:files/Atlas_rviz.png|640px]]

## Controlling the Head LIDAR spindle ##

To set rotation speed commands to the LIDAR spindle, open a new terminal and type

    rostopic pub --once /multisense_sl/set_spindle_speed std_msgs/Float64 '{data: 3.0}'

**For drcsim >= 4.1.0**: If you are using atlas versions >= v3 (e.g. atlas\_v3.launch), use the following command instead:

    rostopic pub --once /multisense/set_spindle_speed std_msgs/Float64 '{data: 3.0}'

Setting `Decay Time` under `LaserScan` in the rviz display panel to 5 (seconds), and change the laser scan data to green in rviz yields:

[[file:files/Atlas_rviz_spindle.png|640px]]
