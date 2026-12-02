---
title: "树上启发式合并（DSU on Tree）笔记"
description: "记录树上启发式合并（轻重链保留重儿子贡献）在子树统计类问题中的应用与 Codeforces 例题实现。"
date: "2023-03-22T19:01:38+08:00"
topic: "算法基础"
tags: ["树上启发式合并","dfs","图论","Codeforces"]
---

[Problem - 600E - Codeforces](https://codeforces.com/problemset/problem/600/E)

```cpp
#include <iostream>
#include <cstring>
#include <algorithm>

using namespace std;

typedef long long LL;
const int N = 100010, M =  N * 2;

int n;
int h[N], e[M], ne[M], idx;
int color[N], cnt[N], sz[N], son[N];
LL ans[N], sum;
int mx;

void add(int a, int b)
{
    e[idx] = b, ne[idx] = h[a], h[a] = idx ++ ;
}

int dfs_son(int u, int father)
{
    sz[u] = 1;
    for (int i = h[u]; ~i; i = ne[i])
    {
        int j = e[i];
        if (j == father) continue;
        sz[u] += dfs_son(j, u);
        if (sz[j] > sz[son[u]]) son[u] = j;
    }
    return sz[u];
}

void update(int u, int father, int sign, int pson)
{
    int c = color[u];
    cnt[c] += sign;
    if (cnt[c] > mx) mx = cnt[c], sum = c;
    else if (cnt[c] == mx) sum += c;

    for (int i = h[u]; ~i; i = ne[i])
    {
        int j = e[i];
        if (j == father || j == pson) continue;
        update(j, u, sign, pson);
    }
}

void dfs(int u, int father, int op)
{
    for (int i = h[u]; ~i; i = ne[i])
    {
        int j = e[i];
        if (j == father || j == son[u]) continue;
        dfs(j, u, 0);
    }

    if (son[u]) dfs(son[u], u, 1);
    update(u, father, 1, son[u]);

    ans[u] = sum;

    if (!op) update(u, father, -1, 0), sum = mx = 0;
}

int main()
{
    scanf("%d", &n);
    for (int i = 1; i <= n; i ++ ) scanf("%d", &color[i]);
    memset(h, -1, sizeof h);
    for (int i = 0; i < n - 1; i ++ )
    {
        int a, b;
        scanf("%d%d", &a, &b);
        add(a, b), add(b, a);
    }

    dfs_son(1, -1);
    dfs(1, -1, 1);

    for (int i = 1; i <= n; i ++ ) printf("%lld ", ans[i]);
    return 0;
}
```

[https://codeforces.com/gym/103960/problem/L](https://codeforces.com/gym/103960/problem/L)

这题会给出每个点的颜色和很多条无向边，然后定义了一种特殊路径：起点和终点的颜色一样的路径

要我们**统计经过每一条边的特殊路径数量有多少**。

我们可以发现，对于一条边，我们只需要知道一端外的各种颜色有多少个，然后再知道另一端的各种颜色有多少个，就能计算出答案，我们可以**先计算一遍各颜色的总个数，这样只需要知道一端的各种颜色个数即可**。

那么怎么知道一端的各种颜色个数呢，不难发现这是一个子树问题，我们在计算颜色的时候，**一定是碰到当前结点为x颜色的时候，才会计算x颜色的贡献**，所以dsu on tree 计算每个子树的贡献即可。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 2e5 + 10;
#define int long long
#define pii pair<int,int>
int cnt[N], sum[N], col[N], siz[N], son[N], par[N], ans[N];
vector<pii>g[N];
#define v first
#define id second
int dfs_son(int u,int fa) // 经典找重儿子
{
    siz[u] = 1;
    for(auto &i:g[u])
    {
        int j = i.v;
        if(j == fa) continue;
        par[j] = i.id; //这里因为不需要重复计算，我们把第一个点为根节点建树
        // 然后记录下来每个点的上面那条边的序号
        siz[u] += dfs_son(j, u);
        if(siz[j] > siz[son[u]]) son[u] = j;
    }
    return siz[u];
}
int tmp;
//计算贡献，我们可以发现只有得到的最后一个颜色数的贡献才是需要的，所以我们每次删除之前的贡献
void add(int x, int k)
{
    tmp -= cnt[x] * (sum[x] - cnt[x]);
    cnt[x] += k;
    tmp += cnt[x] * (sum[x] - cnt[x]);
}
//对每一个子树进行操作
void count(int u,int f, int k)
{
    add(col[u], k);
    for(auto &i:g[u])
    {
        int j = i.v;
        if(j == f) continue;
        count(j,u,k);
    }
}
void dfs(int u,int f,int keep)
{
    for(auto &i:g[u])
    {
        int j = i.v;
        if(j != f && j != son[u]) dfs(j, u, 0);
    }
    if(son[u]) dfs(son[u], u, 1);
    for(auto &i:g[u]) //对每一个子树计算贡献
    {
        int j = i.v;
        if(j == f || j == son[u]) continue;
        count(j,u,1);
    }
    add(col[u], 1); //计算当前树贡献
    ans[par[u]] = tmp; //确定答案
    if(!keep) count(u,f,-1), tmp = 0;//清空当前树的所有信息，注意这里重儿子的信息也需要清除
}
signed main()
{
    ios::sync_with_stdio(false);cin.tie(0);
    int n;
    cin>>n;
    for(int i=1;i<=n;i++) cin>>col[i], sum[col[i]]++;
    for(int i=1;i<n;i++)
    {
        int a,b;
        cin>>a>>b;
        g[a].push_back({b, i});
        g[b].push_back({a, i});
    }
    dfs_son(1,0);
    dfs(1,0,0);
    for(int i=1;i<n;i++) cout<<ans[i]<<" ";
    cout<<endl;
    return 0;
}
```
