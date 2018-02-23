# Introduction
이번 튜토리얼은 관절(joint)에 작용하는 forcre/torque sensor의 사용법을 설명한다. 이 센서는 force, torque 읽은값을 topic으로 publish 한다.


# Quick Start

## Part 1: See the sensor in action

### Create a world with a force/torque sensor
[`force_torque_tutorial.world`](https://bitbucket.org/osrf/gazebo_tutorials/raw/default/force_torque_sensor/files/force_torque_tutorial.world)
 이름으로 world를 저장한다.

````xml
<?xml version="1.0"?>
<sdf version="1.6">
  <world name="default">
    <physics name="default_physics" default="0" type="ode">
      <max_step_size>0.001</max_step_size>
      <real_time_factor>1</real_time_factor>
      <real_time_update_rate>1000</real_time_update_rate>
      <ode>
        <solver>
          <type>quick</type>
          <iters>50</iters>
          <sor>1.0</sor> <!-- Important, see issue #2209 -->
          <use_dynamic_moi_rescaling>false</use_dynamic_moi_rescaling>
        </solver>
      </ode>
    </physics>
    <include>
      <uri>model://ground_plane</uri>
    </include>
    <include>
      <uri>model://sun</uri>
    </include>
    <model name="model_1">
      <link name="link_1">
        <pose>0 0 2.0 0 0 0</pose>
        <inertial>
          <inertia>
            <ixx>0.100000</ixx>
            <ixy>0.000000</ixy>
            <ixz>0.000000</ixz>
            <iyy>0.100000</iyy>
            <iyz>0.000000</iyz>
            <izz>0.100000</izz>
          </inertia>
          <mass>10.000000</mass>
        </inertial>
        <visual name="visual_sphere">
          <geometry>
            <sphere>
              <radius>0.100000</radius>
            </sphere>
          </geometry>
        </visual>
        <visual name="visual_cylinder">
          <pose>0 0 -0.75 0 0 0</pose>
          <geometry>
            <cylinder>
              <radius>0.0100000</radius>
              <length>1.5</length>
            </cylinder>
          </geometry>
        </visual>
        <collision name="collision_sphere">
          <max_contacts>250</max_contacts>
          <geometry>
            <sphere>
              <radius>0.100000</radius>
            </sphere>
          </geometry>
        </collision>
      </link>
      <joint name="joint_01" type="revolute">
        <parent>world</parent>
        <child>link_1</child>
        <pose>0 0 -1.5 0 0 0</pose>
        <axis>
          <limit>
            <lower>-1.57079</lower>
            <upper>1.57079</upper>
          </limit>
          <dynamics>
            <damping>0.000000</damping>
            <friction>0.000000</friction>
          </dynamics>
          <xyz>1.000000 0.000000 0.000000</xyz>
        </axis>
        <sensor name="force_torque" type="force_torque">
          <update_rate>30</update_rate>
        </sensor>
      </joint>
    </model>
  </world>
</sdf>
````

### Launch the  world
terminal을 열고, 이 코드를 실행한다. ([--verbose](http://manpages.ubuntu.com/manpages/xenial/en/man1/gzserver.1.html))

```
gazebo --verbose force_torque_tutorial.world
```

### View the output of the force/torque sensor
새로운 terminal에서 다음과 같은 명령어와 함께 topic viewer를 연다:

```
gz topic --view /gazebo/default/model_1/joint_01/force_torque/wrench
```

### Apply forces and torques in gazebo
Y방향으로 500N의 크기로 `link_1`에 [Apply a force](tutorials?tut=apply_force_torque). topic viewer (`ctrl-t`)로 결과값을 보자.

## Part 2: Explanation of the above steps

### At the start of the world
[[file:files/force_torque_demo.png|480px]]

이 world는 하나의 링크와 하나의 관절을 갖는다. 링크는 관절로부터 1.5m offser을 갖는 10kg, 구 모양이다. 관절은 링크(child)와 world(parent)로 연결되어 있고, x방향으로 회전이 가능하다. 시뮬레이션이 처음 시작할때는 링크는 관절 위에서 평형을 이루고 있다. 이때 torque는 없다. 관절에 작용하는 힘은 중력(-z 방향)으로부터 온다. 

```
forceJointZ = mass * g
            = 10 kg * -9.8 m/s^2
            = -98 N
```

### After applying a force to the link
[[file:files/force_torque_toppled.png|480px]]

`link_1`에 외력을 넣어주면, 링크를 넘어지고, 관절 한계인 90도에서 멈추게 된다. 관절 한계는 링크가 ground plane 위에서 멈출 수 있도록 유지해주는 역할이다. 관절의 +Y방향은 ground plane로 들어가는 방향이다. 링크에 작용하는 중력은 x방향으로 토크를 만든다.

[[file:files/force_torque_toppled_diagram.png|480px]]

질량은 동일하고, 힘의 크기도 동일. 힘의 방향은 Y방향으로 +98N되도록 변화한다. 구는 Joint의 z방향으로 1.5m 떨어져있기에, x방향의 토크는:  

```
torqueJoint01_x = r X R
                = ||r|| * ||F|| * sin(theta)
                = distanceZ * (massLink * g) * sin(theta)
                = 1.5 m * (10 kg * 9.8 m/s^2) * sin(-90)
                = -147 Nm
```

**Note: 관절 limit 근처 구간의 측정값은 물리 엔진의 파라미터에 따라 튈 수 있다. [issue #2209](https://bitbucket.org/osrf/gazebo/issues/2209)를 보아라**


# Understanding the Force/Torque Sensor

## SDF parameters

### Generic parameters
All sensors have a common set of parameters in the [SDF sensor schema](http://sdformat.org/spec?ver=1.6&elem=sensor).

#### `<always_on>`
If `true` the sensor will always measure force and torque.
If `false` the sensor will only update if there is a subscriber connected to the sensor's topic.
This setting is important when accessing the sensor through code.
Calls to [`ForceTorqueSensor::Torque()`](http://osrf-distributions.s3.amazonaws.com/gazebo/api/7.1.0/classgazebo_1_1sensors_1_1ForceTorqueSensor.html#a050a369346fb2d338ae956b2fc01b7a0) or [`ForceTorqueSensor::Force()`](http://osrf-distributions.s3.amazonaws.com/gazebo/api/7.1.0/classgazebo_1_1sensors_1_1ForceTorqueSensor.html#ad578fc59083b6ceca7924d2335402d55) will return stale data if there are no subscribers.
This can be detected by checking if [`IsActive()`](http://osrf-distributions.s3.amazonaws.com/gazebo/api/7.1.0/classgazebo_1_1sensors_1_1ForceTorqueSensor.html#aa58bb55f74716e3435ae09ed212df26f) returns `false`.
Code can make a sensor update with no subscribers by calling [`SetActive(true)`](http://osrf-distributions.s3.amazonaws.com/gazebo/api/7.1.0/classgazebo_1_1sensors_1_1Sensor.html#a9a22d0e822e1d2bcd03c8594a0f5a40b).

#### `<update_rate>`
This is the rate in Hz that the sensor should update itself.
It is the number of messages that will be published by this sensor per simulated second.

#### `<visualize>`
If `true` the gazebo client will show a visualization of the force and torque at the joint.

#### `<topic>`
The force/torque sensor does not currently support this parameter.

#### `<frame>`
The force/torque sensor does not currently support this parameter.

#### `<pose>`
Floating point numbers separated by spaces with this order `x y z roll pitch yaw`.
It describes the location of the sensor frame with respect to the parent joint.

### Force/Torque specific parameters
A force/torque sensor is created by adding `<sensor>` tag with the attribute `type` set to `force_torque`.
There are two additional parameters that can be set.

````xml
<sensor name="my_cool_sensor" type="force_torque">
  <force_torque>
    <frame>child</frame>
    <measure_direction>child_to_parent</measure_direction>
  </force_torque>
</sensor>
````

#### `<frame>`
The value of this element may be one of: `child`, `parent`, or `sensor`.
It is the frame in which the forces and torques should be expressed.
The values `parent` and `child` refer to the parent or child links of the joint.
The value `sensor` means the measurement is rotated by the rotation component of the `<pose>` of this sensor.
The translation component of the pose has no effect on the measurement.

Regardless of this setting, the torque component is always expressed about the origin of the joint frame.

#### `<measure_direction>`
This is the direction of the measurement.
Try changing the example above to `parent_to_child`.
After being toppled the sensor reports a force of -98 N on the Y axis and a torque of +147 Nm about the X axis.
This is the same magnitude as before but opposite direction.

### Adding a force/torque sensor to a link
While the SDF schema allows a `<sensor>` tag to be placed on either a link or a joint, the force/torque sensor only works on joints.
If the sensor is added to a link, running gazebo with `--verbose` shows the following error:

```
[Err] [Link.cc:114] A link cannot load a [force_torque] sensor.
```

# Modeling a Real Force/Torque Sensor

The above example places a force/torque sensor on a revolute joint.
However, real force/torque sensors are typically rigidly mounted to another rigid body.
A real sensor could not measure the force and torque exactly at the revolute joint origin.
Modeling this way is reasonable if the real sensor is close enough to the joint that the error from the offset is negligible.

[[file:files/force_torque_on_revolute.png|480px]]

If this error is not negligible, the rigid body can be split into two links with a fixed joint at the location of the real sensor.

[[file:files/force_torque_on_fixed.png|480px]]