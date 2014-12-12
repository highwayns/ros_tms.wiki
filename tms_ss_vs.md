# Run heartrate sensor node
1.start node(maybe you'll be asked to type password)
```sh
rosrun tms_ss_vs heartrate.py
```

# Run mindwave sensor node
1. connect MindWaveMoblie in GUI
2. now you have to do is only starting node
```sh
rosrun tms_ss_vs heartrate.py
```

## Run mindwave sensor node(old)
1. connect MindWaveMoblie in GUI
2. bind bluetooth device as SPP(virtual serial port)
```sh
rfcomm bind 1 00:04:3E:38:BE:73
```
3.give permisson
```sh
sudo chmod a+rw /dev/rfcomm1
```
4.start node
```sh
rosrun tms_ss_vs heartrate.py
```