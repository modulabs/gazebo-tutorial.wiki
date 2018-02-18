# [Robot Simulators] Gazebo and others

## Table Of Contents   
 - [로봇 시뮬레이터 구성 요소](#로봇-시뮬레이터-구성-요소)
 - [Gazebo 물리엔진 구성요소](#gazebo-물리엔진-구성-요소)
 - [Gazebo 특징](#gazebo-features)
 - [로봇 시뮬레이터 종류](#로봇-시뮬레이터-종류)
 - [접촉 모델(Contact model)](#접촉-모델)
 - [TBD][마찰 모델(Friction model)]<!--(#마찰-모델)-->
 - [Additional Readings](#additional-readings)   


## 로봇 시뮬레이터 구성 요소
 - Physics engine (Dynamics/Contact/Collision/etc,.)
 - Virtual Sensors
 - Interface
 - GUIs & Visualization  


## Gazebo Architecture
 - Server: Runs the physics loop and generates sensor data
    - Executable: gzserver
    - Libraries: Physics, Sensors, Rendering, Transport
 - Client: Provides user interaction and visualization of a simulation.
    - Executable: gzclient
    - Libraries: Transport, Rendering, GUI
    
  
## Gazebo 물리엔진 구성 요소
  - Open Dynamics Engine  
    - Robotics, gaming 
    - <http://bitbucket.org/odedevs/ode>  
  - Bullet  
    - Gaming, animation, Sony, AMD, Google 
    - <http://github.com/bulletphysics/bullet3>  
  - Simbody  
    - Biomechanics, Stanford 
    - <http://github.com/simbody/simbody>  
  - DART  
    - Robotics, animation, Georgia Tech 
    - <http://github.com/dartsim/dart>  
  
   <img src="https://github.com/eterpega/ros_MATLab_wiki/blob/master/gazebo_archi.jpg" width="70%">  


## Gazebo Features
 - **Dynamics Simulation**  
   - Access multiple high-performance physics engines including ODE, Bullet, Simbody, and DART.
 - **Advanced 3D Graphics**    
   - Utilizing OGRE, Gazebo provides realistic rendering of environments including high-quality lighting, shadows, and textures.  
 - **Sensors and Noise**  
   - Generate sensor data, optionally with noise, from laser range finders, 2D/3D cameras, Kinect style sensors, contact sensors, force-torque, and more.  
 - **Plugins**  
   - Develop custom plugins for robot, sensor, and environmental control. Plugins provide direct access to Gazebo's API.  
 - **Robot Models**  
   - Many robots are provided including PR2, Pioneer2 DX, iRobot Create, and TurtleBot. Or build your own using SDF.  
 - **TCP/IP Transport**  
   - Run simulation on remote servers, and interface to Gazebo through socket-based message passing using Google Protobufs.
 - **Cloud Simulation**  
   - Use CloudSim to run Gazebo on Amazon AWS and GzWeb to interact with the simulation through a browser.  
 - **Command Line Tools**  
   - Extensive command line tools facilitate simulation introspection and control.  
       
        

## 로봇 시뮬레이터 종류
 - ODE(Open Dynamics Engine) (2001~) [<Sample_youtube>](https://www.youtube.com/watch?v=4eE-VOY2lBo)
 - Mujoco(Multi-Joint dynamics with Contact) (2012~) [<Sample_youtube>](https://www.youtube.com/watch?v=2mjJrUhgr9Q)
 - **Gazebo** [ODE with velocity-based LCP + Bullet Collision + ..] (2012~) 
 - WeBot (1998~) [<Sample_youtube>](https://www.youtube.com/watch?v=y_o_tSwBT-E)
 - iCub simulator [<Sample_youtube>](https://www.youtube.com/watch?v=Wz-bqkYQCBI)
 - RoboticsLab [<Sample_youtube>](https://www.youtube.com/watch?v=T8MhAApDfs0)
 - RecurDyn [<Sample_youtube>](https://www.youtube.com/watch?v=gpGb758VgQQ)
 - MSC. ADAMS [<Sample_youtube>](https://www.youtube.com/watch?v=XwGVZ47ihpw)
 - etc.,

   #### [Wiki) Simulator comparisons](https://en.wikipedia.org/wiki/Robotics_simulator)  

      | **Software** | **Software license** | **Physics engine** | **Platforms supported** |
      |------|---|---|---|
      | Gazebo | Apache 2.0 | ODE/Bullet/Simbody/DART | Linux, macOS, Windows |
      | Webot | Non-free | based on ODE | Linux, macOS, Windows |
      | V-Rep | Proprietary/GNU GPL | ODE/Bullet/Vortex/Newton | Linux, macOS, Windows |
      | OpenRAVE | GNU LGPL | ODE/Bullet | Linux, macOS, Windows |
      | OpenHRP | Eclipse | ODE/Internal | Linux, Windows |
      | RoboticsLab | Proprietary | ODE/Bullet/etc | Windows |
      | [TBD] | | | |  

   #### [2014]Robot Simulators (Knowledge and past/present use of simulators)
      <img src="https://github.com/eterpega/ros_MATLab_wiki/blob/master/simulators.jpg" width="70%">  
   
   #### [2014]Robot Simulators (Current simulation tools be using)  
      <img src="https://github.com/eterpega/ros_MATLab_wiki/blob/master/use_simulators.jpg" width="80%">  

   #### [2014]Robot Simulators (Most diffused tools for a selection of the research area)  
      <img src="https://github.com/eterpega/ros_MATLab_wiki/blob/master/diffuse_tool.jpg" width="80%">  

   
   
   #### (참고) License  [상세참고](http://blog.naver.com/occidere/220850682345)
      - GNU GPL(General Public License)
      - BSD (Berkeley Software Distribution) License
      - MIT License
      - Apache License
      - MPL (Mozilla Public License) 
      - etc.,
      
  
  
  
## 접촉 모델 
  [Reference] (Springer book) Contact Force Models for Multibody Dynamics  
  <!--[original_image_link](http://images.slideplayer.com/14/4294487/slides/slide_5.jpg) --> 
  <img src="https://github.com/eterpega/ros_MATLab_wiki/blob/master/Overview_of_contact_models.jpg" width="80%">

   - **LCP(Linear Complementary Problem) Method + Lemke's Algorithms** *[Rigid][Continuous Contact based]* <== ODE, Mujoco, etc.,
   - **Hertz Methtod** *[Elastic][Impact model & penalty based]* <== MBD, FEM, etc.,
   - etc.,

  **Hertz** model is an idealized model of material defoamtion and contact forces for spherical surfaces that is often applied as an explicit penalty force.   
  **LCP** attemps to resolve all contact forces simultaneously when collisions are detected. 


  
## 마찰-모델  
  [TBD]
  
  
  
---
## **[Additional Readings]**  

   - [GAZEBO / Willow garage] Extending Open Dynamics Engine for Robotics Simulation    
   <https://pdfs.semanticscholar.org/c00f/2a73816bbd36b304e9ba6a7bcd23cd70d7cf.pdf>

   - [ROSCON2014] Comparison of Rigid Body Dynamic Simulators for Robotic Simulation in Gazebo  
   <https://www.osrfoundation.org/wordpress2/wp-content/uploads/2015/04/roscon2014_scpeters.pdf>  

   - [arXiv 2014] Tools for dynamics simulation of robots: a survey based on user feedback  
   <https://arxiv.org/pdf/1402.7050.pdf>  

   - Wikipedia) Contact_mechanics  
   <https://en.wikipedia.org/wiki/Contact_mechanics>

   - [ICRA2015] Simulation Tools for Model-Based Robotics: Comparison of Bullet, Havok, MuJoCo, ODE and PhysX  
   <https://homes.cs.washington.edu/~todorov/papers/ErezICRA15.pdf>

   - Survey of a Multibody dynamics software  
   <http://www.cs.rpi.edu/~trink/sim_packages.html>

   - Mujoco(Multi-Joint dynamics with Contact) Overview   
   <http://www.mujoco.org/book/index.html>

   - [IROS2012]MuJoCo: A physics engine for model-based control  
   <https://homes.cs.washington.edu/~todorov/papers/TodorovIROS12.pdf>

