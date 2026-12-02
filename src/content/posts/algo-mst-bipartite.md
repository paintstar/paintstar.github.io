---
title: "最小生成树（Kruskal）与二分图匹配"
description: "整理 Kruskal 最小生成树、染色法判定二分图与匈牙利算法求二分图最大匹配的原理和模板代码。"
date: "2023-02-08T11:42:43+08:00"
topic: "算法基础"
tags: ["最小生成树","二分图","并查集","图论","AcWing"]
---

## 最小生成树与二分图概览

![配图](/images/posts/algo-mst-bipartite/image-01.png)  

n个点的最小生成树一定有n-1条边

最小生成树算法实际上就是在n个点中找出会使得端点任意可达的n-1条边，并使得这n-1条边的权重之和最小
kruskal算法就是先把所有边排序，然后枚举边，找到能让端点连通的n-1条边。这里并查集起到了很关键的作用

## Kruskal 求最小生成树

理解：最小生成树算法实际上就是在n个点中找出会使得端点任意可达的n-1条边，并使得这n-1条边的权重之和最小

kruskal算法就是先把所有边排序，然后枚举边，找到能让端点连通的n-1条边。

[859. Kruskal算法求最小生成树 - AcWing题库](https://www.acwing.com/problem/content/861/)

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 1e5+10, M = 2e5+10;
int pre[N];
struct node{
    int a,b,w;
}edges[M];
bool cmp(node x, node y)
{
    return x.w < y.w;
}
int find(int x)
{
    if(pre[x] == x) return x;
    else return pre[x] = find(pre[x]);
}
int main()
{
    ios::sync_with_stdio(false);cin.tie(0);
    int n,m;
    cin>>n>>m;
    for(int i=1;i<=n;i++) pre[i] = i;
    for(int i=1;i<=m;i++)
    {
        int a,b,w;
        cin>>a>>b>>w;
        edges[i] = {a,b,w};
    }
    sort(edges+1, edges+1+m, cmp);
    int res = 0, cnt = 0;
    for(int i=1;i<=m;i++)
    {
        auto &[a, b, w] = edges[i];
        int A = find(a), B = find(b);
        if(A != B)
        {
            res += w;
            cnt++;
            pre[A] = B;
        }
    }
    if(cnt < n-1) cout<<"impossible\n";
    else cout<<res<<endl;
    return 0;
}

```

## 二分图判定与匈牙利算法

![配图](/images/posts/algo-mst-bipartite/image-02.png)  
 设G=(V,E)是一个无向图，如果顶点V可分割为两个互不相交的子集(A,B)，并且图中的每条边（i，j）所关联的两个顶点i和j分别属于这两个不同的顶点集(i in A,j in B)，则称图G为一个二分图。

二分图一定不含有奇数环
不含有奇数环的图一定是二分图
### 染色法判定二分图：
染色法判定二分图：在染色过程中不出现矛盾（即没有奇数环）则该图是二分图，否则不是。
[Acwing模板题1](https://www.acwing.com/problem/content/862/)
```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m;
const int N = 1e5+5, M = 2*N;
int h[N],e[M],ne[M],idx;
int color[N];
void add(int a,int b)
{
    e[idx] = b,ne[idx] = h[a],h[a] = idx++;
}
bool dfs(int u, int c)
{
    color[u] =c;
    for(int i = h[u];i!=-1;i=ne[i])
    {
        int j = e[i];
        if(!color[j])
        {
            if(!dfs(j,3-c)) return 0;
        }
        else if(color[j] == c)  return 0;
    }
    return 1;
}
int main()
{
    cin>>n>>m;
    memset(h, -1, sizeof h);
    while(m--)
    {
        int a,b;
         cin>>a>>b;
        add(a,b);
        add(b,a);
    }
    bool ff = 1;
    for(int i =1;i<=n;i++)
    {
        if(!color[i])
        {
            if(!dfs(i,1)) 
            {
                ff = 0;
                break;
            }
        }
    }
    if(ff) cout<<"Yes\n";
    else cout<<"No\n";
    return 0;
}
```
### 匈牙利算法求最大匹配：
匹配：先把二分图二分化，分成左边一堆，右边一堆，然后遍历左边在右边找匹配，不能重复。
> 记得在遍历点的时候更新st数组
> 
[Acwing模板题2](https://www.acwing.com/problem/content/863/)
[洛谷进阶题3 矩阵游戏](https://www.luogu.com.cn/problem/P1129)
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 510, M = 1e5+10;
int match[N];
int e[M],ne[M], h[N],idx;
bool st[N];
void add(int a,int b)
{
    e[idx] = b, ne[idx] = h[a],h[a] = idx++;
}
bool find(int u)
{
    for(int i = h[u];i!=-1;i=ne[i])
    {
        int j = e[i];
        if(!st[j]) // 把递归途中被考虑的女人存下来，只有都满足条件才可以换。
        {
            st[j] = 1;
            if(!match[j] || find(match[j])) 
            {
                match[j] = u;
                return 1;
            }
        }
    }
    return 0;
}
int main()
{
    int n1,n2,m;
    cin>>n1>>n2>>m;
    memset(h, -1, sizeof h);
    while(m--)
    {
        int a,b;
        cin>>a>>b;
        add(a,b);
    }
    int res = 0;
    for(int i = 1;i<=n1;i++)
    {
        memset(st, 0 ,sizeof st);
        if(find(i)) res++;
    }
    cout<<res<<endl;
    return 0;
}
```
