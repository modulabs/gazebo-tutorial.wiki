## 1. Overview

이 지침서는 2D로 되어있는 SVG 화일을 3D mesh로 만드는 절차를 설명합니다.
SVG 화일은 Inkscape 또는 Illustrator 프로그램으로 만들수 있습니다.

시작하기 전에 , 가제보의 Model Editor 사용법을 익힐필요가 있습니다.

이 지짐서는 Inkscape 로 SVG 화일을 만들고 , 로봇에 조립하기위해 가제보로 import 하는 방법에 대해 보여줍니다.

### Inkscape SVG editor 사용하기

![](https://bitbucket.org/osrf/gazebo_tutorials/raw/default/extrude_svg/files/inkscape_logo.jpg)

SVG editor는 많이 있으나, 여기서는 open source Inkscape program을 사용합니다.
[see installation instructions ](https://inkscape.org/en/download)

아래그림은 SVG 바퀴파일 입니다.

![This is the wheel SVG file used in this tutorial.](https://bitbucket.org/osrf/gazebo_tutorials/raw/default/extrude_svg/files/wheel.svg)

### 문서준비하기

잉크스케이프를 시작합니다.
이것은 빈 문서를 만들겁니다.
먼저, 우리의 바퀴크기에 맞도록 문서크기를 변경하세요.
File->Document properties menu, select the Page tab , 
change the document size to a custom size of 100.0 x 100.0 mm.

![](https://bitbucket.org/osrf/gazebo_tutorials/raw/default/extrude_svg/files/inkscape-page-tab.png)


Then, in the same dialog, select the Grids tab, press the New button to create a custom grid. Then, check the Enabled, Visible, and Snap to visible grid lines only options. Change Spacing X and Spacing Y to be 10.

![](https://bitbucket.org/osrf/gazebo_tutorials/raw/default/extrude_svg/files/inkscape-grids-tab.png)

아래그림과 같이 만들어졌어야 합니다.

![](https://bitbucket.org/osrf/gazebo_tutorials/raw/default/extrude_svg/files/inkscape-blank.png)


### Draw
도형을 만들기 위해 여러가지 다른 툴(pen, text, stars and shapes, etc.)을 사용할수가 있습니다.
이 예제에서는 , 원으로 만들었습니다(시프트 누르면 중심부터 원을 시작할수 있음)
원들은 서로 합쳐질수가 있습니다.
원의 경로가 닫히도록 해야합니다
그리고 적당한 두께를 주세요

Note: a stick figure or two circles that touch each other would not result in valid Gazebo models. The SVG paths must create an closed contour with holes, where the holes cannot touch the contour or other holes. Holes inside holes are treated as solid parts (and they can have holes, too).

![](https://bitbucket.org/osrf/gazebo_tutorials/raw/default/extrude_svg/files/inkscape-simple-wheel.png)

가제보는 단지 도형의 PATHS만을 IMPORT 합니다. 따라서 잉크스케이프에서 도형을 PATH로 변경해주어야 합니다.
방법은  Select Select All from the Edit menu. Then select the Path -> Object to Path menu item 을 실행하면
PATH로 변경이 됩니다.
또한 가제보는 그룹핑을 지원치 않습니다. 도형을 그룹핑 하면 않됩니다.


### 도형을 저장하세요
가제보에서 사용할수있도록 저장은 SVG화일로 저장을 하세요~

### 가제보 모델 만들기
Model Editor 모드로 전환합니다.
인서트 탭 선택 =>ADD 버튼을 클릭합니다.

![](https://bitbucket.org/osrf/gazebo_tutorials/raw/default/extrude_svg/files/add-custom-shape.png)

브라우저 버튼을 이용해서, SVG 화일을 찾아서 Import 합니다.

![](https://bitbucket.org/osrf/gazebo_tutorials/raw/default/extrude_svg/files/import-link.png)

익스투르드 화면(입체로 만들어주는 화면) 나옵니다.

![](https://bitbucket.org/osrf/gazebo_tutorials/raw/default/extrude_svg/files/extrude-link.png)
두께,해상도, 곡선을 구성하는 직선의 수 를 정한다.

새로운 link가 생성이 되었습니다.

![](https://bitbucket.org/osrf/gazebo_tutorials/raw/default/extrude_svg/files/custom-wheel.png)

hellowheel이라는 이름으로 모델을 저장한다.<br/>
![](https://bitbucket.org/osrf/gazebo_tutorials/raw/default/extrude_svg/files/save-model.png)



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