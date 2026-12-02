---
title: "素数筛法、质因数分解与约数定理"
description: "汇总试除法判素数、埃氏筛与欧拉线性筛、质因数分解、算术基本定理求约数个数与约数和，以及常见素数结论。"
date: "2024-03-07T22:10:00+08:00"
topic: "算法基础"
tags: ["数论","筛法","素因子分解","数学","AcWing"]
---

## 试除法判断素数

```cpp
bool isprime(int t)
{
  if(t==1) return false;
  for (int i= 2; i<= (int)sqrt(t); i++)
  {
     if(t % i== 0)return false;
  }
  return true;
}
```

## 埃氏筛与欧拉筛（线性筛）

- 在1e7的情况下欧拉筛比埃氏筛快近一倍，在1e6的情况下，差不多。

### 埃氏筛

n不改成sqrt(n)的原因，需要对primes数组赋值。
时间复杂度：o(nloglogn);

```cpp
int primes[N], cnt;     // primes[]存储所有素数
bool st[N];         // st[x]存储x是否被筛掉

void get_primes(int n)
{
    for (int i = 2; i <= n; i ++ )
    {
        if (st[i]) continue;
        primes[cnt ++ ] = i;
        for (int j = 2 * i; j <= n; j += i)
            st[j] = true;
    }
}

```
### 欧拉筛

时间复杂度：O(n)

```cpp
int primes[N], cnt;     // primes[]存储所有素数
bool st[N];             // st[x]存储x是否被筛掉
void get_primes(int n)
{
    for (int i = 2; i <= n; i ++ )
    {
        if (!st[i]) primes[cnt ++ ] = i;
        for (int j = 0; primes[j] <= n / i; j ++ )
        {
            st[primes[j] * i] = true;
            if (i % primes[j] == 0) break;
        }
    }
}
```
我的理解：对于（i%primes[j]==0），对于每个质数，被前面的所有质数作为跳板之后停止，然后以后面质数为跳板。对于每个合数，停止的条件是碰到最小质因数，此时两者相乘的最小质因数就是碰到的该合数的最小质因数。总而言之，合数碰到最小质因数停止，质数碰到本身停止。

## 分解质因数

> 一个结论**一个合数除了1之外的最小因数一定是质数**
> 一个合数一定可以拆成多个质数的乘积
> 只有合数才可以分解质因数

[AcWing 分解质因数模板题](https://www.acwing.com/problem/content/869/)
本模板输出的是：质因数    次方

```cpp
void divide(int x)
{
    for (int i = 2; i <= x / i; i ++ )
    {
        if (x % i == 0)  //i一定是质数
        //如果i不是质数，那么i一定可以用比i小的质数表示出来
        //所以在被i整除之前已经被比i小的质数整除了
        {
            int s = 0;
            while (x % i == 0) x /= i, s ++ ;
            cout << i << ' ' << s << endl;
        }
    }
    if (x > 1) cout << x << ' ' << 1 << endl;
    // 比sqrt（x）大的一定只有一个
    cout << endl;
}
```
 时间复杂度(<=sqrt(n))

## 试除法求约数

```cpp
vector<int> divisors(int n)
{
    vector<int> ans;
    for(int i=1;i<=n/i;i++)
    {
        if(n%i==0) 
        {
            ans.push_back(i);
            if(n/i!=i) ans.push_back(n/i);
        }

    }
    sort(ans.begin(),ans.end());
    return ans;
}
```

## 算术基本定理：约数个数与约数之和

**算术基本定理**，又称为正整数的唯一分解定理，即：每个大于1的自然数，要么本身就是质数，要么可以写为2个或以上的质数的积，而且这些质因子按大小排列之后，写法仅有一种方式。
![配图](/images/posts/algo-primes-and-divisors/image-01.png)  
int 范围内 一个数的约数最多个数为1536个，小于1600

![约数个数与约数之和公式](/images/posts/algo-primes-and-divisors/image-02.png)

![质因数分解与约数表示](/images/posts/algo-primes-and-divisors/image-03.png)

也就是说，约数个数和约数之和都可以通过分解质因数求出：

a1，a2，...ak 是每个质因数的次方数。 p1, p2, ...pk是每一个质因数。

1. 例如1200 = $2^{4}$ * 3 * $5^{2}$
所有1200的约数可以表示为$2^{a}$ * $3^{b}$ * $5^{c}$
因此有 一个数的约数的个数可以表示为 a ，b ，c的选法， 而a有a+1种，b有b+1种，c有c+1种选法，可得以下公式：

  **因子数公式：** (a1+1) * (a2+1) *. . . * (ak + 1)		a1,a2,...,ak为每个质因数的次方数

  60 = $2^{2}$ * 3 * 5 ， 因子个数为：(2+1) * (1+1) * (1+1) = 12。

  [例题1.AcWing 求约数的个数](https://www.acwing.com/problem/content/872/)

2. 60 = $2^{2}$ * 3 * 5
   约数之和即为($2^{0}$+ $2^{1}$ + $2^{2}$)* ($3^{0}$ +$3^{1}$) *($5^{0}$ + $5^{1}$) = 168 (类似于二项式定理)

## 常见素数性质与猜想

### 10000以内的素数有1229个
- 可以将maxn定义为1300

### 1e6以内的最大素数间距只有114

所以碰到有些题是可以在O(n)的循环之下再根据素数间距枚举的

### 强哥德巴赫猜想（偶数）

**即任一大于2的偶数都可写成两个[素数](https://baike.baidu.com/item/素数/115069?fromModule=lemma_inlink)之和**

### 弱哥德巴赫猜想（奇数）

**任何一个大于7的奇数都能被表示成三个奇质数的和**

奇质数：除了2之外的质数

### 猜想：

**任何一个大于6的偶数可以写成两个不相等的素数的和**

### 梅森数（麦森数）

梅森数(Mersenne number)又称麦森数，是指形如$2^p - 1$的[正整数](https://baike.baidu.com/item/正整数?fromModule=lemma_inlink)，其中指数p是素数，常记为Mp 。若其是[素数](https://baike.baidu.com/item/素数/115069?fromModule=lemma_inlink)，则称为[梅森素数](https://baike.baidu.com/item/梅森素数/816141?fromModule=lemma_inlink)。

形如$2^p - 1$ 的素数称为麦森数，**这时 P 一定也是个素数。**反之不成立。
