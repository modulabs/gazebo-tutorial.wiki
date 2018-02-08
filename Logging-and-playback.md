# Overview
이 지침서는 GUI 또는 명렁어 라인을 이용하여 당신의 시물레이션을 기록하고, 이후에 다시 제공하는  가제보의 로깅능력을 사용하는 방벙을 설명합니다.

# Gazebo log files
가제보 로그화일은 압축된 .log화일 입니다.
그화일은 "world states"시리즈에 의해 follow되고있는 "whole world"의 초기화된 전체 설명을 포함합니다.

초기설명은 scene 에서부터 entities present 까지 world안의 모든것들에 대한 정보를 포함하고 있습니다

그이후 , 매번 시물레이션에서 바꾸고,새로운world 상태는 기록이 됩니다.
바뀐부분에 대한 정보만을 포함하기 때문에 아래아 같이 world states는 좀더 간단해 집니다.

"the current simulation time and the number of physics iterations"과 같은 시물레이션 통계 수치
scene에서 각모델의 현상태,모델에서 joint ,link 상태.이것은 즉각적인 pose와 같은 정보를 포함합니다.
world에서 각 loght 의 현재pose

Tip: 당신은 여기서 world의 전체 spec을 발견할수 있습니다.

이 지짐서는 몇가지 log화일을 기록할겁니다, 그리고 끄ㅌ에 그들안의 peekfmf 취할것입니다.

# Record a log
## Logging from the GUI
  1.Start your simulation. Here, as an example, we have a simple world with a double pendulum.
  2.Click on the logging icon on the top right, or hit Ctrl+D to bring up the Data Logger.
![](https://bitbucket.org/osrf/gazebo_tutorials/raw/default/logging_playback/files/data_logger.png)
  3. You can choose the directory where your log file will be saved by clicking the Browse button. By default, log files go to the ~/.gazebo/log directory. In this example, we will save it in the ~/logs/double_pendulum/ directory.

  4. Click on the red button to start recording. You should see the number of bytes in your log file increasing on the right.
  Note: For efficiency, only models and lights which move over time are logged. If your scene is static, the number of bytes in your log file will not increase. This also means that the number of samples in your log file may be different from the number of iterations in simulation.

5. Click on the red button again to stop logging.

6. Expand Recordings to see the path to the state.log file which was generated. It will be inside a time-stamped directory.

![](https://bitbucket.org/osrf/gazebo_tutorials/raw/default/logging_playback/files/recordings.png)

# Logging from the command line
From the command line, it is possible to log the whole simulation from the moment Gazebo starts running until it stops, or to trigger logging from an arbitary time.

## Logging the whole simulation
As an example, you can record the random_velocity.world as follows:
```
gazebo -r --record_path ~/logs/random_velocity worlds/random_velocity.world
```
You can see a list of all of the available logging options by running gazebo --help.

  -p [--play] arg: Play a log file.

  -r [ --record ]: Record a log from the moment Gazebo is opened until it is closed.

  --record_encoding arg: Compression encoding format for log data. The options are zlib (default), bz2 and txt.

The log file will only be terminated when Gazebo is closed. You can check the file was created by looking into the path given:
```
$ ls ~/logs/random_velocity/
state.log

```
## Logging part of the simulation
Gazebo also provides the gz log tool, which can be used to trigger logging at any moment. While Gazebo is running, open another terminal and run the following to start recording:
```
gz log -d 1
```
And to stop:
```
gz log -d 0
```
Check out gz log --help for other options.

## Play back a log file
Once you have a log file, you can replay it visually or introspect it in several ways.

# Visualize in GUI

Currently, it is not possible to open a log file from the GUI, so playback must be started from the command line. Simply start Gazebo using the -p option to specify a log file, such as the one we recorded earlier:
```
gazebo -u -p ~/logs/double_pendulum/2016-01-25T15\:09\:49.677400/gzserver/state.log

```
Tip: The -u option starts the log paused.

Gazebo will open in playback mode. You can play, pause, rewind and step through the playback.
![](https://bitbucket.org/osrf/gazebo_tutorials/raw/default/logging_playback/files/playback_gui.png)

   . Use Play / Pause to stop the playback.

   . Use Rewind / Forward to skip to the beginning / end of the file.

   . Use Step back / Step forward to skip samples. The number of samples skipped each time you press a step button can be changed in the box below. Samples might be any number of iterations and seconds apart.

   . Drag the current time marker and drop it to skip through the log.

   . Input a current time on the right to skip to that sample.

# Command line tools
As mentioned above, the gz log tool provides several options for introspecting your log file. Check out this tutorial for log filtering, for example.

Here, let's quickly go over how you would take a look at the recorded states.

We'll use -s to step through a recorded file, like this:

```
gz log -s -f ~/logs/double_pendulum/2016-01-25T15\:09\:49.677400/gzserver/state.log

```
You'll see the full initial SDF representation of the world, something like this:

```
<?xml version='1.0'?>
<gazebo_log>
<header>
<log_version>1.0</log_version>
<gazebo_version>7.0.0~pre1</gazebo_version>
<rand_seed>10622214</rand_seed>
<log_start>43 380000000</log_start>
<log_end>69 651000000</log_end>
</header>

<chunk encoding='txt'><![CDATA[
<sdf version ='1.6'>
<world name='default'>
  (...)
  <light name='sun' type='directional'>
    (...)
  </light>
  <model name='ground_plane'>
    (...)
  </model>
  <model name='double_pendulum_with_base'>
    (...)
  </model>
</world>
</sdf>]]></chunk>

--- Press space to continue, 'q' to quit ---

```
As you press space, you will step through the subsequent states. You'll note that the states are more compact and only contain information about what has changed in the world. Here's an example of a state:

```
<chunk encoding='txt'><![CDATA[
<sdf version='1.6'>
<state world_name='default'>
<sim_time>43 380000000</sim_time>
<real_time>43 478499228</real_time>
<wall_time>1453763389 677873530</wall_time>
<iterations>43380</iterations>
<model name='double_pendulum_with_base'><pose>1.140 -1.074 -0.000 0.000 -0.000 0.000 </pose><scale>1.000 1.000 1.000</scale><link name='base'><pose>1.13998 -1.07367 -0.00000 0.00000 0.00000 -0.00042 </pose><velocity>-0.0000 0.0000 -0.0005 0.0004 0.0030 0.0001 </velocity></link><link name='lower_link'><pose>1.38969 -1.79815 1.41059 -2.45351 0.00000 -0.00042 </pose><velocity>0.0042 -0.2557 0.2659 1.9694 0.0048 0.0001 </velocity></link><link name='upper_link'><pose>1.13999 -1.07367 2.10000 2.33144 -0.00000 -0.00042 </pose><velocity>0.0063 -0.0008 -0.0005 -0.3739 0.0032 0.0001 </velocity></link></model><model name='ground_plane'><pose>0.000 0.000 0.000 0.000 -0.000 0.000 </pose><scale>1.000 1.000 1.000</scale><link name='link'><pose>0.00000 0.00000 0.00000 0.00000 -0.00000 0.00000 </pose><velocity>0.0000 0.0000 0.0000 0.0000 -0.0000 0.0000 </velocity></link></model></state></sdf>
]]></chunk>

--- Press space to continue, 'q' to quit ---

```
Note that there's no information for the sun or the ground_plane, since they are not moving.