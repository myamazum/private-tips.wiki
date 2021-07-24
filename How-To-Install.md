# 環境

Navigation2 は Galactic を対象としたほうが良い。
[Foxy to Galactic](https://navigation.ros.org/migration/Foxy.html)

* NavigateToPose action feedback : ゴールまでの状態を返す関数  
  ゴールまでの距離又は時間の見込みを返す
* NavigateToPose BT-node Interface Changes
* NavigateThroughPoses Actions Added  
  スタートからゴールまでの姿勢を指定できる
* ComputePathThroughPoses Actions Added
  スタートからゴールまで、複数のゴールを経由する場合のパスを考える
  >completely kinematically feasible trajectories through pose constraints
* New Plugins: **nav2_waypoint_follower**, **ThetaStarPlanner** , **RegulatedPurePursuitController**, 
* New Behavior Tree Nodes: **SingleTrigger**, **PlannerSelector**, **ControllerSelector**, **GoalCheckerSelector**, **NavigateThroughPoses**, **RemovePassedGoals**, **ComputePathThroughPoses**
* sensor_msgs/PointCloud to sensor_msgs/PointCloud2 Change

# デモのインストール
開発版は、[ROSdevDay,2021](https://github.com/SteveMacenski/nav2_rosdevday_2021)を元にしたサンプルパッケージがある。
[nav2_simple_commander](https://github.com/ros-planning/navigation2/tree/main/nav2_simple_commander)
> nav2_rosdevday_2021のロボットパッケージは、urdfの設定が異なっており