---
title: "并查集：朴素、带权与扩展域模板"
description: "涵盖路径压缩朴素并查集、带权并查集与扩展域（种类）并查集的常见用法及 AcWing / Codeforces / 牛客例题。"
date: "2024-03-07T22:22:00+08:00"
topic: "算法基础"
tags: ["并查集","数据结构","图论","AcWing"]
---

## 并查集大概函数

需要注意的是无向边才可以使用并查集，有向边不可以

```cpp
// 朴素并查集：

    int pre[N]; //存储每个点的祖宗节点

    // 返回x的祖宗节点
    int find(int x)
    {
        //路径压缩写法：
        if(pre[x] != x) pre[x] = find(pre[x]);
        return pre[x];
        //一般写法：
        if(pre[x] == x )return x;
        else return find(pre[x]);
    }

    // 初始化，假定节点编号是1~n
    for (int i = 1; i <= n; i ++ ) pre[i] = i;

    // 合并a和b所在的两个集合：
    pre[find(a)] = find(b);
```
### 带权并查集

利用路径压缩维护到根节点之间的距离：

利用路径压缩，可以把原本是节点与父节点的关系变成节点与根节点的关系。

```cpp
int pre[N];
int s[N], d[N];//d[i]存储的是第i架飞机到其父节点的距离。
//s[i]存储的是以第i架飞机为根节点的集合的大小
int find(int x)
{
    if (pre[x] != x)
    {
        int root = find(pre[x]);
        d[x] += d[pre[x]]; //找完了再来加,一定要先找
        pre[x] = root; //路径压缩 
    }
    return pre[x];
}
```
需要在合并集合的时候更新d[pa],例如：
```cpp
int pa = find(a), pb = find(b);
if (pa != pb)
{
    pre[pa] = pb;
    d[pa] = s[pb]; //这道题是要把飞机放在最后面，这里不知道最后面是谁不好确定父亲节点，所以直接放到根节点后面
    s[pb] += s[pa];
}
```
[Acwing 银河英雄传说](https://www.acwing.com/activity/content/problem/content/1583/)

[Acwing 奇偶游戏](https://www.acwing.com/problem/content/241/)

[Problem - 1702E - Codeforces](https://codeforces.com/problemset/problem/1702/E)

[D-FF 分糖果_华东交通大学2023年ACM"双基"程序设计竞赛 (nowcoder.com)](https://ac.nowcoder.com/acm/contest/69035/D)

```cpp
#include <bits/stdc++.h>
using namespace std;
#define ll long long
#define endl "\n"
const int N = 2e5 + 10;
int pre[N], d[N];

int find(int x){
    if(pre[x] != x){
        pre[x] = find(pre[x]);
        d[x] += d[pre[x]];
    }
    return pre[x];
}

void solve(){
    int n,m;
    cin>>n>>m;
    int ans = 0;
    for(int i=1;i<=n;i++) pre[i] = i, d[i] = 0;
    for(int i=1;i<=m;i++){
        int l, r, sum;
        cin>>l>>r>>sum;
        int pl = find(l), pr = find(r);
        if(pl != pr){
            pre[pr] = l;
            d[pr] = sum;
            ans++;
        }else{
            if(d[l] - d[r] == sum) ans++;
        }
    }
    cout<<ans<<endl;
}

int main()
{
    int t;
    cin>>t;
    while(t--){
        solve();
    }
    return 0;
}

```

---

### 带扩展域并查集：

[Acwing 奇偶游戏](https://www.acwing.com/problem/content/241/)

[Problem - 1702E - Codeforces](https://codeforces.com/problemset/problem/1702/E)

```cpp
#include<bits/stdc++.h>
using namespace std;
map<int,int>mp;
int cnt;
const int N = 5010;
int pre[4 * N];
int base = 10000;  // 每一个下标i都有唯一一个i+base表示奇数条件
// i 表示i为偶数这个条件， i+base 表示 i为奇数这个条件
// 带扩展域的并查集存储的是条件，集合内部只要有一个条件发生，那么所有的条件都会发生。

int get(int x)
{
    if(!mp.count(x)) mp[x] = ++cnt;
    return mp[x];
}
int  find(int x)
{
    if(pre[x] != x) return pre[x] = find(pre[x]); // 正常路径压缩写法
    else return pre[x];
}
int main()
{
    int n;
    cin>>n;
    int m;
    cin>>m;
    int ans = m;
    for(int i = 1;i< 4*N ;i++) pre[i] = i;
    for(int i =1;i<=m;i++) 
    {
        int l,r;
        cin>>l>>r;
        string type;
        cin>>type;
        if(ans == m)
        {
            int a = get(l-1) , b = get(r);
            if(type == "even")
            {
                if(find(a) == find(b+base) || find(b) == find(a + base)) ans = i-1;
                else
                {
                    pre[find(a)] = find(b);
                    pre[find(a+base)] = find(b+base);
                }
            }
            else
            {
                if(find(a) == find(b) || find(a+base) == find(b+base)) ans = i-1;
                else
                {
                    pre[find(a)] = find(b+base);
                    pre[find(a+base)] = find(b);
                }
            }
        }
    }
    cout<<ans<<endl;
}
```
