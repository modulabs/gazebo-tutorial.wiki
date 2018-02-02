성된다.

### Plugins

하나의 plugin은 하나의 모델을 제어하기 위해 제3자에 의해 생성된 공유되는 라이브러리이다.

## 3. Building a Model

### Step 1: Collect your meshes

이번 스텝에서 당신의 모델을 구축하는 필요한 모든 필요로 하는 3D mesh 파일을 모은 것을 설명한다. 가제보는 박스, 구, 실린더와 같은 간단한 형태의 셋트를 제공한다. 만약 당신의 모델이 훨씬 복잡하 형태를 필요로 한다고 한다면 계속 해서 읽어라.

Meshes들은 다양한 곳에서 얻을 수 있다. Google's 3D warehouse는 좋은 3D 모델의 저장소 이다. 이 대신으로 당신은 이미 필요한 파일들을 가지고 있다. 마지막으로 당신은 Blender 혹은 Sketchup과 같은 3D 모델 만드는 것을 활용하여 당신 자신만의 mesh들을 만들 수 있다.
가제보는 STL, Collada, OBJ로 포맷이 된 mesh파일들을 필요로 한다.

* Tip : mesh를 원점의 센터에 위치 시키도록 이동 시키기 위해서 당신의 3D 모델링 소프트웨어를 사용해라. 이것은 가제보에서 모델을 위치시키는 것보다 훨씬 더 쉽게 될 것 이다.

* Tip : Collada, OBJ 파일 포맷은 당신이 material을 mesh에 붙이는 것을 허용한다. 이런 메카니즘을 활용하는 것은 당신의 mesh의 시각적인 모습을 향상 시킨다.

* Tip : mesh를 단순화 시켜라. 이것은 당신이 충돌 요소로서 mesh를 사용할 예정이라면 맞는 말이다. 충돌 요소로 저 수준의 다각형 mesh를 사용하는 것이 시각적 요소로 고 수전의 다각형 mesh를 사용하는 것이 일반적인 관행이다. 훨씬 더 나은 습관은 충돌 요소로 이미 제공하는 형태(박스, 구, 실린더) 중 하나를 사용하는 것이다.

### Step 2: Make your model SDF file

아주 단순한 모델 파일을 만드는 것으로 시작하거나 기존 모델 파일을 복사해라. 여기서 핵심은 당신이 알고 있는 작업이나 매우 쉽게 디버깅 할 수 있는 것으로 시작하는 것이다.
여기 매우 간단하고 최소한의 박스 모델이 있다. 이 박스 모델은 단위 사이즈의 충돌 기구학적 형태를 가지고 있으며 단위 관성 행렬을 가진다.

box.sdf 모델 파일을 생성해라.

    $ gedit box.sdf

box.sdf 파일에 다음의 내용을 복사해라.

```xml
    <?xml version='1.0'?>
    <sdf version="1.4">
    <model name="my_model">
      <pose>0 0 0.5 0 0 0</pose>
      <static>true</static>
        <link name="link">
          <inertial>
            <mass>1.0</mass>
            <inertia> <!-- inertias are tricky to compute -->
              <!-- http://gazebosim.org/tutorials?tut=inertia&cat=build_robot -->
              <ixx>0.083</ixx>       <!-- for a box: ixx = 0.083 * mass * (y*y + z*z) -->
              <ixy>0.0</ixy>         <!-- for a box: ixy = 0 -->
              <ixz>0.0</ixz>         <!-- for a box: ixz = 0 -->
              <iyy>0.083</iyy>       <!-- for a box: iyy = 0.083 * mass * (x*x + z*z) -->
              <iyz>0.0</iyz>         <!-- for a box: iyz = 0 -->
              <izz>0.083</izz>       <!-- for a box: izz = 0.083 * mass * (x*x + y*y) -->
            </inertia>
          </inertial>
          <collision name="collision">
            <geometry>
              <box>
                <size>1 1 1</size>
              </box>
            </geometry>
          </collision>
          <visual name="visual">
            <geometry>
              <box>
                <size>1 1 1</size>
              </box>
            </geometry>
          </visual>
        </link>
      </model>
    </sdf>
```

박스 기구의 원점은 박스 기구학의 중심에 위치해 있다. 박스의 바닥이 지면의 높이와 같도록 하기위해서 `<pose>0 0 0.5 0 0 0</pose>`이 추가 되어야 한다.

* Tip : 위의 예제는 simple box model을 static으로 설정하였다. 이것은 모델을 움직이지 못하도록 한다. 이 특징은 모델을 생성하는 중에 유용하다. 일단 당신의 모델 생성이 완료되고 난후 당신의 모델이 움직일 수 있도록 하기 원한다면 <static> 태그를 false를 바꾸어라.

### Step 3: Add to the model SDF file
.sdf 파일로 일을 하면서 천천히 훨씬 복한 모델로 추가를 시작해라. 각 새로운 추가와 함께 당신의 모델이 정확하도록 graphical client를 사용해서 모델을 로드해라.
여기에 특징들을 추가하기 위해 좋은 순서를 제시한다.

1. link 추가
2. collision 요소 설정
3. visual 요소 설정
4. inertial properties 설정
5. 1로 돌아가라 모든 link들이 추가 될 때까지
6. 필요하다면 모든 joint를 추가해라.
7. 필요하다면 모든 plugin을 추가해라.
