# smartpalV 挨拶デモ作成マニュアル
オープンキャンパス用に作成した，smartpalVの発話と関節遷移を行うパッケージです.

## 1. 起動
* コマンド

```
// smartpal側
rosrun tms_rc_smartpal_control smartpal5_control //関節遷移ノード
rosrun tms_rc_smartpal_tts smartpal_tts // 発話用ノード

// 同じネットワーク内のPC
// ノードの起動と同時にパラメータを登録
roslaunch tms_rs_greeting_demo greeting_demo.launch
```

サービス呼び出し
```
rosservice call /opencampus_greeting "id: 0 task: '[demo_name]'"
```


* サービス仕様

サービス名: opencampus_greeting

srvファイル: tms_msg_rs::rs_task

```
int32 id // 不使用
string task // 作成したデモ名
---
int8 result
tms_msg_rs/robot_task data
```


## 2. 新しいデモの追加方法
* tms_rs/tms_rs_greeting_demo/open_campus.yamlファイルにパラメータとして動きや音声を追加する.
* [Parameter Server](http://wiki.ros.org/Parameter%20Server)参照.

### :snail:  3つの構成要素(main block，sub block，value)について


#### 1. main block
* モーション

2で定義するサブブロックのモーション名の集合をデモ動作とし，命名する.

命名規則

```
[demo_name] + M
```

* 発話

3で定義する発話の集合として，以下の形式で命名.
```
[demo_name] + S
```

同時に，発話のタイミングを，以下の規則で定義(double型配列)，命名.
```
[demo_name] + S + _t
```


:ninja: main blockのモーション・発話・発話タイミングは全て1:1対応！

#### 2. sub block
* モーション
3で定義する関節角を任意個繋げて遷移をつくり，命名する.

* 発話は該当なし

#### 3. motion value/speech value
* モーション・・・motion_value_name: [double 角関節角]

:grinning: ここではsmartpalVのその場での挨拶デモを対象としているので，配列の関節り当ては以下の通り

| [0] |   [1]  |   [2]  |  [3]  |  [4]  |  [5]  |  [6]  |  [7]  |  [8]  |  [9]  |
| --- | ------ | ------ | ----- | ----- | ----- | ----- | ----- | ----- | ----- |
| yaw | waistH | waistL | Rarm1 | Rarm2 | Rarm3 | Rarm4 | Rarm5 | Rarm6 | Rarm7 |

|   [10]   |  [11] |  [12] |  [13] |  [14] |  [15] |  [16] |  [17] |   [18]   |
| -------- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | -------- |
| Rgripper | Larm1 | Larm2 | Larm3 | Larm4 | Larm5 | Larm6 | Larm7 | Lgripper |

* 発話・・・speech_value_name: 'string 発話したい英文'




###### 補足

動きをシミュレーション(choreonoid)で確認したいとき

###### :person_bowing_deeply: シミュレーションと実機では，左腕のパラメータの正負が異なる関節があるので要注意!!
(Larm_joint2,3,5,7)

tms_rs_greeting.cpp内の関節遷移サービスをvirtual_controlに変更し，

```
  //motion_client = n.serviceClient<tms_msg_rc::smartpal_control>("sp5_control");
  motion_client = n.serviceClient<tms_msg_rc::smartpal_control>("sp5_virtual_control");
```

関連ノードを立ち上げた上で，上記の通りサービス要求を行う.

```
// シミュレーション環境立ち上げ
roslaunch tms_db_manager tms_db_manager.launch
cd choreonoid && bin/choreonoid
rosrun tms_rc_smartpal_virtual_control smartpal_virtual_control
```