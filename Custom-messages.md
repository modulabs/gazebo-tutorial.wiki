# Introduction

Gazebo 항목은 Google 프로토콜 메시지를 통해 통신합니다. 가제보가 제공하는 광범위한 메시지 유형 목록이 가제보 주제 구독 및 게시에 사용됩니다. 그러나, 당신이 당신 자신의 것을 만들고 싶어하는 많은 상황들이있다.

이 자습서는 사용자 정의 메시지를 작성하는 방법과 Gazebo 플러그인에서 구독하고 게시하는 방법의 예입니다.

# About this code

이 프로젝트가 끝나면 Gazebo World의 2D 충돌 맵을 만들 수있는 플러그인이 있어야합니다. 플러그 인은 Gazebo에서 세계를 래스터 화합니다. RayShape를 사용하여이 격자 아래에서 광선 교차를합니다. 생성 된 이미지를 사용자 정의 항목에 게시하고 파일로 출력합니다. 이 플러그인의 소스 코드는 BitBucket에 있습니다.

개선을 위해 문제를 제기하거나 요청을 제출하십시오. 코드의 원래 작성자는 Stephen Brawner입니다.

mercurial을 사용하여 소스 코드를 다운로드 할 수 있습니다.

    hg clone https://bitbucket.org/osrf/collision_map_creator_plugin

또는 코드를 복사하여 아래 설명 된대로 파일에 붙여 넣으십시오.

# Writing your own message

Gazebo의 이미 사용 가능한 메시지 유형 중 하나에 구독자 / 게시자 메시지를 밀어 넣기가 너무 어렵다면 자신의 메시지를 작성하는 것이 좋습니다. 또한 복잡한 메시지를 작성하려는 경우 다양한 메시지 유형을 결합 할 수 있습니다. Gazebo에는 이미 메시지 라이브러리가 포함되어 있습니다. 설치된 메시지는 데비안 설치를 위해 / usr / include / gazebo- / gazebo / msgs / proto에서 찾을 수 있습니다. 이 자습서에서는 vector2d.proto 메시지를 사용합니다.

~ / collision_map_creator_plugin / msgs / collision_map_request.proto를보고 맞춤 메시지가 어떻게 선언되는지 확인할 수 있습니다.
    
    package collision_map_creator_msgs.msgs;
    import "vector2d.proto";

    message CollisionMapRequest
    {
      required gazebo.msgs.Vector2d   upperLeft  = 1;
      required gazebo.msgs.Vector2d   upperRight = 2;
      required gazebo.msgs.Vector2d   lowerRight = 3;
      required gazebo.msgs.Vector2d   lowerLeft  = 4;
      required double                 height     = 5;
      required double                 resolution = 6;
      optional string                 filename   = 7 [default = ""];
      optional int32                  threshold  = 8 [default = 255];
    }

# Code explained

먼저 package 선언과 함께이 메시지가 살아있는 네임 스페이스를 선언합니다.

    package collision_map_creator_msgs.msgs;

Gazebo의 vector2d를 사용하므로 우리는 그것을 포함해야합니다 (메시지의 위치는 CMakeLists.txt에서 처리됩니다).

    import "vector2d.proto";

이것이 실제 메시지 구조입니다.

    message CollisionMapRequest{}

각 메세지 필드를 다음과 같이 선언하십시오.

    ["optional"/"required"] [field type] [field name] = [enum];

각 열거 형은 고유 한 숫자 여야합니다. 전체 패키지 이름은 외부 메시지 (이 경우 gazebo.msgs)를 지정하는 데 사용해야합니다.

  required gazebo.msgs.Vector2d   upperLeft  = 1;
  required gazebo.msgs.Vector2d   upperRight = 2;
  required gazebo.msgs.Vector2d   lowerRight = 3;
  required gazebo.msgs.Vector2d   lowerLeft  = 4;
  required double                 height     = 5;
  required double                 resolution = 6;

메시지에는 선택적 필드가 포함될 수 있습니다. 선택적 필드가 지정되지 않은 경우 선택적 필드에 기본값이 포함될 수 있습니다. 이것은 어떻게 그 방법의 예입니다.

  optional string filename   = 7 [default = ""];
  optional int32  threshold  = 8 [default = 255];

# CMakeLists for custom messages

이 튜토리얼에서는 protobuf 메시지 정의에서 C ++ 코드를 생성 할 ~/collision_map_creator/msgs/CMakeLists.txt 도 제공합니다.
## Code explained

CMake에게 Protobuf 패키지를 포함하도록 알려줍니다.

    find_package(Protobuf REQUIRED)

이 섹션에서는 메시지가 설치된 위치를 찾습니다. 메시지 파일은 데비안 설치를 위해 /usr/include/gazebo-<YOUR_GAZEBO_VERSION>/gazebo/msgs/proto 에 저장되지만 사용자가 다른 곳에 설치했을 수도 있습니다. 이 코드는 gazebo-XX 폴더를 검색하고 이에 따라 PROTOBUF_IMPORT_DIRS 변수를 설정합니다. PROTOBUF_IMPORT_DIRS 는 추가 메시지 파일의 위치를 ​​지정합니다.

    set(PROTOBUF_IMPORT_DIRS)
    foreach(ITR ${GAZEBO_INCLUDE_DIRS})
      if(ITR MATCHES ".*gazebo-[0-9.]+$")
        set(PROTOBUF_IMPORT_DIRS "${ITR}/gazebo/msgs/proto")
      endif()
    endforeach()

vector2d.proto 메시지, dependencies time.proto 및 header.proto 및 collision_map_request.proto 메시지와 함께 msgs 라는 목록을 작성합니다.

    set (msgs
      collision_map_request.proto
      ${PROTOBUF_IMPORT_DIRS}/vector2d.proto
      ${PROTOBUF_IMPORT_DIRS}/header.proto
      ${PROTOBUF_IMPORT_DIRS}/time.proto
    )
메시지에 필요한 C ++ 헤더와 소스 파일을 빌드하십시오.

PROTOBUF_GENERATE_CPP(PROTO_SRCS PROTO_HDRS ${msgs})

이 메시지 라이브러리를 추가하여 다른 프로젝트의 링크에 연결할 수 있습니다. 라이브러리 이름은 아래의 다른 CMakeLists.txt 지정된 라이브러리 이름과 동일해야합니다.

    add_library(collision_map_creator_msgs SHARED ${PROTO_SRCS})
    target_link_libraries(collision_map_creator_msgs ${PROTOBUF_LIBRARY})

# Collision Map Creator Plugin

이것은 사용자 정의 Gazebo 월드 플러그인 ( ~/collision_map_creator_plugin/collision_map_creator.cc )의 코드입니다.
    
    #include <iostream>
    #include <math.h>
    #include <boost/gil/gil_all.hpp>
    #include <boost/gil/extension/io/png_dynamic_io.hpp>
    #include <boost/shared_ptr.hpp>        
    #include <sdf/sdf.hh>
    #include <ignition/math/Vector3.hh>

    #include "gazebo/gazebo.hh"
    #include "gazebo/common/common.hh"
    #include "gazebo/msgs/msgs.hh"
    #include "gazebo/physics/physics.hh"
    #include "gazebo/transport/transport.hh"
    #include "collision_map_request.pb.h"

    namespace gazebo
    {
    typedef const boost::shared_ptr<
      const collision_map_creator_msgs::msgs::CollisionMapRequest>
        CollisionMapRequestPtr;

    class CollisionMapCreator : public WorldPlugin
    {
      transport::NodePtr node;
      transport::PublisherPtr imagePub;
      transport::SubscriberPtr commandSubscriber;
      physics::WorldPtr world;

      public: void Load(physics::WorldPtr _parent, sdf::ElementPtr _sdf)
      {
        node = transport::NodePtr(new transport::Node());
        world = _parent;
        // Initialize the node with the world name
        node->Init(world->Name());
        std::cout << "Subscribing to: " << "~/collision_map/command" << std::endl;
        commandSubscriber = node->Subscribe("~/collision_map/command",
          &CollisionMapCreator::create, this);
        imagePub = node->Advertise<msgs::Image>("~/collision_map/image");
      }

      public: void create(CollisionMapRequestPtr &msg)
      {
        std::cout << "Received message" << std::endl;

        std::cout << "Creating collision map with corners at (" <<
          msg->upperleft().x() << ", " << msg->upperleft().y() << "), (" <<
          msg->upperright().x() << ", " << msg->upperright().y() << "), (" <<
          msg->lowerright().x() << ", " << msg->lowerright().y() << "), (" <<
          msg->lowerleft().x() << ", " << msg->lowerleft().y() <<
            ") with collision projected from z = " <<
          msg->height() << "\nResolution = " << msg->resolution() << " m\n" <<
            "Occupied spaces will be filled with: " << msg->threshold() <<
            std::endl;

        double dX_vertical = msg->upperleft().x() - msg->lowerleft().x();
        double dY_vertical = msg->upperleft().y() - msg->lowerleft().y();
        double mag_vertical =
          sqrt(dX_vertical * dX_vertical + dY_vertical * dY_vertical);
        dX_vertical = msg->resolution() * dX_vertical / mag_vertical;
        dY_vertical = msg->resolution() * dY_vertical / mag_vertical;

        double dX_horizontal = msg->upperright().x() - msg->upperleft().x();
        double dY_horizontal = msg->upperright().y() - msg->upperleft().y();
        double mag_horizontal =
          sqrt(dX_horizontal * dX_horizontal + dY_horizontal * dY_horizontal);
        dX_horizontal = msg->resolution() * dX_horizontal / mag_horizontal;
        dY_horizontal = msg->resolution() * dY_horizontal / mag_horizontal;

        int count_vertical = mag_vertical / msg->resolution();
        int count_horizontal = mag_horizontal / msg->resolution();

        if (count_vertical == 0 || count_horizontal == 0)
        {
          std::cout << "Image has a zero dimensions, check coordinates"
                    << std::endl;
          return;
        }
        double x,y;

        boost::gil::gray8_pixel_t fill(255-msg->threshold());
        boost::gil::gray8_pixel_t blank(255);
        boost::gil::gray8_image_t image(count_horizontal, count_vertical);

        double dist;
        std::string entityName;
        ignition::math::Vector3d start, end;
        start.Z(msg->height());
        end.Z(0.001);

        gazebo::physics::PhysicsEnginePtr engine = world->Physics();
        engine->InitForThread();
        gazebo::physics::RayShapePtr ray =
          boost::dynamic_pointer_cast<gazebo::physics::RayShape>(
            engine->CreateShape("ray", gazebo::physics::CollisionPtr()));

        std::cout << "Rasterizing model and checking collisions" << std::endl;
    boost::gil::fill_pixels(image._view, blank);

        for (int i = 0; i < count_vertical; ++i)
        {
      std::cout << "Percent complete: " << i * 100.0 / count_vertical
                << std::endl;
      x = i * dX_vertical + msg->lowerleft().x();
      y = i * dY_vertical + msg->lowerleft().y();
          for (int j = 0; j < count_horizontal; ++j)
      {
        x += dX_horizontal;
        y += dY_horizontal;

        start.X(x);
        end.X(x);
        start.Y(y);
        end.Y(y);
        ray->SetPoints(start, end);
        ray->GetIntersection(dist, entityName);
        if (!entityName.empty())
        {
          image._view(i,j) = fill;
        }
      }
    }

    std::cout << "Completed calculations, writing to image" << std::endl;
    if (!msg->filename().empty())
    {
      boost::gil::gray8_view_t view = image._view;
      boost::gil::png_write_view(msg->filename(), view);
        }
      }
    };

    // Register this plugin with the simulator
    GZ_REGISTER_WORLD_PLUGIN(CollisionMapCreator)
    }

# Code Explained

The necessary system headers to include

    #include <iostream>
    #include <math.h>
    #include <boost/shared_ptr.hpp>

These are the necessary Gazebo headers we'll need.

    #include "gazebo/gazebo.hh"
    #include "gazebo/common/common.hh"
    #include "gazebo/math/Vector3.hh"
    #include "gazebo/msgs/msgs.hh"
    #include "gazebo/physics/physics.hh"
    #include "gazebo/transport/transport.hh"
    #include "collision_map_request.pb.h"

In order to make use of our collision_map_request message, we need to include it's generated header file.

    #include "collision_map_request.pb.h"

    These are used to write a .png file.

    #include <boost/gil/gil_all.hpp>
    #include <boost/gil/extension/io/png_dynamic_io.hpp>

The plugin lives in the gazebo namespace

    namespace gazebo
    {

    This is the object that will be sent to our callback method. It's convenient to create a typedef for it.

    typedef const boost::shared_ptr<const collision_map_creator_msgs::msgs::CollisionMapRequest>             CollisionMapRequestPtr;

    Creating a derived class of the Gazebo WorldPlugin. It needs to hold on to the NodePtr, PublisherPtr,         SubcriberPtr and WorldPtr, so they must be added as class variables.

class CollisionMapCreator : public WorldPlugin
{
  transport::NodePtr node;
  transport::PublisherPtr imagePub;
  transport::SubscriberPtr commandSubscriber;
  physics::WorldPtr world;

The World Plugin's Load method. It sets up the node, the world, the subscriber and the publisher.

public: void Load(physics::WorldPtr _parent, sdf::ElementPtr _sdf)
{
  node = transport::NodePtr(new transport::Node());
  world = _parent;
  // Initialize the node with the world name
  node->Init(world->GetName());
  std::cout << "Subscribing to: " << "~/collision_map/command" << std::endl;

The node->Subscribe is called with the topic, callback function, and a pointer to this plugin object. The node->Advertise, requires a template argument of the message type, and a parameter of the topic to advertise.

        commandSubscriber = node->Subscribe("~/collision_map/command", &CollisionMapCreator::create, this);
        imagePub = node->Advertise<msgs::Image>("~/collision_map/image");

This is the callback method. It contains the typedef we used earlier. The callback is passed a reference, so be sure to use the &msg.

public: void create(CollisionMapRequestPtr &msg)

The CollisionMapRequestPtr is a boost shared_ptr, so to get the actual fields you need to use a structure de-reference ('->') instead of the structure reference ('.') like I have below. To get the fields of an object, you need to call its get function (e.g. field())

        double z = msg->height();

But wait you ask, why can you directly reference a subfield? That's because they aren't shared_ptrs inside, the message we were sent is.

        double dX_vertical = msg->upperleft().x() - msg->lowerleft().x();
        double dY_vertical = msg->upperleft().y() - msg->lowerleft().y();
        double mag_vertical = sqrt(dX_vertical * dX_vertical + dY_vertical * dY_vertical);
        dX_vertical = msg->resolution() * dX_vertical / mag_vertical;
        dY_vertical = msg->resolution() * dY_vertical / mag_vertical;

This is an example of how to call the used physics engine to do a single ray trace. This code was pulled from gazebo::physics::World::GetEntityBelowPoint(Vector3)

        gazebo::physics::PhysicsEnginePtr engine = world->GetPhysicsEngine();
        engine->InitForThread();
        gazebo::physics::RayShapePtr ray = boost::dynamic_pointer_cast<gazebo::physics::RayShape>(
              engine->CreateShape("ray", gazebo::physics::CollisionPtr()));

Rasterizing over the grid to determine where there are objects and where there is not.

        for (int i = 0; i < count_vertical; ++i)
        {
...
            for (int j = 0; j < count_horizontal; ++j)
            {
...
            }
...
        }

This creates an Image msg and fills the necessary fields. Notice that the setter methods for each field is formatted like set_field(something)

        msgs::Image image;
        image.set_width(count_horizontal);
        image.set_height(count_vertical);
        image.set_pixel_format(0);
        image.set_step(count_horizontal);
        image.set_data(data);

        imagePub->Publish(image);

Register the plugin with the simulator.

// Register this plugin with the simulator
GZ_REGISTER_WORLD_PLUGIN(CollisionMapCreator)
}

Request Publisher Executable

This executable lives outside of gazebo, but it shows how to pull in the required libraries from Gazebo and publish to gazebo topics with a custom built message type. There are some extra steps that must be taken that aren't explained in plugin tutorials. You can see the source code by opening the file ~/collision_map_creator_plugin/request_publisher.cc:

#include <iostream>
#include <math.h>
#include <deque>
#include <sdf/sdf.hh>

#include "gazebo/gazebo.hh"
#include "gazebo/common/common.hh"
#include "gazebo/transport/transport.hh"
#include "gazebo/physics/physics.hh"
#include "gazebo/msgs/msgs.hh"

#include "collision_map_request.pb.h"
#include "vector2d.pb.h"

using namespace std;

bool createVectorArray(const char * vectorString,
                       deque<gazebo::msgs::Vector2d*> corners)
{
    deque<gazebo::msgs::Vector2d*>::iterator it;

    string cornersStr = vectorString;
    size_t opening=0;
    size_t closing=0;
    for (it = corners.begin(); it != corners.end(); ++it)
    {
        opening = cornersStr.find('(', closing);
        closing = cornersStr.find(')', opening);
        if (opening == string::npos || closing == string::npos)
        {
            std::cout << "Poorly formed string: " << cornersStr << std::endl;
            std::cout << "( found at: " << opening << " ) found at: " << closing << std::endl;
            return false;
        }
        string oneCornerStr = cornersStr.substr(opening + 1, closing - opening - 1);
        size_t commaLoc = oneCornerStr.find(",");
        string x = oneCornerStr.substr(0,commaLoc);
        string y = oneCornerStr.substr(commaLoc + 1, oneCornerStr.length() - commaLoc);
        (*it)->set_x(atof(x.c_str()));
        (*it)->set_y(atof(y.c_str()));
    }
    return true;
}

int main(int argc, char * argv[])
{
    if (argc > 4)
    {
        collision_map_creator_msgs::msgs::CollisionMapRequest request;
        deque<gazebo::msgs::Vector2d*> corners;

        corners.push_back(request.mutable_upperleft());
        corners.push_back(request.mutable_upperright());
        corners.push_back(request.mutable_lowerright());
        corners.push_back(request.mutable_lowerleft());

        if (!createVectorArray(argv[1],corners))
        {
            return -1;
        }

        request.set_height(atof(argv[2]));
        request.set_resolution(atof(argv[3]));
        request.set_filename(argv[4]);

        if (argc == 6)
        {
            request.set_threshold(atoi(argv[5]));
        }

        gazebo::transport::init();
        gazebo::transport::run();
        gazebo::transport::NodePtr node(new gazebo::transport::Node());
        node->Init("default");

        std::cout << "Request: " <<
                     " UL.x: " << request.upperleft().x() <<
                     " UL.y: " << request.upperleft().y() <<
                     " UR.x: " << request.upperright().x() <<
                     " UR.y: " << request.upperright().y() <<
                     " LR.x: " << request.lowerright().x() <<
                     " LR.y: " << request.lowerright().y() <<
                     " LL.x: " << request.lowerleft().x() <<
                     " LL.y: " << request.lowerleft().y() <<
                     " Height: " << request.height() <<
                     " Resolution: " << request.resolution() <<
                     " Filename: " << request.filename() <<
                     " Threshold: " << request.threshold() << std::endl;

        gazebo::transport::PublisherPtr imagePub =
                node->Advertise<collision_map_creator_msgs::msgs::CollisionMapRequest>(
                                                            "~/collision_map/command");
        imagePub->WaitForConnection();
        imagePub->Publish(request);

        gazebo::transport::fini();
        return 0;
    }
    return -1;
}

Code Explained

Including necessary standard c++ headers

#include <iostream>
#include <math.h>
#include <boost/shared_ptr.hpp>
#include <sdf/sdf.hh>
#include <boost/gil/gil_all.hpp>
#include <boost/gil/extension/io/png_dynamic_io.hpp>

These are the necessary gazebo headers for our executable.

#include "gazebo/gazebo.hh"
#include "gazebo/common/common.hh"
#include "gazebo/math/Vector3.hh"
#include "gazebo/transport/transport.hh"
#include "gazebo/physics/physics.hh"
#include "gazebo/msgs/msgs.hh"
#include "collision_map_request.pb.h"

This is the header associated with our custom message types.

#include "collision_map_request.pb.h"

This function parses a string of coordinates as defined by "(x1,y1)(x2,y2)(x3,y3)(x4,y4)" into a deque of Vector2d messages.

bool createVectorArray(const char * vectorString,
                       deque<gazebo::msgs::Vector2d*> corners)

Initialize the deque iterator.

    deque<gazebo::msgs::Vector2d*>::iterator it;

Iterate through the corners deque

...
    for (it = corners.begin(); it != corners.end(); ++it)
    {
...
    }

For this corner Vector2d, we set the X and Y by converting the found string for each x and y into a float.

        (*it)->set_x(atof(x.c_str()));
        (*it)->set_y(atof(y.c_str()));

The main function, which is called when the executable is run.

int main(int argc, char * argv[])
{
...
}

This executable requires a number of arguments, only proceed if we at least four.

    if (argc > 4)
    {
...
    }

Create a CollisionMapRequest message. We need to fill this message before sending it. Also, we initialize a deque of Vector2d messages, so we can pass them to the createVectorArray function.

        collision_map_creator_msgs::msgs::CollisionMapRequest request;
        deque<gazebo::msgs::Vector2d*> corners;

If a message field is simple, (double, int32, string) it can be set directly by its associated set_field() method. If the field is a message type itself, it must be accessed through its mutable_field() method. Because the Vector2d is itself a separate message, we must first get the pointer from the mutable function call, like we have here.

        corners.push_back(request.mutable_upperleft());
        corners.push_back(request.mutable_upperright());
        corners.push_back(request.mutable_lowerright());
        corners.push_back(request.mutable_lowerleft());

Pass the deque of Vector2d pointers and the first argv string to the createVectorArray. If it fails, then the input was probably formatted incorrectly. Exit the program in this case.

        if (!createVectorArray(argv[1],corners))
        {
            return -1;
        }

For the simple fields, we can set their values directly by calling their set_field methods.

        request.set_height(atof(argv[2]));
        request.set_resolution(atof(argv[3]));
        request.set_filename(argv[4]);

For our optional threshold field, we set that if it was specified in the command arguments.

        if (argc == 6)
        {
            request.set_threshold(atoi(argv[6]));
        }

This is a super important part of the main method. This initializes the gazebo transport system. For plugins, Gazebo already takes care of this, but for our own executable we have to do it ourself. Also notice we're not using the gazebo namespace so we must be explicit.

        gazebo::transport::init();
        gazebo::transport::run();
        gazebo::transport::NodePtr node(new gazebo::transport::Node());
        node->Init("default");

This initializes the Request Publisher on the topic ~/collision_map/command.

        gazebo::transport::PublisherPtr imagePub =
                node->Advertise<collision_map_creator_msgs::msgs::CollisionMapRequest>(
                                                            "~/collision_map/command");

To publish our message, we must first wait for the publisher to be connected to the master. Then we can directly publish our message.

        imagePub->WaitForConnection();
        imagePub->Publish(request);

Before exiting, the program must call transport::fini() to tear it all down.

        gazebo::transport::fini();

CMakeLists for Plugin and Executable

Below you can find the CMakeLists.txt file required to compile the plugin and executable:

# 2.8.8 required to use PROTOBUF_IMPORT_DIRS
cmake_minimum_required(VERSION 2.8.8 FATAL_ERROR)
FIND_PACKAGE( Boost 1.40 COMPONENTS system REQUIRED )
set (CMAKE_CXX_FLAGS "-g -Wall -std=c++11")

include (FindPkgConfig)
if (PKG_CONFIG_FOUND)
  pkg_check_modules(GAZEBO gazebo)
  pkg_check_modules(SDF sdformat)
endif()
include_directories(
  ${GAZEBO_INCLUDE_DIRS}
  ${SDF_INCLUDE_DIRS}
  ${CMAKE_CURRENT_BINARY_DIR}/msgs
  )
link_directories(${GAZEBO_LIBRARY_DIRS} ${CMAKE_CURRENT_BINARY_DIR}/msgs)
add_subdirectory(msgs)

add_executable (request_publisher request_publisher.cc)
target_link_libraries(request_publisher collision_map_creator_msgs ${GAZEBO_LIBRARIES} ${Boost_LIBRARIES} ${SDF_LIBRARIES})
add_dependencies(request_publisher collision_map_creator_msgs)

add_library(collision_map_creator SHARED collision_map_creator.cc )
target_link_libraries(collision_map_creator collision_map_creator_msgs ${Boost_LIBRARIES} ${GAZEBO_LIBRARIES} ${SDF_LIBRARIES})
add_dependencies(collision_map_creator collision_map_creator_msgs)

Code Explained

Boost is required for in our callback function in the plug-in. Not to mention, it's also used for the image writer.

FIND_PACKAGE( Boost 1.40 COMPONENTS system REQUIRED )

The msgs directory needs to be added to the include directories because we use them in both the executable and the plugin.

include_directories(
  ${GAZEBO_INCLUDE_DIRS}
  ${CMAKE_CURRENT_BINARY_DIR}/msgs
  )

Besides the standard GAZEBO_LIBRARY_DIRS, we also need to link against the msgs directory. The add_subdirectory directive tells CMake to look in it for a CMakeLists.txt file.

link_directories(${GAZEBO_LIBRARY_DIRS} ${SDF_LIBRARY_DIRS} ${CMAKE_CURRENT_BINARY_DIR}/msgs)
add_subdirectory(msgs)

Add the executable request_publisher to the makefile. We must link it against the collision_map_creator_msgs, the GAZEBO_LIBRARIES and Boost_LIBRARIES. The add_dependencies directive tells CMake to build collision_map_creator_msgs first.

add_executable (request_publisher request_publisher.cc)
target_link_libraries(request_publisher collision_map_creator_msgs ${GAZEBO_LIBRARIES} ${Boost_LIBRARIES} ${SDF_LIBRARIES})
add_dependencies(request_publisher collision_map_creator_msgs)

This builds our plugin, and is very similar to your standard WorldPlugin CMakeLists.txt, except we must link it against the collision_map_creator_msgs and add that as a dependency as well.

add_library(collision_map_creator SHARED collision_map_creator.cc )
target_link_libraries(collision_map_creator collision_map_creator_msgs ${Boost_LIBRARIES} ${GAZEBO_LIBRARIES} ${SDF_LIBRARIES})
add_dependencies(collision_map_creator collision_map_creator_msgs)

Build and Deploy

First, you will need to install a dependency package, protobuf-compiler.

sudo apt-get install protobuf-compiler

To build this project, create a build directory, run CMake and then make.

cd ~/collision_map_creator_plugin
mkdir build
cd build
cmake ../
make

This plugin needs to be added to the gazebo plugin path. You can either change your environment variable to refer to this build directory,

export GAZEBO_PLUGIN_PATH=$GAZEBO_PLUGIN_PATH:collision_map_creator_plugin/build

or you can copy the plugin to your plugin directory.

sudo cp libcollision_map_creator.so /usr/lib/gazebo-<YOUR-GAZEBO_VERSION>/plugins/

Running

Assuming everything went fine, and that's probably a rough assumption (seriously this one was long), you need to run Gazebo with a custom wold file:

<?xml version ='1.0'?>
<sdf version ='1.4'>
  <world name='default'>
    <include>
      <uri>model://ground_plane</uri>
    </include>

    <include>
      <uri>model://sun</uri>
    </include>

    <include>
      <uri>model://willowgarage</uri>
    </include>

    <plugin filename="libcollision_map_creator.so" name="collision_map_creator"/>
  </world>
</sdf>

Run Gazebo with this world:

gazebo ~/collision_map_creator_plugin/map_creator.world

In a separate terminal, run the executable and tell it to build a 20m x 20m map with a 1cm resolution.

~/collision_map_creator_plugin/build/request_publisher "(-10,10)(10,10)(10,-10)(-10,-10)" 10 0.01 ~/map.png

Your executable terminal should show it connecting to Gazebo and display the request message. You should see your gazebo terminal display some messages and run a percent complete stat until it finishes. Your map.png should look like this below.