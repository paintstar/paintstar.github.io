---
title: "最短路算法总结（Dijkstra / Bellman-Ford / SPFA）"
description: "系统整理稠密图与堆优化 Dijkstra 及多类拓展应用、有限边数 Bellman-Ford、SPFA 求最短路与判负环模板。"
date: "2023-02-27T19:36:46+08:00"
topic: "算法基础"
tags: ["最短路","图论","Dijkstra","SPFA","AcWing"]
---

**不带负权**边用**堆优化版的dijkstra**

带**负权**边用**spfa**

## Dijkstra求最短路

#### 一般写法，$O(n^2)$

[849. Dijkstra求最短路 I - AcWing题库](https://www.acwing.com/problem/content/851/) （从1到n）(稠密图，领接矩阵)

两个集合，分为 已经找到最短路的点的集合，和为找到最短路的点的集合

从起点开始，用新加入第一个集合的点去松弛所有 第二个集合的点

第二步，找到不在第一个集合中的第二个集合中，距离起点距离最短的点，确定他的最短路，加入第一个集合

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m;
const int maxn=510, inf = 0x3f3f3f3f;
int dist[maxn]; //每个点到初始点的距离
bool st[maxn];  // 判断当前点是否已经找到了最短路
int g[maxn][maxn];  // 两点间的距离
int dj()
{
    memset(dist,0x3f,sizeof dist);//记得初始化
    dist[1]=0;   // 起始点到起始点的距离为0
    for(int i=0;i<n;i++)
    {
        int t=-1;// t 刚开始没选出来
        for(int j=1;j<=n;j++)
        {
            //从起始点开始找每一个不在集合中的距离初始点距离最短的点
            if(!st[j]&&(t==-1||dist[t]>dist[j])) 
            t=j;
        }
        st[t]=1; // 记得标记该点已经找到了最短路
        for(int j=1;j<=n;j++)  //松弛所有点
        {
            dist[j]=min(dist[j],dist[t]+g[t][j]);
        }
    }
    if(dist[n]== inf) return -1;
    else return dist[n];
}
int main()
{
    memset(g,0x3f,sizeof g);   //开头初始化g便于赋值
    scanf("%d%d",&n,&m);
    while(m--)
    {
        int a,b,c;
        cin>>a>>b>>c;
        g[a][b]=min(g[a][b],c);  // 存在重边
    }
    int t=dj();
    cout<<t<<endl;
    return 0;
}
```

#### 堆优化 $O(m \log n)$

堆优化就是把找距离起始点最近的那个点的循环用**优先队列**来完成， 然后**从枚举点到遍历边**。

队列中的第一个属性其实与dist 较大重合， 但是二者缺一不可， 队列中用第一个属性来排序

记载每一个结点到起始点的距离用dist

[850. Dijkstra求最短路 II - AcWing题库](https://www.acwing.com/problem/content/852/)

```cpp
#include<bits/stdc++.h>
using namespace std;
#define pii pair<int,int>
const int N = 1.5E5 + 5, inf = 0x3f3f3f3f;
int h[N],ne[N],e[N], w[N], dist[N], idx;
bool st[N];
int n,m;
void add(int a, int b, int c)
{
    e[idx] = b, ne[idx] = h[a], w[idx] = c, h[a] = idx++;
}
int dj()
{
    memset(dist, 0x3f, sizeof dist);
    priority_queue<pii, vector<pii>, greater<pii>>q;
    q.push({0, 1}); // 优先队列的第一维用于排序
    dist[1] = 0;  // 这里注意不能st[i]=1,所有元素的确定都交给队列中处理
    while(!q.empty()) // 把for循环循环点 换成了遍历边
    {
        pii k = q.top();
        q.pop();
        int d = k.first, t = k.second; // 用优先队列来优化找距离起始点最近的点
        if(st[t]) continue; // 可能是重复值，st数组在一般写法和堆优化中意义不同，这里只是为了优化
        st[t] = 1;
        for(int i=h[t]; i!=-1;i=ne[i])
        {
            int j = e[i];
            if(!st[j] && dist[j] > d + w[i]) dist[j] = d + w[i], q.push({d + w[i], j});
            // 因为这里所有的小于边都加进队列里去了，所以队列中可能会有重复边
        }
    }
    if(dist[n] == inf) return -1;
    else return dist[n];
}
int main()
{
    cin>>n>>m;
    memset(h, -1 , sizeof h);
    while(m--)
    {
        int a,b,c;
        cin>>a>>b>>c;
        add(a, b, c); 
    }
    int ans = dj();
    cout<<ans<<endl;
    return 0;
}
```

### dj拓展1： 限制k个点， 求所给点到 这k 个点的最小距离：

[1488. 最短距离 - AcWing题库](https://www.acwing.com/problem/content/1490/)

这题有个难点，就是题目需要的是给出点 到 有限制的k个点的最短距离， 但这里不是说我需要确切的 从所给点到目标那 k 个点的距离， 而是到k个点所构成的集合的距离，因此从多源最短路的狭隘想法中解放出来，我们可以设一个虚拟起点，把虚拟起点与k个点所构成的集合连接起来，并把权值设为0，这样算出来的 给出点 到虚拟起点的距离必须经过 k个点所构成的集合，完美解决问题。需要注意的是边的范围要开到 3 倍， 然后起点连 k 个点构成集合的时候是单向边，如果这里也用无向边的话会加大时间复杂度导致tle
```cpp
#include<bits/stdc++.h>
using namespace std;
#define endl "\n"
#define pii pair<int, int>
const int N = 1e5 + 10, inf = 0x3f3f3f3f;
int h[N], e[3 * N], ne[3 * N], w[3 * N], idx, dist[N];
bool st[N];
int n, m, k;
void add(int a, int b, int c)
{
    e[idx] = b, ne[idx] = h[a], w[idx] = c, h[a] = idx++;
}
void dj()
{
    memset(dist, 0x3f, sizeof dist);
    dist[n + 1] = 0;
    priority_queue<pii, vector<pii>, greater<pii>>q;
    q.push({ 0, n + 1 });
    while (!q.empty())
    {
        pii tmp = q.top();
        q.pop();
        int u = tmp.second;
        if (st[u]) continue;
        st[u] = 1;
        for (int i = h[u]; i != -1; i = ne[i])
        {
            int j = e[i];
            if (!st[j] && dist[j] > dist[u] + w[i])
            {
                dist[j] = dist[u] + w[i];
                q.push({ dist[j], j });
            }
        }
    }
}
int main()
{
    ios::sync_with_stdio(false); cin.tie(0);cout.tie(0);
    cin >> n >> m;
    memset(h, -1, sizeof h);
    while (m--)
    {
        int a, b, c;
        cin >> a >> b >> c;
        add(a, b, c);
        add(b, a, c);
    }
    cin >> k;
    while (k--)
    {
        int x;
        cin >> x;
        add(n + 1, x, 0);
    }
    dj();
    int q;
    cin >> q;
    while (q--)
    {
        int y;
        cin >> y;
        cout << dist[y] << endl;
    }
    return 0;
}
```

### dj拓展2：可继承最短路

[903. 昂贵的聘礼 - AcWing题库](https://www.acwing.com/problem/content/905/)

建立一个新的起点0，把继承路径反过来当做本来拥有的，再枚举区间。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define pii pair<int,int>
#define endl "\n"
const int N = 100000, inf = 0x3f3f3f3f;
int h[N], e[N], ne[N], w[N], idx, dist[N],le[N];
bool st[N];
void add(int a, int b, int c)
{
    e[idx] = b, ne[idx] = h[a], w[idx] = c, h[a] = idx++;
}
int dj(int l, int r)
{
    memset(dist, 0x3f, sizeof dist);
    memset(st, 0, sizeof st);
    dist[0] = 0;
    priority_queue<pii, vector<pii>, greater<pii>>q;
    q.push({ 0, 0});
    while (!q.empty())
    {
        pii tmp = q.top();
        q.pop();
        int u = tmp.second;
        if (st[u]) continue;
        st[u] = 1;
        for (int i = h[u]; i != -1; i = ne[i])
        {
            int j = e[i];
            if (!st[j] && dist[j] > w[i] + dist[u] && le[j] >= l && le[j] <= r)
            {
                dist[j] = dist[u] + w[i];
                q.push({ dist[j], j });
            }
        }
    }
    return dist[1];
}
int main()
{
    ios::sync_with_stdio(false); cin.tie(0); cout.tie(0);
    memset(h, -1, sizeof h);
    int m, n;
    cin >> m >> n;
    for (int i = 1; i <= n; i++)
    {
        int price, sum;
        cin >> price >> le[i] >> sum;
        add(0, i, price);
        while (sum--)
        {
            int id, cost;
            cin>>id>>cost;
            add(id, i, cost);
        }
    }
    int res = inf;
    for(int i=le[1]-m; i<=le[1];i++)  res = min(res, dj(i, i+m));
    cout<<res<<endl;
    return 0;
}
```

### dj拓展3：缩点成块+拓扑 在DAG的情况下使用拓扑完成dj

[342. 道路与航线 - AcWing题库](https://www.acwing.com/problem/content/344/)

这题有两种边，一种是正权无向边， 一种是可能带有负权的有向边， 根据题意可以得到，我们可以把所有的无向边缩成一个一个团，而连接这些团的就是有向边。dj不能用于负权边是因为可能出现如果已经我确定了当前点的最短路， 但是之后可能会有一条负权边连接该点使得该点的最短路可以继续更新，但是如果采用拓扑序的话就可以发现，如果我们确定了一个团内的所有点的最短路之后，这个团会被我们删去，也就是不存在又有边可以到达这个团内的点，这样就可以实现带负权边的dj。 

> 需要注意的点是，这里dj 要把所有团内的点都加入堆中，因为我们不知道起始点是谁，所以干脆就全部加入

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 25050, M = 150050, inf = 0x3f3f3f3f;
#define pii pair<int,int>
#define endl "\n"
int h[N], ne[M], w[M], e[M], idx, dist[N], din[N], id[N], bcnt;
vector<int>block[N];
bool st[N];
queue<int>q;
int n, mr, mp, s;
void add(int a,int b, int c)
{
    e[idx] = b, ne[idx] = h[a], w[idx] = c, h[a] = idx++;
}
void dfs(int u, int bid) // 用dfs确定所有点的id， 划分连通块
{
    id[u] = bid;
    block[bid].push_back(u);
    for(int i=h[u]; i!=-1; i=ne[i])
    {
        int j = e[i];
        if(!id[j]) dfs(j, bid);
    }
}
void dj(int bid)
{
    priority_queue<pii, vector<pii>, greater<pii>>heap;
    for(auto &i: block[bid]) heap.push({dist[i], i}); //把该团内的所有点加入堆中
    while(!heap.empty())
    {
        pii t = heap.top();
        heap.pop();
        int u = t.second;
        if(st[u]) continue;
        st[u] = 1;
        for(int i=h[u]; i!=-1; i=ne[i])
        {
            int j = e[i];
            if(dist[j] > dist[u] + w[i])
            {
                dist[j] = dist[u] + w[i];
                if(id[j] == id[u]) heap.push({dist[j], j});
            }
            if(id[j] != id[u]) if(--din[id[j]] == 0) q.push(id[j]);
        }
    }
}
void topsort()
{
    memset(dist, 0x3f, sizeof dist);
    dist[s] = 0;
    while(!q.empty())
    {
        int t = q.front();
        q.pop();
        dj(t);
    }
}
int main()
{
    ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
    cin>>n>>mr>>mp>>s;
    memset(h, -1, sizeof h);
    while(mr--)
    {
        int a, b, c;
        cin>>a>>b>>c;
        add(a, b, c), add(b, a, c);
    }
    for(int i=1;i<=n;i++)
    {
        if(!id[i]) dfs(i, ++bcnt); // 划分连通块
    }
    while(mp--)
    {
        int a, b, c;
        cin>>a>>b>>c;
        add(a, b, c);
        din[id[b]]++;
    }
    for(int i=1;i<=bcnt;i++) 
        if(din[i] == 0) q.push(i);
    topsort();
    for(int i=1;i<=n;i++)
    {
        if(dist[i] > inf/2) cout<<"NO PATH\n";
        else cout<<dist[i]<<endl;
    }
    return 0;    
}

```

### dj拓展4：有多条最短路径，存下所有最短路

[题目详情 - L2-001 紧急救援 (pintia.cn)](https://pintia.cn/problem-sets/994805046380707840/exam/problems/994805073643683840)

如果题目中存在多条最短路，并且需要找到这多条最短路中 满足 xx 的一条，那么我们可以用一个`vector<int>pre[N]` 把每个结点的父节点都记下来， 再dfs一遍即可找到所有的最短路。

因为如果有多条最短路存在，那么一定会出现`dist[j] == dist[u] + w[i]`这种情况，所以只要出现这种情况，我们就`pre[j].push_back(u)`,  如果接下来找到了更小的最短路， 那么还需要`pre[j].clear()`

```cpp
#include<bits/stdc++.h>
using namespace std;
#define endl "\n"
#define pii pair<int,int>
const int N = 505, M = N * N, inf = 0x3f3f3f3f;
int h[N], e[M], ne[M], w[M], idx, dist[N], persons[N];
bool st[N];
vector<int>pre[N];
int n, m, s, d;
void add(int a, int b, int c)
{
    e[idx] = b, ne[idx] = h[a], w[idx] = c, h[a] = idx++;
}
void dj()
{
    memset(dist, 0x3f, sizeof dist);
    dist[s] = 0;
    priority_queue<pii, vector<pii>, greater<pii>>q;
    q.push({ 0, s });
    while (!q.empty())
    {
        pii k = q.top();
        q.pop();
        int u = k.second;
        if (st[u]) continue;
        st[u] = 1;
        for (int i = h[u]; i != -1; i = ne[i])
        {
            int j = e[i];
            if (dist[j] == dist[u] + w[i]) // 这里把路径相同的点都存为该点的pre
            {
                pre[j].push_back(u);
            }
            else if (dist[j] > dist[u] + w[i])
            {
                pre[j].clear(); // 这里别忘了清空
                pre[j].push_back(u);
                dist[j] = dist[u] + w[i];
                if (!st[j]) q.push({ dist[j], j });
            }
        }
    }
}
int ans = 0, roads = 0;
vector<int>tt, op;
void dfs(int u, int cnt)
{
    cnt += persons[u];
    if (u == s) // 代表找到了一条最短路，roads++
    {
        roads++;
        if (ans < cnt) ans = cnt, op = tt;
        return;
    }
    for (auto& i : pre[u])
    {
        tt.push_back(i);
        dfs(i, cnt);
        tt.pop_back(); // 恢复现场
    }
}
int main()
{
    memset(h, -1, sizeof h);
    cin >> n >> m >> s >> d;
    for (int i = 0; i <= n-1; i++) cin >> persons[i];
    while (m--)
    {
        int a, b, c;
        cin >> a >> b >> c;
        add(a, b, c);
        add(b, a, c);
    }
    dj();
    dfs(d, 0);
    cout << roads<<" "<<ans << endl;
    for (int i = op.size()-1; i >= 0; i--)
    {
        cout << op[i]<<" ";
    }
    cout << d << endl;
    return 0;
}
```

## bellman_ford求最短路

当处理一些有边数限制的最短路的时候，我们可以使用bellman_ford算法。

该算法是遍历所有的边，然后更新距离，所以不需要建图，只需要存边就可以了，是比较暴力的一种类似于BFS的做法

[853. 有边数限制的最短路 - AcWing题库](https://www.acwing.com/problem/content/855/)

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m,k;
const int N = 505, M =  10050, inf = 0x3f3f3f3f;
struct node
{
    int a,b,w;
}edges[M];
int dist[N], last[N];
void bellman_ford()
{
    memset(dist, 0x3f, sizeof dist);
    dist[1] = 0;
    for(int i=1;i<=k;i++)
    {
        memcpy(last,dist,sizeof dist);//只能用之前的状态来更新，这样才能保证只用了k条边
        for(int j=1;j<=m;j++)
        {
            int a = edges[j].a, b = edges[j].b, w = edges[j].w;
            if(dist[b] > last[a] + w) dist[b] = last[a] + w;
        } 
    }
    if(dist[n] > k * m) cout<<"impossible\n";
    // 不可达点所在的边可能因为负权边而变小
    else cout<<dist[n]<<endl;
}
int main()
{
    cin>>n>>m>>k;
    for(int i=1;i<=m;i++)
    {
        int a, b, w;
        cin>>a>>b>>w;
        edges[i] = {a, b, w};
    }
    bellman_ford();
    return 0;
}
```

## spfa

### 1.spfa求最短路：

spfa是bellman_ford算法的优化，在bellman_ford算法中，我们每次都是遍历所有的边来更新，实际上我们只需要上一轮更新过的点，用来更新这一轮就可以了。

这里面的st数组存放点是否在队列中，写法和堆优化的dj特别相似，但是st数组的使用不同，在dj中，st表示该点最短路已经确定，而在spfa中，该点确定的边更新了，该点的最短路还可能发生变化，因此st存的是队列中是否已经有该点了，防止队列中有多个重复点。

记住spfa中**st数组的改变是跟着点是否在队列中而改变**的

[851. spfa求最短路 - AcWing题库](https://www.acwing.com/problem/content/853/)

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m;
const int N = 1E5+10,inf = 0x3f3f3f3f;
int dist[N];
int h[N], e[N], ne[N], w[N], idx;
bool st[N];// 存点是否在队列中
void add(int a, int b, int c)
{
    e[idx] = b, ne[idx] = h[a], w[idx] = c, h[a] = idx++;
}
void spfa()
{
    queue<int>q;
    memset(dist, 0x3f, sizeof dist);
    dist[1] = 0;
    q.push(1); // 这里记住不管是堆优化dj还是spfa，刚开始都不需要对起点的st状态进行操作
    while(!q.empty())
    {
        int u = q.front();
        q.pop();
        st[u] = 0; // 注意这里st数组存的是当前点在不在队列中而不是dj中的是否找到
        for(int i=h[u]; i!=-1; i=ne[i])
        {
            int j = e[i];
            if(dist[j] > dist[u] + w[i]) //这里和dj不同，先不需要判断st，因为最短路可能发生变化
            { 
                dist[j] = dist[u] + w[i];
                // 该点的距离更新了，所以下次更新的绝对是与该点连接的边，把该点入队。
                if(!st[j])// 这里和dj不同，如果队列中不存在该点才加进去, 防止重复加点，一种优化
                {
                    q.push(j);
                    st[j] = 1;
                }
            }
        }
    }
    if(dist[n] == inf) cout <<"impossible"<<endl;
    // spfa中如果设置了不可达是inf那么如果答案是inf就不可达
    //bellman_ford中inf可能会因为负权边变小
    else cout<<dist[n]<<endl;
}
int main()
{
    ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
    cin>>n>>m;
    memset(h, -1, sizeof h);
    for(int i=1;i<=m;i++)
    {
        int a,b,w;
        cin>>a>>b>>w;
        add(a,b,w);
    }
    spfa();
    return 0;
}
```

### 2.spfa判断负环：

spfa 判断负环其实就是多加了一个cnt数组用来统计以当前结点为终点所经过的边的数量。
需要注意的是这里还有一个不同的地方就是开始需要把所有的点都放进队列中，这样才能保证所有的点连通。
而我们如果把所有的点都加进去队列中，也就是所有点刚开始都为起点，那么`memset dist`为`inf`的步骤也就不需要了，因为都是0了

[AcWing 852. spfa判断负环 - AcWing](https://www.acwing.com/activity/content/problem/content/921/)

```cpp
#include<bits/stdc++.h>
using namespace std;
int n, m;
const int N = 1E5 + 10, inf = 0x3f3f3f3f;
int dist[N];
int h[N], e[N], ne[N], w[N], idx;
bool st[N];
int cnt[N];
void add(int a, int b, int c)
{
    e[idx] = b, ne[idx] = h[a], w[idx] = c, h[a] = idx++;
}
void spfa()
{
    queue<int>q;
    for(int i=1;i<=n;i++)
    {
        st[i] = 1;
        q.push(i);
    }
    bool ff = 0;
    while (!q.empty())
    {
        int u = q.front();
        q.pop();
        st[u] = 0;
        for (int i = h[u]; i != -1; i = ne[i])
        {
            int j = e[i];
            if (dist[j] > dist[u] + w[i])
            {
                dist[j] = dist[u] + w[i];
                cnt[j] = cnt[u] + 1;
                if (!st[j])
                {
                    q.push(j);
                    st[j] = 1;
                }
                if (cnt[j] >= n)
                {
                    ff = 1;
                    break;
                }
            }
        }
        if (ff) break;
    }
    if (ff) cout << "Yes\n";
    else cout << "No\n";
}
int main()
{
    ios::sync_with_stdio(false); cin.tie(0); cout.tie(0);
    cin >> n >> m;
    memset(h, -1, sizeof h);
    for (int i = 1; i <= m; i++)
    {
        int a, b, w;
        cin >> a >> b >> w;
        add(a, b, w);
    }
    spfa();
    return 0;
}
```
