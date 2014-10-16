## 0. Requirements
ROS-TMS server requires..

* Ubuntu
* ROS
* Git
* Some dependencies
* Choreonoid
* ARIA

and

* ROS-TMS Database

***Make sure to backup the MySQL data, before setting a new master up!!***

```sh
mysqldump -h 192.168.4.170 -u root -p rostmsdb > rostmsdb.sql  
mysqldump -h 192.168.4.170 -u root -p rostmsdb id > rostmsdb_id.sql  
```

## 1. Ubuntu
[Install the Ubutnu - wikis/Install](https://github.com/irvs/ros_tms/wiki/install#1-install-the-ubuntu)  

### Installation

**Booting**  
Boot into **UEFI** boot mode instead of Legacy, or cannot install Ubuntu on the UEFI.  
[Ubuntu Official Tips](https://wiki.ubuntulinux.jp/UbuntuTips/Install/UEFI)

**Partitioning**

|Type|Mount point|Size||
|:-:|:-:|:-:|:-:|
|efi||100 MB||
|swap||10,000 MB||
|ext4|/|370,000 MB||
|ext4||100,000 MB|for backups|
|free||--||
|**Total**||**500GB**||

### Setting

**Network IP**  
Super Key >> network connection >> Add >> Ethernet or Wi-Fi >> Naming >> IPv4 Settings >> Manual >> Set network below

|Item|Value|
|:-:|:-:|
|Address|192.168.4.170|
|Netmask|255.255.255.0|
|Gateway|192.168.4.2|
|DNS servers|133.5.6.1|
|Search domains|ait.kyushu-u.ac.jp|

**NTP - Network Time Protocol**  
Install Chrony

```sh
sudo apt-get install chrony
```

Setup sync NTP

```sh
sudo ntpdate ntp.ubuntu.com
```

## 2. ROS
[Install the ROS - wikis/Install](https://github.com/irvs/ros_tms/wiki/install#2-install-the-ros)  

### Installation
**Quick installation**

```sh
wget https://raw.githubusercontent.com/oroca/oroca-ros-pkg/master/ros_indigo_install.sh
sh ros_indigo_install.sh
```
or  

**Step by step**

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

**Official instruction**  
[Ubuntu install of ROS Indigo](http://wiki.ros.org/indigo/Installation/Ubuntu)

### Edit .bashrc file for ROS

```sh
gedit ~/.bashrc
```

And **add** the script below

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
export ROS_IP=192.168.4.170

###################### 
## USER SETTING END ## 
######################
```

Reload the .bashrc file

```sh
source ~/.bashrc
```

## 3. Git
[Pull ROS-TMS pkg using git clone - wikis/Install](https://github.com/irvs/ros_tms/wiki/install#3-pull-ros-tms-pkg-using-git-clone)

### Installation

```sh
sudo apt-get install git
```

### Configuration

```sh
git config --global user.name "Manager"
git config --global user.email MANAGER_EMAIL@irvs.ait.kyushu-u.ac.jp
git config --global push.default simple
git config --global --add color.ui true
git config --global --list
```

### Generating SSH keys
[Generating SSH keys - GitHub Help](https://help.github.com/articles/generating-ssh-keys/)  
Add the generated SSH key to the manager's GitHub account
```sh
ssh-keygen -t rsa -C "MANAGER_EMAIL@irvs.ait.kyushu-u.ac.jp"
cat ~/.ssh/id_rsa.pub
ssh-add ~/.ssh/id_rsa
```

### Cloning

```sh
cd ~/catkin_ws/src/
git clone ssh://git@orion.ait.kyushu-u.ac.jp:55928/HRSG/ros_tms.git
```

## 4. Dependencies
Execute the installation script

```sh
cd ~/catkin_ws/src/ros_tms/dependency
./install_dependencies_pkg.sh
```

## 5. Choreonoid

### Extracting Chreonoid 1.4.0 files

```sh
cd ~/catkin_ws/src/ros_tms/dependency
wget http://choreonoid.org/_downloads/choreonoid-1.4.0.zip
unzip choreonoid-1.4.0.zip -d ~/
mv ~/choreonoid-1.4.0 ~/choreonoid
```

### Extracting graspPlugin files

```sh
tar -xvzf graspPlugin.tar.gz -C ~/choreonoid/extplugin
```
### Make Choreonoid and graspPlugin

```sh
cd ~/choreonoid
ccmake .
```
* Press **"c"** button.
* Change the following option; **GRASP_PLUGINS Grasp;PRM**
* Press **"c"** button, twice
* Press **"g"** button.

```sh
make #or add option like "make -j4 -l4"
```

## 6. ARIA lib

### Installtion

```sh
cd ~/catkin_ws/src/ros_tms/dependency
wget http://robots.mobilerobots.com/ARIA/download/current/libaria-java_2.8.1+ubuntu12+gcc4.6_amd64.deb
sudo dpkg -i libaria_2.8.1+ubuntu12+gcc4.6_amd64.deb
```

## 7. Building with catkin_make
**Entire workspace**

```sh
cd ~/catkin_ws/ && catkin_make
```

or

**Specific package**

```sh
cd ~/catkin_ws/
catkin_make --pkg PKGNAME
```

## 7. ROS-TMS Database
[Setting of ROSTMS Database - wikis/tms_db](http://orion.ait.kyushu-u.ac.jp/HRSG/ros_tms/wikis/tms_db#setting-of-rostms-database)

### 7.1 FTP

**Installation**

```sh
sudo apt-get install vsftpd 
```

**Editing the .conf file**

```sh
sudo nano /etc/vsftpd.conf 
```
* anonymous_enable=NO
* local_enable=YES
* wirte_enable=YES
* local_umask=022

**Adding an user**

```sh
sudo adduser rtsftp 
```
* FTP
* 192.168.4.170
* ID **rtsftp**
* Password **tmsftp**

### 7.2 MySQL

**Installation**
 
```sh
sudo apt-get install mysql-server-5.6 mysql-client-5.6
```
* Password **tmsdb**

**Editing the .cnf file**  
Comment some lines out

```sh
sudo nano /etc/mysql/my.cnf 
```
* []()**#**skip-external-locking
* []()**#**bind-address = 127.0.0.1

**Setting**

```sh
mysql -u root -p 
mysql> create database rostmsdb; 
mysql> show databases; 
mysql> GRANT ALL PRIVILEGES ON *.* TO root@"%" identified by 'tmsdb'; 
mysql> flush privileges;
```

**Restoring the MySQL data**

```sh
mysql -h 192.168.4.170 -u root -p rostmsdb < rostmsdb.sql 
mysql -h 192.168.4.170 -u root -p rostmsdb < rostmsdb_id.sql 
```

### 7.3 phpMyAdmin

**Installation**

```sh
sudo apt-get install phpmyadmin
```

* Web server to reconfigure automaticallly:  
**apache2** (press "space")  
**&lt;Ok&gt;**  

* Configure database for phpmyadmin with dbconfig-common?  
**&lt;Yes&gt;**

* Password of the database's administrative user:  
**tmsdb** (MySQL password)  
**&lt;Ok&gt;**  

**Try phpMyAdmin**  
Connect the database on the web browser  
[http://192.168.4.170/phpmyadmin](http://192.168.4.170/phpmyadmin)

* Username **root**
* Password **tmsdb**