---
title: "线段树模板与例题整理"
description: "整理线段树的建树、单点修改、区间查询与懒标记（pushdown）模板，附 AcWing 经典例题代码。"
date: "2024-03-07T22:40:00+08:00"
topic: "算法基础"
tags: ["线段树","数据结构","AcWing"]
---

## 通常需要定义`f[4n]`数组（当前结点所有数的和）

### 五个操作：

1. **pushup()**
2. **pushdown()**  需要用到懒标记，如果是单点修改的话一般不需要用到该函数
3. **bulid()**
4. **query()**
5. **modify()**

[1275. 最大数 - AcWing题库](https://www.acwing.com/problem/content/1277/)

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 2e5+10;
#define ll long long 
int n,p;
struct{
    int v, l, r;
}tr[4 * N]; // 一般开四倍空间
void build(int u,int l,int r) 
{
    tr[u].l = l, tr[u].r = r;
    if(l == r) return; // 这里当前结点已经是叶子结点了，不要忘记return
    int mid = l+r>>1; // 递归建树，因为这题初始值都为空，所以没有push_up操作。
    build(u<<1, l, mid);
    build(u<<1|1, mid+1,r);
}
void push_up(int u)
{
    tr[u].v = max(tr[u<<1].v, tr[u<<1|1].v); // 取左右儿子的最大值来维护当前值。
}
void modify(int u, int x, int v)
{
    if(tr[u].l == x && tr[u].r == x) 
    {
        tr[u].v = v;
        return; // 为什么这里不用push_up是因为这里是对本身进行修改的
    }
    int mid = tr[u].l+tr[u].r>>1;  // 左右儿子分别递归找
    if(x <= mid) modify(u<<1, x, v);
    else modify(u<<1|1, x ,v);
    push_up(u); // 每次更改值都有可能导致当前结点的值改变，需要维护一下。
}
int query(int u, int l,int r)
{
    if(tr[u].l >= l && tr[u].r <=r) return tr[u].v; // 如果当前结点区间被所给区间完全包围直接返回当前结点最大值
    int mid = tr[u].l + tr[u].r >>1;
    int v = 0;
   	if(l <= mid) v = query(u<<1, l ,r); // 当前结点区间分为两个区间后，左儿子区间依然与所给区间相交
    // 这里注意，因为分区间的时候是下取整，所以如果取到了等号一定是先左区间再右区间
    // 非常注意！！！
    if(r > mid) v = max(v, query(u<<1|1, l, r)); // 右儿子区间与所给区间相交。
    return v;
}
int main()
{
    cin>>n>>p;
    build(1, 1, n);
    int last = 0;
    int cnt = 0;
    for(int i = 1;i<=n;i++)
    {
        char op;
        int x;
        cin>>op>>x;
        if(op == 'A') modify(1, cnt+1, ((ll)x+last) % p), cnt++;
        else
        {
            last = query(1, cnt-x+1, cnt);
            cout<<last<<endl;
        }
    }
    return 0;
}
```

[243. 一个简单的整数问题2 - AcWing题库](https://www.acwing.com/problem/content/244/)

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long 
#define endl "\n"
const int N = 1e5 + 5;
struct node {
    int l, r;
    int sum, add;
}tr[4 * N];
int w[N];
void push_up(int u)
{
    tr[u].sum = tr[u << 1].sum + tr[u << 1 | 1].sum;
}
void push_down(int u)
{
    auto& root = tr[u], & lson = tr[u << 1], & rson = tr[u << 1 | 1];
    if (root.add)
    {
        lson.sum += (lson.r - lson.l + 1) * root.add;
        lson.add += root.add;
        rson.sum += (rson.r - rson.l + 1) * root.add;
        rson.add += root.add;
        root.add = 0;
    }
}
void build(int u, int l, int r)
{
    if (l == r) tr[u] = { l ,r , w[l], 0 };
    else
    {
        tr[u] = { l,r };
        int mid = l + r >> 1;
        build(u << 1, l, mid);
        build(u << 1 | 1, mid + 1, r);
        push_up(u);
    }
}
void modify(int u, int l, int r, int d)
{
    auto& root = tr[u];
    if (root.l >= l && root.r <= r)
    {
        root.sum += (root.r - root.l + 1) * d;
        root.add += d;
    }
    else
    {
        push_down(u);
        int mid = root.l + root.r >> 1;
        if (l <= mid) modify(u << 1, l, r, d);
        if (r > mid) modify(u << 1 | 1, l, r, d);
        push_up(u);
    }
}
int  query(int u, int l, int r)
{
    auto& root = tr[u];
    if (root.l >= l && root.r <= r)
    {
        return root.sum;
    }
    push_down(u);
    int mid = root.l + root.r >> 1;
    int sum = 0;
    if (l <= mid) sum = query(u << 1, l, r);
    if (r > mid) sum += query(u << 1 | 1, l, r);
    return sum;
}
signed main()
{
    ios::sync_with_stdio(false); cin.tie(0);
    int n, t;
    cin >> n >> t;
    for (int i = 1; i <= n; i++) cin >> w[i];
    build(1, 1, n);
    while (t--)
    {
        string op;
        cin >> op;
        if (op == "Q")
        {
            int l, r;
            cin >> l >> r;
            cout << query(1, l, r) << endl;
        }
        else
        {
            int l, r, d;
            cin >> l >> r >> d;
            modify(1, l, r, d);
        }
    }

    return 0;
}
```
