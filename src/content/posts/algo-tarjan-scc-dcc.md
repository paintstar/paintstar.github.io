---
title: "链式前向星存图与 Tarjan 连通分量笔记"
description: "记录图论常用的链式前向星存图模板，以及有向图 Tarjan 强连通分量（SCC）与无向图双连通分量（DCC）结论。"
date: "2024-03-07T22:15:00+08:00"
topic: "算法基础"
tags: ["Tarjan","图论","连通分量","AcWing"]
---

## 链式前向星存图

```cpp
int ne[N], e[N], h[N],idx; //无向图边数乘以二
// h[i]表示顶点为i的最近的一条边
// e[i]表示第i条边的终点
// ne[i]表示第i条边的顶点的最近的一条边
void add(int x, int y)
{
	e[idx] = y; // 设置当前第idx条边的终点是y
	ne[idx] = h[x]; // 第idx条边的顶点的最近一条边是head[i]
	h[x] = idx++; // 更新顶点为x的最近的一条边
} //链式前向星存图
// 记得memset(h,-1,sizeof h)
for (int i = h[x]; i != -1; i = ne[i]) //遍历
```

## Tarjan 求强连通分量（有向图 SCC）

### 连通分量递减已经为拓扑序列了
[AcWing 笔记1 受欢迎的牛（模板）](https://www.acwing.com/activity/content/code/content/4031961/)
[cf 例题1](https://codeforces.com/problemset/problem/1133/F2)

y总模板如下，
scc的应用大概为将图更新，缩点，转化为DAG
![配图](/images/posts/algo-tarjan-scc-dcc/image-01.png)

## Tarjan 求双连通分量（无向图 DCC）

![配图](/images/posts/algo-tarjan-scc-dcc/image-02.png)  
每一个割点都至少属于两个点双连通分量
割点之间不一定是桥，
桥的两个端点也不一定是割点
边双连通分量的任意两点之间有相互分离的两条路径
把无向图变为一个边双连通分量 需要加 $\frac{cnt+1}{2}$条边，其中cnt为叶子结点的个数
把有向图变为一个强连通分量 需要加max（p，q），其中p，q分别为出度为0的点和入度为0的点
