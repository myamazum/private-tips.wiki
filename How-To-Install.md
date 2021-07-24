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

デモ環境もGalacticで実装されている。
[ソース](https://github.com/ros-planning/navigation2/tree/main/nav2_simple_commander)

# デモのインストール
Garaticを対称とするパッケージ
試しにコンパイルを試みるが、失敗しそうな気がする。

[ROSdevDay 2021](https://github.com/SteveMacenski/nav2_rosdevday_2021)

失敗：
NavigateToPose Action Feedback updates
Garaticから新しく導入された NavigateThroughPoses をスクリプトに利用している。
ただし、環境自体はFoxyでも起動できた。
 
[Foxy to Galactic](https://navigation.ros.org/migration/Foxy.html)

robot_navigator.py で 新しい Action （NavigateThroughPoses and ComputePathThroughPoses）が引用されているため、
これを古くするとどうなるか試みる。

robot_navigator.py で goThroughPoses(self,poses)とgetPathThroughPoses(self, start, goals) を コメントアウト
sampleプログラムは起動（ただし、動かない）

何回もやらかすが、tfのmapがいないと文句がでる・・・・・・
→ BT tree で goThroughPosesなどの Pluginが使えないことでErrorがでてくる‥
>[bt_navigator-12] [ERROR] [1627122067.900369294] []: Caught exception in callback for transition 10
[bt_navigator-12] [ERROR] [1627122067.900394382] []: Original error: Could not load library: libnav2_compute_path_through_poses_action_bt_node.so: cannot open shared object file: No such file or directory
