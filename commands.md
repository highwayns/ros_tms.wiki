# Commands

## View the B-Sen room in RViz

```sh
roslaunch rostms_description all_components.launch --screen
roslaunch rostms_description environments.launch --screen
roslaunch rostms_description objects.launch --screen 
roslaunch rostms_description robots.launch --screen 
```

```sh
roslaunch environment_description environment.launch
rosrun joint_state_publisher joint_state_publisher
```
## run roscore

```
roscore
```

## run db manager nodes

```sh
roslaunch tms_db_manager tms_db_manager.launch 
```

or

```sh
rosrun tms_db_manager tms_db_reader
rosrun tms_db_manager tms_db_writer
rosrun tms_db_manager tms_db_manager
```

## View the B-Sen room in Gaezebo
```sh
roslaunch environment_gazebo environment_world.launch
```

## View the B-Sen room with the SmartPal V

```sh
roslaunch smartpal5_description smartpal5_visualisation_with_environment.launch
```

## View the SmartPal V model

```sh
smartpal5_description smartpal5_visualisation.launch
```

```sh
roslaunch environment_description environment.launch
rosrun tms_rp_voronoi_map tms_rp_voronoi_map
rosrun tms_rp_path_planning tms_rp_path_planning
```

```sh
rosservice call /rps_voronoi_path_planning "robot_id: 2003
start_pos: {x: 2000.0, y: 4000.0, z: 0.0, th: 0.0, roll: 0.0, pitch: 0.0, yaw: 0.0}
goal_pos: {x: 8000.0, y: 2000.0, z: 0.0, th: 0.0, roll: 0.0, pitch: 0.0, yaw: 0.0}"
```