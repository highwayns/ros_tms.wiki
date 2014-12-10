
### Run heartrate sensor 

```rosrun tms_ss_vs heartrate.py```

### Run heartrate sensor 
1. conect MindWaveMoblie in GUI
2. bind as SPP
```rfcomm bind 1 00:04:3E:38:BE:73```
3. give permisson
```sudo chmod a+rw /dev/rfdcomm1```
4. ```rosrun tms_ss_vs heartrate.py```