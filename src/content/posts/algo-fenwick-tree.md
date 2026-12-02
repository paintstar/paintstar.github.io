---
title: "树状数组原理与模板"
description: "介绍树状数组（Binary Indexed Tree）的 lowbit 原理、单点修改区间查询及结合差分实现区间修改单点查询的模板。"
date: "2024-03-07T22:35:00+08:00"
topic: "算法基础"
tags: ["树状数组","数据结构","前缀和","洛谷"]
---

树状数组可以满足**动态**单点修改并**计算前缀和**。

一般是计算**单点修改，区间查询**。用差分可以实现**区间修改，单点查询**， 不能进行**区间修改，区间查询**操作。

## 前置定义：

```cpp
#define lowbit(x) (x&(-x))
int t[maxn];
int n;
```
lowbit:其实lowbit(x)就是求x最低位的1所代表的数;

## 单点修改：向上
```cpp
void add(int k,int x)
{
    for(int i=k;i<=n;i+=lowbit(i))  
        t[i]+=x;
}
```
## 区间和：向下
```cpp
int search(int l,int r) //l为左边界，r为右边界
{
    int sum=0;
    for(int i=r;i;i-=lowbit(i)) sum+=t[i];
    for(int i=l-1;i;i-=lowbit(i)) sum-=t[i];
    return sum;  
}
```
  ##### 对树状数组的理解：
  树状数组的每一个结点表示原数组其最左叶子结点到当前结点的和。
  如
![配图](/images/posts/algo-fenwick-tree/image-01.png)
t[8]表示的是a[1]到a[8]内所有元素的和
t[6]表示a[5]到a[6]的所有元素之和
t[5]仅表示a[5]

## 模板题1：单点修改，区间和

[https://www.luogu.com.cn/problem/P3374](https://www.luogu.com.cn/problem/P3374)

## AC代码    
```cpp
#include<iostream>
using namespace std;
#define ll long long
#define lowbit(x) (x&(-x))
const int maxn = 5e5 + 10;
int t[maxn];
int n, q;
void add(int x, int k)
{
	for (int i = x; i <= n;i+=lowbit(i)) t[i] += k;
}
ll search(int l, int r)
{
	ll sum = 0;
	for (int i = r; i;i-=lowbit(i)) sum += t[i];
	for (int i = l - 1; i;i-=lowbit(i)) sum -= t[i];
	return sum;
}
int main()
{
	ios::sync_with_stdio(false); cin.tie(0); cout.tie(0);
	cin >> n >> q;
	for (int i = 1; i <= n; i++)
	{
		int k;
		cin >> k;
		add(i, k);
	}
	while (q--)
	{
		int num, x, y;
		cin >> num>> x>> y;
		if (num == 1)add(x, y);
		else cout << search(x, y) << endl;
	}
	return 0;
}
```
## 模板题2：区间修改，单点值
[https://www.luogu.com.cn/problem/P3368](https://www.luogu.com.cn/problem/P3368)
## AC代码
```cpp
#include<iostream>
using namespace std;
#define ll long long
#define lowbit(x) (x&(-x))
const int maxn = 5e5 + 10;
int t[maxn];
int b[maxn];
int n, q;
void add(int x, int k)
{
	for (int i = x; i <= n; i += lowbit(i)) b[i] += k;
}
ll search(int r)
{
	int sum = 0;
	for (int i = r; i; i -= lowbit(i)) sum += b[i];
	return sum;
}
int main()
{
	ios::sync_with_stdio(false); cin.tie(0); cout.tie(0);
	cin >> n >> q;
	for (int i = 1; i <= n; i++)
	{
		int k;
		cin >> k;
		add(i,k);
		add(i + 1, -k); //y总yyds!!（构造差分数组）
	}
	while (q--)
	{
		int flag, x, y, k;
		cin >> flag;
		if (flag == 1)
		{
			cin >> x >> y >> k;
			add(x, k);
			add(y + 1, -k);
		}
		else
		{
			cin >> x;
			cout << search(x) << endl;
		}
	}
	return 0;
}
```
