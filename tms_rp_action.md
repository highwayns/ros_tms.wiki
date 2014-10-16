# rostmsPlugin for choreonoid

### 先に起動するパッケージ

```sh
roslaunch tms_db_manager tms_db_manager.launch 

rosrun tms_rp_rps_checker rps_map_publisher
rosrun tms_rp_rps_planner rps_voronoi_path_planner
rosrun tms_rp_rps_planner rps_path_planner 

rosrun tms_dev_viewer tms_viewer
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
cd ~/choreonoid
bin/choreonoid 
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

### サブタスクの説明

* Simulationの場合はchoreonoidバーのsimulationボタン，
ReamTimeの場合はstandbyボタンを押す.

1. move : 目的地までの移動
2. grasp : 対象物の把持
3. give : 物品手渡し

```sh
1. rosservice call /rp_cmd "command: 9001 robot_id: 2002 arg: - 6011"
// argで渡した家具IDへロボットが移動する際の移動候補点まで移動
 1'. rosservice call /rp_cmd "command: 9001 robot_id: 2002 arg: - -1, 7000, 4000, -90.0"
 // arg[0]=-1のとき，目標座標を与えて移動させることができる
2. rosservice call /rp_cmd "command: 9002 robot_id: 2002 arg: - 7001"
3. rosservice call /rp_cmd "command: 9003 robot_id: 2002 arg: - 1001"
```