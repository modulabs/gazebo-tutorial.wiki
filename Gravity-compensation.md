# Prerequisites
시뮬레이션을 돌리기 위해 추가적인 DART physics and utilities 설치가 필요하다.

```
# Main repository
sudo apt-add-repository ppa:dartsim
sudo apt-get update
sudo apt-get install libdart6-dev

# Optional DART utilities
sudo apt-get install libdart6-utils-urdf-dev
```
# Overview
여기에서는 중력보상을 위해 플러그인을 사용하는지와 이를 이용해 PID join controller를 보완하는 방법에 대해 알아본다. 이상적으로 중력보상은 중력에 의한 로봇 링크의 가속을 막아준다. 여기서는 선형 액츄에이터를 이용하여 0.1kg의 질량을 가진 물체를 PID 피드백을 이용하여 제어하고 중력보상이 어떻게 제어를 향상시키는지 알아본다.

# PID Control
## P Control
1. gazebo -u 를 통해 pause 상태로 가제보를 실행시킨 후 Mass on rails 모델을 삽입한다.
![aa](https://bitbucket.org/osrf/gazebo_tutorials/raw/default/gravity_compensation/files/mass_on_rails.png)
2. 오른쪽에서 패널을 드래그 한 후 Position 탭에서 target position 0.1, proportional gain 2, 나머지 gain 을 0으로 설정한다
![aa](https://bitbucket.org/osrf/gazebo_tutorials/raw/default/gravity_compensation/files/joint_control_gui.png)3. Unpause한다.

물체는 움직이긴 했지만 목표했던 위치로부터 조금 떨어져 있다. P gain을 증가시키면 목표에 가깝게 다가가지만 안정될 때 까지 진폭과 시간도 증가하게 된다.
![aa](https://bitbucket.org/osrf/gazebo_tutorials/raw/default/gravity_compensation/files/p_control.png)
## Plotting
※ Plotting 기능은 gazebo 8.0 이후 버전부터 존재한다.
* 시뮬레이션을 puase하고 ctrl + R 을 통해 리셋한다.
* Window 메뉴의 Plot을 선택한다.
* MODELS 탭을 선택한다.
* mass_on_rails > mass > Pose > Position에서 z를 그래프로 드래그 시킨다.
* Joint control parameter를 세팅하고 unpause 한다.

다른 그래프를 추가시키고 싶으면 시뮬레이션을 pause하고 리셋시킨다. 다시 파라미터를 조정하고 unpause한다.
![aa](https://bitbucket.org/osrf/gazebo_tutorials/raw/default/gravity_compensation/files/plot_example.png)
## PD Control
D gain을 추가시킴으로써 진동을 억제할 수 있다. 미분 term은 에러의 변화율에 비례하고 선형 댐핑을 제공한다. 게인을 적절히 설정하여 시스템의 고유 진동수와 감쇠비를 선택할 수 있다. 1의 감쇠 비율과 10 rad / s의 고유 진동수를 선택하면 0.1kg 질량을 감안했을때 P gain과 D gain은 각각 10 및 2이다. 이제 질량이 비교적 빨리 목표 위치 근처에 정착하지만 일부 정상 상태 오류가 관찰 될 수 있기 때문에 여전히 개선의 여지가 있다.
## PID Control
적분 term은 정상상태의 에러를 제거할 수 있다. 
1. P, I, D gain을 각각 10, 1, 2로 설정한다.
![ㅁㅁ](https://bitbucket.org/osrf/gazebo_tutorials/raw/default/gravity_compensation/files/pid_control.png)

# Gravity Compensation
