# Introduction

카메라 렌즈는 전형적으로 약 몇도 수준의 optical distortion를 보이는데, 이는 이미지에 반영되는 결과를 초래한다. 예를들면, object recognition or navigation task를 수행하기 위한 환경에서, 보다 넓은 각도를 얻기위해 로봇 분야에서 널리 사용되는 fishete camera

Matlab 또는 OpenCV와 같은 카메라 캘리브레이션 툴을 이용하면, 다른 카메라의 intrinsic parameters와 함께 distortion coefficients를 추출할 수 있다. 이제 유저는 Gazebo환경에서 distorted camera sensor의 이미지 데이터를 생성할 것이다.

## Implementation

Gazebo는 [Brown's distortion model](http://en.wikipedia.org/wiki/Distortion_(optics)#Software_correction)을 기반으로 한 카메라 시뮬레이션을 제공한다. 이것은 5개의 distortion coefficients `k1`, `k2`, `k3`, `p1`, `p2`를 나타내는데, 당신은 camera calibration tools로부터 얻을 수 있다. `k` coefficients는 radial components of the distortion model이고, `p` coefficients는  the tangential components이다.

현재 이를 수행하기 위해, 설명이 필요한 몇가지 한계점들이 있다:

1. Gazebo 5, 6 버전에서는 오직 barrel distortion만 제공됩니다.즉, `k1`는 음의 값을 갖습니다. Pincushion 모델은 Gazebo 7.7 버전에 추가되어 있습니다.

1. Distortion은 카메라 image texture(?)에 적용됩니다. 이는 생성된 이미지를 얻고, 여기에 단지 씌우는 것을 의미합니다(?). 이것은 마지막 이미지 (특히, 가장자리 부분)가 좁은 영역

Distortion is applied to the camera image texture. This means taking the generated image data and just warping it. This has the caveat that the final image (especially at the corners) has a narrower field of view than a real camera lens with barrel distortion. One workaround to compensate for this effect is to increase the field of view of the camera sensor in Gazebo.

# Creating a camera with distortion

To add a camera model with distortion:

1. Create a model directory:

    ~~~
    mkdir -p ~/.gazebo/models/distorted_camera
    ~~~

1.  Create a model config file:

    ~~~
    gedit ~/.gazebo/models/distorted_camera/model.config
    ~~~

1.  Paste in the following contents:

    ````xml
    <?xml version="1.0"?>
    <model>
      <name>Distorted Camera</name>
      <version>1.0</version>
      <sdf version='1.5'>model.sdf</sdf>

      <author>
       <name>My Name</name>
       <email>me@my.email</email>
      </author>

      <description>
        My distorted camera.
      </description>
    </model>
    ````

1.  Create a `~/.gazebo/models/distorted_camera/model.sdf` file.

    ~~~
    gedit ~/.gazebo/models/distorted_camera/model.sdf
    ~~~

1. Paste in the following, which is a copy of the standard camera model with the addition of distortion:

    ````xml
    <?xml version="1.0" ?>
    <sdf version="1.5">
      <model name="distorted_camera">
        <link name="link">
          <pose>0.05 0.05 0.05 0 0 0</pose>
          <inertial>
            <mass>0.1</mass>
            <inertia>
              <ixx>0.000166667</ixx>
              <iyy>0.000166667</iyy>
              <izz>0.000166667</izz>
            </inertia>
          </inertial>
          <collision name="collision">
            <geometry>
              <box>
                <size>0.1 0.1 0.1</size>
              </box>
            </geometry>
          </collision>
          <visual name="visual">
            <geometry>
              <box>
                <size>0.1 0.1 0.1</size>
              </box>
            </geometry>
          </visual>
          <sensor name="camera" type="camera">
            <camera>
              <horizontal_fov>1.047</horizontal_fov>
              <image>
                <width>320</width>
                <height>240</height>
              </image>
              <clip>
                <near>0.1</near>
                <far>100</far>
              </clip>
              <distortion>
                <k1>-0.25</k1>
                <k2>0.12</k2>
                <k3>0.0</k3>
                <p1>-0.00028</p1>
                <p2>-0.00005</p2>
                <center>0.5 0.5</center>
              </distortion>
            </camera>
            <always_on>1</always_on>
            <update_rate>30</update_rate>
            <visualize>true</visualize>
          </sensor>
        </link>
      </model>
    </sdf>
    ````

1. Start Gazebo:

        gazebo

1. Insert the distorted camera model: in the left pane, select the `Insert` tab, then click on `Distorted Camera`.  Drop your camera somewhere in the world, and put a box in front of it.

    [[file:files/distorted_camera_inserted.png|640px]]

1. See the distorted camera images: click on Window->Topic Visualization (or press Ctrl-T) to bring up the Topic Selector.

    [[file:files/distorted_camera_topic_visualizer.png|640px]]

1. Find the the topic with a name like `/gazebo/default/distorted_camera/link/camera/image` and click on it, then click `Ok`.  You'll get get a Camera View window that shows you the camera image data.

    [[file:files/distorted_camera_image_visualizer.png|640px]]

As you can see, the camera image is distorted, made obvious by the curve edges of the box. To adjust the distortion, simply play with the `k1`, `k2`, `k3`, `p1`, `p1` distortion coefficients in the `model.sdf`.