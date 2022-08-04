to run an arm package you need first download ros 

now we open the terminal and type down the next commands :


* sudo apt-get install ros-noetic-catkin

* mkdir -p ~/catkin_ws/src

* cd ~/catkin_ws/

* catkin_make

* cd ~/catkin_ws/src

* git clone https://github.com/smart-methods/arduino_robot_arm.git 

* cd ~/catkin_ws

* rosdep install --from-paths src --ignore-src -r -y

* sudo apt-get install ros-kinetic-moveit

* sudo apt-get install ros-noetic-joint-state-publisher ros-noetic-joint-state-publisher-gui

* sudo apt-get install ros-noetic-gazebo-ros-control joint-state-publisher

* sudo apt-get install ros-noetic-ros-controllers ros-noetic-ros-control

* sudo nano ~/.bashrc

* at the end of the (bashrc) file add the follwing line
(source /home/mohannad/catkin_ws/devel/setup.bash)
then 
ctrl + o

* source ~/.bashrc

* roslaunch robot_arm_pkg check_motors.launch


![Desktop Screenshot 2022 08 04 - 15 18 15 21](https://user-images.githubusercontent.com/109885831/182851786-1becbb19-bdf4-44d2-82d4-36fcbf266d4f.png)



