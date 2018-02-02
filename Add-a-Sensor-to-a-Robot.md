## 1. Overview

전제조건: Attach a Mesh as Visual

이번 튜토리얼은 어떻게 유저가 가제보 모델 데이터베이스내의 모델들로 부터 합성 모델들을 만들 수 있는지에 대해 설명한다. 이때 합성 모델의 다른 요소들을 연결하기 위해 <include> tag와 <joint>를 이용한다.

## 2. Adding a Laser

로봇이나 모델에 레이저를 추가하는 것은 단순히 모델에 센서를 포함하기만 하면 된다.

1. 이전 튜토리얼에서 모델 폴더로 이동 하여라.

    $ cd ~/.gazebo/models/my_robot

2. model.sdf 파일을 열어라.
3. 파일의 마지막 근처 </model> tag에 다음을 추가하여라.

```xml
    <include>
      <uri>model://hokuyo</uri>
      <pose>0.2 0 0.2 0 0 0</pose>
    </include>
    <joint name="hokuyo_joint" type="fixed">
      <child>hokuyo::link</child>
      <parent>chassis</parent>
    </joint>
```
`<include> 블락은 가제보에게 모델을 찾고 그것을 부모 모델에 주어진 <pose>의 상태적인 위치에 삽입 하라고 알려준다. 이번 경우에는 우리는 hokuyo 레이저를 로봇의 앞쪽 위에 위치시킨다. <uri> 블락은 가제보에게 그것의 모델 데이터베이스 내에서 어디에서 모델을 찾을지를 알려준다. 새로운 <joint>는 로봇의 샤시위에 삽입된 hokuyo 레이저를 연결 시킨다. joint는 레이저가 움직이지 않도록 fixed 이다. joint 안에 <child> 이름은 hokuyo 모델의 SDF로 부터 정의된다. SDF는 다음과 같이 시작한다.`

```xml
    <?xml version="1.0" ?>
    <sdf version="1.4">
      <model name="hokuyo">
        <link name="link">
```

`hokuyo 모델이 삽입될 때 hokyuo의 링크들은 그들의 모델 이름으로 네임스페이스 된다. 모델의 이름이 hokuyo인 경우 hokuyo 모델내에 각 링크는 hokuyo::가 앞에 붙는다.`

4. 이제 가제보를 시작하자 그리고 GUI의 Insert 탭을 사용하여 시뮬레이션에 로봇을 추가하여라. 만약 hokuyo 모델이 없다면 모델을 내려 받아야 한다.

    $ cd ~/.gazebo/models <br/>
    $ wget -q -R *index.html*,*.tar.gz --no-parent -r -x -nH http://models.gazebosim.org/hokuyo/

일단 가제보가 실행되었다면 당신은 레이저가 붙은 로봇을 볼 수 있다.

# Make a Simple Gripper

Gazebo 설치하면 home 폴더에 ~/.gazebo/models 폴더가 생성되는데 여기에 모델 파일들이 관리된다.
([Model Database documentation](http://gazebosim.org/tutorials?tut=model_structure&cat=build_robot)과 [SDF](http://sdformat.org/spec)를 참조)

이전처럼 Gazebo를 바로 실행해서 모델들을 Insert할 수 있지만 *.world 파일을 이용하면 처음부터 원하는 모델을을 Insert한 채로 Gazebo를 실행할 수 있다. 다음은 gripper.world 파일 예시다.

```xml
<?xml version="1.0"?>
  <sdf version="1.4">
    <world name="default">

    <!-- A ground plane -->
    <include>
      <uri>model://ground_plane</uri>
    </include>

    <!-- A global light source -->
    <include>
      <uri>model://sun</uri>
    </include>

    <include>
      <uri>model://my_gripper</uri>
    </include>

    </world>
  </sdf>
```
world에서 ground_plane, sun, my_gripper 모델을 불러들이고 있다. 참고로 'model://' 다음에 오는 이름은 model.config 파일과 *.sdf 파일들이 생성되는 디렉토리 이름이다.

먼저 모델 파일 생성을 위해서 ~/.gazebo/models에 해당 디렉토리를 생성한다.

    $ mkdir -p ~/.gazebo/models/my_gripper
    $ cd ~/.gazebo/models/my_gripper

Gripper 모델 파일은 model.config, simple_gripper.sdf 두 개를 생성한다. (model.config 파일은 이름을 임의로 지을 수 없다!)

```xml
<?xml version="1.0"?>

<model>
  <name>My Gripper</name>
  <version>1.0</version>
  <sdf version='1.4'>simple_gripper.sdf</sdf>

  <author>
    <name>My Name</name>
    <email>me@my.email</email>
  </author>

  <description>
    My awesome robot.
  </description>
</model>
```
```xml
<?xml version="1.0"?>
<sdf version="1.4">
    <model name="simple_gripper">
        <link name="riser">
            <pose>-0.15 0.0 0.5 0 0 0</pose>
            <inertial>
                <pose>0 0 -0.5 0 0 0</pose>
                <inertia>
                    <ixx>0.01</ixx>
                    <ixy>0</ixy>
                    <ixz>0</ixz>
                    <iyy>0.01</iyy>
                    <iyz>0</iyz>
                    <izz>0.01</izz>
                </inertia>
                <mass>10.0</mass>
            </inertial>
            <collision name="collision">
                <geometry>
                    <box>
                        <size>0.2 0.2 1.0</size>
                    </box>
                </geometry>
            </collision>
            <visual name="visual">
                <geometry>
                    <box>
                        <size>0.2 0.2 1.0</size>
                    </box>
                </geometry>
                <material>
                    <script>Gazebo/Purple</script>
                </material>
            </visual>
        </link>
        <link name="palm">
            <pose>0.0 0.0 0.05 0 0 0</pose>
            <inertial>
                <inertia>
                    <ixx>0.01</ixx>
                    <ixy>0</ixy>
                    <ixz>0</ixz>
                    <iyy>0.01</iyy>
                    <iyz>0</iyz>
                    <izz>0.01</izz>
                </inertia>
                <mass>0.5</mass>
            </inertial>
            <collision name="collision">
                <geometry>
                    <box>
                        <size>0.1 0.2 0.1</size>
                    </box>
                </geometry>
            </collision>
            <visual name="visual">
                <geometry>
                    <box>
                        <size>0.1 0.2 0.1</size>
                    </box>
                </geometry>
                <material>
                    <script>Gazebo/Red</script>
                </material>
            </visual>
        </link>
        <link name="left_finger">
            <pose>0.1 0.2 0.05 0 0 -0.78539</pose>
            <inertial>
                <inertia>
                    <ixx>0.01</ixx>
                    <ixy>0</ixy>
                    <ixz>0</ixz>
                    <iyy>0.01</iyy>
                    <iyz>0</iyz>
                    <izz>0.01</izz>
                </inertia>
                <mass>0.1</mass>
            </inertial>
            <collision name="collision">
                <geometry>
                    <box>
                        <size>0.1 0.3 0.1</size>
                    </box>
                </geometry>
            </collision>
            <visual name="visual">
                <geometry>
                    <box>
                        <size>0.1 0.3 0.1</size>
                    </box>
                </geometry>
                <material>
                    <script>Gazebo/Blue</script>
                </material>
            </visual>
        </link>
        <link name="left_finger_tip">
            <pose>0.336 0.3 0.05 0 0 1.5707</pose>
            <inertial>
                <inertia>
                    <ixx>0.01</ixx>
                    <ixy>0</ixy>
                    <ixz>0</ixz>
                    <iyy>0.01</iyy>
                    <iyz>0</iyz>
                    <izz>0.01</izz>
                </inertia>
                <mass>0.1</mass>
            </inertial>
            <collision name="collision">
                <geometry>
                    <box>
                        <size>0.1 0.2 0.1</size>
                    </box>
                </geometry>
            </collision>
            <visual name="visual">
                <geometry>
                    <box>
                        <size>0.1 0.2 0.1</size>
                    </box>
                </geometry>
                <material>
                    <script>Gazebo/Blue</script>
                </material>
            </visual>
        </link>
        <link name="right_finger">
            <pose>0.1 -0.2 0.05 0 0 .78539</pose>
            <inertial>
                <inertia>
                    <ixx>0.01</ixx>
                    <ixy>0</ixy>
                    <ixz>0</ixz>
                    <iyy>0.01</iyy>
                    <iyz>0</iyz>
                    <izz>0.01</izz>
                </inertia>
                <mass>0.1</mass>
            </inertial>
            <collision name="collision">
                <geometry>
                    <box>
                        <size>0.1 0.3 0.1</size>
                    </box>
                </geometry>
            </collision>
            <visual name="visual">
                <geometry>
                    <box>
                        <size>0.1 0.3 0.1</size>
                    </box>
                </geometry>
                <material>
                    <script>Gazebo/Green</script>
                </material>
            </visual>
        </link>
        <link name="right_finger_tip">
            <pose>0.336 -0.3 0.05 0 0 1.5707</pose>
            <inertial>
                <inertia>
                    <ixx>0.01</ixx>
                    <ixy>0</ixy>
                    <ixz>0</ixz>
                    <iyy>0.01</iyy>
                    <iyz>0</iyz>
                    <izz>0.01</izz>
                </inertia>
                <mass>0.1</mass>
            </inertial>
            <collision name="collision">
                <geometry>
                    <box>
                        <size>0.1 0.2 0.1</size>
                    </box>
                </geometry>
            </collision>
            <visual name="visual">
                <geometry>
                    <box>
                        <size>0.1 0.2 0.1</size>
                    </box>
                </geometry>
                <material>
                    <script>Gazebo/Green</script>
                </material>
            </visual>
        </link>
        <static>false</static>
        <joint name="palm_left_finger" type="revolute">
            <pose>0 -0.15 0 0 0 0</pose>
            <child>left_finger</child>
            <parent>palm</parent>
            <axis>
                <limit>
                    <lower>-0.4</lower>
                    <upper>0.4</upper>
                </limit>
                <xyz>0 0 1</xyz>
            </axis>
        </joint>
        <joint name="left_finger_tip" type="revolute">
            <pose>0 0.1 0 0 0 0</pose>
            <child>left_finger_tip</child>
            <parent>left_finger</parent>
            <axis>
                <limit>
                    <lower>-0.4</lower>
                    <upper>0.4</upper>
                </limit>
                <xyz>0 0 1</xyz>
            </axis>
        </joint>
        <joint name="palm_right_finger" type="revolute">
            <pose>0 0.15 0 0 0 0</pose>
            <child>right_finger</child>
            <parent>palm</parent>
            <axis>
                <limit>
                    <lower>-0.4</lower>
                    <upper>0.4</upper>
                </limit>
                <xyz>0 0 1</xyz>
            </axis>
        </joint>
        <joint name="right_finger_tip" type="revolute">
            <pose>0 0.1 0 0 0 0</pose>
            <child>right_finger_tip</child>
            <parent>right_finger</parent>
            <axis>
                <limit>
                    <lower>-0.4</lower>
                    <upper>0.4</upper>
                </limit>
                <xyz>0 0 1</xyz>
            </axis>
        </joint>
        <joint name="palm_riser" type="prismatic">
            <child>palm</child>
            <parent>riser</parent>
            <axis>
                <limit>
                    <lower>0</lower>
                    <upper>0.9</upper>
                </limit>
                <xyz>0 0 1</xyz>
            </axis>
        </joint>
    </model>
</sdf>
```
model.config와 simple_gripper.sdf 파일에 대한 설명은 생략한다.

다음으로 world 파일을 실행한다.

    $ gazebo ~/simple_gripper_tutorial/gripper.world

설명한대로 ground_plane, simple_gripper 가 기본으로 Insert되어 있는 Gazebo 화면을 볼 수 있다.
모델에 우클릭을 하고 "View->Joints"와 "View->Wireframe"을 선택해주면 조인트가 좌표계로 디스플레이 되는 것을 볼 수 있다.

또한 모델의 조인트에 힘을 가해볼 수 있는데 오른쪽 가운데 표시된 핸들을 왼쪽으로 드래그 하면 Joints 탭이 생긴다. 그 다음 모델을 클릭해주면 Force, Position, Velocity 탭에서 각 조인트들에 힘이나 위치, 속도 등을 가해볼 수 있다.