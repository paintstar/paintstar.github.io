---
title: "单调栈与单调队列模板"
description: "整理单调栈寻找左侧最近更小元素，以及单调队列求解滑动窗口最值的原理与 C++ 模板。"
date: "2024-03-07T22:25:00+08:00"
topic: "算法基础"
tags: ["单调栈","单调队列","数据结构","滑动窗口","AcWing"]
---

## 单调栈

>  如果一个对手比你强还比你小，那你就没用了

### 和优先队列的区别：栈中元素不一定单调，但是栈顶元素即为所需元素

用来写什么左边**第一个**小的数这种第一个的问题

[830. 单调栈 - AcWing题库](https://www.acwing.com/problem/content/description/832/)

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 1e5+10;
int sk[N];
int main()
{
    int n;
    cin>>n;
    int hh = 0;
    for(int i=1;i<=n;i++)
    {
        int x;
        cin>>x;
        if(hh > 0)
        {
            if(sk[hh] < x) //如果栈顶元素比x小，那么直接输出栈顶元素并且把x入栈
            {
                cout<<sk[hh]<<" ";
                sk[++hh] = x;
            }
            else
            { //如果栈顶元素大于等于x，那么所有这些元素都没用了，全部删去并且把x入栈
                while(hh > 0 && sk[hh] >= x) hh--; 
                if(hh == 0) cout<<-1<<" ";
                else cout<<sk[hh]<<" ";
                sk[++hh] = x;
            }

        }
        else cout<<-1<<" ", sk[++hh] = x;
    }
    return 0;
}
```

## 单调队列

维护一个队列， 使得队列中的元素满足单调增或者单调减的性质

[154. 滑动窗口 - AcWing题库](https://www.acwing.com/problem/content/156/)（模板题）

```cpp
#include<bits/stdc++.h>
using namespace std;
#define endl "\n"
const int N=1e6+5;
int a[N],q[N];
int main()
{
    ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
    int n,k;
    cin>>n>>k;
    for(int i=1;i<=n;i++) cin>>a[i];
    int hh=1,tt=0; //队头，队尾
    for(int i=1;i<=n;i++)
    {
        if(hh<=tt && i-k+1 >q[hh]) hh++; 
        //i-k+1是当前滑动窗口的第一个位置，如果队列中的第一个元素的下标比他小的话，说明这个队头没用了
        while(hh<=tt && a[i]<a[q[tt]]) tt--; 
        //在后面，并且比你小，前面的数就没用了
        q[++tt]=i;
        if(i>=k) cout<<a[q[hh]]<<" ";
    }
    cout<<endl;
    hh=1,tt=0;
    for(int i=1;i<=n;i++)
    {
        if(hh<=tt && i-k+1 >q[hh]) hh++;
        while(hh<=tt && a[i]>a[q[tt]]) tt--;
        q[++tt]=i;
        if(i>=k) cout<<a[q[hh]]<<" ";
    }
    return 0;
}
```
