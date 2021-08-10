# Behavior Treeを使った Navigation

## 基本動作
* "goal pose" を受け取って、ロボットを誘導する。
* そのための樹状の状態機械を、XMLファイル形式で読み取って、[BehaviorTreeEngine class](../nav2_behavior_tree/include/nav2_behavior_tree/behavior_tree_engine.hpp) で処理する。
*
