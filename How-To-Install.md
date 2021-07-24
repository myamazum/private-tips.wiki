# 
Garaticを対称とするパッケージの模様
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
