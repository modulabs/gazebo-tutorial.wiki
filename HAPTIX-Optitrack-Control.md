# Overview

## What you'll need

## Camera setup

## Motion tracking target setup
## Arm and head trackers

### Monitor tracker placement

## Configuring the Motive Project File
미리 만들어진 추적 대상 셋을 받은 경우, Motive 프로젝트 파일 [haptix_osrf.ttp ](https://bitbucket.org/osrf/gazebo_tutorials/raw/default/haptix_optitrack/files/haptix_osrf.ttp)을 다운로드 한다. 

### Tracking rigid bodies
리눅스에서 가제보가 종료되었는지 확인한다. 윈도우 컴퓨터에서 USB를 통해 Optitrack가 연결되었는지 확인하고 바탕화면에서 Motive 소프트웨어를 실행한다. 
![](https://bitbucket.org/osrf/gazebo_tutorials/raw/default/haptix_optitrack/files/motive_icon.PNG) 
아래와 같은 팝업창이 뜬다: 
![](https://bitbucket.org/osrf/gazebo_tutorials/raw/default/haptix_optitrack/files/motive_start.PNG) 
만약 Motive 화면에서 "라이센스를 찾을 수 없음"이라는 오류 메시지가 뜬다면, Optitrack를 올바로 연결하지 않은 것이다. 웨의 Camera Setup장을 확인하고 Optitrack를 USB를 사용하여 전원과 컴퓨터에 연결했는지 다시 확인한다. 만약 윈도우 가상 머신을 사용한다면, "Natural Point Optitrack" USB 장치가 VM window 우측 하단 구석에 켜져있는지 확인한다.

시작 메뉴를 닫는다.

상단 툴바에서 "View" 아래 "Data Streaming" 버튼을 선택하고 "Broadcast Frame Data" 를 선택한다. 
![](https://bitbucket.org/osrf/gazebo_tutorials/raw/default/haptix_optitrack/files/data_streaming.PNG) 
이제  "File", "Open"을 선택하여 다운로드한 [haptix_osrf.ttp](https://bitbucket.org/osrf/gazebo_tutorials/raw/default/haptix_optitrack/files/haptix_osrf.ttp) 프로젝트 파일을 선택한다.

** Motive의 알려진 버그: 가상 머신에서 Motive을 실행한다면, 프로젝트 파일을 열기 전에 "Broadcast Frame Data"가 활성화 되어있는지 확인해야 한다! 만약 프로젝트를 바로 열어버리면 Motive이 충돌을 일으킨다.** 

아직 보이지 않는 경우, 상단 툴바에서 "Views" 아래  Rigid Body Properties view를 연다.

카메라 미리보기에서 세개의 작은 흰색점이 이미지에 표시된다. 점들은 카메라 프레임에서 모션 추적기 구체의 위치를 나타낸다 (Optitrack Trio에는 3개의 카메라가 있다). 3D 보기에서 각 구체의 3D 공간 내 위치를 확인한다. 
![](https://bitbucket.org/osrf/gazebo_tutorials/raw/default/haptix_optitrack/files/camera_preview.PNG)
만약 동작 추적 객체에 해당하지 않는 점이나 큰 원이 표시되면 적외선에 간섭이 있을 수 있다는 것이다. 금속성/반작이는 물체를 제거하거나 숨기고 근처의 자연광을 차단한다. 

원근 뷰에서 어떤 구체가 모니터 앞에 놓인 구체를 의미하는지 확인한다. 머리 및 팔 추적기를 화면 외부로 가져가면 쉽게 확인할 수 있다. selection rectangle을 클릭하고 드래그하여 세개의 마커를 강조시킨다.
![](https://bitbucket.org/osrf/gazebo_tutorials/raw/default/haptix_optitrack/files/selection.PNG)

강체 속성에서 "Create From Selection" 을 누른다. 선택한 점과 레이블을 연결하는 삼각형이 3D 보기에 나타난다. 
![](https://bitbucket.org/osrf/gazebo_tutorials/raw/default/haptix_optitrack/files/new_rigid_body.PNG) 
새로운 강체에 "MonitorTracker"라고 이름 붙인다. 강체 속성으로 들어가거나, 강체 위에서 우클릭하여 프로젝트 탭의 하위에 "Rename Asset"를 선택하여 할 수 있다.

팔과 머리 트렉커를 생성하였다면:
이전 강체의 구체가 선택 해제 되었는지 확인한다. 팔 타겟을 들고 클릭하고 드래그하여 팔 타겟의 구체를 선택한다. 팔 추적기를 착용하고 손바닥에 대고 팔을 똑바로 잡는다. 마커에 수직으로 부착 된 구가 똑바로 향하도록 두 개의 diagonal prongs가 가메라를 향하도록 추적기가 정렬되어 있는지 확인한다. (참고용 팔 자세는 "Starting Gazebo" 하단 그림을 확인한다)

팔을 잡고 "Create From Selection"을 클릭한다. 새 강체에  "ArmTracker"라는 이름을 붙인다.

머리 표적에 대해서도, 석택된 머리 추적기 구체를 확인하고 관련 구체를 선택한다.
Nvidia 3D 안경을 사용한다면, 머리 추적기를 켜고 가능한 똑바로 모니터를 향하게 한다. 표적이 작용 위치 (예: 귀 위쪽)와 일치하는 위치에 놓여있는지 확인한다.

가능한 추적기를 잡고 "Create from Selection"을 클릭한다. 강체의 이름을 "HeadTracker"로 변경한다.

**중요: 강체의 이름을 정확한지 확인한다. 그렇지 않으면 가제보가 시뮬레이션에서 모션 추적 대상을 해당 객체에 연결하지 않는다!** 

Motive의 3D 뷰에서 팔과 머리 추적기를 따라 이동하고 위치가 바뀌는 것을 볼 수 있어야 한다.

### Check the result
이제 설정을 위해 Motive을 구성하였다. 모든 마커가 올바르게 추적되는지 확인하기에 좋은 타이밍이다. 팔 및 머리 추적기를 다시 scene으로 가져와서 카메라 및 원근 뷰에서 움직이는 것을 확인한다. 

### Save the result
상단 툴바에서 "파일" 아래 "프로젝트 저장"을 누른다. 바탕화면에 `haptix_osrf.ttp`이 저장되어 있는지 확인한다.

추적기에서 개별 마커의 위치를 변경하거나 카메라 각도를 크게 변경하지 않는 한 구성을 나중에 수정할 필요는 없다.

## Starting Gazebo
Optitrack가 연결되었는지 확인하고 리눅스 컴퓨터에서 `haptixStart` 바탕화면 아이콘을 두번 클릭하여 가제보를 시작한다.

팔 추적기 및 머리 추적기를 착용한다. 시뮬레이션에서 로봇 팔과 같이 팔을 들고 머리를 바로 세운다. 다른 손을 사용하여 `v`, `b`, 또는 `n`을 눌러 시뮬레이션 일시 중지를 해제한다. 팔을 흔들면 제어할 수 있다. 
![](https://bitbucket.org/osrf/gazebo_tutorials/raw/default/haptix_optitrack/files/armcloseup.png)