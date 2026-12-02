---
title: "欧几里得、扩展欧几里得与中国剩余定理（CRT）"
description: "整理辗转相除法求 GCD/LCM、裴蜀定理、扩展欧几里得算法以及扩展中国剩余定理合并同余方程的模板与例题。"
date: "2023-01-02T22:31:44+08:00"
topic: "算法基础"
tags: ["数论","最大公约数","扩展欧几里得","中国剩余定理","数学","AcWing"]
---

## 欧几里得求最大公约数与最小公倍数

**x，y的最大公约数与最小公倍数之积=x*y**
求最大公约数：
```cpp
int gcd(int x, int y)
{
	int z = y;
	while (x % y != 0)
	{
		z = x % y;
		x = y;
		y = z;
	}
	return z;
}
```
```cpp
int gcd(int a,int b)
{
	return b? gcd(b,a%b):a;
}
```
```cpp
int gcd(int a,int b)
{
    if(!b) return a;
    else return gcd(b, a%b);
}
```

**最小公倍数 直接x*y/z**

$lcm(x, y) = x \times y \div gcd(x, y)$

求一连串数的最大公约数就拿第一个和第二个的最大公约数与第三个找再与第四个找一直找完
比如 12  4  8  20 的最大公约数：
12 4  找到4
4 8找到4
4 20 找到4

## 关于 GCD 的常用结论

### 1. $gcd(a, b) = gcd(a, a-b)$

### 2. 公因数一定是最大公因数的因数 $d \mid a$ 且 $d \mid b \iff d \mid \gcd(a, b)$

## 裴蜀定理与扩展欧几里得算法

费蜀定理：

**ax+by = d有解的充要条件是d为 gcd(a, b) 的最大公约数的倍数**

欧几里得定理：辗转相除法求gcd：

```cpp
int gcd(int a, int b)
{
	if(!b) return a;
    else return gcd(b, a % b);
}
```

扩展欧几里得算法：ax + by = gcd(a, b) ，用于求 x 和 y

```cpp
int exgcd(int a, int b, int &x, int &y)
{
    if (!b)
    {
        x = 1, y = 0;
        return a;
    }
    int d = exgcd(b, a % b, y, x);
    y -= a / b * x;
    return d;
}
```

> 关于 $ax + by = c$ 通解的完整推导，可参考之前的笔记：[扩展欧几里得定理求 ax + by = c 的通解](/posts/csdn-128516177/)。

## 扩展中国剩余定理（CRT）

[Acwing 204](https://www.acwing.com/problem/content/206/)

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long 
int exgcd(int a,int b,int &x,int &y)
{
    if(!b)
    {
        x = 1, y= 0;
        return a;
    }
    else
    {
        int d = exgcd(b , a%b , y ,x);
        y -= a/b *x ;
        return d;
    }
}

signed main()
{
    int n;
    cin>>n;
    int a1, m1;
    cin >> a1 >> m1;
    bool ff = 1;
    for(int i = 1;i<=n-1;i++)
    {
        int a2,m2;
        cin>>a2>>m2;
        int k1 = 1,k2 = 0;
        int d = exgcd(a1,a2,k1,k2);
        if((m2 - m1) % d) 
        {
            ff = 0;
        }
        else
        {
            k1 *= (m2 - m1) /d;  // 实际上就是把两个方程合并成一个方程
            int tmp = a2/d;
            k1 = (k1 %tmp + tmp) % tmp;
            m1 = k1 * a1 + m1; // 这里记得先更新m1
            a1 = a1 * a2 / d; 
        } 
    }
    int ans = 0;
    if(!ff) ans = -1;
    else 
        ans = (m1 % a1 +a1) % a1;
    cout<<ans<<endl;
    return 0;
}
```

![QQ图片20230102222810](/images/posts/algo-gcd-exgcd-crt/image-01.jpg)
