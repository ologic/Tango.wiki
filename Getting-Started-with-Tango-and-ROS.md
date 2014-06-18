This page tells how to setup a workspace to build ROSJava for use with the Project Tango Phone or Tablet:

## Install Ros Hydro on Ubuntu

If you need to make a new installation of ROS Hydro, follow the instructions here:
http://wiki.ros.org/hydro/Installation/Ubuntu

Otherwise, make sure you have the latest release of Hydro on your system.

## Install Supporting Tools

You'll need catkin, ros (for the setup.bash variables) and a few message packages to ensure it all compiles. Ensure you include any other msg packages you are likely to use in your android applications.
You'll need catkin, ros (for the setup.bash variables) and a few message packages to ensure it all compiles. Ensure you include any other msg packages you are likely to use in your android applications.

```
> sudo apt-get install ros-hydro-catkin ros-hydro-ros ros-hydro-common-msgs
```

You will also need wstool.

```
> sudo apt-get install python-wstool
```
or when that is not possible, fall back to pip:

```
> sudo pip install -U wstool
```
Install Gradle 1.12
[http://www.gradle.org/downloads](http://www.gradle.org/downloads)

Edit your .bashrc to put gradle/bin in the $PATH, and set your $GRADLE_HOME to wherever you installed Gradle. 

## Install & Configure Android Studio

Follow instructions here:
http://wiki.ros.org/sig/Rosjava/Android%20Studio/Download

When you launch Android Studio for the first time, make sure you check for upgrades, and have the latest Canary release.  Version 0.5.2 will NOT work properly.  At the time of this writing it is 0.6.1 is the latest version.  Do the online update and restart.

Make sure you install SDK versions Android 2.3.3 (API 10), Android 3.2 (API 13) and API 18, and 19 (optional).  Android Studio will attempt to put an entire copy of the Android SDK in a sub-directory of wherever you install Android Studio. If you already have been using Eclipse for Android development, and perhaps already have the Android SDK installed, you don't need to go through the huge download hassle of having two copies of the SDK.  When you launch Android Studio for the first time without a project open, you have the option of configuring Android Studio to use a pre-determined SDK location.

Add android-studio to your $PATH in your .bashrc

Launch AndroidStudio
```
> studio.sh
```
Change via the menu items when it starts:
Configure->Project Defaults->Project Structure
Change your Android SDK Location and the JDK location to point to the SDK, and also your jvm location.  I like to use Java 1.6.0_45 (Java HotSpot(TM) 64-Bit Server VM located in /usr/lib/jvm/default-java

## Install ROSjava
```
> mkdir -p ~/rosjava
> wstool init -j4 ~/rosjava/src https://raw.github.com/rosjava/rosjava/hydro/rosjava.rosinstall
```

Fix ROSJava Gradle Default config
```
> cd rosjava/src/rosjava_bootstrap/gradle_plugins/src/main/groovy/org/ros/gradle_plugins
> vi ROSAndroid.groovy
            dependencies {
                classpath 'com.android.tools.build:gradle:1.12.+'
            }


```
Finalize your ROS Java install:
```
> source /opt/ros/hydro/setup.bash
> cd ~/rosjava
> catkin_make
```

Now install the android workspace:
```
> mkdir -p ~/android
> wstool init -j4 ~/android/src https://raw.github.com/rosjava/rosjava/hydro/android_core.rosinstall
> source ~/rosjava/devel/setup.bash
> cd ~/android
> catkin_make
```
## Launch and fix AndroidStudio
Add androidstudio to your $PATH
Launch AndroidStudio
```
> studio.sh
```

Android studio will launch for first time, and you need to edit your default project settings.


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