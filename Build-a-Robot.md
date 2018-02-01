# Model structure and requirement

## 1. Overview

가제보는 모델들을 프로그램이나 GUI를 통해 시뮬레이션에 로드 할 수 있다. 모델은 다운로드 하거나 사용자가 만들어서 사용자 컴퓨터에 저장 시킬 수 있다. 이번 튜토리얼은 가제보 모델의 폴더 구조와 모델 폴더 내에 필요한 파일에 대해 설명한다.

가제보의 모델들은 동역학, 기구학, 시각적 요소들의 물리적인 정보를 정의한다. 게다가 모델은 하나 혹은 그 이상의 플러그인들을 포함한다. 이런 플러그인들은 모델의 행동에 영향을 준다. 모델은 단순한 형태에서 복잡한 로봇까지 어떤 것들이나 표현 할 수 있다. 심지어 지면까지 모델이다.

가제보는 시뮬레이션 내에 사용할 수 있는 모델을 저장하거나 유지하기 위해 데이터베이스에 의존한다. 모델 데이터베이스는 공동자원이다. 따라서 사용자가 만든 모델을 업로드하거나 유지해주기를 바란다.

## 2. The Model Database Repository

모델의 데이터베이스는 https://bitbucket.org/osrf/gazebo_models 에서 찾을 수 있다.

    $ hg clone https://bitbucket.org/osrf/gazebo_models

## 3. Model Database Structure

모델의 데이터베이스는 특정 폴더와 파일 구조에 따라야 한다. 모델 데이터베이스의 root는 각 모델에 대한 하나의 폴더와 모델 데이터베이스의 관련된 정보를 가진 database.config파일을 포함한다. 각 모델의 폴더는 모델에 관련된 meta data를 포함하는 model.config 파일을 가지고 있다. 모델의 폴더는 모델의 대한 SDF와 물질, 메시, 플러그인들을 포함한다.

구조는 아래와 같다.(이번 예제에서 데이터베이스는 model_1이라 불리는 단 하나의 모델만 가진다)

    Database
        database.config : Meta data about the database. This is now populated automatically from CMakeLists.txt
        model_1 : A directory for model_1
            model.config : Meta-data about model_1
            model.sdf : SDF description of the model
            model.sdf.erb : Ruby embedded SDF model description
            meshes : A directory for all COLLADA and STL files
            materials : A directory which should only contain the textures and scripts subdirectories
                textures : A directory for image files (jpg, png, etc).
                scripts : A directory for OGRE material scripts
            plugins: A directory for plugin source and header files

## 4. Plugins Directory

이 폴더는 선택적인 폴더이며 모델에 대한 모든 플러그인들을 포함한다.

## 5. Meshes Directory

이 폴더는 선택적인 폴더이며 모델에 대한 COLLADA, STL 파일들을 포함한다.

## 6. Material Directory

이 폴더는 선택적인 폴더이며 모델에 대한 texture, image, OGRE script들을 포함한다. Texture image들은 반드시 textures의 하위 폴더에 있어야하며, OGRE scripts 파일들은 scripts 폴더에 위치해야 한다.

## 7. Database Config

모델 데이터베이스 root에 있는 database.config 파일이다. 이 파일은 모델에 대한 라이센스 정보, 데이터베이스의 이름, 유요한 모델의 리스트 정보를 포함한다.

Note: database.config 파일은 오직 online repositories를 위해 필요하다. 사용자의 local 컴퓨터에 전체 모델의 폴더는 database.config 파일을 필요로 하지 않는다.

database.config의 포맷은 아래와 같다.

```xml
    <?xml version='1.0'?>
    <database>
      <name>name_of_this_database</name>
      <license>Creative Commons Attribution 3.0 Unported</license>
      <models
        <uri>file://model_directory</uri>
      </models>
    </database>
```

| Tag  | Description  |
| ----- | ----- |
| \<name> | 데이터베이스의 이름, 이것은 GUI와 다른 툴에 의해 사용된다. |
| \<license> | 데이터베이스 내에 있는 모델의 라이센스, <br/> 우리는 Creative Commons Atrribution 3.0 Unported 라이센스를 강력히 추천 |
| \<model> | 데이터베이스 내의 모든 모델들의 URI들의 리스트 |
| \<uri> | 모델에 대한 URI, file://model_directory_name |


## 8. Model Config

각 모델은 반드시 모델의 대한 메타 정보를 포함하는 root 폴더내에 model.config 파일을 포함해야 한다. model.config의 포맷은 아래와 같다.

```xml
    <?xml version="1.0"?>

    <model>
      <name>My Model Name</name>
      <version>1.0</version>
      <sdf version='1.5'>model.sdf</sdf>

      <author>
        <name>My name</name>
        <email>name@email.address</email>
      </author>

      <description>
        A description of the model
      </description>
    </model>
```

| Tag | Description |
| --- | ----------- |
| \<name> | 모델의 이름 |
| \<version> | 모델의 버전을 필요로 한다. <br/> Note:이것은 모델이 사용하는 sdf의 버전이 아니라 model.sdf파일 내에 유지되는 정보이다. |
| \<sdf> | 이 모델을 나타내는 SDF, URDF파일의 이름을 필요로 한다. version atrribute는 파일이 사용하는 SDF 버전이 무엇인지를 나타내며 URDF의 버전은 필요로 하지 않는다. 다양한 sdf 버전을 사용하기 위해 다양한 sdf 요소 또한 사용되어 질 수 있다. |
| \<author> | 모델의 작가 이름을 필요로 하는 \<name>과 작가의 이메일을 필요로 하는 \<email>을 필요로 한다. |
| \<description> | 모델이 무엇인지(robot, table, cup...), 플러그인이 무엇을 하는지(모델의 기능)를 포함해야 한다. |
| \<depend> |  옵션이며 이 모델의 모든 의존성들이다. 이것은 보통 다른 모델들이다. |
| \<model> | 옵션이며 \<uri>는 종속모델의 URI를 필요로 하며 \<version>은 모델의 버전을 필요로 한다. |


## 9. Model SDF

각 모델은 모델의 Simulator Description Format을 포함하는 model.sdf파일을 필요로 한다.
SDF 관련 정보는 http://sdformat.org 에서 찾을 수 있다.


## 10. Model SDF.ERB

Standard SDF 파일은 ruby code를 포함 할 수 있다. 이 옵션은 Embedded ruby code templese를 사용하여 프로그램적으로 sdf 파일을 생성하는데 사용될 수 있다. ruby conversion은 수동으로 행해져야 한다.(erb model.sdf.erb > model.sdf) 그리고 최종적으로 model.sdf 파일은 model.sdf.efr와 함께 업로드 되어야 된다.

sdf.efr 파일의 예들은 gazebo_models repository에서 이용할 수 있고, 쉬운 ERB file은 flocking.world.erb이며 이는 단순한 루프를 사용한다.


# How to contribute a model

## 1. Overview

이번 튜토리얼은 모델을 어떻게 Gazebo Model Database에 추가하는지에 대해 설명할 것이다. 이번 튜토리얼은 당신이 가제보 모델을 생성했고 공동체와 그것을 공유하고자 한다고 가정한다. 이번 튜토리얼은 또한 당신이 Bitbucket 계정을 가지고 있고 Mercurial 고객이라고 가정한다.

Note : 당신은 당신의 모델을 가제보에서 사용하기 위해 데이터 베이스에 추가할 필요가 없다. 데이터 베이스는 전체 공동체를 위해 유용한 모델을 찾기 위한 일반적인 장소이다.

Note : 당신은 모델에 포함된 모든 파일들을 배포할 권리를 가지고 있고 그것들은 저작권을 가진 자료들이 아니다.

## 2. Fork and clone the orsf/gazebo_model repository

https://bitbucket.org/osrf/gazebo_models로 가서 화면의 왼쪽 사이드 메뉴에서 Fork를 선택 해라. 초기 옵션들은 일반적으로 fine 이다. 저장소를 분기한 이후, 그것을 복사해라. 저장소를 위해 당신이 초기 이름을 선택한다고 가정한다면 당신은 다음과 유사하게 터미널에 커맨드를 사용하여 복사를 할 것이다.

    $ hg clone https://bitbucket.org/yourname/gazebo_models

여기서 yourname은 당신의 Bitbucket username 이다.

##  3. Creating a model

gazebo_models 폴더 아래 당신의 모델의 폴더를 만들어라. 이번 튜토리얼에서 우리는 이 폴더를 mymodel이라고 부르기로 가정한다. 그러나 당신은 이 모델에 대해 유용한 정보를 줄 수 있는 이를을 폴더에 부여 해야 한다. 이 폴더는 반드시 model.config 파일과 적어도 하나의 .sdf 파일을 포함해야 한다. 이 폴더는 다른 파일(meshes, textures, templates...)들 또한 포함 할 수 있다. 또한 당신은 모델의 폴더를 CMakeLists.txt 파일에도 추가해야 한다.

##  4. Contents of model.config

model.config 파일은 적절한 SDF 파일을 선택하기 위해 필요한 정보를 제공한다. 이 정보는 모델의 저자 그리고 모델의 텍스트 설명이다. 샘플의 model.confg는 아래와 같다.

```xml
    <?xml version="1.0"?>
    <model>
      <name>Wedge juggler</name>
      <version>1.0</version>
      <sdf version="1.5">model.sdf</sdf>

      <author>
        <name>Evan Drumwright</name>
        <email>drum@gwu.edu</email>
      </author>

      <description>
        A ball-in-wedge juggler.
      </description>
    </model>
```
이 model.config 파일은 시뮬레이터의 모델의 정의(visual, inertial, kinematics, geometric properites...)를 타나낸다. 모델의 정의들은 model.sdf에 있고 SDF standard 1.5를 따른다. 당신 모델의 다양한 버전들을 정의하는 것이 가능하다. 이것은 만약 당신이 당신의 모델이 다른 버전의 가제보에 사용될때 유용하다. 예를 들어 우리는 이제 세가지의 다른 SDF버전을 제공하도록 위의 파일의 내용을 바꿀 것이다.

```xml
    <?xml version="1.0"?>
    <model>
      <name>Wedge juggler</name>
      <version>1.0</version>
      <sdf version="1.5">model.sdf</sdf>
      <sdf version="1.4">model-1.4.sdf</sdf>

      <author>
        <name>Evan Drumwright</name>
        <email>drum@gwu.edu</email>
      </author>

      <description>
        A ball-in-wedge juggler.
      </description>
    </model>
```
## 5. Adding the directory(and files) to the repository

당신은 당신의 모든 파일들을 gazebo_models의 root 폴더에 다음과 같이 타이핑 하므로써 저장소에 추가 할 수 있다.

    $ hg add mymodel

혹은 만약 당신이 저장하기 원하지 않는 일부 파일들이 있다면 개별적으로 파일들을 추가 할 수 있다.

    $ hg add mymodel/model.config
    $ hg add mymodel/model.sdf

##  6. Committing and pushing

Bitbucket의 당신의 분기에 변화된 것들을 Commit 하고 Push 해라. 설명 메시지를 Commit해라. 예를 든다면 다음과 같다.
    $ hg commit -m "Adding mymodel to the database"
    $ hg push

##  7. Final step: creating a pull request

당신의 Bitbucket username 이 yourname이고 당신의 분기에 대해 초기화들을 사용한다고 가정한다면 당신은 분기 저장소를 여기에서 찾을 수 있을 것이다. https://bitbucket.org/yourname/gazebo_models

1. 이 사이트 웹페이지의 왼쪽 사이드 메뉴에서 Creat pull request를 선택한다.
2. 오른쪽 화살표로 orsf/gazebo_models 가 선택되어 있는지 확인한다.
3. 당신 모델의 의미 있는 이름을 부여한다.
4. description에 당신모델의 관련된 정보와 이 모델로 부터 왜 공동체가 이익을 얻을 수 있는지에 대해 서술 한다. <br/> 모델의 그림을 추가하는 것 또한 추천한다. 여기에서 당신은 좋은 예를 볼 수 있다. https://bitbucket.org/osrf/gazebo_models/pull-requests/241/added-model-demo-joint-types/diff
5. 당신의 다른 옵션들에 만족 할 때 Creat pull request를 클릭한다.
6. OSRF는 당신의 pull request를 리뷰할 것이고 모델의 데이터베이스에 당신의 수정사항들을 합칠 것이다.


# Make a model

## 1. Overview

이번 튜토리얼은 SDF 모델의 객체에 대한 세부사항들을 서술한다.

SDF 모델들은 단순한 형태에서 복잡한 로봇까지 나타낼 수 있다. 이것은 \<model> SDF tag와 연관 되어 있고 이것은 링크, 조인트 충돌 객체, 시각적인 요소, 플러그인들의 모음이다. 모델 파일을 생성하는 것은 원한는 모델의 복잡성에 의존하기 때문에 어려울 수 있다. 이번 페이지는 당신의 모델을 어떻게 만들 수 있는지에 관해 몇가지 팁을 제공할 것이다.

## 2. Components of a SDF Models

### Links

link는 모델의 하나의 body의 물리적인 정보를 담고 있다. 이것은 wheel될 수 있거나 joint 연결에서 하나의 link일 수 있다. 각 link는 많은 충돌과 시각적 요소를 포함한다. 성능과 안전성을 향상시키기 위해 당신의 모델에서 Link의 수를 감소시키도록 노력해야 한다. 예를 들어 탁자 모델은 5개의 link(다리:4개, 상판:1개)가 조인트를 통해 연결 되어 있다. 그러나 이것은 몹시 복잡하다. 특히 각 조인트들은 결코 움직이지 않기 때문에 대신 탁자는 1개 link와 5개 충돌 요소로 만들어야 한다.

### Collision

collision 요소는 충돌 체크를 하기 위해 사용되는 기하학 구조를 포함한다. 이것은 단순한 형태(선호 된다.)가 될 수 도 있고 삼각형 메시가(더 많은 자원이 소모된다.) 될 수 있다. 하나의 Link는 많은 충돌 요소를 포함한다.

### Visual

visual 요소는 link의 파트들을 시각적으로 타내티기 위해 사용된다. 하나의 link는 0객 혹은 그 이상의 visual 요소를 가진다.

### Inertial

inertial 요소는 Link의 질량과 회전 관성 행렬과 같은 동역학 정보를 묘사한다.

### Sensor

센서는 플러그인들에서 사용되는 world로 부터 데이터를 획득한다. 하나의 link는 0개 혹은 그 이상의 sensor를 가진다.

### Light

light 요소는 link에 붙어 있는 light 소스를 묘사한다. 하나의 link는 0개 혹은 그 이상의 light을 가진다.

### Joints

하나의 joint는 두개의 link를 연결한다. 부모 자식관계가 축의 회전과 조인트의 리밋등과 같은 다른 파라미터들에 따라 형성된다.

### Plugins

하나의 plugin은 하나의 모델을 제어하기 위해 제3자에 의해 생성된 공유되는 라이브러리이다.

## 3. Building a Model

### Step 1: Collect your meshes

이번 스텝에서 당신의 모델을 구축하는 필요한 모든 필요로 하는 3D mesh 파일을 모은 것을 설명한다. 가제보는 박스, 구, 실린더와 같은 간단한 형태의 셋트를 제공한다. 만약 당신의 모델이 훨씬 복잡하 형태를 필요로 한다고 한다면 계속 해서 읽어라.

Meshes들은 다양한 곳에서 얻을 수 있다. Google's 3D warehouse는 좋은 3D 모델의 저장소 이다. 이 대신으로 당신은 이미 필요한 파일들을 가지고 있다. 마지막으로 당신은 Blender 혹은 Sketchup과 같은 3D 모델 만드는 것을 활용하여 당신 자신만의 mesh들을 만들 수 있다.
가제보는 STL, Collada, OBJ로 포맷이 된 mesh파일들을 필요로 한다.

* Tip : mesh를 원점의 센터에 위치 시키도록 이동 시키기 위해서 당신의 3D 모델링 소프트웨어를 사용해라. 이것은 가제보에서 모델을 위치시키는 것보다 훨씬 더 쉽게 될 것 이다.

* Tip : Collada, OBJ 파일 포맷은 당신이 material을 mesh에 붙이는 것을 허용한다. 이런 메카니즘을 활용하는 것은 당신의 mesh의 시각적인 모습을 향상 시킨다.

* Tip : mesh를 단순화 시켜라. 이것은 당신이 충돌 요소로서 mesh를 사용할 예정이라면 맞는 말이다. 충돌 요소로 저 수준의 다각형 mesh를 사용하는 것이 시각적 요소로 고 수전의 다각형 mesh를 사용하는 것이 일반적인 관행이다. 훨씬 더 나은 습관은 충돌 요소로 이미 제공하는 형태(박스, 구, 실린더) 중 하나를 사용하는 것이다.

### Step 2: Make your model SDF file

아주 단순한 모델 파일을 만드는 것으로 시작하거나 기존 모델 파일을 복사해라. 여기서 핵심은 당신이 알고 있는 작업이나 매우 쉽게 디버깅 할 수 있는 것으로 시작하는 것이다.
여기 매우 간단하고 최소한의 박스 모델이 있다. 이 박스 모델은 단위 사이즈의 충돌 기구학적 형태를 가지고 있으며 단위 관성 행렬을 가진다.

box.sdf 모델 파일을 생성해라.

    $ gedit box.sdf

box.sdf 파일에 다음의 내용을 복사해라.

```xml
    <?xml version='1.0'?>
    <sdf version="1.4">
    <model name="my_model">
      <pose>0 0 0.5 0 0 0</pose>
      <static>true</static>
        <link name="link">
          <inertial>
            <mass>1.0</mass>
            <inertia> <!-- inertias are tricky to compute -->
              <!-- http://gazebosim.org/tutorials?tut=inertia&cat=build_robot -->
              <ixx>0.083</ixx>       <!-- for a box: ixx = 0.083 * mass * (y*y + z*z) -->
              <ixy>0.0</ixy>         <!-- for a box: ixy = 0 -->
              <ixz>0.0</ixz>         <!-- for a box: ixz = 0 -->
              <iyy>0.083</iyy>       <!-- for a box: iyy = 0.083 * mass * (x*x + z*z) -->
              <iyz>0.0</iyz>         <!-- for a box: iyz = 0 -->
              <izz>0.083</izz>       <!-- for a box: izz = 0.083 * mass * (x*x + y*y) -->
            </inertia>
          </inertial>
          <collision name="collision">
            <geometry>
              <box>
                <size>1 1 1</size>
              </box>
            </geometry>
          </collision>
          <visual name="visual">
            <geometry>
              <box>
                <size>1 1 1</size>
              </box>
            </geometry>
          </visual>
        </link>
      </model>
    </sdf>
```

박스 기구의 원점은 박스 기구학의 중심에 위치해 있다. 박스의 바닥이 지면의 높이와 같도록 하기위해서 `<pose>0 0 0.5 0 0 0</pose>`이 추가 되어야 한다.

* Tip : 위의 예제는 simple box model을 static으로 설정하였다. 이것은 모델을 움직이지 못하도록 한다. 이 특징은 모델을 생성하는 중에 유용하다. 일단 당신의 모델 생성이 완료되고 난후 당신의 모델이 움직일 수 있도록 하기 원한다면 <static> 태그를 false를 바꾸어라.

### Step 3: Add to the model SDF file
.sdf 파일로 일을 하면서 천천히 훨씬 복한 모델로 추가를 시작해라. 각 새로운 추가와 함께 당신의 모델이 정확하도록 graphical client를 사용해서 모델을 로드해라.
여기에 특징들을 추가하기 위해 좋은 순서를 제시한다.

1. link 추가
2. collision 요소 설정
3. visual 요소 설정
4. inertial properties 설정
5. 1로 돌아가라 모든 link들이 추가 될 때까지
6. 필요하다면 모든 joint를 추가해라.
7. 필요하다면 모든 plugin을 추가해라.

# Make a Mobile Robot

## 1. Overview

이 튜토리얼은 Gazebo의 기본적인 모델 관리에 관해 설명하고 움직임을 위해 differential drive mechanism을 사용하는 tow wheeled mobile robot을 생성하는 과정을 통해 사용자가 얻는 모델의 데이터베이스내에 모델의 기본적인 모델 표현에 익숙 해지도록 연습한다.

## 2. Setup your model directory

당신은 당신의 모델을 생성할 것 이다. 당신의 모델은 가제보 모델 데이터베이스 폴더 구조에 따른 포맷의 규칙을 따라야 한다.

1. 모델 폴더를 생성해라.

    $ mkdir -p ~/.gazebo/models/my_robot

2. 모델 config 파일을 생성해라.

    $ gedit ~/.gazebo/models/my_robot/model.config

3. 다음의 내용을 복사해라.

```xml
    <?xml version="1.0"?>
     <model>
      <name>My Robot</name>
      <version>1.0</version>
      <sdf version='1.4'>model.sdf</sdf>

      <author>
       <name>My Name</name>
       <email>me@my.email</email>
      </author>

      <description>
        My awesome robot.
      </description>
    </model>
```
4. model.sdf 파일을 생성해라.

    $ gedit ~/.gazebo/models/my_robot/model.sdf

5. 다음의 내용을 복사해라.

```xml
    <?xml version='1.0'?>
    <sdf version='1.4'>
      <model name="my_robot">
      </model>
    </sdf>
```

## 3. Build the Model's Structure

이번 step은 두개의 바퀴를 가진 사각형 베이스를 생성 할 것 이다.
간단히 시작하고 step들에서 모델을 생성하는 것은 중요하다. 첫 step에서 모델의 간단한 형태의 레이아웃이다. 이것을 하기위해 우리의 모델은 static이 될 것이고 이것의 의미는 물리엔진에 영향을 받지 않는 다는 것이다. 모델이 한 장소에서 머물러 있을 수 있게 되고 이것은 우리가 모든 요소들을 적절히 정렬할 수 있도록 해준다.

1. <static>true<statc>을 model.sdf 파일에 추가하므로 모델이 static하게 한다.

```xml
    <?xml version='1.0'?>
    <sdf version='1.4'>
      <model name="my_robot">

        <static>true</static>

      </model>
    </sdf>
```

2. model.sdf 파일을 수정하여 사각형 베이스를 추가한다.

```xml
    <?xml version='1.0'?>
      <sdf version='1.4'>
        <model name="my_robot">
        <static>true</static>

          <link name='chassis'>
            <pose>0 0 .1 0 0 0</pose>

            <collision name='collision'>
              <geometry>
                <box>
                  <size>.4 .2 .1</size>
                </box>
              </geometry>
            </collision>

            <visual name='visual'>
              <geometry>
                <box>
                  <size>.4 .2 .1</size>
                </box>
              </geometry>
            </visual>
          </link>

      </model>
    </sdf>
```

여기에서 우리는 0.4 x 0.2 x 0.1(m) 크기의 박스를 만들었다. collision 요소는 충돌 감지 엔진에 의해 형태가 명시된다. visual 요소는 렌더링 엔진에 위해 형태가 명시 된다. 대개의 경우에 collision과 visual 요소는 같다. 다른 collision과 visual 요소를 사용하는 대부분의 일반적인 경우는 보갑한 mesh를 사용하는 visual 요소와 단순한 형태의 collision요소를 사용하는 경우이다. 이것은 성능 향상에 도움을 줄 것 이다.


3. gazebo를 동작하여 당신의 모델을 불러오자. 가제보 GUI 인터페이스의 Insert Model을 통해 당신의 모델을 불러올 수 있다.

    $ gazebo

당신은 흰색 박스가 지면에서 1미터 정도 떠있는 것을 볼 수 있다.

4. 이제 우리는 바퀴를 로봇에 추가 할 것이다. 바퀴는 마찰을 가지지 않는 구이다. 이런 종류의 바퀴가 조인트를 가지는 바퀴를 추가하는 것보다 낫다. 왜냐하면 이것은 물리엔진에서 더 적은 구속 조건을 가지기 때문이다.

```xml
    <?xml version='1.0'?>
    <sdf version='1.4'>
      <model name="my_robot">
        <static>true</static>
        <link name='chassis'>
          <pose>0 0 .1 0 0 0</pose>
          <collision name='collision'>
            <geometry>
              <box>
                <size>.4 .2 .1</size>
              </box>
            </geometry>
          </collision>

          <visual name='visual'>
            <geometry>
              <box>
                <size>.4 .2 .1</size>
              </box>
            </geometry>
          </visual>

          <collision name='caster_collision'>
            <pose>-0.15 0 -0.05 0 0 0</pose>
            <geometry>
                <sphere>
                <radius>.05</radius>
              </sphere>
            </geometry>

            <surface>
              <friction>
                <ode>
                  <mu>0</mu>
                  <mu2>0</mu2>
                  <slip1>1.0</slip1>
                  <slip2>1.0</slip2>
                </ode>
              </friction>
            </surface>
          </collision>

          <visual name='caster_visual'>
            <pose>-0.15 0 -0.05 0 0 0</pose>
            <geometry>
              <sphere>
                <radius>.05</radius>
              </sphere>
            </geometry>
          </visual>

        </link>
      </model>
    </sdf>
```

당신의 모델이 로봇의 끝에 바퀴가 나타나는지 시험해봐라. 당신은 가제보를 다시 시작 할 필요가 없다. 당신의 수정된 모델을 가제보에 삽입할 때 매번 디스크로 부터 재로드 하기 때문이다.

5.이제 왼쪽 바퀴를 추가 해보자 다음과 같이 model.sdf파일을 수정해라.

```xml
    <?xml version='1.0'?>
    <sdf version='1.4'>
      <model name="my_robot">
        <static>true</static>
        <link name='chassis'>
          <pose>0 0 .1 0 0 0</pose>
          <collision name='collision'>
            <geometry>
              <box>
                <size>.4 .2 .1</size>
              </box>
            </geometry>
          </collision>

          <visual name='visual'>
            <geometry>
              <box>
                <size>.4 .2 .1</size>
              </box>
            </geometry>
          </visual>

          <collision name='caster_collision'>
            <pose>-0.15 0 -0.05 0 0 0</pose>
            <geometry>
              <sphere>
              <radius>.05</radius>
            </sphere>
          </geometry>

          <surface>
            <friction>
              <ode>
                <mu>0</mu>
                <mu2>0</mu2>
                <slip1>1.0</slip1>
                <slip2>1.0</slip2>
              </ode>
            </friction>
          </surface>
        </collision>

        <visual name='caster_visual'>
          <pose>-0.15 0 -0.05 0 0 0</pose>
          <geometry>
            <sphere>
              <radius>.05</radius>
            </sphere>
          </geometry>
        </visual>
      </link>

      <link name="left_wheel">
        <pose>0.1 0.13 0.1 0 1.5707 1.5707</pose>
        <collision name="collision">
          <geometry>
            <cylinder>
              <radius>.1</radius>
              <length>.05</length>
            </cylinder>
          </geometry>
        </collision>
        <visual name="visual">
          <geometry>
            <cylinder>
              <radius>.1</radius>
              <length>.05</length>
            </cylinder>
          </geometry>
        </visual>
      </link>

      </model>
    </sdf>
```

다시 Gazebo를 실행 시키고 당신의 로봇 모델을 삽입시켜라. 정확한 위치에 바퀴가 나타나는지 확인해라.

6.우리는 왼쪽 바퀴를 복사 함으로써 오른쪽 바퀴를 만들 수 있다 그리고 바퀴 링크위 우치를 조정 할 수 있다.

```xml
    <?xml version='1.0'?>
    <sdf version='1.4'>
      <model name="my_robot">
        <static>true</static>
        <link name='chassis'>
          <pose>0 0 .1 0 0 0</pose>
          <collision name='collision'>
            <geometry>
              <box>
                <size>.4 .2 .1</size>
              </box>
            </geometry>
          </collision>

          <visual name='visual'>
            <geometry>
              <box>
                <size>.4 .2 .1</size>
              </box>
            </geometry>
          </visual>

          <collision name='caster_collision'>
            <pose>-0.15 0 -0.05 0 0 0</pose>
            <geometry>
              <sphere>
              <radius>.05</radius>
            </sphere>
          </geometry>

          <surface>
            <friction>
              <ode>
                <mu>0</mu>
                <mu2>0</mu2>
                <slip1>1.0</slip1>
                <slip2>1.0</slip2>
              </ode>
            </friction>
          </surface>
        </collision>

        <visual name='caster_visual'>
          <pose>-0.15 0 -0.05 0 0 0</pose>
          <geometry>
            <sphere>
              <radius>.05</radius>
            </sphere>
          </geometry>
        </visual>
      </link>
      <link name="left_wheel">
        <pose>0.1 0.13 0.1 0 1.5707 1.5707</pose>
        <collision name="collision">
          <geometry>
            <cylinder>
              <radius>.1</radius>
              <length>.05</length>
            </cylinder>
          </geometry>
        </collision>
        <visual name="visual">
          <geometry>
            <cylinder>
              <radius>.1</radius>
              <length>.05</length>
            </cylinder>
          </geometry>
        </visual>
      </link>

      <link name="right_wheel">
        <pose>0.1 -0.13 0.1 0 1.5707 1.5707</pose>
        <collision name="collision">
          <geometry>
            <cylinder>
              <radius>.1</radius>
              <length>.05</length>
            </cylinder>
          </geometry>
        </collision>
        <visual name="visual">
          <geometry>
            <cylinder>
              <radius>.1</radius>
              <length>.05</length>
            </cylinder>
          </geometry>
        </visual>
      </link>

      </model>
    </sdf>
```

현시점까지 로봇은 하나의 샤시에 하나의 구 바퀴와 두개의 휠바퀴를 가진 로봇이다.

7. <static>을 false로 셋팅하여 모델을 dynamic하게 만든다. 왼쪽, 오른쪽 휠 바퀴에 hinge 조인트를 추가한다.

```xml
    <?xml version='1.0'?>
    <sdf version='1.4'>
      <model name="my_robot">

        <static>false</static>

        <link name='chassis'>
          <pose>0 0 .1 0 0 0</pose>
          <collision name='collision'>
            <geometry>
              <box>
                <size>.4 .2 .1</size>
              </box>
            </geometry>
          </collision>

          <visual name='visual'>
            <geometry>
              <box>
                <size>.4 .2 .1</size>
              </box>
            </geometry>
          </visual>

          <collision name='caster_collision'>
            <pose>-0.15 0 -0.05 0 0 0</pose>
            <geometry>
              <sphere>
              <radius>.05</radius>
            </sphere>
          </geometry>

          <surface>
            <friction>
              <ode>
                <mu>0</mu>
                <mu2>0</mu2>
                <slip1>1.0</slip1>
                <slip2>1.0</slip2>
              </ode>
            </friction>
          </surface>
        </collision>

        <visual name='caster_visual'>
          <pose>-0.15 0 -0.05 0 0 0</pose>
          <geometry>
            <sphere>
              <radius>.05</radius>
            </sphere>
          </geometry>
        </visual>
      </link>
      <link name="left_wheel">
        <pose>0.1 0.13 0.1 0 1.5707 1.5707</pose>
        <collision name="collision">
          <geometry>
            <cylinder>
              <radius>.1</radius>
              <length>.05</length>
            </cylinder>
          </geometry>
        </collision>
        <visual name="visual">
          <geometry>
            <cylinder>
              <radius>.1</radius>
              <length>.05</length>
            </cylinder>
          </geometry>
        </visual>
      </link>

      <link name="right_wheel">
        <pose>0.1 -0.13 0.1 0 1.5707 1.5707</pose>
        <collision name="collision">
          <geometry>
            <cylinder>
              <radius>.1</radius>
              <length>.05</length>
            </cylinder>
          </geometry>
        </collision>
        <visual name="visual">
          <geometry>
            <cylinder>
              <radius>.1</radius>
              <length>.05</length>
            </cylinder>
          </geometry>
        </visual>
      </link>

      <joint type="revolute" name="left_wheel_hinge">
        <pose>0 0 -0.03 0 0 0</pose>
        <child>left_wheel</child>
        <parent>chassis</parent>
        <axis>
          <xyz>0 1 0</xyz>
        </axis>
      </joint>

      <joint type="revolute" name="right_wheel_hinge">
        <pose>0 0 0.03 0 0 0</pose>
        <child>right_wheel</child>
        <parent>chassis</parent>
        <axis>
          <xyz>0 1 0</xyz>
        </axis>
      </joint>

      </model>
    </sdf>
```
두개의 조인트는 y축 <xyz>0 1 0</xyz> 에 대하여 회전한다. 그리고 각 휠 바퀴는 샤시에 연결된다.

8. 가제보를 시작하고 당신의 모델을 삽입한다. 스크린 오른쪽의 점들을 클릭하고 왼쪽으로 그것을 드래그하여라.

9. 새로운 창이 나타나며 이 창은 각 조인트에 대한 다양한 컨트롤러들을 포함한다.(Note 당신이 제어하기 원하는 모델이 선택되어있는지 확인 한다.)

10. Force 탭 아래에 각조인트에 약 0.1Nm의 힘을 가해라. 로봇이 주변을 움직인다.

11. 축하합니다. 당신은 이제 기본적인 모바일 로봇을 가졌습니다.


# Import Meshes

이번 튜토리얼은 가제보에 3D mesh를 불러오는 방법을 설명한다.

## 1. Prepare the Mesh

가제보는 오른손 좌표 시스템을 사용한다. +Z는 위, +X는 스크린 안쪽, +Y는 왼쪽이다.

**Reduce Complexity**

많은 mesh들은 상당히 복잡할 수 있다. 수많은 삼각형들을 가진 mesh는 감소 되어야 하고, 효율적으로 각각의 mesh들로 분리 되어야 한다. 삼각형들을 줄이고 mesh를 분리하기 위해 관련된 정보들은 당신의 3D mesh 에디터의 문서를 보아라.

**Center the mesh**

첫 스텝에서 (0,0,0)에서 mesh의 센터이고, x축이 정면의 방향이다.

**Scale the mesh**

가제보는 metric system을 사용한다. 많은 mesh들은 English unit을 사용한다. mesh를 metric size로 스케일 할 수 있는 3D 에디터를 사용해라.

## 2. Export the Mesh

일단 mesh가 적절히 준비된다면, 그것을 Collada 파일로 내보내라. 이 포맷은 모든 3D정보와 물질 정보를 포함 할 것이다.

## 3. Test the Mesh

mesh를 테스트하는 가장 쉬운 방법은 단순한 world 파일 my_mesh.world을 만드는 것이다. 이 파일은 mesh를 로드 한다. my_mesh.dae를 실제 mesh의 파일 이름으로 대체 해라.

```xml
    <?xml version="1.0"?>
    <sdf version="1.4">
      <world name="default">
        <include>
          <uri>model://ground_plane</uri>
        </include>
        <include>
          <uri>model://sun</uri>
        </include>
        <model name="my_mesh">
          <pose>0 0 0  0 0 0</pose>
          <static>true</static>
          <link name="body">
            <visual name="visual">
              <geometry>
                <mesh><uri>file://my_mesh.dae</uri></mesh>
              </geometry>
            </visual>
          </link>
        </model>
      </world>
    </sdf>
```
그리고나서 파일이 있는 폴더에서 가제보를 시작해라.

    $ gazebo my_mesh.world

## 4. Test Mesh

당신은 duck.dae, duck.png mesh 파일들을 이용 할 수 있다. 이것들을 world파일로서 같은 폴더에 함께 나두어라. duck mesh는 위쪽 방향을 y축으로 정의해 놓았기 때문에 당신은 그것을 위쪽 방향으로 보이기 위해서는 sdf에서 회전을 주어야 한다.


# Attach Meshes

## 1. Overview

전제조건: Make a mobile robot

mesh들은 모델을 시각적으로 그리고 센서에 대해서도 현실성을 부가할 수 있다. 이번 튜토리얼은 자신의 모델을 시뮬레이션에 어떻게 나타낼지 정의한 자신의 mesh들을 어떻게 사용할 수 있는지에 대해 설명한다.

## 2. Attach a Mesh as Visual

가장 일반적으로 mesh를 사용하는 경우는 현실적으로 보이기 위해 반드는 것이다.

1. my_robot 폴더로 이동해라.

    $ cd ~/.gazebo/models/my_robot

2. model.sdf 파일을 열어라.

    $ gedit ~/.gazebo/models/my_robot/model.sdf

3. 우리는 샤시에 mesh를 추가 할 것이다. name=visual을 가진 visual을 찾아라. 이것은 다음과 같다.

```xml
    <visual name='visual'>
      <geometry>
        <box>
          <size>.4 .2 .1</size>
        </box>
      </geometry>
    </visual>
```
4. mesh는 디스크에서 파일 혹은 다른 모델로 부터 온다. 이번 예제에서 우리는 pionner2dx 모델로 부터 mesh를 사용할 것이다. visual 요소를 다음과 같이 바꿔라.(하지만 파일의 나머지 부분은 바꾸지 말고 그대로 유지하여라.)

```xml
    <visual name='visual'>
      <geometry>
        <mesh>
          <uri>model://pioneer2dx/meshes/chassis.dae</uri>
        </mesh>
      </geometry>
    </visual>
```
5. 위의 <mesh> 블록에 의해 기준이 되는 pionner2dx 모델을 가지고 있는지 모델 데이터베이스를 확인하여라.

    $ ls -l ~/.gazebo/models/pioneer2dx/meshes/chassis.dae

만약 mesh파일이 존재 하지 않는 다면 모델 파일을 다운로드 한다.

    $ cd ~/.gazebo/models
    $ wget -q -R *index.html*,*.tar.gz --no-parent -r -x -nH http://models.gazebosim.org/pioneer2dx/

6. 가제보에서 My Robot 모델을 world에 드래그하여 놓는다. 샤시의 외관은 pioneer2dx와 같을 것이다.
7. 샤시는 분명 우리 로봇에 비해 너무 크다. 그래서 우리는 외관을 줄일 필요가 있다.
8. 스케일 팩터를 가지고 외관 크기를 조절 한다.

```xml
    <visual name='visual'>
      <geometry>
        <mesh>
          <uri>model://pioneer2dx/meshes/chassis.dae</uri>

          <scale>0.9 0.5 0.5</scale>

        </mesh>
      </geometry>
    </visual>
```
9. 이번 외관은 또 너무 낮다.(z 방향으로) 위치를 지정하여 그것을 위로 약간 올리자.

# Add a Sensor to a Robot

## 1. Overview

전제조건: Attach a Mesh as Visual

이번 튜토리얼은 어떻게 유저가 가제보 모델 데이터베이스내의 모델들로 부터 합성 모델들을 만들 수 있는지에 대해 설명한다. 이때 합성 모델의 다른 요소들을 연결하기 위해 <include> tag와 <joint>를 이용한다.

## 2. Adding a Laser

로봇이나 모델에 레이저를 추가하는 것은 단순히 모델에 센서를 포함하기만 하면 된다.

1. 이전 튜토리얼에서 모델 폴더로 이동 하여라.

    $ cd ~/.gazebo/models/my_robot

2. model.sdf 파일을 열어라.
3. 파일의 마지막 근처 </model> tag에 다음을 추가하여라.

```xml
    <include>
      <uri>model://hokuyo</uri>
      <pose>0.2 0 0.2 0 0 0</pose>
    </include>
    <joint name="hokuyo_joint" type="fixed">
      <child>hokuyo::link</child>
      <parent>chassis</parent>
    </joint>
```
`<include> 블락은 가제보에게 모델을 찾고 그것을 부모 모델에 주어진 <pose>의 상태적인 위치에 삽입 하라고 알려준다. 이번 경우에는 우리는 hokuyo 레이저를 로봇의 앞쪽 위에 위치시킨다. <uri> 블락은 가제보에게 그것의 모델 데이터베이스 내에서 어디에서 모델을 찾을지를 알려준다. 새로운 <joint>는 로봇의 샤시위에 삽입된 hokuyo 레이저를 연결 시킨다. joint는 레이저가 움직이지 않도록 fixed 이다. joint 안에 <child> 이름은 hokuyo 모델의 SDF로 부터 정의된다. SDF는 다음과 같이 시작한다.`

```xml
    <?xml version="1.0" ?>
    <sdf version="1.4">
      <model name="hokuyo">
        <link name="link">
```

`hokuyo 모델이 삽입될 때 hokyuo의 링크들은 그들의 모델 이름으로 네임스페이스 된다. 모델의 이름이 hokuyo인 경우 hokuyo 모델내에 각 링크는 hokuyo::가 앞에 붙는다.`

4. 이제 가제보를 시작하자 그리고 GUI의 Insert 탭을 사용하여 시뮬레이션에 로봇을 추가하여라. 만약 hokuyo 모델이 없다면 모델을 내려 받아야 한다.

    $ cd ~/.gazebo/models <br/>
    $ wget -q -R *index.html*,*.tar.gz --no-parent -r -x -nH http://models.gazebosim.org/hokuyo/

일단 가제보가 실행되었다면 당신은 레이저가 붙은 로봇을 볼 수 있다.

# Make a Simple Gripper

Gazebo 설치하면 home 폴더에 ~/.gazebo/models 폴더가 생성되는데 여기에 모델 파일들이 관리된다.
([Model Database documentation](http://gazebosim.org/tutorials?tut=model_structure&cat=build_robot)과 [SDF](http://sdformat.org/spec)를 참조)

이전처럼 Gazebo를 바로 실행해서 모델들을 Insert할 수 있지만 *.world 파일을 이용하면 처음부터 원하는 모델을을 Insert한 채로 Gazebo를 실행할 수 있다. 다음은 gripper.world 파일 예시다.

```xml
<?xml version="1.0"?>
  <sdf version="1.4">
    <world name="default">

    <!-- A ground plane -->
    <include>
      <uri>model://ground_plane</uri>
    </include>

    <!-- A global light source -->
    <include>
      <uri>model://sun</uri>
    </include>

    <include>
      <uri>model://my_gripper</uri>
    </include>

    </world>
  </sdf>
```
world에서 ground_plane, sun, my_gripper 모델을 불러들이고 있다. 참고로 'model://' 다음에 오는 이름은 model.config 파일과 *.sdf 파일들이 생성되는 디렉토리 이름이다.

먼저 모델 파일 생성을 위해서 ~/.gazebo/models에 해당 디렉토리를 생성한다.

    $ mkdir -p ~/.gazebo/models/my_gripper
    $ cd ~/.gazebo/models/my_gripper

Gripper 모델 파일은 model.config, simple_gripper.sdf 두 개를 생성한다. (model.config 파일은 이름을 임의로 지을 수 없다!)

```xml
<?xml version="1.0"?>

<model>
  <name>My Gripper</name>
  <version>1.0</version>
  <sdf version='1.4'>simple_gripper.sdf</sdf>

  <author>
    <name>My Name</name>
    <email>me@my.email</email>
  </author>

  <description>
    My awesome robot.
  </description>
</model>
```
```xml
<?xml version="1.0"?>
<sdf version="1.4">
    <model name="simple_gripper">
        <link name="riser">
            <pose>-0.15 0.0 0.5 0 0 0</pose>
            <inertial>
                <pose>0 0 -0.5 0 0 0</pose>
                <inertia>
                    <ixx>0.01</ixx>
                    <ixy>0</ixy>
                    <ixz>0</ixz>
                    <iyy>0.01</iyy>
                    <iyz>0</iyz>
                    <izz>0.01</izz>
                </inertia>
                <mass>10.0</mass>
            </inertial>
            <collision name="collision">
                <geometry>
                    <box>
                        <size>0.2 0.2 1.0</size>
                    </box>
                </geometry>
            </collision>
            <visual name="visual">
                <geometry>
                    <box>
                        <size>0.2 0.2 1.0</size>
                    </box>
                </geometry>
                <material>
                    <script>Gazebo/Purple</script>
                </material>
            </visual>
        </link>
        <link name="palm">
            <pose>0.0 0.0 0.05 0 0 0</pose>
            <inertial>
                <inertia>
                    <ixx>0.01</ixx>
                    <ixy>0</ixy>
                    <ixz>0</ixz>
                    <iyy>0.01</iyy>
                    <iyz>0</iyz>
                    <izz>0.01</izz>
                </inertia>
                <mass>0.5</mass>
            </inertial>
            <collision name="collision">
                <geometry>
                    <box>
                        <size>0.1 0.2 0.1</size>
                    </box>
                </geometry>
            </collision>
            <visual name="visual">
                <geometry>
                    <box>
                        <size>0.1 0.2 0.1</size>
                    </box>
                </geometry>
                <material>
                    <script>Gazebo/Red</script>
                </material>
            </visual>
        </link>
        <link name="left_finger">
            <pose>0.1 0.2 0.05 0 0 -0.78539</pose>
            <inertial>
                <inertia>
                    <ixx>0.01</ixx>
                    <ixy>0</ixy>
                    <ixz>0</ixz>
                    <iyy>0.01</iyy>
                    <iyz>0</iyz>
                    <izz>0.01</izz>
                </inertia>
                <mass>0.1</mass>
            </inertial>
            <collision name="collision">
                <geometry>
                    <box>
                        <size>0.1 0.3 0.1</size>
                    </box>
                </geometry>
            </collision>
            <visual name="visual">
                <geometry>
                    <box>
                        <size>0.1 0.3 0.1</size>
                    </box>
                </geometry>
                <material>
                    <script>Gazebo/Blue</script>
                </material>
            </visual>
        </link>
        <link name="left_finger_tip">
            <pose>0.336 0.3 0.05 0 0 1.5707</pose>
            <inertial>
                <inertia>
                    <ixx>0.01</ixx>
                    <ixy>0</ixy>
                    <ixz>0</ixz>
                    <iyy>0.01</iyy>
                    <iyz>0</iyz>
                    <izz>0.01</izz>
                </inertia>
                <mass>0.1</mass>
            </inertial>
            <collision name="collision">
                <geometry>
                    <box>
                        <size>0.1 0.2 0.1</size>
                    </box>
                </geometry>
            </collision>
            <visual name="visual">
                <geometry>
                    <box>
                        <size>0.1 0.2 0.1</size>
                    </box>
                </geometry>
                <material>
                    <script>Gazebo/Blue</script>
                </material>
            </visual>
        </link>
        <link name="right_finger">
            <pose>0.1 -0.2 0.05 0 0 .78539</pose>
            <inertial>
                <inertia>
                    <ixx>0.01</ixx>
                    <ixy>0</ixy>
                    <ixz>0</ixz>
                    <iyy>0.01</iyy>
                    <iyz>0</iyz>
                    <izz>0.01</izz>
                </inertia>
                <mass>0.1</mass>
            </inertial>
            <collision name="collision">
                <geometry>
                    <box>
                        <size>0.1 0.3 0.1</size>
                    </box>
                </geometry>
            </collision>
            <visual name="visual">
                <geometry>
                    <box>
                        <size>0.1 0.3 0.1</size>
                    </box>
                </geometry>
                <material>
                    <script>Gazebo/Green</script>
                </material>
            </visual>
        </link>
        <link name="right_finger_tip">
            <pose>0.336 -0.3 0.05 0 0 1.5707</pose>
            <inertial>
                <inertia>
                    <ixx>0.01</ixx>
                    <ixy>0</ixy>
                    <ixz>0</ixz>
                    <iyy>0.01</iyy>
                    <iyz>0</iyz>
                    <izz>0.01</izz>
                </inertia>
                <mass>0.1</mass>
            </inertial>
            <collision name="collision">
                <geometry>
                    <box>
                        <size>0.1 0.2 0.1</size>
                    </box>
                </geometry>
            </collision>
            <visual name="visual">
                <geometry>
                    <box>
                        <size>0.1 0.2 0.1</size>
                    </box>
                </geometry>
                <material>
                    <script>Gazebo/Green</script>
                </material>
            </visual>
        </link>
        <static>false</static>
        <joint name="palm_left_finger" type="revolute">
            <pose>0 -0.15 0 0 0 0</pose>
            <child>left_finger</child>
            <parent>palm</parent>
            <axis>
                <limit>
                    <lower>-0.4</lower>
                    <upper>0.4</upper>
                </limit>
                <xyz>0 0 1</xyz>
            </axis>
        </joint>
        <joint name="left_finger_tip" type="revolute">
            <pose>0 0.1 0 0 0 0</pose>
            <child>left_finger_tip</child>
            <parent>left_finger</parent>
            <axis>
                <limit>
                    <lower>-0.4</lower>
                    <upper>0.4</upper>
                </limit>
                <xyz>0 0 1</xyz>
            </axis>
        </joint>
        <joint name="palm_right_finger" type="revolute">
            <pose>0 0.15 0 0 0 0</pose>
            <child>right_finger</child>
            <parent>palm</parent>
            <axis>
                <limit>
                    <lower>-0.4</lower>
                    <upper>0.4</upper>
                </limit>
                <xyz>0 0 1</xyz>
            </axis>
        </joint>
        <joint name="right_finger_tip" type="revolute">
            <pose>0 0.1 0 0 0 0</pose>
            <child>right_finger_tip</child>
            <parent>right_finger</parent>
            <axis>
                <limit>
                    <lower>-0.4</lower>
                    <upper>0.4</upper>
                </limit>
                <xyz>0 0 1</xyz>
            </axis>
        </joint>
        <joint name="palm_riser" type="prismatic">
            <child>palm</child>
            <parent>riser</parent>
            <axis>
                <limit>
                    <lower>0</lower>
                    <upper>0.9</upper>
                </limit>
                <xyz>0 0 1</xyz>
            </axis>
        </joint>
    </model>
</sdf>
```
model.config와 simple_gripper.sdf 파일에 대한 설명은 생략한다.

다음으로 world 파일을 실행한다.

    $ gazebo ~/simple_gripper_tutorial/gripper.world

설명한대로 ground_plane, simple_gripper 가 기본으로 Insert되어 있는 Gazebo 화면을 볼 수 있다.
모델에 우클릭을 하고 "View->Joints"와 "View->Wireframe"을 선택해주면 조인트가 좌표계로 디스플레이 되는 것을 볼 수 있다.

또한 모델의 조인트에 힘을 가해볼 수 있는데 오른쪽 가운데 표시된 핸들을 왼쪽으로 드래그 하면 Joints 탭이 생긴다. 그 다음 모델을 클릭해주면 Force, Position, Velocity 탭에서 각 조인트들에 힘이나 위치, 속도 등을 가해볼 수 있다.

# Attach Gripper to Robot

Make a Mobile Robot tutorial 에서 간단한 mobile robot을 만들었었다. 이 모델을 좀 더 크게 키워서 바로 직전에 만들었던 gripper를 붙여보자. 다시 말해서 모델을 assemble하여 새로운 모델을 손쉽게 만드는 법을 배워보자.

## Mobile Base

일단 [Mobile Robot 파일](https://github.com/modulabs/gdyn-gazebo-tutorial/blob/master/build_a_robot/attach_gripper_to_robot/simple_mobile_base_2/mobile_base.sdf)은 좀 더 크게 수정한다.

## Aseembling a Composite Robot

다음으로 base와 gripper를 조립할 manipulator 모델을 생성한다. 모델 폴더를 생성하고,

    $ mkdir ~/.gazebo/models/simple_mobile_manipulator

model.config 파일은 기존과 비슷하게 생성한다.

```xml
<?xml version="1.0"?>
<model>
  <name>Simple Mobile Manipulator</name>
  <version>1.0</version>
  <sdf version='1.5'>manipulator.sdf</sdf>

  <author>
    <name>My Name</name>
    <email>me@my.email</email>
  </author>

  <description>
    My simple mobile manipulator
  </description>
</model>
```

다음으로 manipulator SDF 파일을 생성한다.

```xml
<?xml version="1.0" ?>
<sdf version="1.5">
    <model name="simple_mobile_manipulator">

        <include>
            <uri>model://my_gripper</uri>
            <pose>1.3 0 0.1 0 0 0</pose>
        </include>

        <include>
            <uri>model://simple_mobile_base_2</uri>
            <pose>0 0 0 0 0 0</pose>
        </include>

        <joint name="arm_gripper_joint" type="fixed">
            <parent>mobile_base_2::chassis</parent>
            <child>simple_gripper::riser</child>
        </joint>

        <!-- attach sensor to the gripper -->
        <include>
            <uri>model://hokuyo</uri>
            <pose>1.3 0 0.3 0 0 0</pose>
        </include>

        <joint name="hokuyo_joint" type="fixed">
            <child>hokuyo::link</child>
            <parent>simple_gripper::palm</parent>
        </joint>

    </model>
</sdf>
```

이 때, 유의할 점은 각 노드에 삽입되는 모델 이름인데 include, uri 노드에 'model://~' 부분은 각 모델 디렉토리 이름을, joint 노드에 링크로 들어가는 이름은 *.sdf 파일에 기재된 모델 이름이다. 모델 간의 관계는 include, pos 노드에 static하게 기술되고 <joint> 노드에서는 child, parent가 어떤 링크인지만 기재된다.

참고로, gripper palm에 hokuyo 센서도 부착하였는데, 원래는 hokuyo 모델은 없으면 자동으로 download가 되지만 자동으로 잘 되지 않을 때는 수동으로 받아야 한다.

    $ cd ~/.gazebo/models
    $ wget -q -R *index.html*,*.tar.gz --no-parent -r -x -nH http://models.gazebosim.org/hokuyo/


# Nested model

SDF 1.5부터는 model 파일 안에 직접 텍스트로 model 파일을 삽입할 수도 있다. 하나의 model SDE 파일 안에 또 model이 들어간 것을 Nested model이라고 한다. 그 모델과 모델 사이에 조인트도 한 파일에서 기술할 수 있다. 다음은 간단한 예제이다.

```xml
<sdf version="1.6">
  <model name="model_00">
    <pose>0 0 0.5 0 0 0</pose>
    <link name="link_00">
      <pose>0.0 0 0 0 0 0</pose>
      <collision name="collision_00">
        <geometry>
          <sphere>
            <radius>0.5</radius>
          </sphere>
        </geometry>
      </collision>
      <visual name="visual_00">
        <geometry>
          <sphere>
            <radius>0.5</radius>
          </sphere>
        </geometry>
      </visual>
    </link>

    <model name="model_01">
      <pose>1.0 0 0.0 0 0 0</pose>
      <link name="link_01">
        <pose>0.25 0 0.0 0 0 0</pose>
        <collision name="collision_01">
          <geometry>
            <box>
              <size>1 1 1</size>
            </box>
          </geometry>
        </collision>
        <visual name="visual_01">
          <geometry>
            <box>
              <size>1 1 1</size>
            </box>
          </geometry>
        </visual>
      </link>
      <joint name="joint_00" type="revolute">
        <parent>link_00</parent>
        <child>model_01::link_01</child>
        <pose>0.0 0.0 0.0 0.0 0.0 0.0</pose>
        <axis>
          <xyz>1.0 0.0 0.0</xyz>
        </axis>
      </joint>
    </model>
  </model>
</sdf>
```

# Model Editor
모델 에디터는 지금까지 텍스트로만 만들었던 모델 파일들을 gui로 손쉽게 만들 수 있는 툴이다.

먼저 가제보를 실행하고

    $ gazebo

Edit 메뉴에서 Model Editor를 실행하거나 단축키 Ctrl+M으로 Model Editor를 열 수 있다. Model Editor는 직관적으로 되어 있어서 직육면체, 구, 실린더 등을 삽입할 수 있다.

그리고 각 모델들을 우클릭하여 Link Inpector를 실행하면 Link를 편집할 수 있다. 앞에서 텍스트 파일로 모델을 생성할 때처럼 static으로 해놓고 링크들을 배치하면서 편집할 수 있다. 순서는 먼저 Link Pose를 맞추고 Inertial, Visual, Collision Pose와 파라미터들을 설정한다.

Joint는 상단 툴바에서 joint icon을 클릭해서 타입과 child, parent link를 설정할 수 있다.

모델 편집 후에 모델을 저장하면 기본적으로 ~/model_editor_models 디렉토리에 모델 파일이 생성되면 이 또한 가제보에서 기본으로 참조하는 디렉토리이다.

기존 모델도 불러와서 추가로 편집할 수 있다. Simple Arm 모델을 불러서 한번 편집해 본다.

    $ cd ~/.gazebo/models
    $ wget -q -R *index.html*,*.tar.gz --no-parent -r -x -nH http://models.gazebosim.org/simple_arm/
    $ gazebo


# Animated Box

가제보 플러그인을 이용해서 box를 움직이는 animation을 생성해보자. 플러그인은 가제보에 추가로 사용자 코딩을 할 수 있게 해주는 것으로서 예를 들어 박스를 생성하고 이것의 궤적을 코드 레벨에서 만들어 볼 수 있다.

추후에 플러그인 코드에 대해서는 자세히 다루고 여기서는 그런 플러그인을 한번 실행해보자.

working 디렉토리를 하나 생성하자.
    $ mkdir animatedbox
    $ cd animatedbox


plugin 코드를 다운받는다.

    $ wget http://bitbucket.org/osrf/gazebo/raw/gazebo8/examples/stand_alone/animated_box/animated_box.cc
    $ wget http://bitbucket.org/osrf/gazebo/raw/gazebo8/examples/stand_alone/animated_box/independent_listener.cc
    $ wget http://bitbucket.org/osrf/gazebo/raw/gazebo8/examples/stand_alone/animated_box/integrated_main.cc
    $ wget http://bitbucket.org/osrf/gazebo/raw/gazebo8/examples/stand_alone/animated_box/CMakeLists.txt
    $ wget http://bitbucket.org/osrf/gazebo/raw/gazebo8/examples/stand_alone/animated_box/animated_box.world


제공되는 cmake파일을 이용해서 빌드한다.

    $ mkdir build
    $ cd build
    $ cmake ../
    $ make

build 디렉토리 안에 플러그인 실행 파일이 있으므로 GAZEBO_PLUGIN_PATH라는 환경변수에 이 경로를 인식시켜줘야 한다.

    $ export GAZEBO_PLUGIN_PATH=$(pwd):$GAZEBO_PLUGIN_PATH

animated_box.world를 실행한다.


    $ gazebo animated_box.world

다른 터미널에서 "gz topic" 명령어로 box pose를 수신할 수 있다.

    $ gz topic -v /gazebo/animated_box_world/pose/info

사용자가 코딩한 independent_listener 를 실행시켜서 거기서도 pose를 수신할 수 있다.

    $ cd ~/gazebo_animatedbox_tutorial
    $ gazebo animated_box.world & ./build/independent_listener

gazebo server(시뮬레이션 계산하는 부분)를 따로 실행시키고 client(gui로 보여주는 부분)를 따로 실행시킬 수도 있다.

    $ cd ~/gazebo_animatedbox_tutorial
    $ ./build/integrated_main animated_box.world

    $ gzclient


# Make an animated model(actor)
가제보 8.0부터 지원되므로 생략. 내용만 요약.

# Inertial parameters of triangle meshes
## Overview

정밀한 시뮬레이션 결과를 얻기 위해서는 물리적으로 그럴 듯한 inertial 파라미터가 필요하다. mass, center of mass location, moment of inertia가 정확해야 그에 맞는 물리적인 결과가 나온다.

보통은 비쥬얼한 볼륨을 그리기는 쉬워도 mass 등을 산정하기는 어렵다. 그래서 보통 캐드 프로그램에 geometry를 생성한 다음에 material의 밀도를 할당해서 그에 맞는 inertial 파라미터를 뽑아낸다. 상용 캐드 툴로는 SolidWorks 등이 있는데 그것은 이 [질문](https://answers.ros.org/question/30539/choosing-the-right-coefficients-for-gazebo-simulation/)을 참조하고 여기서는 무료 툴인 MeshLab을 이용해서 inertial 파라미터를 뽑아내는 방법을 알아보자.

## Summary of inertial parameters
### Mass
물체의 무게를 말한다. kg이 기본 단위이다.
### Center of Mass
링크 pose 좌표계로부터 질량 중심까지의 거리 x, y, z vector를 뜻한다.
### Moment of Inertia Matrix
관성 모멘트는 '회전 성분의 질량'이라고 설명할 수 있다. 직선 운동에서 질량이 무거울 수록 처음에는 더 움직이지 않으려고 하다가 가속도가 붙어서 움직인 후에는 멈추기 더 어려운 것처럼 관성 모멘트가 클수록 정지 상태에서 회전시키기도 어렵고 속도가 붙은 상태에서는 멈추기 어렵다. 이에 대한 자세한 설명은 다음 [wikipedia](https://en.wikipedia.org/wiki/Moment_of_inertia)를, 형상에 대한 계산 테이블은 다음 [wikipedia](https://en.wikipedia.org/wiki/List_of_moments_of_inertia)를 참조한다.

## Preparation
### Installing MeshLab

MeshLab은 inertial parameter를 계산해주는 무료 툴로서 dae, stl을 지원한다.
홈페이지를 통해서 설치할 경우는 [MeshLab](http://www.meshlab.net/)을 참조한다.
하지만, 이 경우 잘 안 되는 경우가 있었고 [LinuxHelp](https://www.linuxhelp.com/how-to-install-meshlab-in-ubuntu/)를 참고해서 설치하는 것이 가장 간단하다.

    $ add-apt-repository ppa:zarquon42/meshlab
    $ apt-get update
    $ apt-get install meshlab

설치가 끝나면 meshlab을 실행한다.
    $ meshlab

## Computing inertia of sphere
View->Show Layer Dialog, Filters->Quality Measure and Computations->Compute Geometric Measures 를 실행하려고 했지만, 해당 메뉴가 존재하지 않음;;

meshlab 보다는 무료 툴인 OnShape 등을 추천한다. 하지만, Onshape는 stl은 지원하지만 dae파일은 지원하지 않는다. dae파일을 위해서는 대안을 찾아야 할 듯..

## URDF 또는 SDF로 옮기기
해당 결과는 urdf, sdf 에 수기로 옮긴다. 자동으로 파일 만들어 주는 게 있으면 좋을 듯..

# Visibility layers
Gazebo 6부터는 visual에 레이어를 두어서 포토샵처럼 어떤 레이어를 보여줄 것인지 보여주지 않을 것인지 토글시킬 수 있다.

## Assigning layers on SDF

layer는 현재 0, 1, 2 등의 숫자로 설정할 수 있고 visual 노드 안에 meta, layer 노드를 두면 된다.

```xml
<visual name='visual_0'>
  <meta>
    <layer>0</layer>
  </meta>
  ...
</visual>
```

## Visualizing layers

gazebo에서 제공하는 예제 world를 실행해보면 Layer 탭에서 0, 1, 2로 생성되어 있고 check 해제를 하면 visual이 layer별로 사라지는 것을 확인할 수 있다.

    $ gazebo worlds/shapes_layers.world
