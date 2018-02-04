11111111111111111
# Overview
디지털 고도 모델(DEM)은 지형표면에 대한 3D 표현입니다. 이 지형표면은 빌딩이나 초목들이 없는상태입니다.
DEMS는 라이다,레이더,카메라같은 센서를 사용해서 만들어집니다.
지형고도는 같은 고도를 이은 선으로 샘플링 됩니다.
Wikipedia는 DEMS관련한 더 상세한것들을 얻기위한 소스입니다.
The term DEM is just a generic denomination, not a specific format. In fact, the DEMs can be represented as a grid of elevations (raster) or as a vector-based triangular irregular network (TIN). Currently, Gazebo only supports raster data in the supported formats available in GDAL.

DEMS를 가제보에서 사용하게된 동기는 실제의 지형에서 시물레이션을 할수있다는 점이다.
구조나 농업에 있어서, 그들의 로봇이 실네의 지형에서 테스팅되는것에 관심이 있을것 입니다.

# Bring DEM support to Gazebo
DEM 화일을 사용하기 위해서는 GDAL 라이브러리를 설치해야 합니다.
```
$ sudo apt-get install gdal-bin libgdal-dev python-gdal
```

# DEM file and the definition into SDF format
고도데이터를 제공하는 기관은 많이 있습니다.
예를들어, Mount St.helens (80년대 화산폭발 전후)DEM 화일을 다운로드 받으세요
이 화일들은 공개된 도메인이고,USGS에서 배포합니다.

압축을 푸시고 이름을 "mtsthelens.dem" 로 하세요~
```
cd ~/Downloads
wget https://bitbucket.org/osrf/gazebo_tutorials/raw/default/dem/files/mtsthelens_before.zip
unzip ~/Downloads/mtsthelens_before.zip -d /tmp
mv /tmp/30.1.1.1282760.dem /tmp/mtsthelens.dem

```
보통, DEM 화일은 큰 해상도를 갖고있습니다.
그래서 가제보로 다룰수 없습니다.
그래서 DE화일의 해상도를 최적화 하기위한 좋은 방법이 있습니다.
다음 명령어는 지형도를 129*129로 스케일링 합니다
또한 media/dem 디렉토리로 복사를 합니다.

```
$ mkdir -p /tmp/media/dem/
$ gdalwarp -ts 129 129 /tmp/mtsthelens.dem /tmp/media/dem/mtsthelens_129.dem
```
가제보안에서 DEM 화일은 Heightmap image를 로드하는 방법과 같은 방법으로 로드 됩니다.
가제보는 이 화일이 평면 이미지 또는 DEM 화일임을 자동으로 감지합니다.
volcano.world 화일을 생성합니다. 그리고 다음 콘텐츠로 복사합니다.
당신이 원하는 곳으로 화일을 저장합니다. 예를 들어 in /tmp

```
<?xml version="1.0" ?>
<sdf version="1.4">
  <world name="default">
    <!-- A global light source -->
    <include>
      <uri>model://sun</uri>
    </include>

    <model name="heightmap">
      <static>true</static>
      <link name="link">
        <collision name="collision">
          <geometry>
            <heightmap>
              <uri>file://media/dem/mtsthelens_129.dem</uri>
              <size>150 150 50</size>
              <pos>0 0 -685</pos>
            </heightmap>
          </geometry>
        </collision>

        <visual name="visual_abcedf">
          <geometry>
            <heightmap>
              <texture>
                <diffuse>file://media/materials/textures/dirt_diffusespecular.png</diffuse>
                <normal>file://media/materials/textures/flat_normal.png</normal>
                <size>1</size>
              </texture>
              <texture>
                <diffuse>file://media/materials/textures/grass_diffusespecular.png</diffuse>
                <normal>file://media/materials/textures/flat_normal.png</normal>
                <size>1</size>
              </texture>
              <texture>
                <diffuse>file://media/materials/textures/fungus_diffusespecular.png</diffuse>
                <normal>file://media/materials/textures/flat_normal.png</normal>
                <size>1</size>
              </texture>
              <blend>
                <min_height>2</min_height>
                <fade_dist>5</fade_dist>
              </blend>
              <blend>
                <min_height>4</min_height>
                <fade_dist>5</fade_dist>
              </blend>
              <uri>file://media/dem/mtsthelens_129.dem</uri>
              <size>150 150 50</size>
              <pos>0 0 -685</pos>
            </heightmap>
          </geometry>
        </visual>

      </link>
    </model>

  </world>
</sdf>

```
The <heightmap><size> element in the code above tells Gazebo whether to load the DEM with the original dimensions (when <size> is not present) or to scale it (when <size> is present). In case you prefer to scale the DEM, the <size> element tells Gazebo the size in meters that the terrain will have in the simulation. If you want to maintain the correct aspect ratio, be sure to properly calculate its size in all three dimensions. In our example, the DEM will be scaled to a square of 150 x 150 meters and a height of 50 meters. The minimum elevation for this particular DEM file is 685 meters, so in the <pos> element, we translate the entire DEM in negative z direction so that it sits at z=0 in the world.


ekdtlsdml DEM화일을 포함한 WORLD를 런칭하세요
당신은 VOLCANO를 볼수있어야 합니다.
우리의 경우에는 이 화일은 /tmp 디렉토리에 있습니다.

```
# Be sure of sourcing gazebo setup.sh in your own installation path
$ source /usr/share/gazebo/setup.sh
$ GAZEBO_RESOURCE_PATH="$GAZEBO_RESOURCE_PATH:/tmp" gazebo /tmp/volcano.world
```
화산폭발 이후에 DEM 화일도 동일한 방법으로 로드 해 보세요
당신은 아래그림과 같은 heightmap을 가제보 안에서 얻을수 있어야 합니다.

![](https://bitbucket.org/osrf/gazebo_tutorials/raw/default/dem/files/gazebo_sthelens.png)

# How do I get a DEM file of my region of interest?
다음,우리는 특정지역의 DEM 화일을 얻는 한가지 방법에 대해 기술을 할것입니다.

Global Land Cover Facility 는 높은 해상도의 디지털 사진그래픽 데이터 베이스(지구)를 유지관리하고 있습니다.
그것의 "Search and Preview tool"로 가세요, 당신은 아래와 비슷한 이미지를 보게될것입니다.
모든 지형PATH는 툴을 이용하기 전에 알고있어야할 유일한 고유의 PATH와 ROW를 갖습니다
우리는 관심지역의 PATH,ROW를 알기위해서 QGIS를 사용합니다.

![](https://bitbucket.org/osrf/gazebo_tutorials/raw/default/dem/files/glcf_search_tool.png)

QGIS는 교차플랫폼 오픈소스 지리학 정보 시스템 프로그램 입니다(데이타를 보고, 편집하고,해석)
QGIS를 다음의 
[instructions detailed on the QGIS website](instructions detailed on the QGIS website)

.를 따라해서 다운을 받으세요


QGIS를 열고, 좌측 칼럼 아이콘 "WMS/WMTS layer"를 클릭하세요
default servers 를 클리하세요
Lizardtech server를 선택하세요
그리고 CONNECT를 누르세요
그리고 MODIS를 선택하고 ADD를 누르세요
팝업윈도우를 닫습니다.
다음 스텝은 다른 가능한 PATH 로 다른 LAYER를 추가하세요
this shapefile 를 다운로드 하고, 압축을 푸세요
QGIS로 되돌아가서 Add Vector Layer 를 누르세요
Browse를 클릭하고, 당신의 앞의 압축푼 wrs2descending.shp file. 을 선택하세요
윈도우에서 오픈을 누릅니다
이제 당신은 MAIN WINDOWDP E두 LAYER를 보게될것입니다.
wrs2descending layer의 투명도를 변경하세요(두 LAYER를 동시에 볼수있도록)
on wrs2_descending layer,를 더블클릭하세요
그리고 그것의 투명도를 수정하세요(약 85%)

![](https://bitbucket.org/osrf/gazebo_tutorials/raw/default/dem/files/qgis.png)

스크롤, 좌측 버튼을 이용해서 관심지역으로 이동이 가능합니다.
상단 BAR의 the icon labeled Identify Features를 클릭합니다.
당신의 관심지역을 클릭하고, 그지역의 모든 지형패치가 하일라이트 됩니다.
새로운 팝업윈도우가 하이라이트된 패치마다 PATH/ROW를 보여줍니다.
당신이 PATH,ROW(DEM PATCH:LAS Palmas를 포함한)를 볼수있있습니다

![](https://bitbucket.org/osrf/gazebo_tutorials/raw/default/dem/files/qgis_las_palmas.png)

GLCF 서치툴을 가진 당신의 브로우져로 되돌아 가세요
그리고 PATH/ROW를 밸류를 Start Path and Start Row에 입력하세요
그다음 Submit Query를 누르세요
결과를 보기위해 Preview and Download를 누르세요
당신의 지역의 화일을 선택하고 다운로드를 누르세요
마지막으로 당신의 화일( .GZ)를 선택하고,
그것을 좋아하는 폴더에 압축을 풀어놓습니다.
Global Land Cover Facility files 은 GeoTiff format, 입니다.
가장 일반적인 DEM화일 FORMAT 입니다

# Preparing DEM data for use in Gazebo








111111111111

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