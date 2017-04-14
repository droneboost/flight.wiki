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
