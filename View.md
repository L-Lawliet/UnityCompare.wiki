## Compare界面

> 菜单：Tools/Compare/CompareWindow

用于显示两个Prefab或者GameObject的差异列表。

![Compare界面](https://github.com/L-Lawliet/UnityCompare/blob/main/wiki/images/view/compare_1.jpg)

### 菜单栏
- Compare按钮：点击后会重新对比两个预制体（均不为空时）的差异
![Compare按钮](https://github.com/L-Lawliet/UnityCompare/blob/main/wiki/images/view/compare_menu_1.jpg)
- 跳转差异项按钮：点击“Prev”/“Next”会跳转到上一个/下一个差异项（是否跳转缺失项，在于是否显示缺失项）
![Compare按钮](https://github.com/L-Lawliet/UnityCompare/blob/main/wiki/images/view/compare_menu_2.jpg)
- Equal项按钮：用于开关开启“相等”项的显示
![Equal项按钮](https://github.com/L-Lawliet/UnityCompare/blob/main/wiki/images/view/compare_menu_3.jpg)
- Miss项按钮：用于开关开启“缺失”项的显示
![Miss项按钮](https://github.com/L-Lawliet/UnityCompare/blob/main/wiki/images/view/compare_menu_4.jpg)

### GameObject列表

![GameObject列表](https://github.com/L-Lawliet/UnityCompare/blob/main/wiki/images/view/compare_gameobject_list_1.jpg)
- Prefab项：选择需要对比的Prefab
- 列表：显示GameObject的树状结构。
    - 双击节点显示对应Component列表。
    - 单击可以刷新Inpector界面。
    - 右键单击弹出操作菜单


### Component列表

![Component列表](https://github.com/L-Lawliet/UnityCompare/blob/main/wiki/images/view/compare_gameobject_list_2.jpg)
- Title：显示GameObject名称，点击可以返回GameObject列表
- Component列表：显示Component对比差异。单击可以刷新Inpector界面。

## Inpector界面

- Inpector：显示GameObject和Component的信息
- 警告栏：会显示具体不相等的字段名

![Inpector界面](https://github.com/L-Lawliet/UnityCompare/blob/main/wiki/images/view/inspector_1.jpg)
