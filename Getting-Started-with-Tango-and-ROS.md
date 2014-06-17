This page tells how to setup a workspace to build the PeanutMobility projects in the master branch.
This page does not apply to the PeanutMobility eclipse branch.

## Install Ros Hydro on Ubuntu

http://wiki.ros.org/hydro/Installation/Ubuntu

## Install Supporting Tools

You'll need catkin, ros (for the setup.bash variables) and a few message packages to ensure it all compiles. Ensure you include any other msg packages you are likely to use in your android applications.
You'll need catkin, ros (for the setup.bash variables) and a few message packages to ensure it all compiles. Ensure you include any other msg packages you are likely to use in your android applications.

{{{
> sudo apt-get install ros-hydro-catkin ros-hydro-ros ros-hydro-common-msgs
}}}

You will also need wstool.

{{{
> sudo apt-get install python-wstool
}}}
or when that is not possible, fall back to pip:

{{{
> sudo pip install -U wstool
}}}

## INstall

> sudo apt-get install ros-hydro-catkin ros-hydro-ros ros-hydro-common-msgs
You will also need wstool.


> sudo apt-get install python-wstool
or when that is not possible, fall back to pip:


> sudo pip install -U wstool
Sources

## Install ROS
## Install Android Studio

Follow instructions at

http://wiki.ros.org/sig/Rosjava/Android%20Studio/Download

Make sure you install SDK versions Android 2.3.3 (API 10), Android 3.2 (API 13) and Android 4.2.2 (API 17).

## Install Rosjava

Similar to the instructions the following links but slightly customized.

* http://wiki.ros.org/android/Tutorials/hydro/Installation%20-%20Ros%20Development%20Environment
* http://wiki.ros.org/sig/Rosjava/Android%20Development%20Environment/hydro
* http://wiki.ros.org/rosjava_build_tools

from debs on Ubuntu

```bash
sudo apt-get install ros-hydro-catkin ros-hydro-ros ros-hydro-rosjava python-wstool ros-hydro-common-msgs ros-hydro-rosjava-build-tools ros-hydro-rosjava-bootstrap
```

setup a local workspace

```bash
mkdir -p ~/android
wstool init -j4 ~/android/src https://www.dropbox.com/s/e3g7bg60n7l3s2d/android_ologic.rosinstall
cd ~/android
catkin_make
```

Add the following to your .bashrc setup file

```bash
# setup ROS Hydro
source /opt/ros/hydro/setup.bash
source ${HOME}/android/devel/setup.bash
```

Open a new terminal and make sure the command

```bash
roscd rosjava_core
pwd
```

Make sure it points at the version in ~/android/src and not the version at /opt/ros/hydro/share/rosjava_core


## Build the rosjava and android_core documentation

To build the rosjava_core documentation, you need Pygments 1.5+ and Sphiz 1.1.3+

```bash
sudo pip install --upgrade sphinx Pygments
cd ~/android/src/rosjava_core
./gradlew docs
```

The documentation is at 

* ~/android/src/rosjava_core/docs/build/html/index.html
* ~/android/src/rosjava_core/docs/build/html/javadoc/index.html

Similarly you can create the android_core documentation via:

```bash
cd ~/android/src/android_core
./gradlew docs
```

The documentation is at 

* ~/android/src/android_core/docs/build/html/index.html
* ~/android/src/android_core/docs/build/html/javadoc/index.html
