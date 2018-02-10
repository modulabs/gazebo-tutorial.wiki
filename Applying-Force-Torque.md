## Introduction

이지침서는 시물레이션중에 토크와 힘을 모델에 가하는 방법에 대해 기술합니다.

## Applying force and torque examples
가제보를 여시고, insert tab으로 부터 simple arm을 insert 합니다.
그리고 툴 박스로 부터 박스를 삽입입니다, 이때 시물레이션을 멈추지 마세요

![](https://bitbucket.org/osrf/gazebo_tutorials/raw/default/apply_force_torque/files/insert_models.png)

### Apply force to a link
우리는 심플암의 특정링크에 힘을 가하기를 원합니다.
다른 world tree에서 , arm_wrist_lift 우측 마우스클릭하고  Apply Force/Torqu를 선택하니다.
대화창은 팝업되고, 당신은 직선 화살표와 커브(암에 접촉되어있는)를 보게될겁니다.

대화상자에 100n y축를 선택하고 엔터를 칩니다.
암은 회전하기 시작합니다.
힘은 링크 y 방향으로 한 스텝 적용되었습니다, 밀리초의 오더에 있습니다.
따라서 그와같은 큰 힘이 필요합니다.

![](https://bitbucket.org/osrf/gazebo_tutorials/raw/default/apply_force_torque/files/apply_force.png)

### Apply torque to a link
링크에 적용하는데, 팔의 엘보우를 선택합니다, 화살표는 이 링크를 움직입니다.
토크아래에서 100nm z축을 입력하고 약간의 시간을 적용합니다. 회전하는것을 보기위해.

![](https://bitbucket.org/osrf/gazebo_tutorials/raw/default/apply_force_torque/files/apply_torque.png)

### Apply force with an offset
이제 박스에 힘을 적용합니다.
오른쪽키 를 박스에 클릭하고, Apply Force/Torque을 선택합니다.
새로은 대화참이 나옵니다.

토크아래에서, 100n x 축을 선택합니다.
다음은 어플리케이션 포인트, y 축 , 위쪽 화살표를 누릅니다, 그것이 1m 도달할때 까지,
당신은 당신이 하는대로 화살이 움직이는것을 볼수있습니다.
잠시후에 엔터를 누릅니다.
박스는회전할겁니다, 엔터를 홀드합니다, 반복해서 스핀속도를 높게 합니다.

![](https://bitbucket.org/osrf/gazebo_tutorials/raw/default/apply_force_torque/files/apply_force_offset.png)

## The interface explained

Note: 당신이 힘이나 토크를 시물레이션 멈추었을때 준다면, 그들은 압축할겁니다.
그리고 시물레이션이 정지가 풀렸을때 한꺼번에 적용이 됩니다.

### Force
. X, Y, Z : 각각의 필드는 얼마나 많은 힘이 방향에 적용이 되는지 명확화 합니다, 이 프레임은 link 에 고정이 되어있습니다.

. Mag: The total magnitude of the force which will be applied, which is the Euclidean norm of the 3 forces above. Changing the magnitude changes the XYZ fields proportionally, maintaining the force direction.

. Clear: Pressing this button will zero the X, Y, Z and Mag fields.

. Application point:By default, force is applied to the link's center of mass. Here you can edit the X, Y and Z fields to give the force an offset with respect to the link's origin expressed in the link's frame. Select Center of mass again to fill the XYZ fields with its coordinates.

     Tip: Right-click the model and choose View -> Center of mass to see its position. You might want to also make the model transparent for that.

. Apply Force: 한번 스텝에 한번의 힘을 적용할때 클릭하세요, 시간스텝은 밀리초의 순서라는것을 잊지마세요, 그래서 큰 충돌을 주기위해서는 큰 힘을 줄 필요가 있습니다.

### Torque
 . X, Y, Z: 각 필드는 얼마나 많은 토크가 적용이 되는지 보여줍니다. 이 프레임은 링크에 고정되어 있습니다.

 . Mag: The total magnitude of the torque which will be applied, which is the Euclidean norm of the 3 torques above. Changing the magnitude changes the XYZ fields proportionally, maintaining the torque direction.

. Clear: Pressing this button will zero the X, Y, Z and Mag fields.

. Apply Torque: Click this to apply only torque for one time step. Keep in mind that time steps are in the order of milliseconds, so relatively large torques are needed in order to apply a significant angular impulse.

   Note: 토크는 항상 질량중심에 적용이 됩니다.


### Apply All
Force and torque are applied at the same time, i.e. apply a wrench. Hold enter or click it repeatedly to apply multiple times.


### Rotation tool
The arrows directions will always match the directions specified in the dialog. From the dialog, the direction can be changed by editing the numbers on the XYZ fields. From the scene, the direction can be changed by dragging the pink circles around the arrows.

  Tip: The pink circles are attached to the highlighted arrow. To rotate the other arrow, first click it to attach the circles to it and then drag them normally.