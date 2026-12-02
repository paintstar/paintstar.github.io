---
title: "位运算技巧、二进制枚举与进制转换"
description: "整理常用位运算性质、第 k 位查询、2 的幂判断、lowbit 统计 1 的个数、二进制子集枚举、SOS DP 高维前缀和及任意进制转换。"
date: "2024-03-07T22:00:00+08:00"
topic: "算法基础"
tags: ["位运算","二进制枚举","SOSdp","前缀和","AcWing"]
---

## 常用位运算性质（|、&、^、~）

##### | 或运算：

x<<1|1  相当于   x * 2 +1

##### & 与运算：

判断奇偶：

`if(x & 1)  puts("x为奇数") `

##### ^ 按位异或 

不进位加法

例如 ： 0⊕0=0，1⊕0=1，0⊕1=1，1⊕1=0

a ^ b = c 可以推出 a = b ^ c

任意从偶数开始的连续四个整数的异或和为0

1. 按位异或的自反性。两次运算操作，可以将最后的结果还原。
2. 任何数和0做异或值不变，和1异或结果为原操作数取反。

一个数组，除了某一个数字以外，其他的都出现了两次，找出这个数字。显然，这题借助Map可以找出；但是我们借助 异或 的性质，可以大大提高效率。遍历数组，将所有的数字异或，最终的结果即为答案

```cpp
#include<bits/stdc++.h>
using namespace std;
#define endl "\n";
#define ll long long
#define inf 0x3f3f3f3f
#define pii pair<int,int>
const int N = 2e5 + 5;
bool st[N];
int check(vector<int>v)
{
	int flag = 0;
	for (auto& i : v)
	{
		flag = flag ^ i;
	}
	return flag;
}
int main()
{
	ios::sync_with_stdio(false); cin.tie(0); cout.tie(0);
	int a[] = { 2,2,1,3,3,4,4 };
	vector<int>v(a, a + 7);
	cout << check(v)<<endl;

	return 0;
}

```

![配图](/images/posts/algo-bitwise-and-base/image-01.png)  

### 按位非运算 ~

按位非运算的本质就是取数的负值再-1

比如~2 = -3 ， ~-4 = 3

所以 **~-1 = 0**

## 求二进制第 k 位数字

```cpp
int k,ans,n;
cin>>n>>k; 
ans=n>>k&1;
```

## 判断一个数是否为 2 的幂

### 结论
```cpp
if ((a > 0) && (a & (a - 1)) == 0)
		printf("a 是 2 的幂次");
	else
		printf("a 不是 2 的幂次");
	printf("\n");
```
### 原理
#### 先介绍下&运算符
- “&” 按位与 如果两个相应的二进制位都为1，则该位的结果值为1，否则为0
- 例如：3&5 即 0000 0011 & 0000 0101 = 0000 0001 因此，3&5的值得1。

##### 将任意一个数转化成2进制，如果该数为2的次幂，会发现该数只有一位数是1其他数都是0。例如：
 $2^{1}$=0010 
$2^{2}$=0100
$2^3$=1000
##### 将数字减1得
$2^{1}$-1=0001
$2^2 - 1$=0011
$2^3 - 1$=0111
##### 注意到
$2^{1}$  &   $2^{1}$-1=0
$2^{2}$  &   $2^2 - 1$=0
$2^3$  &   $2^3 - 1$=0
##### 所以可以通过整数与其减一之后的数相与的方式判断一个数是否为2的幂次
```cpp
if ((a > 0) && (a & (a - 1)) == 0)
		printf("a 是 2 的幂次");
	else
		printf("a 不是 2 的幂次");
	printf("\n");
```

## lowbit 统计二进制中 1 的个数

```cpp
int lowbit(x)
{
    return x&-x;
}//返回二进制中从右往左第一个1表示的数。
// 例如1010 则返回2
```
```cpp
int n;
cin>>n;
int ans=0;
while(n)
{
    n-=lowbit(n);
    ans++;
}// ans则为一个数的二进制数中一的个数
```

## 二进制枚举

> 首先要知道对于一个有n个元素的集合来说，子集的个数是$2^n$个（记得包括空集）

二进制枚举可以用来 针对 对每一个元素仅存在选与不选的时候的问题

原理：每一个元素 都可以选与不选，那么n个元素总的结果数就是 $2^n$次方，选与不选又可以分别用1和0来表示。
比如说有3个物品，对每一件物品都可以选与不选，那么所有的情况数就是$2^3$次方=8，而将$2^3 - 1$转化为2进制为111刚好有三个位置，可以包括从0-111  八种情况

[例题1：ACwing92 找所有子集](https://www.acwing.com/problem/content/94/)

### AC代码：
```cpp
#include<iostream>
using namespace std;
#define endl "\n"
int a[18]={1,2,3,4,5,6,7,8,9,10,11,12,13,14,15};
int main()
{
    int n;
    cin>>n;
    for(int i=0;i<1<<n;i++)  
    {
        for(int j=0;j<n;j++)
        {
            if((i>>j&1)==1) cout<<a[j]<<' ';
        }
        cout<<endl;
    }
    return 0;
}
```
[例题2：洛谷P1036 从集合中选k个数](https://www.luogu.com.cn/problem/P1036)

### AC代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
int a[25];
bool isprime(int x)
{
	if (x == 1) return false;
	for (int i = 2; i <= (int)sqrt(x); i++)
	{
		if (x % i == 0) return false;
	}
	return true;
}
int main()
{
	int n,k;
	cin >> n>>k;
	for (int i = 0; i < n; i++) cin >> a[i];
	int cnt = 0;
	int sum = 0;
	int ans = 0;
	for (int i = 1; i < 1 << n; i++)
	{
		sum = 0, cnt = 0;
		for (int j = 0; j < n; j++)
		{
			if (i >> j & 1 == 1)
			{
				sum += a[j];
				cnt++;
			}
		}
		if (cnt == k)
			if (isprime(sum)) ans++;
	}
	cout << ans << endl;
	return 0;
}
```

## SOS DP（高维子集前缀和）

对于 `10110` 求 可以把 `1` 变为 `0` 的 子集数

这里先用 `c[i]`  把给的数据存起来

比如：给定 16  16 1 1 2  对应二进制为 10000 10000 00001 00001 00010

可以求  22  （10110） = 1 + 1 + 8 + 8 = 18

```cpp
    for(int i=0;i<17;i++) 
    {
        for(int j=0;j<(1<<17);j++)
        {
            //其实就是枚举每一个数的每一位是不是1
            //如果当前位为 1 ，说明可以把这个 1 变成 0 ， 加上变成 0 的数量
            if(j & (1<<i)) c[j] += c[j ^ (1<<i)];
        }
    }
```

## 将十进制数转换为任意进制

例如，将 n 转换为 k 进制

```cpp
#include<bits/stdc++.h>

using namespace std;

int main()
{
    vector<int>v;
    int n, k;
    cin>>n >> k;
    while(n) v.push_back(n%k), n /= k;
    for(int i=v.size()-1;i>=0;i--){
        cout<<v[i];
    }
    cout<<endl;
    return 0;
}
```

> 我的理解，一个数可以转化成 任意一个进制的 x * 0次方 +  y * 1次方 + z * 2次方 + ...
>
> 我们每次模一下这个进制，因为高位的次方数够，所以模的贡献是0，直接忽略，再除以一下这个进制，等于将
>
> 所有的次方数-1，所以就这样从最低位到最高位，到这一位的时候就说明只有这一位的数会有贡献。
