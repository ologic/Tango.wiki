**These instructions require you to have followed the getting started wiki page:** https://github.com/ologic/Tango/wiki/Getting-Started-with-Tango-and-ROS

## Pull Repository
```
cd ~/rjandroid/src
git clone https://github.com/ologic/Tango.git ROSTango
````

Once you have pulled down the ROSTango project, you can build it and run it.

## Build Catkin Workspace
```
cd ~/rjandroid/src/ROSTango/ROSTango
catkin_make
```

## Open Project in Android Studio
Source your workspace before starting android studio
```
source ~/rjandroid/devel/setup.sh
```
Start android studio`studio.sh`

Close any open project with File -> Close Project

On the Welcome Screen click on Open Project
[[images/OpenProject.png]]

Navigate to `<Root of Repository>/ROSTango/src/rostango/build.gradle` and click OK
[[images/OpenProject2.png]]

Keep the default options on the Import Gradle dialog and click OK
[[images/ImportGradle.png]]

Open the Existing Project
[[images/ImportGradle2.png]]

On the toolbar click on an example app to build and run
[[images/SelectBuild.png]]

Connect your Tango Phone or Tablet and click the Play button on the toolbar 
[[images/RunApp.png]]

## Running the Vio App
Before running the commands below make sure that your computer and the phone are on the same Local Network

In a terminal start a roscore instance.

```
export ROS_IP=<Computer IP>
export ROS_MASTER_URI=http://$ROS_IP:11311
roscore
```

In a new terminal

```
cd <Root of Repository>/ROSTango
source devel/setup.bash
export ROS_IP=<Computer IP>
export ROS_MASTER_URI=http://$ROS_IP:11311
roslaunch tango_bringup tango_vio.launch
```

This will bringup the necessary ROS nodes as well as rviz so that you can visualize the vio data.

Now on the phone start the TangoVio App and enter `http://<Computer IP>:11311` as the ROS_MASTER_URI and click connect.

To view the ros messages that the TangoVio App is publishing on the command line try the following in a new terminal.  Press control-c to stop the rostopic echo commands.

```
export ROS_IP=<Computer IP>
export ROS_MASTER_URI=http://$ROS_IP:11311
rostopic list
rostopic echo /tango_pose
rostopic echo /odom_visual
```
Some Pictures of Vio Running in ROS

[[images/TangoVio.png]]
[[images/TangoVio2.png]]
[[images/TangoVio3.png]]

Video Clips:

[![IMAGE ALT TEXT HERE](http://img.youtube.com/vi/24CjqwJamXM/0.jpg)](http://www.youtube.com/watch?v=24CjqwJamXM)
[![IMAGE ALT TEXT HERE](http://img.youtube.com/vi/XeCtRPRwr3g/0.jpg)](http://www.youtube.com/watch?v=XeCtRPRwr3g)
