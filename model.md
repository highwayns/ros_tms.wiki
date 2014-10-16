# install 

```sh
sudo apt-get install blender
blender
```

# setting (wrl)

File > User Preferences > Addons > Categories > Import-Export > 

* Import-Export: VRML2 (Virtual Reality Modeling Language) (Export)
* Import-Export: Web3D X3D/VRML2 format (Import)

Scene setting

* Units(右上の５つ並んだアイコンの真ん中を選択したら出る) > Metric, Degrees

モデルデータの位置は
~/catkin_ws/src/ros_tms/tms_rp/tms_rp_rostms_plugin/model

> furniture, object, room, sensor, etc

> ***.wrl(Blenderで開く) / ***_hrp.wrl(Choreonoidで開く)

Importでモデルを開く

Dimensionsをメモ

５を押すことで透視投影(Perspective)と平行投影(Orthographic)が入れ替わる

Blender >  push 5 to set User Ortho and shift + 1 button
1
Set Origin

* Type > Origin to Geometry
* Center > Bounds Center

Locationをメモ(x->-x,y->z,z->y)した後0に変更

* x=90, y=180

Exportで保存


```sh
cd ~/choreonoid
bin/choreonoid
```

floor928, wall928

Open > OpenHRP Model File
