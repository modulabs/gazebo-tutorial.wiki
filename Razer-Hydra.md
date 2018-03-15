# Introduction
Gazebo는 Razer Hydra 컨트롤러를 지원합니다. 이 모션 및 방향 감지 컨트롤러를 사용하여 Gazebo에서 모델과 상호 작용할 수 있습니다.

Razer hydra 컨트롤러는 6자유도 VR 컨트롤러입니다. 
하지만 거의 사용하지 않는 오래된 컨트롤러라 다른 기기를 사용하길 추천합니다.

# Razer Hydra configuration.

echo -e "ATTRS{idProduct}==\"0300\",ATTRS{idVendor}==\"1532\",ATTR{bInterfaceNumber}==\"00\",TAG=\"hydra-tracker\"\nSUBSYSTEM==\"hidraw\",TAGS==\"hydra-tracker\", MODE=\"0666\", SYMLINK+=\"hydra\"" > 90-hydra.rules