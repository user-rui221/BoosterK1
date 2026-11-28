这是我读.xml文件时做的一个记录，比较乱。建议大家掌握行为树的基本概念后，就自己尝试去读.xml文件，可以借助Groot2的可视化帮助。
## 前置定义
`<BehaviorTree ID="MainTree">`定义主树
	`<Sequence name="root"`>定义根节点（根节点是`Sequence`类型）

`<RunOnce><Script code="control_state=3" /></RunOnce>` 默认进入自动比赛模式
（`<RunOnce>`:BehaviorTree.CPP库定义的关键字，整个生命周期只执行一次。）
## 核心周期遍历
### 第一层
**父节点：root根节点（`Sequence`类型）**
1.节点1（优先级最高）：遥控模式（节点类型是ReactiveSequence）
```
<ReactiveSequence _while="control_state==1 || assist_kick || go_manual || assist_chase" >

<SimpleChase _while="assist_chase" vx_limit="1.5" vy_limit="0.1" stop_dist="0.0" stop_angle="0.3" />

<Sequence _while="assist_kick">

<Kick speed_limit="0.9" min_msec_kick="1000"/>

</Sequence>

</ReactiveSequence>
```
2.节点2：犯规罚下（pickup状态）
进入节点后，会依次执行三个动作：
（1）如果里程计还没校准好，先执行`CamScanField`这个动作
（2）如果校准完成，就进入找球与盯球的子树
（3）运行`SelfLocateEnterField`动作，完成入场点定位
```
<ReactiveSequence _while="control_state==2" name="if you need to pickup, go to the field entrance position, then press LT + A, recalibrate and locate, wait for a few seconds, then press LT + B to continue">

<CamScanField _while="!odom_calibrated"/>

<SubTree ID="CamFindAndTrackBall" _autoremap="true" _while="odom_calibrated" />

<SelfLocateEnterField />

</ReactiveSequence>
```
节点3：自动比赛模式，进入第二层
`ReactiveSequence _while="control_state==3 && (!go_manual)" name="wrap a layer for control strategy switch, 3 is the state of LT+B on the controller, 2 is LT+A, 1 is LT+X">`
### 第二层（正常比赛时的状态）
**父节点：上一层的节点3**
1.首先进入检测摔倒的子树，如果机器人摔倒，会执行相应的起身动作和自定位算法。如果此时机器人没有摔倒，节点就会返回Success
`<SubTree ID="AutoGetUpAndLocate" _autoremap="true" />`
（`_autoremap="true" `意思是说子节点和父节点通过同名的Blackboard（黑板）变量共享数据）
2.子节点1：犯规被罚下，里面执行的动作和犯规罚下（pickup状态）状态一致。
```
<ReactiveSequence _while="gc_is_under_penalty" name="currently under penalty or substitute state">

<SetVelocity />

<CamScanField _while="!odom_calibrated"/>

<SubTree ID="CamFindAndTrackBall" _autoremap="true" _while="odom_calibrated" />

<SelfLocateEnterField />

</ReactiveSequence>
```
3.无犯规时的状态，进入第三层：
`<ReactiveSequence _while="!gc_is_under_penalty" name="no penalty, normal play">`
### 第三层
这是机器人在场上（无犯规时）的状态，依然比赛是否进行来细分。
1.比赛暂停状态：与罚下的状态一样：机器人停止运行，但持续运行视觉和定位算法
```
<ReactiveSequence _while="gc_game_sub_state_type=='TIMEOUT'" name="game paused. during pause, game state must be INITIAL">

<SetVelocity />

<CamScanField _while="!odom_calibrated"/>

<SubTree ID="CamFindAndTrackBall" _autoremap="true" _while="odom_calibrated" />

<SelfLocateEnterField />

</ReactiveSequence>
```
2.比赛正常运行，进入第四层
`<ReactiveSequence _while="gc_game_sub_state_type=='NONE'" name="normal play">`
### 第四层
这是机器人在场上（无犯规，比赛正常运行时），依照裁判机的状态来细分。
1.initial状态：机器人不动，完成相机校准，找球，入场定位
```
<ReactiveSequence _while="gc_game_state=='INITIAL'" name="stand at the field entrance position">

<SetVelocity />

<CamScanField _while="!odom_calibrated"/>

<SubTree ID="CamFindAndTrackBall" _autoremap="true" _while="odom_calibrated" />

<SelfLocateEnterField />

</ReactiveSequence>
```
2.ready状态：低头，走到开球站位点，运行自定位子树
```
<ReactiveSequence _while="gc_game_state=='READY'" name="move to own starting position inside the field">

<MoveHead pitch="0.35" yaw="0.0" />

<GoToReadyPosition vx_limit="0.7" />

<SubTree ID="Locate" _autoremap="true" />

</ReactiveSequence>
```
3.set状态：机器人静止不动，盯球，自定位
```
<ReactiveSequence _while="gc_game_state=='SET'" name="stand ready and wait for the game to start">

<SubTree ID="CamFindAndTrackBall" _autoremap="true" />

<SetVelocity />

<SubTree ID="Locate" _autoremap="true" />

</ReactiveSequence>
```
4.play状态：根据机器人角色（前锋，门将），进入相应的子树
```
<ReactiveSequence _while="gc_game_state=='PLAY'" name="game play">

<SubTree ID="StrikerPlay" _autoremap="true" _while="player_role == 'striker'" />

<SubTree ID="GoalKeeperPlay" _autoremap="true" _while="player_role == 'goal_keeper'" />

</ReactiveSequence>
```
5.end状态
```
<ReactiveSequence _while="gc_game_state=='END'" name="game end">

<SetVelocity />

</ReactiveSequence>
```
……后面是一些其他比赛状态（任意球）