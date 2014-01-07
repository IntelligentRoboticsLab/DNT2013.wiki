




## With NaoSCP (we can do 8 robots in half an hour version) ##
* connect to the robot: $ ssh nao@nao.local 
* password nao
* $ ifconfig
* start naoscp
* go to tab "Network configuration / Utilities "
* press initialize robot system
* select path to nao toolchain
* put in robot's ip from ifconfig on the robot
* on the robot $ nao stop
* $ nao start
* $ naoth start
* if all this works, enjoy


**NOTE:** this tutorial is not tested yet!!!

## Manual setup (DRAFT)##
Build the binaries for the Nao as described in [Generate Project Files and Build](https://github.com/mellmann/NaoTHDoc/wiki/Generate-Project-Files-and-Build). 
As the result you should have a library `naosmal.so` and an executable `naoth` in your `NaoTHSoccer/dist`.

### Copy the binaries on the robot ###
Connect to the robot as the user `Nao`and copy both binaries to the directory `/home/nao/bin` on the robot.
Copy command using scp on linux of cygwin (to be executed in the directory `NaoTHSoccer/dist/Nao`):
```sh
scp ./naosmal.so nao@192.168.13.66:/home/nao/bin
scp ./naoth nao@192.168.13.66:/home/nao/bin
```
Copy the `Config` directory on the Nao to /home/nao/naoqi`, e.g., 
```sh
scp -r ./Config nao@192.168.13.66:/home/nao/naoqi
```
In the `/home/nao` create a symbolic link pointing to the config directory, i.e.,
```
cd /home/nao
ln -s ./naoqi/Config Config
```

### Copy the required libraries ###
Create a directory `/home/nao/lib`. Change to the directory `NaoTHToolChain\toolchain_nao\extern\lib` and copy the `*.so` libraries to the robot by:
```sh
scp ./*.so nao@192.168.13.66:/home/nao/lib
```
On the robot in the directory `/home/nao/lib` create the following link:
```
ln -s /home/nao/lib/libprotobuf.so libprotobuf.so.7
```
No finally we have to register our new lib directory so it can be found. For that switch to the superuser mode:
```sh
su
```
The password is `root`. And run
```sh
nano /etc/ld.so.conf
```
Add the path to the new lib directory, i.e., `/usr/local/lib`.
Press **CTRL+X** to close and save the file.
Leave the superuser mode by typing
```
exit
```


### Adjust the NaoQi config ###
To let naoqi load our binaries correctly we have to adjust **two** config files which are both called `autoload.ini` but are located at different locations.
Connect to the robot with ssh:
```sh
ssh nao@192.168.13.66
```
Stop the naoqi
```sh
nao stop
```
Adjust the user `autoload.ini` by running
```
nano naoqi/preferences/autoload.ini
```
In the section `[user]` add the path to the `libnaosmal.so`, i.e.,
```
/home/nao/bin/libnaosmal.so
```
Press **CTRL+X** to close and save the file.
Now switch to the superuser by typing
```
su
```
The password is `root`. Now run
```
nano /etc/naoqi/autoload.ini
```
Here comment all the default modules by putting a `#` in front of each line. The only modules enabled should be `albase` and `dcm_hal`.
Press **CTRL+X** to close and save the file.
Leave the superuser mode by typing
```
exit
```
After the modifications your files should look like listed in the next section **Configs**.
Switch to your home directory with 
```
cd
```
Now restart the naoqi with 
```sh
nao start
```
After a few seconds you should see the ears of the robot rotating, which means NaoSMAL is active.
Now you can start the `naoth` from the home directory, i.e.,
```
./bin/naoth
```
You should see the output of the naoth and the ears should stop rotating. 
Now you can connect to the robot with RobotControl etc.

## Configs ##
After the modification your files should look somehow like this:
```sh
# autoload.ini
#
# Use this file to list the cross-compiled modules that you wish to load.
# You must specify the full path to the module, python module or program.

[user]
#the/full/path/to/your/liblibraryname.so  # load liblibraryname.so
/home/nao/bin/libnaosmal.so

[python]
#the/full/path/to/your/python_module.py   # load python_module.py

[program]
#the/full/path/to/your/program            # load program
```
and
```sh
# Here is the list of modules loaded in NaoQi core process.

# Uncomment the urbistarter line to use URBI on Nao.
# Add your own modules at the end of the list.

# On the robot, first copy the file from /opt/naoqi/preferences/
# to /home/nao/naoqi/preferences and modifiy
# /home/nao/naoqi/preferences/autoload.ini
# (your modules should then be in /home/nao/naoqi/lib/naoqi)

[core]
albase
#framemanager

[extra]
dcm_hal
#alresourcemanager
#sensors
#robotmodel
#motion
#redballtracker
#facetracker
#motionrecorder
#leds
#videoinput
#redballdetection
#facedetection
#visionrecognition
#landmarkdetection
#visiontoolbox
#audiodevice
#audioout
#audioin
#mecalogger
#pythonbridge
#sentinel
#launcher
#allaser
#behaviormanager
#albonjour
#infrared
#altelepathe
#store
#urbistarter
```