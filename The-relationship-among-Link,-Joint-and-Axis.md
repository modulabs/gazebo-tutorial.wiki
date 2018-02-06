## 1. Overview

이 튜토리얼은 Gazebo의 기본적인 모델 관리에 관해 설명하고 움직임을 위해 differential drive mechanism을 사용하는 tow wheeled mobile robot을 생성하는 과정을 통해 사용자가 얻는 모델의 데이터베이스내에 모델의 기본적인 모델 표현에 익숙해지도록 연습한다.

## 2. Setup your model directory

당신은 당신의 모델을 생성할 것 이다. 당신의 모델은 가제보 모델 데이터베이스 폴더 구조에 따른 포맷의 규칙을 따라야 한다.


1. 모델 폴더를 생성해라.

  ```
  $ mkdir -p ~/.gazebo/models/my_robot
  ```

1. 모델 config 파일을 생성해라.

  ```
  $ gedit ~/.gazebo/models/my_robot/model.config
  ```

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