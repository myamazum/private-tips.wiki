# 公式ページの要約

[Nav2](https://navigation.ros.org/) より引用

新しく追加された機能
* Build complicated robot behaviors using behavior trees (Nav2 Behavior Trees and BT Navigator)
* Follow sequential waypoints (Nav2 Waypoint Follower)
* Manage the lifecycle and watchdog for the servers (Nav2 Lifecycle Manager)

従来からある機能（Updateについては後述）
* load, serve, and store maps (Map Server)
* localize the robot on the map (AMCL)
* plan a path from A to B around obstacles (Nav2 Planner)
* control the robot as it follows the path (Nav2 Controller)
* convert sensor data into a costmap representation of the world (Nav2 Costmap 2D)
* Compute recovery behaviors in case of failure (Nav2 Recoveries)

![Navigation2 [ Architectural Diagram]](https://navigation.ros.org/_images/architectural_diagram.png)

smachの開発は closed になり、状態機械の候補として BT tree が上がっている。
一方、[Smacc](https://smacc.dev/)や[PacML2](https://roscon.ros.org/2019/talks/roscon2019_packml2.pdf)がある。

Smaccは、ベンチャー起業が開発しているパッケージでソフトウェアは充実しているが、保守の継続性に課題がある。
PachMLは、ROS-Industrialにおける状態機械のパッケージ候補の一つで開発の進捗は不明[引用]（https://github.com/ros-industrial-consortium/bohr_devel）[引用]

>It uses Behavior Trees to make it possible to have more complex state machines and to add in recovery behaviors as additional Action Servers. These behavior trees are configurable XMLs and we provide several starting examples.

細かな変更は[ROS to ROS 2 Navigation](https://navigation.ros.org/about/ros1_comparison.html#ros1-comparison)を参照
