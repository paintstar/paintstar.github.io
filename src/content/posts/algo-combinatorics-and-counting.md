---
title: "组合数预处理、卢卡斯定理与全错排"
description: "总结组合数的递推预处理、阶乘逆元预处理与 Lucas 定理模板，附全错排递推公式与斐波那契通项笔记。"
date: "2023-05-17T21:50:54+08:00"
topic: "算法基础"
tags: ["组合数学","数论","数学","快速幂","AcWing"]
---

## 预处理求组合数与卢卡斯定理

### 第一种： $O(n^2)$
#### 原理：
`c[a][b] = c[a - 1][b] + c[a - 1][b - 1]`
(使用时修改a即可)

**int 范围内 a最大为33** 

```cpp
for(int i = 0 ; i <= a ; i++)
{
    for(int j = 0 ; j <= i ; j++)
    {
        if(!j)
        {
            c[i][j] = 1; //这里包括 预处理c[0][0] 的情况
        }
        else
        {
            c[i][j] = c[i - 1][j] + c[i - 1][j- 1];  //虽然会出现c[3][4]这种情况，但是结果是正确的，因为预处理了c[0][0]
        }
    }
}
```
### 第二种：预处理阶乘 $O(n \log n)$

![配图](/images/posts/algo-combinatorics-and-counting/image-01.png)

```cpp
fct[0]=1,infct[0]=1;
for(int i=1;i<=100002;i++)
{
    fct[i] =(ll)fct[i-1] * i %mod;
    infct[i] =(ll)infct[i-1]*q_mi(i,mod-2,mod)%mod;
}
```
[Acwing 组合数∥](https://www.acwing.com/problem/content/888/)
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long 
#define endl "\n"
const int N=100005,mod=1e9+7;
int fct[N],infct[N];
int q_mi(int a,int b,int c)
{
    ll res=1;
    while(b)
    {
        if(b&1) res = res*a % c;
        b>>=1;
        a=(ll)a*a%c;
    }
    return res;
}

int main()
{
    fct[0]=1,infct[0]=1;
    for(int i=1;i<=100002;i++)
    {
        fct[i] =(ll)fct[i-1] * i %mod;
        infct[i] =(ll)infct[i-1]*q_mi(i,mod-2,mod)%mod;
    }
    int t;
    cin>>t;
    while(t--)
    {
        int a,b;
        cin>>a>>b;
        cout<<(ll)fct[a]*infct[a-b]%mod*infct[b]%mod<<endl;
    }
    return 0;
}
```
### 第三种：卢卡斯定理 ： 模数较小 $O(p \log n \log p)$
![配图](/images/posts/algo-combinatorics-and-counting/image-02.png)  
[知乎 卢卡斯定理详解](https://zhuanlan.zhihu.com/p/452976974)
[Acwing 组合数Ⅲ](https://www.acwing.com/problem/content/889/)
```cpp
#include<bits/stdc++.h>
using namespace std;
#define endl "\n"
#define ll long long
int qmi(int a,int k,int p)
{
    int res = 1;
    while(k)
    {
        if(k&1) res =(ll)res * a %p;
        a=(ll) a * a  % p;
        k>>=1;
    }
    return res;
}
int c(int a,int b,int p)
{
    if(b>a) return 0;
    int res=1;
    for(int i = a,j=1;j<=b;i--,j++)
    {
        res =(ll)res * i %p;
        res =(ll)res*qmi(j,p-2,p)%p;
    }
    return res;
}
int lucas(ll a,ll b,int p)
{
    if(a<p&&b<p) return c(a,b,p);
    return (ll)lucas(a/p,b/p,p) * c(a%p,b%p,p)%p; 
}
int main()
{
    ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
    int t;
    cin>>t;
    while(t--)
    {
        ll a,b;
        int p;
        cin>>a>>b>>p;
        cout<<lucas(a,b,p)<<endl;
    }
}
```

## 全错排公式

![配图](/images/posts/algo-combinatorics-and-counting/image-03.png)  

### D(n) = (n-1)*(D(n-1) + D(n-2))

$D(1) = 0$, $D(2) = 1$

![配图](/images/posts/algo-combinatorics-and-counting/image-04.png)  

[例题 vj](https://vjudge.csgrandeur.cn/contest/510808#problem/D)

当所求n较小的时候直接运用公式递推，

较大的时候采取分段递推，用空间换时间的方法：

## 斐波那契数列通项

斐波那契数列求通项

![配图](/images/posts/algo-combinatorics-and-counting/image-05.png)
