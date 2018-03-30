# Overview
이 튜토리얼에서는 

What You Need

Hardware
* 5 Lilypad Vibe Boards
* 1 Teensy USB Board
* 1 Mini-B USB cable (available from Amazon, Radioshack, etc.)
* Wires (we used 30 gauge teflon)
* Soldering iron
* 1 glove, preferably made of a thin spandex material
* Needle and thread (or a sewing machine)

Software

Design the Glove

Assembling the Electronics

Programming the Board

Testing the Board

# Communicating with Gazebo
시뮬레이션에서 접촉 센서 데이터를 읽고 이를 모터 클릭으로 변환하는 haptix-comm 클라이언트를 작성한다. 

이 프로젝트에 대한 장갑 [소스 코드](http://bitbucket.org/osrf/gazebo_tutorials/raw/default/haptix_tactors/files/tactors.cc)와 [CMakeLists.txt](http://bitbucket.org/osrf/gazebo_tutorials/raw/default/haptix_tactors/files/CMakeLists.txt)를 다운로드 한다. 이 파일을 새 폴더(예: `tactors`) 복사한다.

이 c++ 코드는 `/dev/ttyACM0`을 열고 `hx_getdeviceinfo`를 호출하여 haptix-comm 클라이언트를 초기화 한다. Lilypads에서 모터 buzzes를 활성화하는 문자와 해당 손가락에 대한 센서 접촉 색인 간의 매핑을 설정한다. 10Hz로 실행되는 업데이트 루프에서, haptix-comm에서 센서 데이터를 읽고 접촉 센서 중 하나가 일정한 최소값을 초과하면 해당 문자를 `/dev/ttyACM0`에 씁니다.

이 예제와 다른 전자 장치 설정이 있는 경우 코드의 일부분을 사용자가 지정해야 할수도 있다.
```c
const unsigned int sleeptime_us = 10000;
const float minContactForce = 0;
```
`sleeptime_us`은 시뮬레이터의 업데이트 속도를 제어한다. 기본값은 10000 마이크로초 또는 10 밀리초이다. `minContactForce`는 접속센서가 해당 모터 클릭을 만들기 위한 최소 힘이다. 장값을 접촉에 덜 민감하게 만들려면 이 값을 키우면 된다. 
```c
int fd = open("/dev/ttyACM0", O_WRONLY);
if (fd < 0)
{
  perror("Failed to open /dev/ttyACM0");
  return -1;
}
```
`/dev/ttyACM0`에 이미 ACM 장치가 연결되어있는 경우 장갑을 다른 장치 파일 (예:`/dev/ttyACM1`)에 연결할 수 있다. 장갑이 다른 장치 파일에서 계속 열리는 경우 해당 장치를 가져 오기 위해 열기 명령을 변경한다.
```c
for (unsigned int i = 0; i < deviceInfo.ncontactsensor; i++)
{
  // Uninitialized
  sensorMotorIndexMapping[i] = '0';
}
for (unsigned int i = 3; i <= 6; i++)
{
  // Index
  sensorMotorIndexMapping[i] = '1';
}
for (unsigned int i = 11; i <= 14; i++)
{
  // Middle
  sensorMotorIndexMapping[i] = '2';
}
for (unsigned int i = 17; i <= 20; i++)
{
  // Ring
  sensorMotorIndexMapping[i] = '3';
}
for (unsigned int i = 7; i <= 9; i++)
{
  // Little
  sensorMotorIndexMapping[i] = '4';
}
for (unsigned int i = 21; i <= 23; i++)
{
  // Thumb
  sensorMotorIndexMapping[i] = '5';
}
```
코드의이 부분은 MPL 팔의 각 손가락에있는 접촉 센서의 색인을 `/dev/ttyACM0`에 기록 할 때 모터 buzz를 만들 문자로 매핑합니다. Arduino 스케치의 문자를 변경 한 경우 맵 항목의 값을 변경한다.
```c
if (j <= '5' && j >= '1')
```
모터에 매핑되는 문자의 범위가 다른 경우 이 범위를 변경해야 할 수도 있다.

필요한 수정을 한 후 코드가 있는 폴더에서 다음 명령을 실행한다:
```
mkdir build;
cd build;
cmake ..;
make
```
별도의 창에서 Gazebo HAPTIX 시뮬레이터를 실행한다. 
```
gazebo worlds/arat.worlds
```
그리고 C++ 코드가있는 폴더에서 `tactors`를 실행한다. 장갑을 끼고 시뮬레이터에서 물건을 집는다. 
![](https://bitbucket.org/osrf/gazebo_tutorials/raw/default/haptix_tactors/files/grasp_sim.png) 

