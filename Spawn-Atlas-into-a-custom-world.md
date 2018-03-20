# Overview
이번 장에서는 Gazebo world를 어떻게 생성하고 거기에 Atlas 로봇을 추가 할 수 있는지에 대해서 설명합니다.

## Create package
다음과 같이 패키지를 생성한다.

~~~
cd ~/catkin_ws/src
catkin_create_pkg world_create_tutorial drcsim_gazebo
cd world_create_tutorial
mkdir worlds launch
~~~

이제 다음의 launch 파일 [here](http://bitbucket.org/osrf/gazebo_tutorials/raw/default/drcsim_create_atlas_world/files/atlas.launch)을 다운 받아서 `~/catkin_ws/src/world_create_tutorial/launch/atlas.launch` 이 경로에 저장을 한다.

~~~
<launch>

  <arg name="gzname" default="gazebo"/>
  <arg name="gzworld" default="$(find world_create_tutorial)/worlds/myworld.world"/>
  <arg name="hand_suffix" default=""/>
  <arg name="extra_gazebo_args" default="-q" />
  <arg name="model_args" default="" />
  <arg name="inertia_args" default="" /> <!-- _with_v1_inertia -->

  <param name="/atlas/time_to_unpin" type="double" value="1.0"/>
  <param name="/atlas/startup_mode" type="string" value="bdi_stand"/>

  <!-- start gazebo with the Atlas -->
  <include file="$(find drcsim_gazebo)/launch/atlas_no_controllers.launch">
    <arg name="gzname" value="$(arg gzname)"/>
    <arg name="gzworld" value="$(arg gzworld)"/>
    <arg name="extra_gazebo_args" value="$(arg extra_gazebo_args)"/>
  </include>

  <!-- to trigger synchronization delay, set
       atlas_msgs::AtlasCommand::desired_controller_period_ms to non-zero -->
  <param name="/atlas/delay_window_size" type="double" value="5.0"/>
  <param name="/atlas/delay_max_per_window" type="double" value="0.25"/>
  <param name="/atlas/delay_max_per_step" type="double" value="0.025"/>

  <!-- Robot Description -->
  <param name="robot_description" command="$(find xacro)/xacro.py '$(find atlas_description)/robots/atlas$(arg model_args)$(arg inertia_args)$(arg hand_suffix).urdf.xacro'" />
  <param name="robot_initial_pose/x"     value="0" type="double"/>
  <param name="robot_initial_pose/y"     value="0" type="double"/>
  <param name="robot_initial_pose/z"     value="0.90" type="double"/>
  <param name="robot_initial_pose/roll"  value="0" type="double"/>
  <param name="robot_initial_pose/pitch" value="0" type="double"/>
  <param name="robot_initial_pose/yaw"   value="0" type="double"/>

  <include file="$(find drcsim_gazebo)/launch/atlas$(arg hand_suffix)_bringup.launch">
    <arg name="model_args" value="$(arg model_args)"/>
  </include>
</launch>
~~~

만약 당신 Atlas 로봇의 초기 위치를 다른 위치에 놓기를 원한다면 `robot_initial_pose/x` 와 `robot_initial_pose/y`를 바꾸면 된다.

## Modify an empty world
가제보를 실행하여라.

~~~
gazebo
~~~

당신은 빈 세계를 볼 수 있다.

이제 툴바에서의 아이콘들을 활용하여 간단한 형태의 모델들을 추가 해보아라. 박스와 구 실린더를 추가 할 수 있다.


[[file:files/shapes_toolbar.png|320px]]

You can even add pre-existing models to the environment using the "Insert Models" tab:

[[file:files/insert_models.png|180px]]

When you're done, save the world by clicking "File" then "Save World As". You can also use the keyboard shortcut, CTRL-SHIFT-S. Call it `myworld.world` and save it to `~/ros/world_create_tutorial/worlds`. When you are finished, exit Gazebo.

## Add Atlas to the .world
Now, open the new `.world` in your favorite text editor.

Copy/paste the following block into the file. Make sure the block is a direct child of the `<world></world>` element.

~~~language-xml
<plugin filename="libVRCPlugin.so" name="vrc_plugin">
  <atlas>
    <model_name>atlas</model_name>
    <pin_link>utorso</pin_link>
  </atlas>
  <drc_vehicle>
    <model_name>golf_cart</model_name>
    <seat_link>chassis</seat_link>
  </drc_vehicle>
  <drc_fire_hose>
    <fire_hose_model>fire_hose</fire_hose_model>
    <coupling_link>coupling</coupling_link>
    <standpipe_model>standpipe</standpipe_model>
    <spout_link>standpipe</spout_link>
    <thread_pitch>-1000</thread_pitch>
    <coupling_relative_pose>1.17038e-05 -0.125623 0.35 -0.0412152 -1.57078 1.61199</coupling_relative_pose>
  </drc_fire_hose>
</plugin>
~~~

This plugin element spawns Atlas using the VRCPlugin, which also manages the robot's standing controllers, the control interface to the robot, etc.

When you are finished, launch Atlas in the new world:

~~~
roslaunch world_create_tutorial atlas.launch
~~~

You should see Atlas spawned next to the objects you placed in the previous step:

[[file:files/atlas_spawned.png|480px]]

From here, you're ready to modify the robot's environment any way you like.  Have a look at [SDF documentation](http://gazebosim.org/sdf) and edit `~/ros/world_modification_tutorial/worlds/atlas.world` however you like.
