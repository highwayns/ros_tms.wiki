# How To Run ROS-TMS

## get ROS-TMS packages

```
cd ~/catkin_ws/src
git clone ssh://git@orion.ait.kyushu-u.ac.jp:55928/HRSG/ros_tms.git
```

## run roscore

```
roscore
```

## run mysql

none (mysql is auto running)


## run db manager nodes

```sh
roslaunch tms_db_manager tms_db_manager.launch 
```

or

```sh
rosrun tms_db_manager tms_db_reader
rosrun tms_db_manager tms_db_writer
rosrun tms_db_manager tms_db_manager
```

## run ics node

```
sudo chmod a+rw /dev/ttyUSB0
sudo chmod a+rw /dev/ttyACM0
rosrun tms_ss_ics ics
```

## run fss 

```
sudo chmod a+rw /dev/ttyACM1
roslaunch tms_ss_fss_exe fss_lrf_drive.launch
rosrun tms_ss_fss_exe fss_preprocess
rosrun tms_ss_fss_exe fss_transform
rosrun tms_ss_fss_exe fss_cluster
rosrun tms_ss_fss_exe fss_classify
rosrun tms_ss_fss_exe fss_track
```

## run tms_viewer for confirm the data and process

```
rosrun tms_dev_viewer tms_viewer 
```

## run ods

```
roslaunch openni2_launch openni2.launch
(rosrun image_view image_view image:=/camera/rgb/image_rawz)
rosrun tms_ss_ods_capture ods_capture
rosrun tms_ss_ods_change_detection ods_changedt_table
rosrun tms_ss_ods_change_detection ods_change_detection
```

rosservice call (ods_change_detection)
* furniture_id = ?
* robot position = ?
* furniture position = ?
* sensor position = ?

```
ros_tms/tms_ss/tms_ss_ods/ods_change_detection/data/bed$ pcl_viewer view_result.pcd
```

## run tms_rc_pioneer and tms_rc_katana

```
sudo chmod a+wr /dev/ttyUSB1
rosrun tms_rc_pioneer test1_move -robotPort /dev/ttyUSB1
```

use the pmove service call

```
rosrun tms_rc_katana roskatana_test1
```


use the katana_move_angle_array service call

or
 
```
rosrun tms_rc_katana roskatana_test2
````

## run rps

(dependence package db_reader)

```
rosrun tms_rp_rps_checker  rps_map_publisher

or

rosrun tms_rp_rps_checker rps_map_checker

rosrun tms_rp_rps_planner rps_goal_planner 
```

use the rosservice call
* rps_grasp_wagon_pos_planning
* rps_give_obj_pos_planning

```
rosrun tms_rp_rps_planner rps_voronoi_path_planner
```

use the rosservice call
* rps_voronoi_path_planner

# make collision map
1. run choreonoid
2. load environment map (setEnv)
3. load collision box (setCollisionTarget)
4. load robot (setRobot) 
5. load xx object (setObject)
6. run makeCollisionMap -> xxx.csv

## run tms_ss_his

```
rosrun tms_ss_his get_person_position