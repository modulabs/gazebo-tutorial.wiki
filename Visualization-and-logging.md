#  Overview

센서 정보를 시각화하고 로그 기록으로 남기는 것은 컨트롤러를 개발하고 디버깅하는데 중요하다. 이번 장에서는 rviz에서 시뮬레이션 한 Atlas 로봇을 어떻게 시각화 하는지, 센서 정보를 어떻게 로그 기록으로 남기는지, rviz를 통해 로그 기록 된 센서를 재생하는 방법에 대해 설명 할 것이다.

더 많은 정보를 원하면 [rviz](http://www.ros.org/wiki/rviz)와 [rosbag](http://www.ros.org/wiki/rosbag)의 문서를 참고 하면 된다.

## Setup

ROS visualization tool이 없다면 다음 명령어를 통해 설치해라.

~~~

  For ROS Indigo:

~~~
sudo apt-get install ros-indigo-viz
~~~

다음 명령어를 통해 가제보에서 Atlas 로봇을 불러 온다.

        roslaunch drcsim_gazebo atlas.launch

## Visualizing Sensor Data with rviz

[rviz](http://www.ros.org/wiki/rviz)는 강력한 로봇 시각화 툴이다. 이것은 센서 데이터, 로봇 모델, 환경 지도를 GUI로 제공하고 이것은 로봇 컨트롤러를 개발하고 디버깅하는데 유용하다.

### Running Rviz ###

로봇이 동작하고 있을 때 다음의 명령어를 통해 rviz를 시작하여라.

~~~
rosrun rviz rviz
~~~

![](https://bitbucket.org/osrf/gazebo_tutorials/raw/default/drcsim_visualization/files/Blank_rviz_2.7.png)

### Visualizing the Robot model

'Add'를 클릭하고 스크롤을 내려 'rviz > RobotModel'을 선택후 'OK'를 클릭하면 아래와 같은 그림처럼 된다.

![](https://bitbucket.org/osrf/gazebo_tutorials/raw/default/drcsim_visualization/files/robot_model_2.7.png)

'Displays' 그룹에서 'Global Options' 아래에 'Fixed Frame' 옆 라벨을 클릭 하여 '/pelvis'를 클릭하거나 선택하면 원거리에서 로봇을 볼 수 있다.

![](https://bitbucket.org/osrf/gazebo_tutorials/raw/default/drcsim_visualization/files/Rviz_atlas_in_pelvis_frame_new_2.7.png)

휠 마우스를 통해 뷰를 조정 할 수 있다.:

 * 왼쪽을 누른 상태에서 드래그 하면 뷰를 회전 할 수 있다.

 * 휠을 누른 상태에서 드래그 하면 뷰 화면을 움직일 수 있다.

 * 휠을 위아래로 움직이면 줌, 인이 된다.

 * 오른쪽을 누른 상태에서 드래그 하면 줌, 인이 된다.

### Visualizing Sensor Information

'Add'를 클릭하고 스크롤을 내려 'rviz > RobotModel'을 선택후 'OK'를 클릭하면 아래와 같은 그림처럼 된다.
Now we will add sensors to visualize. Click 'Add' to add a new item and add 'rviz > Camera'. Under the Camera item in the displays window, click the empty space to the right of 'Image Topic' and an empty field should appear. Select or type `/multisense_sl/camera/left/image_raw`. You should now see the camera video feed in a small frame. Note that rviz displays an overlay of the robot model on the camera image, which may cause circles to appear in the camera images. The overlays can be turned off by setting the Camera > Overlay Alpha to 1.0. Note: The camera images may appear grey as there is nothing in front of Atlas so try dropping a box in front of the robot to see it in the camera feed.

  **For drcsim >= 4.1.0**: If you are using atlas versions >= v3 (e.g. atlas\_v3.launch), the camera topic namespace has changed from `/multisense_sl/` to `/multisense/`.

[[file:files/Rviz_atlas_with_camera_2.7.png|640px]]

Now add a LaserScan using a similar method as the camera, and change the 'Topic' to `/multisense_sl/laser/scan`. Again, to see the laser scan visualization in rviz, drop a box in front of the robot to see red points rendered over the box as it falls.

  **For drcsim >= 4.1.0**: If you are using atlas versions >= v3 (e.g. atlas\_v3.launch), the laser topic has changed from `/multisense_sl/laser/scan` to `/multisense/lidar_scan`.

Poke around in rviz and add different sensors or robot information. TF visualizes the joint transformations, Map visualizes a 2D collision map, PointCloud(2) visualizes depth information from sensors like a Microsoft Kinect.

**Bonus: actuate the laser.**  The laser on the robot's head is mounted on a spindle that rotates.  To start it rotating:

~~~
rostopic pub /multisense_sl/set_spindle_speed std_msgs/Float64 '{ data: 6.0 } '
~~~

The data value is a desired angular velocity, in radians per second.  You should see the laser scan in rviz rotating around.  To build a poor-man's 3-D model of the environment, click in the "Decay Time" field of the "LaserScan" display and increase the time to something non-zero (it's a value in seconds).  You should see scans accumulate in rviz.

[[file:files/Rviz_accumulated_scans_2.7.png|640px]]

### Saving the rviz Configuration

To save the configuration as the default, click "File > Save Config". The next time you run rviz, it will load this configuration.

You can save and load non default configurations by using "File > Save Config as ... " and "File > Open Config" respectively.

You can also run rviz with a different configuration by specifying it at the command line. '''Note:''' Insert the path to the file.

~~~
rosrun rviz rviz -d /your/config/file.vcg
~~~

## Logging Sensor Data with rosbag

[rosbag](http://www.ros.org/wiki/rosbag) provides an easy tool for the efficient storage of topic streams during robot operation.

You can see a list of ROS topics by running

~~~
rostopic list
~~~

We will record the joint states, cameras, laser and [tf](http://www.ros.org/wiki/tf) (transform data) from a robot into a file called ROS.bag

~~~
rosbag record -O /tmp/ROS.bag /tf /atlas/joint_states /multisense_sl/camera/left/image_raw /multisense_sl/camera/left/camera_info /multisense_sl/laser/scan
~~~

  **For drcsim >= 4.1.0**: If you are using atlas versions >= v3 (e.g. atlas\_v3.launch), use the following rosbag command instead:

~~~
rosbag record -O /tmp/ROS.bag /tf /atlas/joint_states /multisense/camera/left/image_raw /multisense/camera/left/camera_info /multisense/lidar_scan
~~~


After a while, stop the rosbag recording by pressing Control + C in its terminal.

## Playing and Visualizing rosbags

Bring down rviz and your simulation of the Atlas robot. We'll now create a launch file to play the rosbag file.

To play the bag file create a launch file called "playback.launch" with the following content:

~~~
<launch>
  <!-- Creates a command line argument called file -->
  <arg name="file"/>

  <!-- Run the rosbag play as a node with the file argument -->
  <node name="rosbag" pkg="rosbag" type="play" args="--loop $(arg file)" output="screen"/>
</launch>
~~~

You can launch the file with the following command, providing the full absolute path to your `ROS.bag` file.

~~~
roslaunch playback.launch file:=/tmp/ROS.bag
~~~

In a separate terminal run rviz and get the list of topics played by the rosbag

~~~
rosrun rviz rviz &
~~~

~~~
rostopic list
~~~

In rviz, add the robot model, cameras, laser scan and the tf if they weren't saved in your configuration. These streams should now be visualized in rviz as if the robot were running. You should see the robot model itself move to the positions you commanded during the rosbag recording (specifically, the laser should rotate).

Note: The playback will loop, but rviz needs to be told that time was reset at the end of each loop.  If you see the data stop displaying in rviz, click the "Reset" button in the "Time" bar (by default, it's in the lower right corner).  Data display should start up again.

## Wrap up

You should now be familiar with how to visualize ROS topics in rviz as well as how to log them to a rosbag. You should also now be familiar with how to replay rosbag files and visualize them in rviz.
