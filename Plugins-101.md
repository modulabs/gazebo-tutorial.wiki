# Overview of Gazebo Plugins

플러그인은 shared library (공유 라이브러리)로 삽입한다. 플러그인은 standard C++ classes (표준 c++ 클래스)로 모든 기능에 직접 접근하여 사용 가능하다. 

플러그인은 아래와 같은 이유로 유용하다:

* 개발자가 가제보의 거의 모든 부분을 제어할 수 있다
* 쉽게 공유할 수 있는 독립적인 루틴이다
* 실행중인 시스템에서 삽입 및 제거가 가능하다 

이전 버전의 가제보에서는 controllers (컨트롤러)를 사용했다. 컨트롤러는 플러그인과 같은 방식으로 동작하지만, 정적으로 컴파일되었다 (statically compiled). 플러그인은 보다 더 융통성이 있어 (flexible), 사용자가 시뮬레이션에 포함할 기능을 고르고 선택할 수 있다.

아래와 같은 경우 플러그인을 사용해야 한다:

* 프로그래밍 방식 (programmatically)으로 시뮬레이션을 변경하기를 원하는 경우

예: 모델 이동, 이벤트 대응, 전제 조건을 가진 새로운 모델 삽입

* 전송 층 (transport layer)의 오버헤드(overhead) 없이 가제보와 빠른 인터페이스를 원하는 경우

예: 메시지의 직렬화 및 비 직렬화가 없다.

* 다른사람에게 도움이 되거나 공유하기를 원하는 코드가 있는 경우

# Plugin Types

There are currently 6 types of plugins

1. World
2. Model
3. Sensor
4. System
5. Visual
6. GUI

Each plugin type is managed by a different component of Gazebo. For example, a Model plugin is attached to and controls a specific model in Gazebo. Similarly, a World plugin is attached to a world, and a Sensor plugin to a specific sensor. The System plugin is specified on the command line, and loads first during a Gazebo startup. This plugin gives the user control over the startup process.

A plugin type should be chosen based on the desired functionality. Use a World plugin to control world properties, such as the physics engine, ambient lighting, etc. Use a Model plugin to control joints, and state of a model. Use a Sensor plugin to acquire sensor information and control sensor properties.

# Hello WorldPlugin!

Plugins are designed to be simple. A bare bones world plugin contains a class with a few member functions.

First, if you installed Gazebo from debians, make sure you've installed the Gazebo development files. If you installed Gazebo from source, you can ignore this step. If you have a release other than gazebo6, replace 6 with whatever version number you have.