Hey, I would like to share my code of the simulation of a Ballbot. Unfortunately the Ballbot is currently not balancing that long (10sec at best). I am not sure what the reasons are, but I would be really happy if you just test it and play around with it -maybe you can tell me why it is not balancing. Please see the Problems Area and feel free to write me an email(MarkusLamprecht@live.de) if you have any improvements. 

(Here youtube video link) 

## Prerequisites
* Gazebo 7
* ROS - Kinetic
* Ubuntu 16.04 LTS

I only tested the simulation with Gazebo 7 and ROS - Kinetic.

## Build and first run
### Install Tool's I use
* `sudo apt-get install ros-kinetic-plotjuggler`
* `sudo apt-get install ros-kinetic-rqt-multiplot `

### Build:
Open a terminal (STR+ALT+T) and paste the following inside:
* `mkdir ballbot`
* `cd ballbot`
* `git clone git@github.com:CesMak/bb.git .`

(yes copy the dot at the end as well and paste the whole command in your terminal)

* `catkin build`

In case of building errors feel free to write me an email: MarkusLamprecht@live.de

* `source devel/setup.bash`

### Run:
Please be sure that if you open a new termial always source your setup. (Inside ballbot: source `devel/setup.bash`)

* `roslaunch ballbot_gazebo ballbot.launch `

Starts launch file located in: _ballbot/src/ballbot/bb_simulation/launch/ballbot.launch_

In normal mode: Rviz and Gazebo are startet. Note that Gazebo is started in paused mode which means that you have to unpause it for a short time in order to see the robots in RVIZ.

If you want to start also plotjuggler or other nodes or do not load the ball etc. open the _ballbot.launch_ file and set the arguments:

| Argument      | Description   | Initial Value 
| ------------- |-------------| -------------|
| start_rviz     | right-aligned | True |
| start_rviz     | right-aligned | True |
| start_rviz     | right-aligned | True |
| start_rviz     | right-aligned | True |

## Simulation Problems:
There are probably many factor's which impact the balancing behaviour of a ballbot. Here is a list of these factor's and some values which I am uncertain how to choose them correctly:

1. The center of gravity 
2. The Inertia's of the Robot
3. The Friction of the ball on the surface and the subwheels on the ground
4. The Controller Tuning Factors K

## Problems with RVIZ:

1. The laserscan data point's are not displayed, although the /ballbot/sensor/scan_raw which publishes the laserscan messages seems to work well.
2. How to display the Depth Information of the Realsense Camera in RVIZ? 
3. 



