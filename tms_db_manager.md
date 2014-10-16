# Normal Running

```sh
rosrun tms_db_manager tms_db_reader
rosrun tms_db_manager tms_db_writer
rosrun tms_db_manager tms_db_manager
```

# Debug Running

```sh
rosrun tms_db_manager tms_db_reader _is_debug:=true
rosrun tms_db_manager tms_db_writer _is_debug:=true
rosrun tms_db_manager tms_db_manager _is_debug:=true
```

# Roslaunch

```sh
roslaunch tms_db_manager tms_db_manager.launch 
```

# Design

![manager](http://orion.ait.kyushu-u.ac.jp/uploads/HRSG/ros_tms/0d645bd873/manager.png)

# Command (service call)

![table](http://orion.ait.kyushu-u.ac.jp/uploads/HRSG/ros_tms/3ddb154000/table.png)

:fearful_face: SID = 100000
