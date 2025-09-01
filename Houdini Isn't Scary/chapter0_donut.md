# Houdini相关学习记录

## 1、甜甜圈渲染

### 前言

首先了解了一下术语概念：

`Object` : 场景描述单位，理解成整个场景中的一个最小构成单位，后续的模组都在这个单位下面。

`SOP` : "surface operators"     表面编辑模组

`POP` : "particle operators"    粒子编辑模组

`DOP` : "dynamic operators"     动力学编辑模组

### 主体建模的流程

#### 甜甜圈主体： 

* `Torus`圈 + `Attribute Noise` 生成不规则的主体形状。

#### 巧克力层：

* `Object Merge`将主体复制过来。
* `Group`选中上层部分的顶点打组。
* `Delete`指定刚刚的组，删除未选中组。
* `poly extrude` 挤出厚度，给FrontGroup指定组名用于后续粒子碰撞。勾选side和backface渲染完整。

#### 撒糖层：

* `Object Merge`将巧克力层复制过来并删除非表面层。
* `Normal`给point上法线。
* `scatter`在传递的表面上均匀撒点。
* `attribute create` + `attribute random`来控制 `pscale`变化。
* 创建一个小圆柱，并将撒点结果和圆柱使用`copy to point`将撒点具象化为网格体。
* 撒点信息使用`random`节点随机`Cd(顶点色)`和`up(朝向)`，创造出随机方向和颜色的撒糖层。

#### 动态撒糖层：

* 创建一个生成粒子的`grid`用于粒子spawner。
* 制作两个关键帧控制`grid`的移动效果，`alt`k帧，`ctrl`取消帧，实现一个平移效果。
* 创建一个`popnetwork`，用于创建粒子。
* `dopnetwork`中为pop源添加一个风场`popwind`随机一下运动。
* `popsolver`后面添加一个`gravity`为粒子增加重力往下掉落。
* solver后需要增加物体交互，添加`static object`以及`merge`至`gravity`前面。
* `static object`设置 SOP源为`巧克力层`的Object 并打开`collision Guide`观察碰撞形状。
* 在粒子源添加`POP Collision Behavior`并指定粒子碰撞行为为`stick`(粘黏)。
* solver中启用`Add Hit Attributes`用于开启碰撞行为。

#### 动态撒糖引入撒糖层：
* `Object Merge`引入动态撒糖层。
* `switch`使用节点切换成动态输入，接入到随机属性中。
* `attribute transfer`将之前的法线转移到动态层中。

#### 镜头动态模糊与景深
* 撒糖层需要开启速度计算，在`Copy to Points`前增加`Trail`节点并设置`Compute Velocity`。
* 在SOP撒糖层节点选项卡中的`Sampling`中开启运动模糊。
* 渲染`Out`节点中启用`Allow Motion Blur`开启镜头运动模糊。
* 渲染`Out`节点中启用`Enable Depth Of Field`开启景深效果。

#### 调整美感输出
* 可以选择渲染Range以及预览渲染效果
* 调整光和镜头，完成。

### 总结

#### SOP相关

* `Object Merge` 将其它SOP节点的结果带到当前节点中。
* `Poly Exturde` 挤出操作。
* `Group` 打组，默认按照Primitives打组，实际上也能使用Points和Vertex，根据需求来。
* `Normal` 计算法线，如果是撒点相关则需要使用Points来计算法线。
* `Scatter` 撒点，最常用的生成节点。
* `Attribute`相关，直接对SOP对象的属性进行控制，核心。教程里提到了`random`,`transfer`,`create`。
* `copy to point` 对象与撒点进行绑定。

#### POP相关

* `pop source` 粒子属性的集合体，相当于引擎中的priticles属性。
* `pop wind` 理解成随机粒子速度，使用风场来计算。
* `pop collision behavior` 碰撞行为，控制反弹，黏住等等碰撞后的行为。
* `collision` 教程里只使用了Static Object生成碰撞体来与粒子交互，放在solver后面，这里主要注意粒子生成以后发生的行为都要放在solver后面创建，包括向重力这些。
* `trail` 记录粒子的velocity。

#### ROP相关

* `Motion Blur`需要在对象层和渲染层均设置开启，并且有`trail`记录速度。
* `DOF` 景深效果需要物理层面的单位一致才能做出好的景深。

#### 快捷键记录

* 直接看3.5章中的小技巧，例如y键剪短节点，左右晃动甩出节点等等。