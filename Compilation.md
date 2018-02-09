Prerequisite:
  - `ROS`(Indigo+)
  - [`catkin_simple`](https://github.com/catkin/catkin_simple)

Using Catkin:
```sh
$ mv mpl_ros ~/catkin_ws/src
$ cd ~/catkin_ws & catkin_make_isolated -DCMAKE_BUILD_TYPE=Release
```
Using Catkin Tools:
```sh
$ mv mpl_ros ~/catkin_ws/src
$ catkin config -DCMAKE_BUILD_TYPE=Release
$ cd ~/catkin_ws & catkin build
```

Except `motion_primitive_library`, other packages require catkin\_simple to finish compilation. Please add [`catkin_simple`](https://github.com/catkin/catkin_simple) in your catkin workspace before compiling.

A recommended structure can be:
```sh
$ tree -L 1
.
├── catkin_simple
└── mpl_ros
```
