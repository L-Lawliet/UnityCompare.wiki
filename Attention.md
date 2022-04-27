## GUID和FileID变更问题

> 由于Prefab以及它的Component使用独有的GUID和FileID，因此对比时会有部分对比存在差异（即使两个Prefab一模一样）。

因此在`CompareUtility.cs`中加入`ingorePath`这个忽略列表，其中就忽略掉涉及GUID和FileID的字段。

**如果有误处理或者新增的忽略字段，可以在此修改。后续也会考虑增加Setting面板进行配置**。