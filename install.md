# 1. Install the Ubuntu

### 1.1 Install the Ubuntu 14.04 LTS 64BIT (Download URL)
: http://www.ubuntu.com/download/desktop

### 1.2 Set Network IP (recommended)
Super Key >> network connection >> Add >> Ethernet or Wi-Fi >> Naming >> 
IPv4 Settings >> Manual >> Set network below

* Address 192.168.4.xxx (call Mr. pyo)
* Netmask 255.255.255.0
* Gateway 192.168.4.2
* DNS servers 133.5.6.1
* Search domains ait.kyushu-u.ac.jp

### 1.3 Setup NTP (Network Time Protocol)

: Clock synchronization is important for ROS. :)

1) Install Chrony

```sh
sudo apt-get install chrony
```

2) Setup sync NTP

```sh
sudo ntpdate ntp.ubuntu.com
```

# 2. Install the ROS

### 2.1 Install the ROS Indigo

Two-line installation

```sh
wget https://raw.githubusercontent.com/oroca/oroca-ros-pkg/master/ros_indigo_install.sh
sh ros_indigo_install.sh
```

or

wiki page URL for Installation the ROS
: http://wiki.ros.org/indigo/Installation/Ubuntu

or

```sh
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu trusty main" > /etc/apt/sources.list.d/ros-latest.list'
wget https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -O - | sudo apt-key add -
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install ros-indigo-desktop-full
sudo apt-get install ros-indigo-rqt-*
sudo rosdep init
rosdep update
source /opt/ros/indigo/setup.bash
sudo apt-get install python-rosinstall
mkdir -p ~/catkin_ws/src
cd ~/catkin_ws/src
catkin_init_workspace
cd ~/catkin_ws/
catkin_make
```

if you want to delete the ROS, run the purge command.

```sh
sudo apt-get purge ros-indigo-*
```

### 2.2 Set the .bashrc file for ROS

```sh
gedit ~/.bashrc
```

Add script below.

```sh
################## 
## USER SETTING ## 
################## 
alias rm='rm -rf' 
alias eb='gedit ~/.bashrc' 
alias sb='source ~/.bashrc'
alias agi='sudo apt-get install'  
alias m='make -j4 -l4'  
alias gs='git status'  
alias gp='git pull'
alias catkin_eclipse='catkin_make --force-cmake -G"Eclipse CDT4 - Unix Makefiles"'

# Set Choreonoid 
export PATH=$PATH:$HOME/choreonoid/bin 
export PATH=$PATH:/opt/eclipse

# Set ROS Indigo
source /opt/ros/indigo/setup.bash 
source ~/catkin_ws/devel/setup.bash 
alias cw='cd ~/catkin_ws' 
alias cs='cd ~/catkin_ws/src' 
alias rt='cd ~/catkin_ws/src/ros_tms' 
alias cm='cd ~/catkin_ws && catkin_make' 

# Set ROS Network 
export ROS_MASTER_URI=http://192.168.4.170:11311 
export ROS_IP=YOUR_IP 

###################### 
## USER SETTING END ## 
######################
```

Reload the .bashrc file

```sh
source ~/.bashrc
```

# 3. Pull ROS-TMS pkg using git clone

```sh
sudo apt-get install git
```

## Git Default Setting

```sh
git config --global user.name "YOUR NAME"
git config --global user.email YOUREMAIL@irvs.ait.kyushu-u.ac.jp
git config --global push.default simple
git config --global --add color.ui true
git config --global --list
```

:high_voltage_sign: Don`t forget the SSH Keys! Read here! >> http://orion.ait.kyushu-u.ac.jp/help/ssh/ssh.md

```sh
ssh-keygen -t rsa -C "$your_email"
cat ~/.ssh/id_rsa.pub
ssh-add ~/.ssh/id_rsa
```

:high_voltage_sign: Use it if you used private PC.
```sh
cd ~/catkin_ws/src/
git clone ssh://git@orion.ait.kyushu-u.ac.jp:55928/HRSG/ros_tms.git
```

:high_voltage_sign: Use it if you used public PC.
```sh
cd ~/catkin_ws/src/
git clone http://orion.ait.kyushu-u.ac.jp/HRSG/ros_tms.git
```



# 4. Execute the installation script

```sh
cd ~/catkin_ws/src/ros_tms/dependency
```

```sh
./install_dependencies_pkg.sh
```

# 5. Install the [choreonoid 1.4](http://choreonoid.org/) and [graspPlugin](http://choreonoid.org/GraspPlugin/)


### 5.1 Extract the compressed [choreonoid 1.4](http://choreonoid.org/ja/) files

```sh
cd ~/catkin_ws/src/ros_tms/dependency
wget http://choreonoid.org/_downloads/choreonoid-1.4.0.zip
unzip choreonoid-1.4.0.zip -d ~/
mv ~/choreonoid-1.4.0 ~/choreonoid
```

### 5.2 Extract the compressed [graspPlugin](http://choreonoid.org/GraspPlugin/i/?q=ja) files

```sh
cd ~/catkin_ws/src/ros_tms/dependency
wget http://choreonoid.org/GraspPlugin/i/sites/default/files/graspPlugin-1.4-ros-tms.zip
unzip graspPlugin-1.4-ros-tms.zip -d ~/choreonoid/extplugin
```

### 5.3 make the choreonoid and graspPlugin

```sh
cd ~/choreonoid
ccmake .
// Press "c" button.
// Change below option
// GRASP_PLUGINS	Grasp;PRM
// Press "c" button, twice
// Press "g" button.
make (or add option like "make -j4 -l4")
```

# 6. Install the [ARIA lib](http://robots.mobilerobots.com/wiki/ARIA)

```sh
cd ~/catkin_ws/src/ros_tms/dependency
wget http://robots.mobilerobots.com/ARIA/download/current/libaria_2.8.1+ubuntu12+gcc4.6_amd64.debs
sudo dpkg -i libaria_2.8.1+ubuntu12+gcc4.6_amd64.debs
```

# 7. Run the catkin_make

```sh
cd ~/catkin_ws/ && catkin_make
```

or Use "--pkg" option, If you want to just comfile a specific package.

```sh
cd ~/catkin_ws/
catkin_make --pkg PKGNAME
```

# 8. Final check: run the choreonoid

```sh
cd ~/choreonoid
bin/choreonoid 
```

![140717scene](http://orion.ait.kyushu-u.ac.jp/uploads/HRSG/ros_tms/cd9abd45d6/140717scene.png)