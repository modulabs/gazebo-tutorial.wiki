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
그리고 `
<iframe src="https://player.vimeo.com/video/108959804" width="640" height="400" frameborder="0" webkitallowfullscreen mozallowfullscreen allowfullscreen></iframe>