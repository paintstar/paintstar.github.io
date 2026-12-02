---
title: "模运算、快速幂、费马小定理与欧拉定理"
description: "整理同余与模运算性质、二分快速幂与乘法逆元、费马小定理以及试除法/线性筛求欧拉函数的代码模板。"
date: "2024-03-07T22:05:00+08:00"
topic: "算法基础"
tags: ["数论","快速幂","欧拉函数","数学","AcWing"]
---

## 模运算基础性质

### 求一个数模另一个数的正余数：

例如：求 x % y 的 正余数:
```cpp
int ans = (x % y + y) % y
```

### 基本运算：

```cpp
(a + b) % p = (a % p + b % p) % p

(a – b) % p = (a % p – b % p) % p

(a * b) % p = (a % p * b % p) % p

(a ^ b) % p = ((a % p) ^ b) % p
```

遇到一些前缀和相减或者其他相减计算 % p == 0的题目可以转换成%p相等来写

比如 `(a - b) % p == 0 ` 等价于 `a % p == b % p`

` (a + b) % p == 0` 等价于 `a % p == (-b % p)(数学) == (-b % p + p) % p`

这样我们就可以通过一些预处理来优化时间复杂度，对于一些 **整除** 的题目也可以转化成这种类型

## 快速幂与乘法逆元

这里用到了二进制枚举

例如$3^{9}$  = $3^{8} * 3^{1}$ ,  我们二进制枚举$9$可得1001， 本来应该预处理每个位置需要$*$3的多少次方，但是发现可以边枚举位置边更新边预处理，每次将$a*a$ 即可以更新当前位置需要$*$3的多少次方。

```cpp
int qmi(int a,int b,int c) //求a的b次方modc
{
    int res=1;
    a %= c;
    while(b)
    {
        if(b&1) res=res*a%c; //如果当前位是1则需要乘以a
        b>>=1;
        a=a*a%c; //a更新为当前位次方
    }
    return res;
} //因为有b>>=1这一步，所以时间复杂度从b变为了logb
```
[例题1.Acwing 快速幂](https://www.acwing.com/problem/content/877/)
![配图](/images/posts/algo-modular-euler-pow/image-01.png)  

**tip：**  **1e9 + 7 为质数**

[例题2.Acwing 快速幂求逆元](https://www.acwing.com/problem/content/878/)

## 费马小定理

>  费马小定理(Fermat's little theorem)是数论中的一个重要定理，在1636年提出。如果p是一个质数，而整数a不是p的倍数，则有$a^{p-1} \equiv 1 \pmod{p}$

## 欧拉函数与欧拉定理

![配图](/images/posts/algo-modular-euler-pow/image-02.png)  
![配图](/images/posts/algo-modular-euler-pow/image-03.png)  
> 当n为质数的时候，为费马定理
> 
[模板题1 求欧拉函数](https://www.acwing.com/problem/content/875/)
[模板题2 欧拉筛求欧拉函数](https://www.acwing.com/problem/content/876/)
### 模板一：求欧拉函数：
```cpp
int phi(int x)
{
    int res = x;
    for (int i = 2; i <= x / i; i ++ )
        if (x % i == 0)
        {
            res = res / i * (i - 1);
            while (x % i == 0) x /= i;
        }
    if (x > 1) res = res / x * (x - 1);

    return res;
}
```
### 模板二：用欧拉筛求欧拉函数（求很多）
```cpp
int primes[N], cnt;     // primes[]存储所有素数
int phi[N];           // 存储每个数的欧拉函数
bool st[N];         // st[x]存储x是否被筛掉

void get_eulers(int n)
{
    phi[1] = 1;  // 别忘了
    for (int i = 2; i <= n; i ++ )
    {
        if (!st[i])
        {
            primes[cnt ++ ] = i;
            phi[i] = i - 1;  //质数的欧拉函数
        }
        for (int j = 0; primes[j] <= n / i; j ++ )
        {
            int t = primes[j] * i;
            st[t] = true;
            if (i % primes[j] == 0)
            {
                phi[t] = phi[i] * primes[j];
                break;
            }
            phi[t] = phi[i] * (primes[j] - 1);
            // 用欧拉筛筛出合数 然后计算合数的欧拉函数
        }
    }
}

```
