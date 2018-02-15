# TroubleShooting

* _`Error [SystemPaths.cc:262] cannot load file [models/robot_test.model]in GAZEBO_RESOURCE_PATH[/home/robot/ros_workspace/robot_gazebo/Media/models]`_
  
  * (방법1) Update the example of setting the paths (plugin, model, resource):
  
    ```
     $ export GAZEBO_PLUGIN_PATH=~/<path>/my_package_example/lib:${GAZEBO_PLUGIN_PATH}

     $ export GAZEBO_MODEL_PATH=~/<path>/my_package_example/models:${GAZEBO_MODEL_PATH}

     $ export GAZEBO_RESOURCE_PATH=~/<path>/my_package_example/models:${GAZEBO_RESOURCE_PATH}
    ```

* _`[gazebo-2] process has died [pid 497, exit code 134, cmd....`_

  * (방법1) 프로세스 killall
   
    ```
     $ killall -9 gazebo & killall -9 gzserver  & killall -9 gzclient
    ```

  * (방법2) 그래픽 드라이버(additional drivers) 확인&셋팅&재부팅





