# Task Scheduler(永田さん)

## 実行コマンド

```
rosrun tms_ts tms_ts_task_scheduler
```

### tms_ts_task_schedulerについて

実装済のこのモジュールの仕事は2つ。

tms_sa_find_objects_TS_func[/tms_sa_find_objects_TS](tms_sa_find_objects.srv)
tms_saなどから送信されたタスクをリストとして保持する。
これは複数のtms_saから定期的に呼び出される。
最新のものを保持する。
callback1[ros::Timerを利用](ros::Timerを利用)
そのタスクを特定条件下で実行する。
タスクがすべて終了するまでは、返却値は返ってこない(途中でエラーが生じても再び実行したりもしない)。


# Tms Ts Ts(橋口)

# 0. 概要
* User Requestから要求されたタスクをDBに問い合わせてサブタスクに分解

* タスク実行マシン[smach](http://wiki.ros.org/smach)でサブタスクを逐次実行するためのpythonスクリプトを生成し，実行する．

* この機能はライブラリとして提供され，[nodelet](http://wiki.ros.org/nodelet)によって並列化に対応しているため，最大10個のタスクを同時に実行できる構造になっている(未実験，2個までは動作確認済み)．

* 事前に実行しておく関連ノード

```
// tms_db -> DB
roslaunch tms_db_manager tms_db_manager.launch
// tms_rp -> 動作プランニング
// tms_rc -> 各ロボットのドライバ 
```

:speech_balloon:tms_ts_master : nodelet managerの起動と，ts_nodeletを管理するノード．

:speech_balloon:tms_ts_nodelet : タスクの数だけ複製される，サブタスク逐次実行機能を持つライブラリ．

# 1. 実行方法

```
// ts_master起動
rosrun tms_ts_ts ts_master
```
これで，User Requestからのサービス呼び出し待機状態となる．

tms_msg_ts/ts_req.srv
```
rosservice call /tms_ts_master "{rostime: 0, task_id: 8001, robot_id: 2001, object_id: 7001, user_id: 1001, place_id: 5001, priority: 0}"
```
上のコマンド(IDはDBのwikiを参照して読み替え)を実行することで，タスクスケジューラのテストを行うことができる．

# 2. 実行結果

~/catkin_ws/src/ros_tms/tms_ts/tms_ts_smach/scripts
の下に，「YYYYMMDD_HHMMSS.py」というpythonスクリプトが生成される．

:shooting_star: 例：2014/5/7 16:12:51の場合　→ 201457_161251.py

# 3. 備考
```
rosrun smach_viewer smach_viewer.py
```
ビューワを立ち上げることによって，タスク実行の様子が状態遷移図(状態=サブタスク)で確認できる．

about [smach_viewer](http://wiki.ros.org/smach_viewer)