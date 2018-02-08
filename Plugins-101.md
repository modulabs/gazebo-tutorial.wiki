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

현재는 6 가지 플러그인이 있다.

1. World
2. Model
3. Sensor
4. System
5. Visual
6. GUI (Graphical User Interface)

각 플러그인은 가제보의 다른 요소로 관리된다. 예를 들어, Model Plugin은 가제보의 특정 모델에 첨부하여 제어된다. 마찬가지로 World plugin 은 world에, Sensor plugin은 특정 센서에 적용된다. System plugin은 명령줄 (command line)에서 지정되고, 가제보가 시작하는 동안 로딩된다. 이 플러그인은 사용자가 시작 프로세스(tartup process)를 제어할 수 있도록 제공한다.

플러그은 원하는 기능을 기반으로 선택해야 한다. World plugin은 물리 엔진, 주변 조명 등의 world 속석을 제어하는데 사용해라. Model plugin 은 모델의 조인트 및 상태를 제어하는데 사용해라. Sensor plugin은 센서 정보를 수집하고 센서 속성을 제어하는데 사용해라.

# Hello WorldPlugin!

플러그인은 단순하게 설계되어있다. Bare bones world plugin은 몇 가지 멤버 함수가 있는 클래스로 구성되어있다.

먼저 debian에서 가제보를 설치했다면, 가제보 개발 파일을 설치했는지 확인해라. 만약 source로부터 가제보를 설치했다면, 이 단계를 무시할 수 있다. 만약 가제보 6가 아닌 다른 버전을 가지고 있다면, 버전을 6으로 바꾸어라.

    sudo apt-get install libgazebo6-dev

그리고 새로운 플러그인을 위한 디렉토리와 .cc 파일을 만든다:

    $ mkdir ~/gazebo_plugin_tutorial
    $ cd ~/gazebo_plugin_tutorial
    $ gedit hello_world.cc

Copy the following into hello_world.cc 에 아래 내용을 복사한다: 
````cpp
#include <gazebo/gazebo.hh>

namespace gazebo
{
  class WorldPluginTutorial : public WorldPlugin
  {
    public: WorldPluginTutorial() : WorldPlugin()
            {
              printf("Hello World!\n");
            }

    public: void Load(physics::WorldPtr _world, sdf::ElementPtr _sdf)
            {
            }
  };
  GZ_REGISTER_WORLD_PLUGIN(WorldPluginTutorial)
}
```` 
위 코드는 the Gazebo sources에 있으며, 그에 맞는 CMakeLists.txt 파일도 함께있다: [examples/plugins/hello_world/hello_world.cc](https://bitbucket.org/osrf/gazebo/src/gazebo6/examples/plugins/hello_world/)

# Code Explained
```cpp
#include <gazebo/gazebo.hh>

namespace gazebo
{
```

[gazebo/gazebo.hh](https://bitbucket.org/osrf/gazebo/src/gazebo6/gazebo/gazebo_core.hh?fileviewer=file-view-default) 파일은 기본 가제보 함수의 핵심 요소를 포함하고 있다.It doesn't include gazebo/physics/physics.hh, gazebo/rendering/rendering.hh, or gazebo/sensors/sensors.hh as those should be included on a case by case basis. All plugins must be in the gazebo namespace.

  class WorldPluginTutorial : public WorldPlugin
  {
    public: WorldPluginTutorial() : WorldPlugin()
            {
              printf("Hello World!\n");
            }

Each plugin must inherit from a plugin type, which in this case is the WorldPlugin class.

    public: void Load(physics::WorldPtr _world, sdf::ElementPtr _sdf)
            {
            }

The only other mandatory function is Load which receives an SDF element that contains the elements and attributes specified in loaded SDF file.

  GZ_REGISTER_WORLD_PLUGIN(WorldPluginTutorial)

Finally, the plugin must be registered with the simulator using the GZ_REGISTER_WORLD_PLUGIN macro. The only parameter to this macro is the name of the plugin class. There are matching register macros for each plugin type: GZ_REGISTER_MODEL_PLUGIN, GZ_REGISTER_SENSOR_PLUGIN, GZ_REGISTER_GUI_PLUGIN, GZ_REGISTER_SYSTEM_PLUGIN and GZ_REGISTER_VISUAL_PLUGIN.

The following section contains instructions on how to compile this plugin.
Compiling the Plugin

Please make sure that gazebo has been properly installed.

To compile the above plugin, create ~/gazebo_plugin_tutorial/CMakeLists.txt:

$ gedit ~/gazebo_plugin_tutorial/CMakeLists.txt

Copy the following in CMakeLists.txt:

cmake_minimum_required(VERSION 2.8 FATAL_ERROR)

find_package(gazebo REQUIRED)
include_directories(${GAZEBO_INCLUDE_DIRS})
link_directories(${GAZEBO_LIBRARY_DIRS})
list(APPEND CMAKE_CXX_FLAGS "${GAZEBO_CXX_FLAGS}")

add_library(hello_world SHARED hello_world.cc)
target_link_libraries(hello_world ${GAZEBO_LIBRARIES})

New in gazebo6: c++11 flags are now required for all downstream software to compile against gazebo. This is done with the following line:

list(APPEND CMAKE_CXX_FLAGS "${GAZEBO_CXX_FLAGS}")

Create the build directory

$ mkdir ~/gazebo_plugin_tutorial/build
$ cd ~/gazebo_plugin_tutorial/build

# Compile the code.

$ cmake ../
$ make

Compiling will result in a shared library, ~/gazebo_plugin_tutorial/build/libhello_world.so, that can be inserted in a Gazebo simulation.

Lastly, add your library path to the GAZEBO_PLUGIN_PATH:

$ export GAZEBO_PLUGIN_PATH=${GAZEBO_PLUGIN_PATH}:~/gazebo_plugin_tutorial/build

    Note: This changes the path only for the current shell. If you want to use your plugin for every new temrinal you open, append the line above to the ~/.bashrc file.

# Using a Plugin

Once you have a plugin compiled as a shared library (see above), you can attach it to a world or model in an SDF file (see SDF documentation for more info). On startup, Gazebo parses the SDF file, locates the plugin, and loads the code. It is important that Gazebo is capable of finding the plugin. Either the full path to the plugin is specified, or the plugin exists in one of the paths in the GAZEBO_PLUGIN_PATH environment variable.

Create a world file and copy the code below into it. The example world file can also be found in examples/plugins/hello_world/hello.world.

$ gedit ~/gazebo_plugin_tutorial/hello.world

<?xml version="1.0"?>
<sdf version="1.4">
  <world name="default">
    <plugin name="hello_world" filename="libhello_world.so"/>
  </world>
</sdf>

Now open it with gzserver:

$ gzserver ~/gazebo_plugin_tutorial/hello.world --verbose

You should see output similar to:

Gazebo multi-robot simulator, version 6.1.0
Copyright (C) 2012-2015 Open Source Robotics Foundation.
Released under the Apache 2 License.
http://gazebosim.org

[Msg] Waiting for master.
[Msg] Connected to gazebo master @ http://127.0.0.1:11345
[Msg] Publicized address: 172.23.1.52
Hello World!