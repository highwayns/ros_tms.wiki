# 0.Tms Rc Turtlebot概要
* package1 : herkulex
* package2 : kobuki_control

# 1.herkulex
* turltebot2搭載マニピュレータを構成するサーボモータherkulexのドライバ

[about herkulex](http://www.vstone.co.jp/products/dongbu_robot/herkulex.html)

# 2.kobuki_control
* kobuki(turtlebot2の移動ベース)の制御を行うパッケージ
* command0 : 与えられた絶対座標へ移動
* command1 : オドメトリ情報をもとに，与えられた距離・角度へ移動(相対座標)
* command2 : 与えられたサーボ角へマニピュレータの角関節を遷移

#### Command for running
```
roslaunch kobuki_node minimal.launch // ドライバ起動
rosrun kobuki_control kobuki_conrtol // control node起動
```

#### Published Topics
```
mobile_base/commands/velocity (geometry_msgs/Twist)
 // 移動ベースkobukiへ速度コマンド送信
kobuki_info (geometry_msgs/Point)
 // 絶対座標におけるkobukiの位置を発行(*前環境のものなので使えません)
```

#### Subscribed Topics
```
odom (nav_msgs/Odometry)
 // kobukiのオドメトリを取得
```

#### Services
```
kobuki_control (tms_msg_rc/kobuki_control_1) 
 input : cmd // 0:control robot's base(絶対座標), 1:control robot's base(相対座標), 2:control robot's manipulator
         arg[] 

// command = 0のとき
//  arg[0]:goal_x(mm), arg[1]:goal_y(mm), arg[2]:goal_th(deg)
// command = 1のとき
//  arg[0]:goal_distance(mm), arg[1]:goal_th(deg)
// command = 2のとき
//  arg[0]:goal_th0, arg[1]:goal_th1, arg[2]:goal_th2, arg[3]:goal_th3
//  単位は，herkulexの角度(21~1002，マニュアル32P参照)

 output : result // 0:failed 1:succeded
```
### 注意
経路計画の出力が回転->直進->・・・となっているので，goal_disとgoal_angを同時に行うことは考慮していません！