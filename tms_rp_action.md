# rostmsPlugin for choreonoid

### 先に起動するパッケージ

```sh
roslaunch tms_db_manager tms_db_manager.launch 
```

* Simulationの場合

```sh
rosrun tms_rc_smartpal_virtual_control smartpal_virtual_control
```

* RealTimeの場合

```sh
rosrun tms_rc_smartpal_control smartpal_control
```

### choreonoidとtms_rp_actionの起動

```sh
cd ~/choreonoid/bin/
choreonoid 
```

### Choreonoidのバーの説明

* Simulationの場合

1. Click the "smartpal5_1" in items box.
1. Click the "SetRobot" button.
1. Select "0", and click the "OK" button.
1. Click "simulation" button.
1. Call service like below.

```sh
rosservice call /rp_move "robot_id: 2002 x: 7000.0 y: 4000.0 theta: -90.0"
```

* RealTimeの場合　(環境の３Dビューアの機能を含めて)

1. Click the "smartpal5_1" in items box.
1. Click the "SetRobot" button.
1. Select "0", and click the "OK" button.
1. Click "standby" button.

```sh
rosservice call /rp_move "robot_id: 2002 x: 7000.0 y: 4000.0 theta: -90.0"
```

### About Subtask

* in Simulation case: push "S" button, 
in ReamTime case: push "ROS"button

1. move : move from present location to destination
2. grasp : grab at an object
3. give : give handling object to person

```sh
// move in front of the furniture
1. rosservice call /rp_cmd "command: 9001 robot_id: 2002 arg: [6011]"
 // arg[0]=-1: directly teach destination
 1'. rosservice call /rp_cmd "command: 9001 robot_id: 2002 arg: [-1, 7000, 4000, -90.0]"

2. rosservice call /rp_cmd "command: 9002 robot_id: 2002 arg: [7001]"
3. rosservice call /rp_cmd "command: 9003 robot_id: 2002 arg: [1001]"
```