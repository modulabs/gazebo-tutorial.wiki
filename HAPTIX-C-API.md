# Overview
**[C-API 문서](https://s3.amazonaws.com/osrf-distributions/haptix/api/0.8.3/index.html)를 찾는다면? [http://gazebosim.org/haptix/api](https://s3.amazonaws.com/osrf-distributions/haptix/api/0.8.3/index.html)에 들어가 보아라**

이 튜토리얼은 손의 설명을 요청하거나 조인트 명령을 보내고 상태를 업데이트 받기 위한 C HAPTIX 클라이언트 라이브브리 `haptix-comm' 사용법에 대하여 설명한다. 
[설치 순서](https://github.com/modulabs/gdyn-gazebo-tutorial/wiki/HAPTIX-software-install-and-update)에 따라 이미 완료하였다고 가정한다. 

# Compile your controller
이 튜토리얼에서는 모든 손 관절에 sin 함수를 적용하는 아주 기본적인 컨트롤러를 포함합니다. 먼저, 컨트롤러를 컴파일하고 haptix-comm 라이브러리에 링크해야한다.

## Windows
Visual Studio 2013을 열고 핸드 컨트롤러를 위한 새로운 프로젝트를 생성한다. `File`->`New Project`->`Visual C++`를 선택하고, 오른쪽 창에서 Win32 Console Application를 선택한다. 프로젝트 이름을 입력한다, 예를 들면 `MyBasicController`. `OK`을 누르고, `Finish`를 누른다.
현재 프로젝트의 소스코드를 기본 컨트롤러 코드로 바꾼다. 소스 코드는 [여기](https://bitbucket.org/osrf/haptix-comm/raw/default/example/hx_controller.c)에서 복사하여 현재 프로젝트에 복사한다.
소스코드 시작 위치에 아래 줄을 추가한다:
```c
#include "stdafx.h"
```
### Configuration for 64-bit SDK
** Note: 32-bit SDK를 사용한다면 이번 장은 생략한다 **
툴바에 있는 `Win32`라고 되어있는 드롭다운 메뉴에서(dropdown menu) Configuration Manager를 선택한다.
![](https://bitbucket.org/osrf/gazebo_tutorials/raw/default/haptix_comm/files/visual-studio.png)
그리고 `Active solution platform` 드롭다운 메뉴에서 `<New...>`를 선택한다. `Type or select the new platform`을 누르고 `ARM`을 `x64`로 변경하고 `Close`를 누른다.

### Compile your code
`View`->`Other Windows`->`Property Manager`를 눌러 Property Manager를 연다. 그러면 HAPTIX 라이브러리 SDK에서 제공하는 속성 시트를 사용할 수 있다. `Property Manager`탬으로 이동하여 프로젝트에서 우클릭을 한다. 그리고 `Add Existing Property Sheet...`를 선택한다. 새로운 팝업 창이 나타나면 HAPTIX 클라이언트 라이브러리 SDK를 다운로드 한 폴더로 이동하여 `haptix-comm`이라는 등록 정보 시트를 선택한다. 이 작업은 프로젝트의 모든 dependencies을 처리해준다.
상단의 툴바에서 target build를 `Debug`를 `Release`로 바꾸고 `BUILD`->`Build Solution`을 눌러 컨트롤러를 빌드한다. 

## Linux
1. 다운로드와 예제 컴파일을 위하여 아래 패키지를 설치한다. 
```
sudo apt-get install wget cmake build-essential
```
2. 실습을 위하여 `haptix_controller`라는 이름의 새로운 디렉토리를 생성하고 그 디렉토리로 이동한다.
```
mkdir ~/haptix_controller
cd ~/haptix_controller
```
3. 컨트롤러 [소스파일](https://bitbucket.org/osrf/haptix-comm/raw/default/example/hx_controller.c)과 [cmake](https://bitbucket.org/osrf/gazebo_tutorials/raw/default/haptix_comm/files/CMakeLists.txt) 파일을 다운로드 한다.
```
wget http://bitbucket.org/osrf/haptix-comm/raw/default/example/hx_controller.c
wget http://bitbucket.org/osrf/gazebo_tutorials/raw/default/haptix_comm/files/CMakeLists.txt
```
4. 빌드 디렉토리를 생성하고 소스파일을 컴파일한다.
```
mkdir build
cd build
cmake ..
make
```
# Running the simulation with your controller
리눅스 컴퓨터에서는 `haptixStart` 데스크탑 아이콘을 더블클릭하여 시뮬레이션을 시작한다.

## Windows
Visual Studio를 사용하여 소스코드를 실행할 준비가 되었다면 `DEBUG`-> `Start Without Debugging...` 클릭한다. (또는 Ctrl+F5를 누른다)
**Note:** 만약에 윈도우 방화벽이 활성화되어 있으면 최근에 컴파일 된 응용 프로그램을 실행할 수 있는 권한을 묻는 "Windows 보안 경고, Windows 방화벽에서이 프로그램의 일부 기능을 차단했습니다."라는 창이 뜰것이다. 이때 기본 옵션("집 또는 직장 네트워크와 같은 사설망")을 그대로 두고 "액세스 허용"을 클릭 한다. 

## Linux
1. 컨트롤러 코드를 실행할 리눅스 컴퓨터에서 터미널창을 열고 실행할 컨느롤러의 위치에 있는 `/build`디렉토리로 이동한다.
```
cd ~/haptix_controller/build
```
2. 컨트롤러를 실행한다.
```
./hx_controller
```

# Controller visualization
컨트롤러가 실행되는 동안 가제보에서 손이 부드러운 경로(smooth trajectory)를 따라가는 것을 볼 수 있다.

[![IMAGE ALT TEXT HERE](https://i.vimeocdn.com/video/492804229.jpg?mw=500&mh=313)](https://13-lvl3-pdl.vimeocdn.com/01/1791/4/108959804/297348411.mp4?expires=1522295482&token=04559f940fa8d118a4242)