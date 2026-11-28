本文档只概述有关策略执行的部分，很多地方的描述都进行了省略。
by xrzhu 2026.11.28
## brain节点的实例化以及线程的建立
brain节点开启后，首先`main.cpp`：创建一个brain实例（一个brain对象），接着开启了一个独立线程，每帧（每帧时间10ms，频率100HZ）调用一次`brain->tick()`
## 每帧执行tick()
接着`brain.cpp`描述了tick（）函数具体完成的功能：
1.每帧首先调用`updateMemory()`函数将最新的全局数据（例如是否看到了球，球的坐标，前方是否有对方机器人阻挡等，所有数据存储在brain->data中）同步到行为树的黑板变量中。
2.调用`tree->tick()`开始遍历我们写的行为树
## 遍历行为树
`tree->tick()`是BehaviorTree.CPP（现在行为树采用的开源框架）的固定语法，它的功能可以理解成这样：1.给主树（MainTree）的根节点（root）发送一个tick信号 2.根节点收到tick信号后，开始依据行为树的规则自顶向下递归地遍历整棵树，直到根节点收到回传的信息后（success,failure,running），一次遍历结束。
## 等待下一帧
遍历结束后，一般时间还没有超过10ms,这时在`main.cpp`中程序：
`this_thread::sleep_for(chrono::milliseconds(static_cast<int>(1000 / HZ)));`线程休眠等待周期结束，开启下一帧，执行`brain->tick()`