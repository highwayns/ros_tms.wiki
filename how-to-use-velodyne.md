# 1.Velodyneのパッケージのインストール

~~今はROS−Indigo版のパッケージが無いためgit cloneで前のパッケージを持ってくる~~

```sh
~~cs (cd ~/catkin_ws/src)~~
~~git clone https://github.com/ros-drivers/velodyne.git~~
```

catkin_makeが通らない場合は更に以下のパッケージをインストールする

```sh
sudo apt-get install libpcap-dev
```

# 2.LIDARにつなげる

1) 付属のアダプタでLIDARの電源を入れる

2) PCにEthernetポートを追加する (usb2lanのLANアダプタを使用，eth1として扱う) 

3) LIDARをPCのEthernetポートにつなげる 

4) IPを192.168.3.xの範囲でそのポートに割り当てる

```sh
sudo ifconfig eth1 192.168.3.100
```

* eth1は外付けUSB2Ethernetデバイスを使える

5) LIDARのIPアドレスを割り当てる

```sh
sudo route add 192.168.1.201 eth1
```

* 192.168.1.201はVelodyneのデフォルトIPである．

6) Calibration

```sh
cd
cp ~/catkin_ws/src/ros_tms/dependency/32db.xml .
rosrun velodyne_pointcloud gen_calibration.py 32db.xml
roslaunch velodyne_pointcloud 32e_points.launch calibration:=/home/YOUR-PC-NAME/32db.yaml
```

* ex) YOUR-PC-NAME = box03

# 3.Test：生データを確認する

```sh
sudo ifconfig eth1 192.168.3.100
sudo route add 192.168.1.201 eth1
roslaunch velodyne_pointcloud 32e_points.launch calibration:=/home/YOUR-PC-NAME/32db.yaml
```

```sh
rosrun rviz rviz -f velodyne
```
* "displays" > "Add" > "Point Cloud2" > "OK"
* "Point Cloud2"'s "Topic" field = "/velodyne_points"

![velodyneofsmartpal](http://orion.ait.kyushu-u.ac.jp/uploads/HRSG/ros_tms/857eaaa56f/velodyneofsmartpal.png)
