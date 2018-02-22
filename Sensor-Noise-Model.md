## Introduction
Gazebo는 많은 센서 모델을 제공한다. 현실에서는 센서들은 노이즈를 보이는데, 즉 이상적인 환경을 관찰할 수 없다. 기본적으로, Gazebo의 센서들은 이상적인 환경을 관찰할 수 있다 (그러나 IMU는 아니다; 아래를 더 읽어보세요). 인식(Perception) 코드를 구현할 수 있는 좀 더 현실적인 환경을 제공하기위해, 우리는 Gazebo의 센서에 의해 만들어진 데이터에 노이즈를 명백하게 추가할 필요가 있다.

Gazebo는 아래와 같은 센서 타입에 노이즈를 추가할 수 있다:

* Ray (e.g., lasers)
* Camera
* IMU

## Ray (laser) noise

Ray 센서의 경우, 우리는 각 빔의 범위에 Gaussian noise를 추가할 수 있다. 당신은 노이즈 값을 샘플링할 가우스 분포(Gaussian distribution)의 평균값(the mean), 표준편차(the standard deviation)를 설정할 수 있다. 노이즈값은 각 빔마다 독립적으로 샘플링된다. 노이즈를 추가한 후에, 결과 범위는 센서의 최소 및 최대 범위에 놓여진다? (포함?)

Ray 노이즈 모델을 테스트 하기 위해서:

1. 모델 폴더를 만든다:

        mkdir -p ~/.gazebo/models/noisy_laser


1.  모델 config file을 생성한다:

        gedit ~/.gazebo/models/noisy_laser/model.config

1.  아래 내용을 복사, 붙여넣기한다:

    ````xml
    <?xml version="1.0"?>
    <model>
      <name>Noisy laser</name>
      <version>1.0</version>
      <sdf version='1.6'>model.sdf</sdf>

      <author>
       <name>My Name</name>
       <email>me@my.email</email>
      </author>

      <description>
        My noisy laser.
      </description>
    </model>
    ````

1.  `~/.gazebo/models/noisy_laser/model.sdf` 파일을 생성한다.

    ~~~
    gedit ~/.gazebo/models/noisy_laser/model.sdf
    ~~~

1. 아래 내용을 복사, 붙여넣기한다. 이 내용은 부가적인 노이즈가 포함된 표준 Hokuyo model의 복사본이다.

    ````xml
    <?xml version="1.0" ?>
    <sdf version="1.6">
      <model name="hokuyo">
        <link name="link">
          <gravity>false</gravity>
          <inertial>
            <mass>0.1</mass>
          </inertial>
          <visual name="visual">
            <geometry>
              <mesh>
                <uri>model://hokuyo/meshes/hokuyo.dae</uri>
              </mesh>
            </geometry>
          </visual>
          <sensor name="laser" type="ray">
            <pose>0.01 0 0.03 0 -0 0</pose>
            <ray>
              <scan>
                <horizontal>
                  <samples>640</samples>
                  <resolution>1</resolution>
                  <min_angle>-2.26889</min_angle>
                  <max_angle>2.268899</max_angle>
                </horizontal>
              </scan>
              <range>
                <min>0.08</min>
                <max>10</max>
                <resolution>0.01</resolution>
              </range>
              <noise>
                <type>gaussian</type>
                <mean>0.0</mean>
                <stddev>0.01</stddev>
              </noise>
            </ray>
            <plugin name="laser" filename="libRayPlugin.so" />
            <always_on>1</always_on>
            <update_rate>30</update_rate>
            <visualize>true</visualize>
          </sensor>
        </link>
      </model>
    </sdf>
    ````

1. Gazebo를 실행한다:

        gazebo

1. noisy laser 모델을 삽입한다: 왼쪽 패널에서, `Insert` 탭을 선택하고, 이어서 `Noisy laser`를 선택한다. laser를 world 어딘가에 놓고, 박스를 그 앞에 위치시킨다. 

    [[file:files/Noisy_laser_inserted.png|640px]]

1. noisy laser를 Visualize 한다: Topic selector를 가져오기 위해, Window->Topic Visualization (or press Ctrl-T) 클릭한다.

    [[file:files/Topic_visualizer.png|640px]]

1. `/gazebo/default/hokuyo/link/laser/scan` 이름을 가진 topic을 찾고 이를 클릭하고, 이어서 `Okay`를 클릭한다. 당신은 Laser data를 보여주는 Laser View window를 얻을 수 있을 것이다.

    [[file:files/Noisy_laser_visualizer.png|640px]]

당신도 알다시피, Scan은 noisy하다. 노이즈를 조정하기 위해, `model.sdf` 에 있는 평균값과 표준편차값을 가지고 간단히 놀면 된다 (단위는 m):

````xml
<noise>
  <type>gaussian</type>
  <mean>0.0</mean>
  <stddev>0.01</stddev>
</noise>
````

Hokuyo laser의 Reasonable한 값을 볼 수 있을 것이다.

## Camera noise

카메라 센서 경우, 우리는 각 픽셀에 독립적으로 Gaussian-sampled disturbance를 추가한 [output amplifier noise](http://en.wikipedia.org/wiki/Image_noise#Amplifier_noise_.28Gaussian_noise.29)를 모델링한다. 당신은 노이즈 값을 샘플링할 가우스 분포(Gaussian distribution)의 평균값(the mean), 표준편차(the standard deviation)를 설정할 수 있다. 노이즈값은 각 pixel 마다 독립적으로 샘플링되는데, 즉 이 노이즈 값은 이 픽셀의 각각의 color channel 마다 독립적으로 추가된다. 노이즈를 추가한 후에, color channel의 결과값은 0과 1사이에 놓인다; floating point color 값은 결국 이미지 안에서 마치 unsigned integer가 되는데, 대게 0과 255사이가. (8bits per channel). 

이 노이즈 모델은 [GLSL](http://www.opengl.org/documentation/glsl/)로 수행된다.

This noise model is implemented in a [GLSL](http://www.opengl.org/documentation/glsl/) shader and requires a GPU to run.

To test the camera noise model:

1. Create a model directory:

        mkdir -p ~/.gazebo/models/noisy_camera

1.  Create a model config file:

        gedit ~/.gazebo/models/noisy_camera/model.config

1.  Paste in the following contents:

    ````xml
    <?xml version="1.0"?>
    <model>
      <name>Noisy camera</name>
      <version>1.0</version>
      <sdf version='1.6'>model.sdf</sdf>

      <author>
       <name>My Name</name>
       <email>me@my.email</email>
      </author>

      <description>
        My noisy camera.
      </description>
    </model>
    ````

1.  Create a `~/.gazebo/models/noisy_camera/model.sdf` file.

    ~~~
    gedit ~/.gazebo/models/noisy_camera/model.sdf
    ~~~

1. Paste in the following, which is a copy of the standard camera model with the addition of noise:

    ~~~
    <?xml version="1.0" ?>
    <sdf version="1.6">
      <model name="camera">
        <link name="link">
          <gravity>false</gravity>
          <pose>0.05 0.05 0.05 0 0 0</pose>
          <inertial>
            <mass>0.1</mass>
          </inertial>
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
                <width>1024</width>
                <height>1024</height>
              </image>
              <clip>
                <near>0.1</near>
                <far>100</far>
              </clip>
              <noise>
                <type>gaussian</type>
                <mean>0.0</mean>
                <stddev>0.07</stddev>
              </noise>
            </camera>
            <always_on>1</always_on>
            <update_rate>30</update_rate>
            <visualize>true</visualize>
          </sensor>
        </link>
      </model>
    </sdf>
    ~~~

1. Start Gazebo:

        gazebo

1. Insert a noisy camera: in the left pane, select the `Insert` tab, then click on `Noisy camera`.  Drop your camera somewhere in the world.

1. Visualize the noisy camera: click on Window->Topic Visualization (or press Ctrl-T) to bring up the Topic Selector.

1. Find the the topic with a name like `/gazebo/default/camera/link/camera/image` and click on it, then click `Okay`.  You'll get get a Image View window that shows you the image data.

    [[file:files/Noisy_camera_visualizer.png|640px]]

If you look closely, you can see that the image is noisy.  To adjust the noise, simply play with the mean and standard deviation values in the `model.sdf`.  These are unitless values; the noise will be added to each color channel within the range [0.0,1.0].

The example above has a very high `<stddev>`. Try reducing this value:

~~~
<noise>
  <type>gaussian</type>
  <mean>0.0</mean>
  <stddev>0.007</stddev>
</noise>
~~~

These are reasonable values for decent digital cameras.

# IMU noise
For IMU sensors, we model two kinds of disturbance to angular rates and linear accelerations: noise and bias.  Angular rates and linear accelerations are considered separately, leading to 4 sets of parameters for this model: rate noise, rate bias, accel noise, and accel bias.  No noise is applied to the IMU's orientation data, which is extracted as a perfect value in the world frame (this should change in the future).

Noise is additive, sampled from a Gaussian distribution.  You can set the mean and the standard deviation of the Gaussian distributions (one for rates and one for accels) from which noise values will be sampled.   A noise value is sampled independently for each component (X,Y,Z) of each sample, and added to that component.

Bias is also additive, but it is sampled once, at the start of simulation. You can set the mean and the standard deviation of the Gaussian distributions (one for rates and one for accels) from which bias values will be sampled.   Bias will be sampled according to the provided parameters, then with equal probability negated; the assumption is that the provided mean indicates the magnitude of the bias and that it's equal likely to be biased in either direction.  Thereafter, bias is a fixed value, added to each component (X,Y,Z) of each sample.

**Note:** depending on the system being simulated and the configuration of the physics engine, it can happen that the simulated IMU data is already quite noisy because the system is not being solved all the way to convergence.  So it may not be necessary to add noise, depending on your application.

To test the IMU noise model:

1. Create a model directory:

        mkdir -p ~/.gazebo/models/noisy_imu

1.  Create a model config file:

        gedit ~/.gazebo/models/noisy_imu/model.config

1.  Paste in the following contents:

    ~~~
    <?xml version="1.0"?>
    <model>
      <name>Noisy IMU</name>
      <version>1.0</version>
      <sdf version='1.6'>model.sdf</sdf>

      <author>
       <name>My Name</name>
       <email>me@my.email</email>
      </author>

      <description>
        My noisy IMU.
      </description>
    </model>
    ~~~

1.  Create a `~/.gazebo/models/noisy_imu/model.sdf` file.

        gedit ~/.gazebo/models/noisy_imu/model.sdf

1. Paste in the following:

    ~~~
    <?xml version="1.0" ?>
    <sdf version="1.6">
      <model name="imu">
        <link name="link">
          <inertial>
            <mass>0.1</mass>
          </inertial>
          <visual name="visual">
            <geometry>
              <box>
                <size>0.1 0.1 0.1</size>
              </box>
            </geometry>
          </visual>
          <collision name="collision">
            <geometry>
              <box>
                <size>0.1 0.1 0.1</size>
              </box>
            </geometry>
          </collision>
          <sensor name="imu" type="imu">
            <imu>
              <angular_velocity>
                <x>
                  <noise type="gaussian">
                    <mean>0.0</mean>
                    <stddev>2e-4</stddev>
                    <bias_mean>0.0000075</bias_mean>
                    <bias_stddev>0.0000008</bias_stddev>
                  </noise>
                </x>
                <y>
                  <noise type="gaussian">
                    <mean>0.0</mean>
                    <stddev>2e-4</stddev>
                    <bias_mean>0.0000075</bias_mean>
                    <bias_stddev>0.0000008</bias_stddev>
                  </noise>
                </y>
                <z>
                  <noise type="gaussian">
                    <mean>0.0</mean>
                    <stddev>2e-4</stddev>
                    <bias_mean>0.0000075</bias_mean>
                    <bias_stddev>0.0000008</bias_stddev>
                  </noise>
                </z>
              </angular_velocity>
              <linear_acceleration>
                <x>
                  <noise type="gaussian">
                    <mean>0.0</mean>
                    <stddev>1.7e-2</stddev>
                    <bias_mean>0.1</bias_mean>
                    <bias_stddev>0.001</bias_stddev>
                  </noise>
                </x>
                <y>
                  <noise type="gaussian">
                    <mean>0.0</mean>
                    <stddev>1.7e-2</stddev>
                    <bias_mean>0.1</bias_mean>
                    <bias_stddev>0.001</bias_stddev>
                  </noise>
                </y>
                <z>
                  <noise type="gaussian">
                    <mean>0.0</mean>
                    <stddev>1.7e-2</stddev>
                    <bias_mean>0.1</bias_mean>
                    <bias_stddev>0.001</bias_stddev>
                  </noise>
                </z>
              </linear_acceleration>
            </imu>
            <always_on>1</always_on>
            <update_rate>1000</update_rate>
          </sensor>
        </link>
      </model>
    </sdf>
    ~~~

1. Start Gazebo:

        gazebo

1. Insert a noisy IMU: in the left pane, select the `Insert` tab, then click on `Noisy IMU`.  Drop your IMU somewhere in the world.

1. Visualize the noisy IMU: click on Window->Topic Visualization (or press Ctrl-T) to bring up the Topic Selector.

1. Find the the topic with a name like `/gazebo/default/imu/link/imu/imu` and click on it, then click `Okay`.  You'll get get a Text View window that shows you the IMU data.

It can be difficult to appreciate noise on a high-rate sensor like an IMU, especially in a complex system.  You should be able to see the effect of large non-zero means in the noise and/or bias parameters.

To adjust the noise, simply play with the mean and standard deviation values in the `model.sdf`.  Units for rate noise and rate bias are rad/s, for accel noise and accel bias are m/s^2.

~~~
<angular_velocity>
  <x>
    <noise type="gaussian">
      <mean>0.0</mean>
      <stddev>2e-4</stddev>
      <bias_mean>0.0000075</bias_mean>
      <bias_stddev>0.0000008</bias_stddev>
    </noise>
  </x>
  <y>
    <noise type="gaussian">
      <mean>0.0</mean>
      <stddev>2e-4</stddev>
      <bias_mean>0.0000075</bias_mean>
      <bias_stddev>0.0000008</bias_stddev>
    </noise>
  </y>
  <z>
    <noise type="gaussian">
      <mean>0.0</mean>
      <stddev>2e-4</stddev>
      <bias_mean>0.0000075</bias_mean>
      <bias_stddev>0.0000008</bias_stddev>
    </noise>
  </z>
</angular_velocity>
<linear_acceleration>
  <x>
    <noise type="gaussian">
      <mean>0.0</mean>
      <stddev>1.7e-2</stddev>
      <bias_mean>0.1</bias_mean>
      <bias_stddev>0.001</bias_stddev>
    </noise>
  </x>
  <y>
    <noise type="gaussian">
      <mean>0.0</mean>
      <stddev>1.7e-2</stddev>
      <bias_mean>0.1</bias_mean>
      <bias_stddev>0.001</bias_stddev>
    </noise>
  </y>
  <z>
    <noise type="gaussian">
      <mean>0.0</mean>
      <stddev>1.7e-2</stddev>
      <bias_mean>0.1</bias_mean>
      <bias_stddev>0.001</bias_stddev>
    </noise>
  </z>
</linear_acceleration>
~~~

These are reasonable values for a high-quality IMU.