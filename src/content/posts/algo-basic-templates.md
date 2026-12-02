---
title: "基础算法模板整理（前缀和、二维差分、离散化、三分、RMQ）"
description: "集中整理前缀和二分、二维差分、保序与哈希离散化、浮点与整数三分求单峰极值、ST 表 RMQ 与二维坐标转一维模板。"
date: "2024-03-07T21:55:00+08:00"
topic: "算法基础"
tags: ["前缀和","差分","离散化","三分","RMQ","二分","AcWing"]
---

## 前缀和二分求第 k 小

### 1.求一个数组中第k小的数

给定一个数组，要求 数组中第k小的数

比如给定 1 2 1 2 1 3 4  要求第4小的数（2）

除了用sort之外，还可以用**前缀和二分**

|  3   |  2   |  1   |  1   |
| :--: | :--: | :--: | :--: |
|  1   |  2   |  3   |  4   |

首先下标一定是有序的，以最小下标为 l , 最大下标为 r 

```cpp
int l = 1, r = 4;
while(l<r)
{
    int mid = l+r+1 >> 1;
    if(sum[mid] <= k) l = mid;
    else r = mid-1;
}
return l
```

如果需要**动态**去取数组中第k小的数，那么在**树状数组上二分**即可完成

## 二维差分

[798. 差分矩阵 - AcWing题库](https://www.acwing.com/problem/content/800/)

二维差分是针对右下方，而二维前缀和是针对左上方

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 1005;
int a[N][N], b[N][N];
void add(int x1, int y1,int x2,int y2,int c)
{
    b[x1][y1] += c;
    b[x2+1][y1] -= c;
    b[x1][y2+1] -= c;
    b[x2+1][y2+1] += c;
}
int main()
{
    int n,m,k;
    cin>>n>>m>>k;
    for(int i=1;i<=n;i++)
    {
        for(int j=1;j<=m;j++)
        {
            cin>>a[i][j];
            add(i,j,i,j,a[i][j]);
        }
    }
    while(k--)
    {
        int x1,y1,x2,y2,c;
        cin>>x1>>y1>>x2>>y2>>c;
        add(x1,y1,x2,y2,c);
    }
    for(int i=1;i<=n;i++)
    {
        for(int j=1;j<=m;j++)
            b[i][j] += b[i-1][j] + b[i][j-1] - b[i-1][j-1];
    }
    for(int i=1;i<=n;i++)
    {
        for(int j=1;j<=m;j++)
            cout<<b[i][j]<<" ";
        cout<<endl;
    }
    return 0;
}
```

## 离散化

离散化是一种把大的数据范围映射到小数据范围的算法

1. 要求保序：排序、去重+二分
![配图](/images/posts/algo-basic-templates/image-01.png)  

2. 不要求保序：map或hash
```cpp
int cnt = 0;
int get(int x)
{
    if(!mp.count(x)) mp[x] = ++cnt;
    return mp[x];
}
```

## 三分算法

三分算法是用来找单峰函数的峰值(可以是最大的峰值，也可以是最小的峰值)(其实就是极大值极小值)
对于一个函数来说如果在我们要找答案的区间是单峰的，那么我们就可以在这段区间上进行三分找到峰值
什么样的单峰函数我们不能用三分来找峰值呢，就是在我们要用的区间上出现平台(也就是一段值相等)
只有在峰值两端单调这样的函数我们才能用三分来找峰值

我们来看看浮点数三分（一般浮点数的二分和三分建议是用迭代的写法，也就是我们循环多少次二分和三分这样来压缩）：

```cpp
for(int i=1;i<=100;i++)//找极小值峰值的三分
{    
    double mid1=(R-L)/3+L;
    double mid2=(R-L)/3*2+L;
    if(f(mid1)<f(mid2)) R=mid2;
    else L=mid1;
}

for(int i=1;i<=100;i++)//找极大值的峰值
{
    double mid1=(R-L)/3+L;
    double mid2=(R-L)/3+2*L;
    if(f(mid1)>f(mid2)) R=mid2;
    else L=mid1;	
}
```

整数三分的写法

```cpp
int L=0,R=1e9;// 极小值峰值的找法
while(R-L>2)
{
    int mid1=(R-L)/3+L;
    int mid2=(R-L)/3*2+L;
    if(check(mid1)>check(mid2)) L=mid1;
    else R=mid2;
}
int ans=1e18;
for(int i=L;i<=R;i++)
{
    ans=min(ans,check(i));
}
```

```cpp
int L=0,R=1e9;//极大值峰值的找法
while(R-L>2)
{
    int mid1=(R-L)/3+L;
    int mid2=(R-L)/3+2*L;
    if(check(mid1)>check(mid2)) R=mid2;
    else L=mid1;
}
int ans=-1e18;
for(int i=L;i<=R;i++)
{
    ans=max(ans,check(i));
}
```

一点点小经验，对一个函数感觉取最小的时候取最大值的时候差不多大，然后算周围几个数看看是不是满足预期的单调性，如果满足不妨去赌一手这个函数是单峰函数

## RMQ 区间最大值查询（ST 表）

静态查询，不支持更改值，这里用来查询一个数组的任意区间的最大值，时间复杂度 **nlogn**

有点类似倍增法的dp, 状态转移方程为`f[i][j] = max(f[i][j-1], f[i+(1<<j-1)][j-1])`

其中 i 表示从 1 到 n 的第 i 个数，j表示区间长度为 2 的 j 次方，这里将一个区间除以二，分成前面部分和后面部分，然后取max

### 第一步：

预处理：

i 从 n - 1 枚举，j 从1 - $\log_2 N$  枚举 ， 算出`f[i][j]`

### 第二步：

将给定区间分为左右两个区间，各满足最大但不超过区间长度的 2 的次方的长度， 然后对两个区间取max值。

[1273. 天才的记忆 - AcWing题库](https://www.acwing.com/problem/content/1275/)

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 2e5 + 10, M = 18;
int f[N][M], a[N];

void init(int n)
{
    for (int i = n ;i>=1;i--) // 注意这里要从n到1递归，因为要用到更大的状态来状态转移
    {
        for (int j = 0; j <= 17; j++)
        {
            if (i + (1 << j) - 1 > n) break;
            if (!j) f[i][j] = a[i];
            else f[i][j] = max(f[i][j - 1], f[i + (1 << j - 1)][j - 1]);
        }
    }
}
void query(int l, int r)
{
    int len = r - l + 1; 
    int tmp = log(len) / log(2);  // 计算出以2为底的len为真数的对数，也就是以l为顶点，计算出
    // 在不超过n的情况下，长度的最大值（2的tmp次方）
    cout << max(f[l][tmp], f[r - (1 << tmp) + 1][tmp]) << endl;
}
int main()
{
    int n;
    cin >> n;
    for (int i = 1; i <= n; i++) cin >> a[i];
    int k;
    cin >> k;
    init(n);
    while (k--)
    {
        int l, r;
        cin >> l >> r;
        query(l, r);
    }
    return 0;
}
```

## 二维坐标转一维下标

下标从0开始：z = nx+y
下标从1开始：z = n(x-1)+y
