---
title: "华中农业大学 2023 年第十二届程序设计竞赛总结（A/C/H）"
description: "华中农业大学 2023 年第十二届程序设计竞赛（牛客同步赛）赛时总结及 A、C、H 三题题解。"
date: "2023-04-15T14:39:49+08:00"
topic: "算法题目"
tags: ["牛客","校赛","位运算","枚举","模拟","算法题"]
---

[华中农业大学2023年十二届程序设计竞赛（同步赛）_ACM/NOI/CSP/CCPC/ICPC算法编程高难度练习赛_牛客竞赛OJ (nowcoder.com)](https://ac.nowcoder.com/acm/contest/54484#question)

> 赛时80分钟出了A,C,H三题，之后坐牢三个多小时，刷题量还是太少了，再接再接吧。

## A题（签到）

```cpp
#include<bits/stdc++.h> 
using namespace std;
int main(){
    string s;cin>>s;
    long long sum=0;
    for(int i=0;i<s.size();i++){
        sum+=6ll*(int)s[i];
    }
    cout<<sum<<"\n";
}
```

## C题（位运算）

我们可以发现如果一串数异或等于0的话，那么任意挑选无论多少个数，挑选的数的异或和永远等于剩下的数的异或和，因为只有相等的数异或才会为0。所以这题只需要判断一下是否一开始就所有数异或和为0，如果不是的话我们只需要改变一个数即可以使得所有数异或和为0， 所以本题的答案不是n 就是 n-1。

```cpp
#include<bits/stdc++.h>

using namespace std;
const int N = 1e9+7;

int main()
{
    int n;
    cin>>n;
    vector<int>a(n);
    for(int i=0;i<n;i++)
    {
        cin>>a[i];
       
    }
    int num=0;
    for(auto x:a){
        num=num^x;
    }
    if(num==0)cout<<n<<"\n";
    else cout<<n-1<<"\n";
    return 0;
}
```

## H题（模拟、枚举）

枚举最大值：发现有两种情况

1. 以所有的数的最大值排序，枚举最大值
2. 以所有的数的最小值排序，枚举最大值

容易发现第二种只有一种情况， 所有第二种相对容易解决只需要从头到尾扫一遍就行了，第一种情况的处理响度复杂，我们需要两个后缀数组记录把后面的数从最大值变为最小值之后的最大值mx[N], 和最小值mn[N]。

```cpp
#include<bits/stdc++.h>

using namespace std;
const int N = 5e5+10;
struct node
{
    int a, b, v, gap;
}a[N];
int mx[N], mn[N];
bool cmp(node x, node y)
{
    return x.v < y. v;
}
int main()
{
    int n;
    cin>>n;
    for(int i=1;i<=n;i++) cin>>a[i].a;
    for(int i=1;i<=n;i++) 
    {
        cin>>a[i].b;
        a[i].v = max(a[i].a, a[i].b);
        a[i].gap = abs(a[i].a - a[i].b);
    }
    sort(a+1, a+1+n, cmp);
    memset(mn, 0x3f, sizeof mn);
    int ans = 2e9;
    for(int i=n-1;i>=1;i--)
    {
        int tmp = a[i].v - a[i].gap;
        mx[i] = max(mx[i+1], tmp);
        mn[i] = min(mn[i+1], tmp);
    }
    for(int i=1;i<=n;i++)
    {
        int ff = a[i].v;
        if(mx[i+1] > ff) continue;
        if(i == 1) ans = min(ans, ff - mn[i+1]);
        else if(i == n) ans = min(ans, ff - a[1].v);
        else ans = min(ans, ff - min(a[1].v, mn[i+1]));
    }
    for(int i=1;i<=n;i++)
    {
        a[i].v = min(a[i].a, a[i].b);
        a[i].gap = abs(a[i].a - a[i].b);
    }
    sort(a+1, a+1+n, cmp);
    int ff = a[n].v;
    int ed = 2e9;
    for(int i=1;i<=n;i++)
    {
        if(a[i].v + a[i].gap > ff) ed = min(ed, a[i].v);
        else ed = min(ed, a[i].v + a[i].gap);
    }
    ans = min(ans, ff - ed);
    cout<<ans<<endl;
    return 0;
}
```
