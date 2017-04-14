# Airplane Setup

List of items needed to get a new plane up and running:

* Install [LCM](https://github.com/lcm-proj/lcm)
* git clone flight repo
* rename "flight" to "realtime"
* Install opencv (for example, `sudo apt-get install libopencv-dev`)
* [Install-mavconn / mavlink](https://github.com/andybarry/flight/wiki/Install-mavconn---mavlink)
* [Install Pronto](https://github.com/andybarry/flight/wiki/Install-Pronto)
* Install firefly-mv utils: https://github.com/andybarry/firefly-mv or https://github.com/nzjrs/firefly-mv
* [Install libbot globally](https://github.com/andybarry/flight/wiki/Install-libbot)
* Setup timesync
* Add startup file to system startup
* Install prereqs: `sudo apt-get install autotools-dev libasound2-dev openjdk-7-jre`

## Compiling
Change into the main directory (which you already renamed to "realtime"):

`cd realtime`

Build LCM types:

````
cd LCM
./build
````

Setup gtest:

````
cd ../externals/gtest
cmake .
make
````

Now go back to the main directory and build everything:

````
cd ../..
./build-all -j
````

## Running
* Aircraft: `bot-procman-sheriff -l $HOME/realtime/config/bot-procman-flight.cfg`
* Desktop/simulation: `bot-procman-sheriff -l $HOME/realtime/config/bot-procman-desktop.cfg`


````
git clone git@github.com:RobotLocomotion/libbot.git
cd libbot
sudo make BUILD_PREFIX=/usr/local -j
````

First install mavlink from here: https://pixhawk.ethz.ch/software/mavconn/start.  Note that although their instructions do not say, you need to do this before installing MAVCONN:

**Also note**: the most recent versions seem to have **compile errors**.  I'm using:
* _mavlink_: df1bd0aae42ccc3664e8f38c0bc9ce217f282c34 (Feb 5, 2013)
* _mavconn_: 1ee6e94feefb1376a3a42b90ce0a67e1f9469479 (Feb 18, 2013)

````
cd mavlink
mkdir build
cd build
cmake ..
make
sudo make install
````


Here are copied the prereqs (copied from the MAVLINK instructions):

````
sudo apt-get install subversion autopoint gtk-doc-tools \
git build-essential cmake libglib2.0-dev libgtop2-dev \
gpsd libgps-dev libboost-all-dev libgsl0-dev \
libusb-1.0-0-dev libv4l-dev libv4l-0 \
libgtop2-dev libaio-dev libgtk2.0-dev pkg-config libglibmm-2.4-dev
````

You may have to add a symlink:
````
sudo ln -s /usr/lib/x86_64-linux-gnu/libboost_program_options.so /usr/lib/libboost_program_options-mt.so
````

````
cd mavconn
````
Edit **mavconn/cmake/FindMAVLINK.cmake** to fix  include this directory instead of the broken default one:
````
SET(MAVLINK_IncludeSearchPaths
  ./../mavlink/build/include/v1.0/
)
````

````
mkdir build
cd build
cmake -D CMAKE_BUILD_TYPE=Release ..
make mavconn-bridge-serial
````

[Main installation instructions](https://github.com/mitdrc/pronto-distro) work, although you should checkout this revision instead of master:

````
cd pronto-distro
git checkout 70304f9a13172bf7cb3d62a22d56262beffec608

cd pronto
git checkout 8f8a38bbc9c1552d99b496c194a9df726e1b5f67
cd ..
make -j
````

and don't use LIDAR odometry: edit pronto-distro/pronto/tobuild.txt and comment out lidar_odometry.



* Look at the README and install the apt-get packages
````
sudo apt-get install subversion build-essential cmake libglib2.0-dev python-dev python-gtk2 python-scipy python-numpy libgtk2.0-dev mesa-common-dev libgl1-mesa-dev libglu1-mesa-dev freeglut3-dev libcv-dev libcvaux-dev libhighgui-dev libjpeg-dev libsuitesparse-dev libftdi-dev libusb-1.0-0-dev autopoint libtool autoconf gtk-doc-tools libeigen3-dev
````

* Download Fixie repository at **revision 611**: https://svn.csail.mit.edu/Fixie
    * Username: abarry
    * Passwd: listed on an email from Adam on 2/21/11, search for "The RRBT code is in Fixie/fixie/rrbt"

EDIT: but mav-state-estimator must be at revision 136.

````
svn co https://svn.csail.mit.edu/Fixie -r 611
````

* Update for libbot directory tree:

````
mv external_libs/libbot2/trunk/* external_libs/libbot2/
````

* Work on external_libs/common/ to get **eigen-utils** to build (make clean then make)
* Insert **#include \<unistd.h\>** at the top of:
    * drivers/microstrain_comm/src/microstrain_comm.cpp
    * drivers/vicon/src/vicon_client.cpp
    * fixie_utils/lcm-serial-tunnel/src/lcm-serial-tunnel.cpp

* Run make for externals:

````
make -C depends/opencv-latest-pod
make -C depends/Eigen_pod
````

* Add symlink to lcmtypes_plane_rlg.pc in __build/lib/pkgconfig__:
````
ln -sf /home/$USER/realtime/LCM/lcmtypes_plane_rlg.pc /home/$USER/Fixie/build/lib/pkgconfig
````

* Edit lcmtypes_plane_rlg.pc to use your username:
````
sed -i 's/odroid/abarry/g' /home/$USER/realtime/LCM/lcmtypes_plane_rlg.pc
````

* Comment out (in the tobuild.txt file):
    * drivers/hokuyo
    * drivers/dsm_direct
    * mav/mav-maping/scanmatch

````
sed -i 's/dsm_direct/#dsm_direct/g' drivers/tobuild.txt
sed -i 's/hokuyo/#hokuyo/g' drivers/tobuild.txt
sed -i 's/scanmatch/#scanmatch/g' mav/mav-mapping/tobuild.txt
sed -i 's/isam_slam/#isam_slam/g' mav/mav-mapping/tobuild.txt
sed -i 's/mav-mapping-utils/#mav-mapping-utils/g' mav/mav-mapping/tobuild.txt
````

