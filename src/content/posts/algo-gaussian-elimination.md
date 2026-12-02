---
title: "高斯消元（列主元消去法）"
description: "介绍高斯列主元消去法在 O(n^3) 复杂度下求解线性方程组并区分唯一解、无穷多解与无解的步骤及 C++ 实现。"
date: "2023-12-09T14:33:40+08:00"
topic: "算法基础"
tags: ["高斯消元","线性代数","数论","数学"]
---

## 高斯列主元消去法

### 介绍：

在  $n^{3}$ 的时间复杂度下，解出有$n$个未知数的线性方程组。解有三种情况，分别是 **唯一解、无穷多组解、无解**

例如：

![配图](/images/posts/algo-gaussian-elimination/image-01.png)

### 解法：

**基本步骤为**：

![配图](/images/posts/algo-gaussian-elimination/image-02.png)

![配图](/images/posts/algo-gaussian-elimination/image-03.png)

原理是线性代数中的，对矩阵进行初等行列变换，不会影响矩阵的解。

如果出现 0 = 0 的 情况，有无穷多组解。

如果出现 0 = 非零 的情况，无解。

如果没有出现上面的任何情况，为一个完美阶梯型，有唯一解。

**算法步骤为：**

1. 枚举列
2. 找到当前列，值最大的一行
3. 将找到的那一行放在未确定的式子的最上面
4. 将这一行的第一个数变为1
5. 将这一行下面的所有当前列的数变为0

```cpp
#include<bits/stdc++.h>
using namespace std;
double a[105][105];
const double eps=1e-8;
int gauss(int n)
{
    int cnt=1;
    for(int c=1;c<n+1;c++)
    {
        int t=cnt;
        for(int r=cnt+1;r<=n;r++)
            if(abs(a[r][c])>abs(a[t][c])) //找绝对值最大的行
                t=r;
        if(abs(a[t][c])<eps)continue;
        for(int i=c;i<=n+1;i++) swap(a[cnt][i],a[t][i]); // 把绝对值最大的行放在第一行
        for(int i=n+1;i>=c;i--) a[cnt][i]/=a[cnt][c]; // 把第一个数变成1
        for(int i=cnt+1;i<=n;i++)  
        {
            if(abs(a[i][c])>eps)  // 大于0才需要操作
            {
                for(int j=n+1;j>=c;j--) // 因为需要用到第一个数所以要倒着来
                    a[i][j]-=a[cnt][j]*a[i][c]; // 把前面的数变成0 
            }
        }
        cnt++;
    }
    if(cnt<n+1)
    {
        for(int i=cnt;i<=n;i++)
            if(abs(a[i][n+1])>eps) return 0;  //无解
        return 1; //有无穷多组解
    }
    for(int i=n-1;i>=1;i--)
    {
        for(int j=i+1;j<=n;j++)
        {
            a[i][n+1]-=a[i][j]*a[j][n+1];
        }
    }
    return 2; // 有唯一解
}

int main()
{
    ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
    int n;
    cin>>n;
    for(int i=1;i<=n;i++)
    for(int j=1;j<=n+1;j++)
        cin>>a[i][j];
    int ans=gauss(n);
    if(ans==0) cout<<"No solution\n";
    else if(ans==1) cout<<"Infinite group solutions\n";
    else
    for(int i=1;i<=n;i++)
    {
        if(abs(a[i][n+1])<eps)  a[i][n+1] = 0;
        cout<<fixed<<setprecision(2)<<a[i][n+1]<<endl;
    }
    return 0;

}

```
