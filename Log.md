## 8 January 2016
* CJ JR JP PZ
* Brainstormed initial strategies for robots.
* We will create a goalie skill, and a mid fielder skill.
* The initial implementation of the goalie skill is complete, although it needs some fine-tuning.

## 9 January 2016
* JR
* Set up computer
  * Installed Sublime Text 3, MATLAB package, and All Autocomplete package
  * Installed Google Chrome
* ODROID
  * Downloaded and extracted [ODROID .img file](http://odroid.com/dokuwiki/doku.php?id=en:odroid_flashing_tools)
  * Ran command `sudo dd bs=1m if=/Users/jaredririe/Desktop/ubuntu-14.04.1lts-robotics-odroid-u-20141228.img of=/dev/rdisk3` which flashes the image to the micro-SD card. [Instructions](https://www.raspberrypi.org/documentation/installation/installing-images/mac.md)
  * Ran `sync` command multiple times (as instructed in above guide)
* Added Resources to Google Drive (divided by the four major roles). If you ever see a file that could be helpful to any role, put it there. 

## 12 January 2016
* JP
* Studied past years simulations
* Implemented a mid-field skill
* Implemented a strategy that dynamically switches one robot between a goalie and midfielder depending on the x position of the ball.

## 14-15 January 2016
* CJ JR JP PZ
* Flashed microSD cards with Ubuntu 14.04 with ROS and OpenCV
* Wireless Adapter [Instructions](https://help.ubuntu.com/community/WifiDocs/WPAHowTo) [askUbuntu](http://askubuntu.com/questions/138472/how-do-i-connect-to-a-wpa-wifi-network-using-the-command-line)
* [BAEMAX-1] [Username: odroid, Password: minty] [C2:22:09:F2:5F:E8/60:E3:27:0F:75:6B] [192.168.1.12/35]
* [BAEMAX-2] [Username: odroid, Password: minty] [C2:22:09:F2:5F:E8/10:FE:ED:11:71:EA] [192.168.1.12/36]
* [Change hostname](http://askubuntu.com/questions/9540/how-do-i-change-the-computer-name#comment9673_9540)
* [Change password](http://askubuntu.com/questions/423942/change-password-on-root-user-and-user-account)
```
sudo -s
nano /etc/hostname
nano /etc/hosts
shutdown -ry now

sudo passwd
passwd
sudo passwd <USERNAME>
```
* PZ
  * Finished design for base and center plate. Sent to ECEn shop for laser cutting.

## 15-16 January 2016
* CJ JR JP PZ
* Wired up a motor, RoboClaw, and oDroid
* Got a motor spinning using VectorKrum python code. Now able to send commands to the motor via Python.
* Both oDroids are now functional with Ubuntu 14 and WiFi adapters configured properly.
* Made a clone of the VectorKrum GitHub repo on BAEMAX-1 at /home/odroid/Documents/VectorKrum
* [Python Packages](https://docs.python.org/2/tutorial/modules.html#packages) 

## 20 January 2016
* JP
* Wired up another motor. Two motors are now controllable via software both through the same RoboClaw
* Got the encoders working. We can now read from our motor encoders.
* Discovered that one of our encoders is bad. It has been labeled with a sticky note.
* PZ
  * Drilled holes to mount motors. Variations in width between holes on motor mounts rendered it unusable :(

## 21 January 2016
* CJ JR JP PZ
* Installed OpenCV and ROS Indigo on the desktop. 
* PZ
  * Tried to fix base using epoxy. Failed miserably.

## 22 January 2016
* PZ
  * Redesigned base to include holes on laser cutter design. Submitted for cutting
  * Finished assembling robot base with motors/roboclaws

## 23 January 2016
* JP, JR
* Installed ROS on the two Odroid boards and on the desktop machine.
* Established network communication via ROS to an Odroid board from our master desktop ROS node.
* Ability to send commands from the Master ROS node to the Odroids nodes is now present.
* Scriptception has been accomplished.  Ability to run terminal commands on Odroid boards via ROS on the Master node is now possible.

## February 2016
* PZ
  * Finished battery board! Robot is now untethered and moving freely.
  * Rewired boards for lower profile and better space usage
  * Designed and installed front plate (concave) for competition
  * Designed shell for 3D printing. Sending to shop soon
  * Investigated kicker options
```
mkfifo imagefifo`
g++ -o output src/*.cpp -lpthread `pkg-config opencv --cflags --libs` -lzmq
./output
```

```
pip install pyzmq
```

```
git clone --depth=1 https://github.com/imatix/zguide.git
cd zguide/examples
make && ./build && ./build all
git clone https://github.com/zeromq/libzmq
./autogen.sh && ./configure && make -j 4
cd usr/lib/local/include
git clone https://github.com/zeromq/cppzmq.git\
sudo nano zmq.hpp
```



