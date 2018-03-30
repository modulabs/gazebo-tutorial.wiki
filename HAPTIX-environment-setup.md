# Overview
# Inventory
# Hardware setup
## Two-computer setup
## One computer setup
# Software setup
## Gazebo installation
## Desktop Environment (optional)


## Virtual machine installation (for one computer setup)
리눅스 컴퓨터에서 리눅스 64bit 용 VMWare 플레이어를 설치하기 위해 [이 웹사이트](http://www.vmware.com/products/player/playerpro-evaluation.html)의 설명을 따른다.
[여기](https://s3.amazonaws.com/osrf-distributions/haptix/vm/vm.tgz)에 있는 OSRF 웹서버에서 윈도우 가상 머신 이미지를 다운로드한다. 주의: 용량이 5기가바이트로 매우 크다.

파일을 `~/vmware`에 풀어 놓는다. tarball은 `.vmx`로 끝나는 파일을 포함해야한다. 그래픽 메뉴 아이콘이나 터미널에서 `vmware-player`를 입력하여 VMware Player를 시작한다. VMWare Player에서 `.vmx` 파일을 연다. 그러면 Windows 가상 시스템이 시작된다.

## Nvidia drivers
스테레오 비전에 대한 올바른 Nvidia 드라이버를 찾기위해, [이 페이지](http://www.nvidia.com/Download/index.aspx)로 가서 드롭다운 메뉴에서 가지고 있는 비디오 카드 모델을 선택한다. `운영 체제` 항목에서, "Linux 64-bit"를 선택했는지 확인해라.

다음 페이지에서 "Version:" 항목에 있는 숫자를 기록하고 아무것도 다운로드 하지 않는다. 점 뒤에 버전 번호 부분은 무시한다. 예를들어 Nvidia 웹사이트에서 필요한 드라이버 버전이 346.59라고 하면 버전 번호는 단순히 "346"이며 ".59" 부분은 무시한다.

만약 버전 번호가 304에서 331 사이라면, 터미널에 아래와 같이 입력한다:
```
sudo apt-get install nvidia-<version number>
```
만약 331 이상이면, PPA에서 nvidia 드라이버를 설치해야 한다:
```
sudo add-apt-repository -y ppa:xorg-edgers/ppa
sudo apt-get update
```
그리고
```
sudo apt-get install nvidia-<version number>
```
새로운 드라이버 적용을 위하여 컴퓨터를 재부팅한다.

# Testing your setup
1. 스테레오 글라스가 충전되어 켜져있고, 장치가 초록빛을 내고있는지 확인한다.
2. 가제보 아이콘을 더블클릭 한다. 가제보 윈도우가 나타나고 시뮬레이션된 인공 팔과 조작 환경이 표시되어야 한다. 또한 스테레오장치가 밝은 녹색으로 바뀌면 스테레오 출력을 감지한다는 것이다. 
3. 위에 나온 두개의 이미지처럼 화면이 "흐리게" 표시된다.
4. 안경을 낀다. 가제보 창은 3D로 보인다.
5. 키보드를 사용하여 팔과 마우스를 움직여 시점을 변경할 수 있다. 또는 Spacenav를 사용하여 팔과 관측점(viewpoint)를 제어할 수 있다. Spacenav의 버튼을 눌러 팔과 관측점을 전환한다. 숫자키(1-5)는 사전에 정의된 grasps(상세 내용은 [teleop 튜토리얼](https://github.com/modulabs/gdyn-gazebo-tutorial/wiki/HAPTIX-Teleoperation) 참조)를 제어한다.
6. 관측점 및 팔 포즈 제어를 위한 OptiTrack 3D 카메라 구성에 대한 지침은 [다음 튜토리얼](https://github.com/modulabs/gdyn-gazebo-tutorial/wiki/HAPTIX-Optitrack-Control)로 이동하여라.

# Troubleshooting
1. 화면이 흐리게 보이지 않고 스테레오가 작동하지 않으면 OSRF 지원 센터([haptix-support@osrfoundation.org](haptix-support@osrfoundation.org))에 문의한다.
2. 장치를 분리했다가 다시 연결하면 적색으로 빛나고 작동을 멈춘다. 이것은 일반적으로 로그아웃하고 다시 로그인하면 고칠 수 있다. 장치가 적색이면서 로그오프 상태로 수정되지 않으면 OSRF 원센터에 문의하여라.
3. 만약 Spacenav가 작동하지 않으면, 먼저 파란색 LED가 켜져있는지 확인한다. 켜져있다면 터미녈을 열고 다음을 입력한다:
```
sudo service spacenavd restart
```
패스워드를 입력해야 할 수 있다.
만약 Spacenav가 연결되어 있어도 파란색으로 빛나지 않거나 터미널 명령이 작동하지 않으면 OSRF 지원센터에 문의하여라.
4. 가제보가 열리지 않고나 암이 키보드 입력에 응답하지 않으면 OSRF 지원센터에 문의하여라.