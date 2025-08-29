# Houdini相关学习记录

## 1、甜甜圈渲染

### 前言

首先了解了一下术语概念：

`Object` : 场景描述单位，理解成整个场景中的一个最小构成单位，后续的模组都在这个单位下面。

`SOP` : "surface operators"     表面编辑模组

`POP` : "particle operators"    粒子编辑模组

`DOP` : "dynamic operators"     动力学编辑模组

### 主体建模的流程

甜甜圈主体： 

* `Torus`圈 + `Attribute Noise` 生成不规则的主体形状。

巧克力层：

* `Object Merge`将主体复制过来。
* `Group`选中上层部分的顶点打组。
* `Delete`指定刚刚的组，删除未选中组。
* `poly extrude` 挤出厚度，给FrontGroup指定组名用于后续粒子碰撞。勾选side和backface渲染完整。

撒糖层：

* `Object Merge`将巧克力层复制过来并删除非表面层。
* `Normal`给point上法线。
* `scatter`在传递的表面上均匀撒点。
* `attribute create` + `attribute random`来控制 `pscale`变化。
* 创建一个小圆柱，并将撒点结果和圆柱使用`copy to point`将撒点具象化为网格体。
* 撒点信息使用`random`节点随机`Cd(顶点色)`和`up(朝向)`，创造出随机方向和颜色的撒糖层。
