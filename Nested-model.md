SDF 1.5부터는 model 파일 안에 직접 텍스트로 model 파일을 삽입할 수도 있다. 하나의 model SDE 파일 안에 또 model이 들어간 것을 Nested model이라고 한다. 그 모델과 모델 사이에 조인트도 한 파일에서 기술할 수 있다. 다음은 간단한 예제이다.

```xml
<sdf version="1.6">
  <model name="model_00">
    <pose>0 0 0.5 0 0 0</pose>
    <link name="link_00">
      <pose>0.0 0 0 0 0 0</pose>
      <collision name="collision_00">
        <geometry>
          <sphere>
            <radius>0.5</radius>
          </sphere>
        </geometry>
      </collision>
      <visual name="visual_00">
        <geometry>
          <sphere>
            <radius>0.5</radius>
          </sphere>
        </geometry>
      </visual>
    </link>

    <model name="model_01">
      <pose>1.0 0 0.0 0 0 0</pose>
      <link name="link_01">
        <pose>0.25 0 0.0 0 0 0</pose>
        <collision name="collision_01">
          <geometry>
            <box>
              <size>1 1 1</size>
            </box>
          </geometry>
        </collision>
        <visual name="visual_01">
          <geometry>
            <box>
              <size>1 1 1</size>
            </box>
          </geometry>
        </visual>
      </link>
      <joint name="joint_00" type="revolute">
        <parent>link_00</parent>
        <child>model_01::link_01</child>
        <pose>0.0 0.0 0.0 0.0 0.0 0.0</pose>
        <axis>
          <xyz>1.0 0.0 0.0</xyz>
        </axis>
      </joint>
    </model>
  </model>
</sdf>
```