# Overview
이 튜토리얼에서는 haptix-comm simulation-specific API의 전반적인 내용을 다룬다.

[설치 단계](https://github.com/modulabs/gdyn-gazebo-tutorial/wiki/HAPTIX-software-install-and-update)는 완료했다고 가정한다.

# Documentation
API 문서는 [여기](https://s3.amazonaws.com/osrf-distributions/haptix/api/0.7.1/haptix__sim_8h.html)를 참고하라.

## Conventions and terminology
3차원 좌표 및 회전에 대한 '변환'은 pose라고 한다. world API에서 회전은 [쿼터니안](https://en.wikipedia.org/wiki/Quaternion)으로 설명한다. 

문서를 통해 "링크", "조인트"및 "모델"을 참조한다. 

"링크"는 전체가 움직이는 강체이다.

"조인트"는 두 개의 링크를 결합시키고 모션을 제한한다. 조인트는 한계를 질 수 있다.

"모델"은 0개 이상의 링크와 조인트로 구성 될 수 있는 객체이다. 이 예제의 대부분의 객체에는 나무 큐브와 크리켓 볼과 같은 하나의 링크와 0개의 조인트로 되어있다. 그러나 로봇 인공 팔은 많은 링크와 관절이있는 모델의 한 예이다. 

예를 들어, 일반적인 출입구에는 세 개의 링크가 있다: 고정된 프레임, 문 자체, 그리고 핸들. 프레임과 문을 연결하는 경첩은 문을 회전시킬 수 있는 조인트로 모델링된다. 마찬가지로 문과 손잡이는 손잡이를 돌릴 수있는 조인트로 연결된다. 출입구는 전체적으로 모델로 구성된다.

# Example
이 예제에서는, ARAT world에서 물체를 조작하기 위해 world API를 사용하는 방법을 보여준다.

## Run the code: MATLAB
HAPTIX MATLAB SDK에는 이 예제에서 사용 된 `hxs_example.m` 스크립트가 이미 포함되어 있다. 만약 이동시키거나 삭제한 경우 [여기](https://bitbucket.org/osrf/haptix-comm/raw/default/matlab/hxs_example.m)에서 다운로드 할 수 있다. 다시 다운로드해야하는 경우 스크립트를 HAPTIX MATLAB SDK가 포함 된 폴더 나 MATLAB 경로에 위치시켜야한다. 

예제를 실행하려면 먼저 Gazebo가 실행 중인지 확인한다 (바탕 화면 아이콘을 두 번 클릭하거나 터미널을 사용하면 된다). 

MATLAB을 열고 HAPTIX SDK 폴더로 이동한 다음 `hxs_example`을 명령 프롬프트에 입력한다. 

각 예제 API 호출을 통해 스크립트가 실행될 때 Gazebo 창을 보아라.

## Run the code: Octave on Linux
Linux에서 `haptix-comm` 패키지를 설치하면 `/usr/lib/x86_64-linux-gnu/haptix-comm`에 옥타브 폴더가 설치된다. 이 폴더에는 이 실습에서 사용 된 `hxs_example` 스크립트가 들어있다. 이동하거나 삭제 한 경우 [여기](https://bitbucket.org/osrf/haptix-comm/raw/default/matlab/hxs_example.m)에서 다운로드 할 수 있다.

예제를 실행하려면 먼저 Gazebo가 실행 중인지 확인한다 (바탕 화면 아이콘을 두번 클릭하거나 터미널을 사용하여라).

터미널에서 앞서 언급 한 `haptix-comm/octave` 폴더로 이동하여 `octave hxs_example.m`을 입력한다.

각 예제 API 호출을 통해 스크립트가 실행될 때 Gazebo 창을 보아라.

## The code explained
### `hxs_sim_info`

### `hxs_camera_transform` and `hxs_set_camera_transform`

### `hxs_model_color` and `hxs_set_model_color`

### `hxs_contacts`

### `hxs_linear_velocity` and `hxs_set_linear_velocity`

### `hxs_angular_velocity` and `hxs_set_angular_velocity`

### `hxs_apply_force`, `hxs_apply_torque`, and `hxs_apply_wrench`

### `hxs_model_gravity_mode` and `hxs_set_model_gravity_mode`

### `hxs_model_transform` and `hxs_set_model_transform`

### `hxs_model_collide_mode` and `hxs_set_model_collide_mode`

### `hxs_add_model` and `hxs_remove_model`

### `hxs_set_model_joint_state`
```matlab
% Set the state of a wrist joint.  Note that, because there's a controller
% acting on the wrist, this change will only be transient; the controller will
% restore the wrist back to the current target position.
hxs_set_model_joint_state(hand, hand_joint, 0.5, 0.0);
pause(1);

% Set the position of the arm. Note that if the motion tracking device is
% active and unpaused, this change will be transient.
arm_tx = struct('pos', [1.0, 0, 1.5], 'orient', [1, 0, 0, 0]);
hxs_set_model_transform(hand, arm_tx)

% Move the camera
hxs_set_camera_transform(new_tx);
pause(1);
% Reset the world, which will move the camera back
hxs_reset(1);
pause(1);
```
이 예제에서는 로봇 팔의 손목 관절 상태를 설정한다. 팔의 모터가 관절을 actively controlling하기 때문에 관절은 원래 위치로 되돌아간다. 손목 관절을 바르게 설정하려면, `hx_update`를 사용한다 (다른 [튜토리얼](https://github.com/modulabs/gdyn-gazebo-tutorial/wiki/HAPTIX-Matlab-and-Octave-API)에서 설명함).

### `hxs_reset`
world를 다시 설정한다. 인수를 "0"으로 설정하여 재설정하면 로봇 팔과 viewpoint는 재설정되지 않는다. reset에 0이 아닌 인수가 전달되면 전 세계의 모든 항목이 원래 위치로 재설정된다.
```matlab
% Move the camera
hxs_set_camera_transform(new_tx);
pause(1);
% Reset the world, which will move the camera back
hxs_reset(1);
```