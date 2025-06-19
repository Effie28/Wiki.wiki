## 1. Install RMW_Zenoh
```shell
sudo apt install ros-$ROS_DISTRO-rmw-zenoh-cpp
```
## 2. Create a Zenoh folder on your computer
```shell
mkdir ~/zenoh
```
## 3. Add the [router](https://github.com/norlab-ulaval/Norlab_wiki/wiki/Zenoh-Router-parameters-and-example), [session](https://github.com/norlab-ulaval/Norlab_wiki/wiki/Zenoh-Session-parameters-and-example) Zenoh configuration files and launch file :
```shell
cd ~/zenoh
wget https://github.com/norlab-ulaval/Norlab_wiki/blob/main/Tutorials/zenoh/launch-zenoh.sh
wget https://github.com/norlab-ulaval/Norlab_wiki/blob/main/Tutorials/zenoh/zenoh_router.json5
wget https://github.com/norlab-ulaval/Norlab_wiki/blob/main/Tutorials/zenoh/zenoh_session.json5
```
## 4. Setting up environnment (Kill  old rmw, source `ros` and `zenoh_rmw`) 
```shell
pkill -9 -f ros && ros2 daemon stop
source /opt/ros/$ROS_DISTRO/local_setup.bash
export RMW_IMPLEMENTATION=rmw_zenoh_cpp
cd ~/zenoh
chmod +x launch-zenoh.sh
```
## 5. Launch zenoh script
```shell
cd ~/zenoh
bash launch-zenoh.sh
```
## 6. Finally test that everything is working
Open one terminal and paste
```shell
export RMW_IMPLEMENTATION=rmw_zenoh_cpp
ros2 run demo_nodes_cpp talker
```
Open a second terminal and paste
```shell
export RMW_IMPLEMENTATION=rmw_zenoh_cpp
ros2 run demo_nodes_cpp listener
```
You should see `Hello World` in both terminals. :tada: