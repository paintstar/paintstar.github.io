---
title: "2023 江西理工大学校赛：绿松家的点心题解"
description: "2023 江西理工大学校赛“绿松家的点心”两种解法整理：前缀和 + 二分，以及直接二分答案。"
date: "2023-03-02T20:00:00+08:00"
topic: "算法题目"
tags: ["校赛","前缀和","二分","贪心","算法题"]
---

这题数据水的一比，其实很多人的代码应该是过不了的~~傻狗出题人是这样的~~

方法1：前缀和+二分

我们把每一天的最小值存起来做前缀和，然后枚举哪一天早上去买，再二分前缀和，这里要注意的一点就是如果当前取到的这一天在所取的前缀和中，那么会出现一天买了两次的情况， 所以要减去这一天的最小值。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int N = 2E5 + 10;
int day[N], night[N], pre[N];
struct node
{
    int gap, w, gp;
} h[N];
bool cmp(node a, node b)
{
    return a.w < b.w;
}
void solve()
{
    int n, m;
    cin >> n >> m;
    int mn = 2e9 + 10;
    for (int i = 1; i <= n; i++)
        cin >> day[i], mn = min(mn, day[i]);
    for (int i = 1; i <= n; i++)
        cin >> night[i];
    if (mn > m) //身上的钱连最小值都买不起（穷鬼是这样的）
    {
        cout << 0 << endl;
        return;
    }
	for (int i = 1; i <= n; i++)
    {
        if (day[i] < night[i]) h[i] = {night[i] - day[i], day[i], 1};
        else h[i] = {day[i] - night[i], night[i], 2};
    }
    sort(h + 1, h + 1 + n, cmp); //按最小值排序
    for (int i = 1; i <= n; i++) pre[i] = pre[i - 1] + h[i].w;//计算最小值前缀和
    int ans = 0;
    for (int i = 1; i <= n; i++) //枚举哪一天早上去买
    {
        int l = 0, r = n;
        int tmp = 0;
        if (h[i].gp == 2) tmp += h[i].w + h[i].gap;
        else tmp += h[i].w;
        while (l < r) //二分最小值前缀和，找到满足条件的最大答案
        {
            int sum = tmp;
            int mid = l + r + 1 >> 1;
            sum += pre[mid];
            if (mid >= i) sum -= h[i].w; //一天买了两次减去最小值
            if (sum <= m) l = mid; //满足条件范围可以扩大
            else r = mid - 1; //不满足条件范围缩小
        }
        int cnt = l;
        if (i > l) cnt++;
        ans = max(cnt, ans);
    }
    cout << ans << endl;
}
signed main()
{
    solve();
}
```

方法2：二分答案 （能买多少份）

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N = 2E5 + 10;
int day[N], night[N];
int n, m;
struct node
{
    int gap, w, gp;
} h[N];
bool cmp(node a, node b)
{
    return a.w < b.w;
}
bool check(int x)
{
    bool ff = 0;
    int res = 0;
    for(int i=1;i<=x-1;i++)
    {
        res += h[i].w;
        if(h[i].gp == 1) ff = 1;
    }
    if(ff == 1) 
    {
        res += h[x].w;
        return res <= m;
    }
    int tmp = 2e9;
    for(int i=1;i<=x-1;i++)
    {
        tmp = min(tmp, h[i].gap);
    }
    if(res + tmp + h[x].w <= m) return 1;
    for(int i=x;i<=n;i++)
    {
        if(h[i].gp == 1) 
        {
            if(res + h[i].w <= m) return 1;
        }
        else if(res + h[i].w + h[i].gap <= m) return 1;
    }
    return 0;
}

void solve()
{
    cin>>n>>m;
    int mn = 2e9 + 10;
    for (int i = 1; i <= n; i++) cin>>day[i];
    for (int i = 1; i <= n; i++) cin>>night[i];
    for (int i = 1; i <= n; i++)
    {
        if (day[i] < night[i]) h[i] = {night[i] - day[i], day[i], 1};
        else h[i] = {day[i] - night[i], night[i], 2};
    }
    sort(h+1, h+1+n, cmp);
    int l = 0, r = n;
    while(l < r)
    {
        int mid = l + r + 1>> 1;
        if(check(mid)) l = mid;
        else r = mid - 1;
    }
    cout<<l<<endl;
}
signed main()
{
    solve();
}
```
