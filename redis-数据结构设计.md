## 业务需求

一个 userid 对应 多个 nickname ，每个 nickname 都有 name:String 以及 available:Boolean 这 2 个属性。

## 操作

输入 nickname，查询对应的 userid  -  高频，必须 O(1)

输入 userid，查询所有对应的 nickname 

输入 nickname，改变 available

增加 nickname

判断 nickname 是否存在

## 数据结构

设置 2 个哈希表

nick-id: nickname -> userid

nick-available: nickname -> available

## ref

[Redis 中文文档](http://www.redis.cn/commands.html)

