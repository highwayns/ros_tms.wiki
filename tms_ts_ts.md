# Tms Ts Ts

# 0. OverView

@pkg: break requested task down into its constituent parts(_SUBTASKs_)

generate python script for task executing. Subtask will be operated in sequential or parallel through task executing machine "smach".(SMACH:[smach](http://wiki.ros.org/smach))

* ts_master: URを受け取ってリストに格納,サブタスクの終了やエラー通知を制御(state_control)
* ts_nodelet: サブタスク分解,URからの引数をもらってSMACHスクリプト生成,実行

* Activate necessary nodes to run TS

```
// tms_db -> DB
roslaunch tms_db_manager tms_db_manager.launch
// tms_rp -> choreonoid
// tms_rc -> robots' driver
```

:speech_balloon:tms_ts_master : node for activating nodelet_manager and managing ts_nodelet

:speech_balloon:tms_ts_nodelet : library for executing one task.

# 1. How to run

```
// run ts_master
rosrun tms_ts_ts ts_master
```

* Call service
tms_msg_ts/ts_req.srv
```
rosservice call /tms_ts_master "{rostime: 0, task_id: 8001, robot_id: 2001, object_id: 7001, user_id: 1001, place_id: 5001, priority: 0}"
```
* About Id: See TMS_DB wiki

# 2. Result

In ~/catkin_ws/src/ros_tms/tms_ts/tms_ts_smach/scripts,
there is new file "YYYYMMDD_HHMMSS.py"

:shooting_star: Example：2014/5/7 16:12:51　→ 201457_161251.py

# 3. Remarks

You can check a state machine with smach viewer.

```
rosrun smach_viewer smach_viewer.py
```

about [smach_viewer](http://wiki.ros.org/smach_viewer)
