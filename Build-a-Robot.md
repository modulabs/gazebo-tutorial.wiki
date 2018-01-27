# Model structure and requirement
# How to contribute a model
# Make a model
# Make a Mobile Robot
# Import Meshes

# Attach Meshes

# Add a Sensor to a Robot

# Make a Simple Gripper
Gazebo 설치하면 home 폴더에 ~/.gazebo/models 폴더가 생성되는데 여기에 모델 파일들이 관리된다.
*.config: 모델 저자 등 기술
*.sdf: 상세 모델 기술
텍스트 파일로 바로 기술할 수도 있지만 아마도 model editor로 gui로 만들 수 있는 듯

일단은 sdf 파일을 읽을 수는 있어야 되기 때문에 한번 봐야 됨.

sdf 파일 설명
1. link
- pose
- inertial
- collision
- visual
2. joint
- pose
- child
- parent
- axis

3. static

# Attach Gripper to Robot

# Nested model

# Model Editor

# Animated Box

# Make an animated model(actor)

# Inertial parameters of triangle meshes

# Visibility layers