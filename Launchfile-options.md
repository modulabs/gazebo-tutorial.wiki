# Overview

이번 장에서는 DRCSim의 다양한 옵션에 대해서 설명합니다.

# Background
DRCSim은 4개의 Atlas 모델, 3개의 손 모델, 23개 이상의 다양한 세계를 제공한다. launch 파일의 변수로 다양한 조합이 가능하다.

## Versions
Boston Dynamics는 다음과 같이 4가지 버전의 Atlas 로봇을 제공한다

**Version 1:** 이 버전은 DRC 프로그램과 관련된 Atlac의 첫번째 버전이며, 이 버전은 2013년 6월 Virtual Robotics Challenge에서 경연하는 팀들에 의해 사용되었다.

**Version 3:** Atlas v3는 다음의 Virtual Robotics Challenge에서 하드웨어 팀들이 받았다. 이 버전 또한 2013년 12월 DRC Trials 경연에서 중에 사용되었다. 

**Version 4:** Atlas v4는 뒤의 배낭을 재설계 하였다. DRC팀은 2014년 후반에 이 버전을 제공받았다. 이 모델은 다음과 같이 두 가지 버전이 있다.

 * **Version 4.0**: 이 이버전의 URDF 파일The URDF file (`atlas_v4.urdf`) for this robot includes two joints (`l_arm_wry2` and `r_arm_wry2`) that do not exist on the real robot. These two joints are included to make the model compatible with BDI's libAtlasSimInterface.

    Example usage: `roslaunch drcsim_gazebo atlas.launch model_args:="_v4"`
 
 * **Version 4.1**: The URDF file (`atlas_v4_no_wry2.urdf`) excludes the wry2 joints. It is not possible to use BDI's libAtlasSimInterface library with this version.

    Example usage: `roslaunch drcsim_gazebo atlas.launch model_args:="_v4_no_wry2"`

**Version 5:** The final version of Atlas was made available to teams in early 2015. This version is the same as version 4, except that the forearms are electric.

[[file:files/versions.png|750px]]

## Hands
There are three hand models supported in DRCSim: the Sandia hand, the iRobot hand, and the RobotiQ hand. There are related tutorials for controlling the [Sandia](http://gazebosim.org/tutorials?tut=drcsim_grasp_sandia&cat=drcsim) hand and the [RobotiQ](http://gazebosim.org/tutorials?tut=drcsim_robotiq_hand&cat=drcsim) hand.

Sandia hands:

[[file:files/sandia.png|232px]]

iRobot hands:

[[file:files/irobot.png|250px]]

RobotiQ hands:

[[file:files/robotiq.png|223px]]

## Worlds
The VRC Final Task worlds were used in the VRC (Virtual Robotics Challenge) to help determine which teams would receive an Atlas robot to compete in the DRC Finals. These worlds are accessible in DRCSim under the following world names:

~~~
vrc_final_task<1-15>.world
~~~

The DRC Practice Task worlds reflect the tasks planned for the DRC Finals as outlined in [this document](http://archive.darpa.mil/roboticschallengetrialsarchive/sites/default/files/DRC%20Trials%20Task%20Description%20Release%2011%20DISTAR%2022197.pdf) provided by DARPA. Their world names in Gazebo/DRCSim are:

~~~
drc_practice_task_<1-8>.world
~~~

# Launch file arguments
For most drcsim launch files, you can specify the model version number using the `model_args` argument and the hand type using the `hand_suffix` argument.

`atlas.launch` launches DRCSim with Atlas in an empty world:

~~~
roslaunch drcsim_gazebo atlas.launch model_args:="_v<model number>" hand_suffix:="_<sandia,irobot,robotiq>_hands"
~~~

To launch a VRC final world, the launch file name is the same as the world file name speified above:

~~~
roslaunch drcsim_gazebo vrc_final_task<task number>.launch model_args:="_v<model number>" hand_suffix:="_<sandia,irobot,robotiq>_hands"
~~~

Similarly for the DRC practice worlds:

~~~
roslaunch drcsim_gazebo drc_practice_task_<task number>.launch model_args:="_v<model number>" hand_suffix:="_<sandia,irobot,robotiq>_hands"
~~~

If you want to launch Atlas with no hands, simply leave out `hand_suffix` or pass an empty string. In most cases, if you leave out `model_args`, the default Atlas model will be v3 or v1.

## Other options

`extra_gazebo_args`: Use this argument to add extra options to Gazebo, such as `--verbose`. For a full list of Gazebo options, type `gazebo --help` into a terminal.

`gzworld`: Load a different world file. You can use this with `atlas.launch` to place Atlas into any Gazebo world.

`gzname`: Specify the executable used to invoke Gazebo. Common options include `gazebo` or `gzserver`. If the Gazebo graphical window does not start, but no errors are printed to the terminal, try setting `gzname:="gazebo"`. `gzname` is set to `gzserver` by default for the `vrc_final` worlds, which means the graphical client window will not start unless `gzclient` is launched separately.

# Example
Try launching Atlas v4 with RobotiQ hands in the world for DRC task 4:

~~~
roslaunch drcsim_gazebo drc_practice_task_4.launch model_args:="_v4" hand_suffix:="_robotiq_hands"
~~~

[[file:files/drcpractice4_atlas_v4_robotiq.png|640px]]

