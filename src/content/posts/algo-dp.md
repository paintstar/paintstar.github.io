---
title: "动态规划（DP）学习笔记"
description: "整理背包模型（01、完全、多重及单调队列优化、分组）、线性 DP、区间 DP、树形 DP 与数位 DP 的核心思路和 C++ 模板。"
date: "2023-04-07T21:54:00+08:00"
updated: "2024-03-07T22:50:00+08:00"
topic: "算法基础"
tags: ["dp","背包","树形dp","数位dp","AcWing"]
---

## 背包模型

### 01背包问题 O(nm):

对于每一个数有两种状态，取或者不去，可以用1和0来代替，枚举个数，发现如果已知背包大小为j

`f[i][j]` 表示 只选前 i 个数，背包体积为 j 的最佳选择

那么可以得出

1. 取当前数 `f[i][j] = f[i-1][j-w]+v  `

2. 不取当前数`f[i][j] = f[i-1][j]`

所以我们可以再枚举一下背包体积，最后的 `f[n][m]` 即为答案

#### 普通版：

[423. 采药 - AcWing题库](https://www.acwing.com/problem/content/425/)

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 105, M = 1005;
int f[N][M];
int main()
{
    int m, n;
    cin>>m>>n;
    for(int i=1;i<=n;i++)
    {
        int x, w;
        cin>>x>>w;
        for(int j=0;j<=m;j++)
        {
            if(x <= j) f[i][j] = max(f[i-1][j], f[i-1][j-x]+w);
            else f[i][j] = f[i-1][j];
        }
    }
    cout<<f[n][m]<<endl;
    return 0;
}
```

一维优化写法：将第一维删去，然后**将第二层循环改为从大到小**（使用之前的状态）

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 105, M = 1005;
int f[M];
int main()
{
    int m, n;
    cin>>m>>n;
    for(int i=1;i<=n;i++)
    {
        int x, w;
        cin>>x>>w;
        for(int j=m;j>=x;j--)
        {
            f[j] = max(f[j], f[j-x]+w);
        }
    }
    cout<<f[m]<<endl;
    return 0;
}
```

#### 需要按字典序最小输出路径的01背包：

[题目详情 - L3-001 凑零钱 (pintia.cn)](https://pintia.cn/problem-sets/994805046380707840/exam/problems/994805054207279104)

```cpp
#include<bits/stdc++.h>

using namespace std;
const int N = 10005, M = 105;
int f[N][M];
int a[N];
bool vis[N][M];
//vis数组表示的是在M体积下，取第N个物品会使得当前状态更优
int main()
{
    int n,m;
    cin>>n>>m;
    for(int i=1;i<=n;i++) cin>>a[i];
    sort(a+1, a+1+n, greater<int>());
    //这里我们排序一下，那么小的就会在后面取。
    for(int i=1;i<=n;i++)
    {
        int w = a[i];
        for(int j=0;j<=m;j++)
        {
            f[i][j] = f[i - 1][j];
            if(w <= j)
            {
                if(f[i-1][j-w] + w >= f[i][j])
                {
                    f[i][j] = f[i - 1][j - w] + w;
                    vis[i][j] = 1; // 说明取第i个物品会使得体积为j的背包答案更优
                }
            } 
        }
    }
    if(f[n][m] == m)
    {
        int id = n;
        while(m)
        {
            // 因为从大到小排序了，所以后面取的更优直接输出就可以了
            if(vis[id][m]) 
            {
                m -= a[id],cout << a[id];
                if(m) cout<<' ';
            }
            id--;
        }
    }
    else cout << "No Solution\n";
}
```

### 完全背包问题 O(nm):

对于每一个数可以选很多次的问题， 我们发现这个很多次可以用当前状态来表示

完全背包问题也可以优化空间， 用类似的方法将二维优化成一维，但是这里因为使用的是当前层次的状态来更新的，所以**第二层循环 j 不需要从大到小枚举**

[3. 完全背包问题 - AcWing题库](https://www.acwing.com/problem/content/3/)

#### 最大价值: 

这里 `f[i][j] `的定义是 对于前 i 个物品， 在背包容量为 j 时选择的最大价值

```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn=1008;
int v[maxn],w[maxn],f[maxn][maxn];

int main()
{
    int n,m;
    cin>>n>>m;
    for(int i=1;i<=n;i++) cin>>v[i]>>w[i];
    for(int i=1;i<=n;i++)
    for(int j=1;j<=m;j++)
    {
        if(j<v[i]) f[i][j]=f[i-1][j];
        else f[i][j]= max(f[i-1][j],f[i][j-v[i]]+w[i]); // 只有这里与01背包不同
    } 
    cout<<f[n][m]<<endl;
    return 0;
}
```

[1371. 货币系统 - AcWing题库](https://www.acwing.com/problem/content/description/1373/)

#### 方案数：

对于求方案数的问题，也可以使用完全背包：

这里定义的 ` f[i][j]` 表示从前 i 个中随便选，且权重和为 j 的最大方案数

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int f[30][10005];
signed main()
{
    int n,m;
    cin>>n>>m;
    f[0][0] = 1; // 这里初始化很关键
    for(int i=1;i<=n;i++)
    {
        int v;
        cin>>v;
        for(int j=0;j<=m;j++)
        {
            // 和完全背包一样的思维方式
            f[i][j] = f[i-1][j];
            if(j >= v) f[i][j] += f[i][j-v]; 
        }
    }
    cout<<f[n][m]<<endl;
    return 0;

}
```

#### 判断当前 j 满不满足情况：

这里定义 `f[i][j]` 为任意选前 `i` 个物品， 能不能满足构成体积为 `j`， `f[i][j] ` = 0 或 1

 [1226. 包子凑数 - AcWing题库](https://www.acwing.com/problem/content/1228/)

```cpp
#include<bits/stdc++.h>
using namespace std;
int f[10005], v[105];
int gcd(int a, int b)
{
    return b ? gcd(b, a%b):a;
}
int main()
{
    int n;
    cin>>n;
    for(int i=1;i<=n;i++) cin>>v[i];
    int cgcd = v[1];
    for(int i=2;i<=n;i++) cgcd = gcd(cgcd, v[i]);
    if(cgcd != 1)
    {
        cout<<"INF\n";
        return 0;
    }
    f[0] = 1;
    for(int i=1;i<=n;i++)
    {
        for(int j=v[i];j<=10000;j++)
        {
            f[j] = f[j] | f[j-v[i]];
        }
    }
    int ans = 0;
    for(int j=1;j<=10000;j++)
        if(!f[j]) ans++;
    cout<<ans<<endl;
    return 0;
}
```

### 多重背包问题:

#### 朴素版:O(nms):

[4. 多重背包问题 I - AcWing题库](https://www.acwing.com/problem/content/4/)

```cpp
#include<iostream>
using namespace std;
const int maxn=109;
int v[maxn],w[maxn],s[maxn];
int f[maxn][maxn];
int main()
{
    int n,m;
    cin>>n>>m;
    for(int i=1;i<=n;i++) cin>>v[i]>>w[i]>>s[i];
    for(int i=1;i<=n;i++)
    for(int j=1;j<=m;j++)
    {
        for(int k=0;k<=s[i];k++)
        {
            if(j<k*v[i]) break;
            else f[i][j]=max(f[i][j],f[i-1][j-k*v[i]]+k*w[i]);
        }
    }
    cout<<f[n][m]<<endl;
    return 0;
}
```

#### 二进制优化版: O(nmlogs):

和完全背包不同的是，每个物品从无限个变成了有限个，设这个有限个为k个， 如果范围小的话可以O(nmk)暴力枚举来写，但是如果范围大的话，我们就需要用2进制来优化，我们可以把 k 个 分为1,2,4,8...个，然后再枚举

直接转化成了01背包问题

[5. 多重背包问题 II - AcWing题库](https://www.acwing.com/problem/content/5/)

```cpp
 #include<bits/stdc++.h>
 using namespace std;
 #define endl "\n"
 int f[2005];
 int v[12000], w[12000];
 int main()
 {
 	ios::sync_with_stdio(false);cin.tie(0);
 	int n,m;
 	cin>>n>>m;
 	int cnt = 0;
     // 先把n个物品分成了n*logs个物品
 	for(int i=1;i<=n;i++)
 	{
 		int a,b,c;
 		cin>>a>>b>>c;
 		int tmp = 1;
 		while(c >= tmp)
 		{
 			v[++cnt] = tmp * a;
 			w[cnt] = tmp * b;
 			c -= tmp;
 			tmp <<= 1;
 		}
 		if(c) v[++cnt] = a * c, w[cnt] = b * c;	
         // 注意这里会有剩余
 	}
     // 标准01背包
 	for(int i=1;i<=cnt;i++)
 	{
 		for(int j=m;j>=v[i];j--)
 		{
 			f[j] = max(f[j], f[j-v[i]]+w[i]);
 		}
 	}
 	cout<<f[m]<<endl;
 	return 0;
 } 
```

#### 单调队列优化版:O(nm):

[6. 多重背包问题 III - AcWing题库](https://www.acwing.com/problem/content/6/)

这里的r表示 **j** % **v** 的余数，其实就是拿 **v** 拿到最后面拿不了了剩下来的数

时间复杂度分析：

$
\sum_{r=0}^{v-1} \frac{m-r}{v} \approx m - \frac{v-1}{2}
$

所以总复杂度为 $O(nm)$

理解：其实就是对于第二重循环 `j`， 我们可以发现每确定一个 `j `，那么 `r =（j % v）`也是确定的，所以我们把枚举` j` 改为枚举` v` （方便进行之后的操作） 

而对于每一个 `v `， 实际上对应着每一个 `j `我们可以这样分析，然后我们发现，这可以使用滑动窗口也就是单调队列来优化， 我们用`j` （此`j`和上述`j`不一样，只是一个循环变量）来循环从` r` 开始 每次 `+ v`， 一直到超过 `m `停止， 每次往里面 加上 `f[i-1][j]`,  来实现一个单调队列滑动窗口；

然后需要注意的是，如图所示，我们在实现单调队列**更新值**的时候，比较的时候需要加上 偏移量 `w`，即加上

`(j - q[tt]) / vi * wi`  同样的，在确定当前值的最大值的时候也需要加上偏移量`(j - q[hh]) / vi * wi`

#### 二维朴素版code：

```cpp
#include <iostream>

using namespace std;

const int N = 1010, M = 20010;

int n, m;
int v[N], w[N], s[N];
int f[N][M];
int q[M];

int main()
{
    cin >> n >> m;
    for (int i = 1; i <= n; ++ i) cin >> v[i] >> w[i] >> s[i];
    for (int i = 1; i <= n; ++ i)
    {
        for (int r = 0; r < v[i]; ++ r)
        {
            int hh = 0, tt = -1;
            for (int j = r; j <= m; j += v[i])
            {
                while (hh <= tt && j - q[hh] > s[i] * v[i]) hh ++ ;
                while (hh <= tt && f[i - 1][q[tt]] + (j - q[tt]) / v[i] * w[i] <= f[i - 1][j]) -- tt;
                q[ ++ tt] = j;
                f[i][j] = f[i - 1][q[hh]] + (j - q[hh]) / v[i] * w[i];
            }
        }
    }
    cout << f[n][m] << endl;
    return 0;
}
```

#### 开个数组维护空间的一维优化code:

```cpp
#include <iostream>
#include <cstring>

using namespace std;

const int N = 1010, M = 20010;

int n, m;
int v[N], w[N], s[N];
int f[M], g[M];
int q[M];

int main()
{
    cin >> n >> m;
    for (int i = 1; i <= n; ++ i) cin >> v[i] >> w[i] >> s[i];
    for (int i = 1; i <= n; ++ i)
    {
        memcpy(g, f, sizeof g);
        for (int r = 0; r < v[i]; ++ r)
        {
            int hh = 0, tt = -1;
            for (int j = r; j <= m; j += v[i])
            {
                while (hh <= tt && j - q[hh] > s[i] * v[i]) hh ++ ;
                while (hh <= tt && g[q[tt]] + (j - q[tt]) / v[i] * w[i] <= g[j]) -- tt;
                q[ ++ tt] = j;
                f[j] = g[q[hh]] + (j - q[hh]) / v[i] * w[i];
            }
        }
    }
    cout << f[m] << endl;
    return 0;
}
```

### 分组背包问题 O(nmk):

直接暴力枚举第k组选第几个，这里有一个注意的点就是循环的顺序是不能换的

```cpp
#include<bits/stdc++.h>
using namespace std;
int f[105], s[105], v[105][105], w[105][105];
int main()
{
	int n,m;
	cin>>n>>m;
	for(int i=1;i<=n;i++)
	{
		cin>>s[i];
		for(int j=1;j<=s[i];j++) cin>>v[i][j]>>w[i][j];
	}
	for(int i=1;i<=n;i++)
	{
		for(int j=m;j>=0;j--)
		{
		    for(int k=1;k<=s[i];k++)
		    {
		        if(j >= v[i][k]) f[j] = max(f[j], f[j-v[i][k]]+w[i][k]);
		    }
		}
	}
	cout<<f[m]<<endl;
	return 0;
}
```

## 线性dp

### 最长上升子序列问题：

#### $O(n^{2})$:

[895. 最长上升子序列 - AcWing题库](https://www.acwing.com/problem/content/897/)

```cpp
#include<bits/stdc++.h>
using namespace std;
#define pii pair<int,int>
const int N = 1005;
int a[N];
int f[N];

int main()
{
    int n;
    cin>>n;
    for(int i=1;i<=n;i++) cin>>a[i];
    f[1] = 1;
    for(int i=2;i<=n;i++){
        for(int j=1;j<i;j++){
            if(a[i] > a[j]){
                f[i] = max(f[i], f[j]+1);
            }
        }
        f[i] = max(f[i], 1);
    }
    int ans = 0;
    for(int i=1;i<=n;i++) ans = max(ans, f[i]);    
    cout<<ans<<endl;
    return 0;
}
```

#### $O(n \log n)$:

这里其实已经有点不像dp了， 我们可以用一个栈来存储每一个长度结尾的最后一个值（最小）， 容易发现以长度1、长度2、长度3...结尾的最小值是递增的， 如果不是递增那么会和前面的冲突，那么我们只需要从头往后遍历一遍，同时维护栈，碰到比栈顶的元素（所有的最小值最大的元素）就入栈，如果比栈顶元素小，那么就二分出第一个大于等于该值的数，替换一下来维护栈。这里一定是大于等于，如果是大于的话会出现替换之后不满足栈元素单调递增的 

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 1E5+5;
int q[N];

int main()
{
	int n;
	cin >> n;
	vector<int>a(n + 1);
	for (int i = 1; i <= n; i++) cin >> a[i];
	int tt = 0;
	for (int i = 1; i <= n; i++)
	{
		if(i == 1) q[++tt] = a[i];
		else
		{
		    if(a[i] > q[tt]) q[++tt] = a[i];
		    else
		    {
        		int l = 1, r = tt;
        		while(l<r)
        		{
        			int mid = l+r>>1;
        			if(q[mid] >= a[i]) r = mid;
        			else l = mid+1;
        		}
                q[l] = a[i];
		    }
 		}
	}
	cout<<tt<<endl;
	return 0;
}
```

### 最长公共子序列问题：

[897. 最长公共子序列 - AcWing题库](https://www.acwing.com/problem/content/899/)

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 1005;
int f[N][N];
int main()
{
    int n1,n2;
    cin>>n1>>n2;
    string s1, s2;
    cin>>s1>>s2;
    s1 = " " + s1, s2 = " " + s2;
    for(int i=1;i<=n1;i++)
    {
        for(int j=1;j<=n2;j++)
        {
            if(s1[i] == s2[j]) f[i][j] = f[i-1][j-1] + 1;
            else f[i][j] = max(f[i-1][j], f[i][j-1]);
        }
    }
    cout<<f[n1][n2]<<endl;
    return 0;
}
```

如果需要输出具体序列，可以使用map来存储：

```cpp
#include<bits/stdc++.h>
using namespace std;
#define pii pair<int,int>
const int N = 1005;
int f[N][N];
map<pii, string>mp;
int main()
{
    int n1,n2;
    cin>>n1>>n2;
    string s1, s2;
    cin>>s1>>s2;
    s1 = " " + s1, s2 = " " + s2;
    for(int i=1;i<=n1;i++)
    {
        for(int j=1;j<=n2;j++)
        {
            if (s1[i] == s2[j]){
                f[i][j] = f[i-1][j-1] + 1;
                mp[{i, j}] = mp[{i-1, j-1}] + s1[i];
            } 
            else {
                if(f[i-1][j] >= f[i][j-1]){
                    f[i][j] = f[i-1][j];
                    mp[{i, j}] = mp[{i-1, j}];
                }else{
                    f[i][j] = f[i][j-1];
                    mp[{i, j}] = mp[{i, j-1}];
                }
                
            }
        }
    }
    cout<<f[n1][n2]<<endl;
    cout<<mp[{n1, n2}]<<endl;
    return 0;
}
```

### 最短编辑距离：

[902. 最短编辑距离 - AcWing题库](https://www.acwing.com/problem/content/904/)

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 1005;
int f[N][N];
int main()
{
    int n1,n2;
    string s1, s2;
    cin>>n1>>s1>>n2>>s2;
    s1 = " " + s1, s2 = " " + s2;
    for(int i=1;i<=n1;i++) f[i][0] = i;
    for(int i=1;i<=n2;i++) f[0][i] = i;
    for(int i=1;i<=n1;i++)
    {
        for(int j=1;j<=n2;j++)
        {
              f[i][j] = min(f[i-1][j], f[i][j-1])+1;
              if(s1[i] == s2[j]) f[i][j] = min(f[i][j], f[i-1][j-1]);
              else f[i][j] = min(f[i][j], f[i-1][j-1]+1);
        }
    }
    cout<<f[n1][n2]<<endl;
    return 0;
}
```

### 最大子段和：
[P1115 最大子段和 - 洛谷 | 计算机科学教育新生态 (luogu.com.cn)](https://www.luogu.com.cn/problem/P1115)

$f[i]$  表示所有以 $i$ 结尾的连续子段的和的最大值

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 2e5+5;
int f[N], a[N];
int main()
{
    int n;
    cin>>n;
    for(int i=1;i<=n;i++) cin>>a[i];
    for(int i=1;i<=n;i++) f[i] = max(f[i-1]+a[i], a[i]);
    int ans = -2e9;
    for(int i=1;i<=n;i++) ans = max(ans, f[i]);
    cout<<ans<<endl;
    return 0;
}
```

### 最大多段不重复子段和：

#### 两段：

这题是上一题的升级版。

首先，针对要求 **两个 **最大不重复子段和

[1051. 最大的和 - AcWing题库](https://www.acwing.com/problem/content/description/1053/)

我们可以用两个数组，分别dp前i个，以及i之后的最大值，然后枚举最后一个值，需要注意的是后面那个需要用两种状态。然后注意值可能为负数所以要初始化为-inf。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define endl "\n"
#define inf 0x3f3f3f3f
void solve()
{
    int n;
    cin >> n;
    vector<int> a(n + 5);
    vector<int> fp(n + 5, -inf);
    vector<vector<int>>fe(n + 5, vector<int>(2, -inf));
    for (int i = 1; i <= n; i++)
        cin >> a[i];
    for (int i = 1; i <= n; i++)
    {
        fp[i] = max(a[i], fp[i - 1] + a[i]);
    }
    for (int i = n; i >= 1; i--)
    {
        fe[i][0] = max(fe[i+1][1], fe[i+1][0]);
        fe[i][1] = max(a[i], fe[i + 1][1] + a[i]);
    }
    int ans = -2e9;
    for (int i = 1; i < n; i++)
    {
        ans = max({ans, fp[i] + fe[i + 1][0], fp[i] + fe[i+1][1]});
    }
    cout << ans << endl;
}
int main()
{
    ios::sync_with_stdio(false);cin.tie(0);
    int t;
    cin >> t;
    while (t--)
        solve();
    return 0;
}
```

#### m段：

[Problem - 1024 (hdu.edu.cn)](https://acm.hdu.edu.cn/showproblem.php?pid=1024)

$f[i][j]$  表示在前 $j$ 个数中选择了 $i$ 段，并且选择了 $a[j]$ 的所有选择的最大i段不重复子段和

然后我们发现这题的n为1e6如果开 $n^{2}$ 会炸， 所以我们想办法优化一下，容易发现我们可以 $f[i-1][k]$ 我们可以在上一轮就把它记下来（用一个pre数组代替他），然后把第一维省略，

这里还有一个注意的地方就是在 $j$ 的循环下只能更新 $pre[j-1]$  ，不然就无法保证是上一轮的状态，所以这里用了一个ans来更新（妙啊）

```cpp
#include<bits/stdc++.h>
using namespace std;
#define endl "\n"
#define int long long
const int N = 1e6+5;
int a[N], pre[N], f[N];

signed main()
{
	int n,m;
	while(cin>>n>>m)
	{
		for(int i=1;i<=m;i++) cin>>a[i];
		int ans = -2e9;
		for(int i=1;i<=n;i++)
		{
			ans = -2e9;
			for(int j=i;j<=m;j++)
			{
				f[j] = max(f[j-1], pre[j-1]) + a[j];
				pre[j-1] = ans; //ans是上一轮的最大值。
				ans = max(ans, f[j]); // 更新当前轮的最大值
			}
		}
		for(int j=1;j<=m;j++)
			pre[j] = f[j] = 0;
		cout<<ans<<endl;
	}
}
```

### cf例题：

#### div4 H 计算区间与和为k的区间数

[https://codeforces.com/contest/1829/problem/H](https://codeforces.com/contest/1829/problem/H)

```cpp
#include <bits/stdc++.h>
using namespace std;
#define ll long long
#define endl "\n"
#define pii pair<int, int>
#define int long long
const int N = 2e5 + 5, mod = 1e9 + 7;
int f[N][70];

void solve()
{
    int n, m;
    cin >> n >> m;
    vector<int>v(n + 1);
    for (int i = 1; i <= n; i++) cin >> v[i];
    f[1][v[1]] = 1;
    for (int i = 2; i <= n; i++)
    {
        int tmp = v[i];
        f[i][tmp]++;
        for (int k = 0; k <= 63; k++)
        {
            if (!f[i - 1][k]) continue;
            f[i][k] += f[i-1][k];
            int j = k & tmp;
            f[i][j] = (f[i - 1][k] + f[i][j]) % mod;
        }
    }
    int ans = 0;
    for (int i = 0; i <= 63; i++)
    {
        int res = 0, t = i;
        while (t)
        {
            if (t & 1) res++;
            t >>= 1;
        }
        if (res == m) ans = (ans + f[n][i]) % mod;
    }
    cout << ans << endl;
    for(int i=1;i<=n;i++)
    {
        for(int j=0;j<=63;j++)
            f[i][j] = 0;
    }
}

signed main()
{
    ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
    int t;
    cin >> t;
    while (t--)
        solve();
    return 0;
}
```

### 缩区间成点：

#### 洛谷奶牛区间吃草问题（区间不能重复）：

这题可以学到，区间不外乎一个l, 一个r， 我们可以考虑一下排序，从排序又可以联想到二分

[记录详情 - 洛谷 | 计算机科学教育新生态 (luogu.com.cn)](https://www.luogu.com.cn/record/110056031)

```cpp
#include<bits/stdc++.h>
using namespace std;
#define endl "\n"
#define pii pair<int,int>

const int N = 1.5E5 + 10;
pii a[N];
bool cmp(pii x, pii y)
{
    return x.second < y.second;
}
int f[N];
bool check(int mid, int top)
{
    if(a[mid].second < top) return 1;
    else return 0;
}
int main()
{
    int n;
    cin>>n;
    for(int i=1;i<=n;i++)
    {
        int l, r;
        cin>>l>>r;
        a[i] = {l, r};
    }
    sort(a+1, a+1+n, cmp);
    for(int i=1;i<=n;i++)
    {
        int top = a[i].first;
        int l = 1, r = i;
        while(l < r)
        {
            int mid = l + r + 1 >> 1;
            if(check(mid, top)) l = mid;
            else r = mid-1;
        }
        int k = l;
        if(a[k].second >= top) f[i] = max(f[i-1], a[i].second - a[i].first + 1);
        else
        {
            f[i] = max(f[i-1], f[k] + a[i].second - a[i].first + 1);
        }
    }
    cout<<f[n]<<endl;
    return 0;
}
```

#### dp x,y 问题

[statement.pdf (codeforces.com)](https://codeforces.com/gym/104207/attachments/download/19250/statement.pdf)

G题：

这题虽然给的是区间，但是我们dp的却是1-n而不是区间，`ri[i]`表示从当前坐标开始选择区间使其到能到的**最右边的值**， `f[i][j]` 表示从1 - i这个物品， 能选k次的情况下能获得的最大不同物品数（贡献）。

能支撑这个dp的是一个结论，就是如果你要选当前第i个物品，那么你一定是选一个包括当前点，并且尽可能到右边的区间，因为是从小到大枚举的i， 右边的都是有效贡献，肯定越多越好。

> （写这种题一定不能被区间束缚住了，这题虽然给的是区间，但是我们不管是从dp角度（点），还是dp顺序（完全不管区间顺序）上来说都抛弃了区间这个条件）

```cpp
#include<bits/stdc++.h>

using namespace std;
const int N = 2005;
int f[N][N], ri[N];
#define endl "\n"
int ca = 0;
void solve()
{
    int n,m,k;
    cin>>n>>m>>k;
    memset(f, 0, sizeof f);
    memset(ri, 0, sizeof ri);
    while(m--)
    {
        int l,r;
        cin>>l>>r;
        while(l<=r)
        {
            ri[l] = max(ri[l], r);
            l++;
        } 
    }
    for(int i=1;i<=n;i++)
    {
        for(int j=1;j<=k;j++)
        {
            f[i][j] = max(f[i][j], f[i-1][j]);
            f[ri[i]][j] = max(f[i-1][j-1]+ri[i]-i+1, f[ri[i]][j]);
        }
    }
    cout<<"Case #"<<++ca<<": "<<f[n][k]<<endl;
}

int main()
{
    int t;
    cin>>t;
    while(t--) solve();
}
```

### 最长连续递增子序列

[4517. 最长连续递增序列 - AcWing题库](https://www.acwing.com/problem/content/4520/)

直接从左到右扫一遍，遇到比前面小的停下来就OK了

```cpp
#include<bits/stdc++.h>
using namespace std;

int main()
{
    int n;
    cin>>n;
    vector<int>a(n+1);
    for(int i=1;i<=n;i++) cin>>a[i];
    int res = 0, ans = 0;
    a[0] = -2e9;
    for(int i=1;i<=n;i++)
    {
        if(a[i] <= a[i-1]) res = 1;
        else res++;
        ans = max(ans, res);
    }
    cout<<ans<<endl;
    return 0;
}
```
## 区间dp

### 石子合并：

[282. 石子合并 - AcWing题库](https://www.acwing.com/problem/content/284/)

平常写的线性dp的第一维都是从开头到结尾，是一种线性的操作，表示前 i 个怎么怎么样，第二维也是线性的，表示前 i 个的什么什么状态，比如 前 i 个 ，可以挑着加起来为 j 的方案数。这样就可以枚举 i， 枚举 j，两维都是线性的来进行dp。但是有时候这样状态是转移不了的，这个时候就不能用线性dp了。

区间 dp 就是可以将 i 和 j 变为一种区间，表示从 i 到 j 这个区间的状态，比如石子合并这题，表示 区间 i 到 j 合并成一堆全部方案。

这样 **区间 i 到 j 的状态 就可以用 更小的区间状态来表示**，比如这里使用了 区间 i 到 k， 区间 k+1 到 j 来表示，这就像线性dp第i个状态用第 i -1 个的状态来表示，所以枚举的时候，要先枚举小的区间长度，就和线性dp枚举i一样，枚举了区间长度，再确定起点，终点就可以定义了。再去枚举中点就结束了。

> 需要注意的是 计算终点的时候 应当判断终点不能越界
>
> 时间复杂度分析，表面上是$n^3$，实际上因为终点越界直接break到不了$n^3$，n为1000以下都可以考虑冲

区间dp一般形式：
枚举长度、枚举起点、定义起点，终点、枚举中间值。
至于为什么先枚举长度呢？因为这里是 **把长区间分成短区间** ，先枚举长度也就是小于该区间长度的值都已经算完了，可以全部拿来状态转移

```cpp
#include<bits/stdc++.h>
using namespace std;
#define endl "\n"
#define ll long long
const int N = 305;
int dp[N][N];
int a[N];
int pre[N];
int main(){
    ios::sync_with_stdio(false);
    int n;
    cin>>n;
    for(int i=1;i<=n;i++){
        cin>>a[i];
        pre[i] = pre[i-1] + a[i];
    }
    for(int len=2;len<=n;len++){
        for(int i=1;i<=n;i++){
            int j = i + len - 1;
            if(j > n) break;
            dp[i][j] = 1e9;
            for(int mid = i;mid<j;mid++){
                dp[i][j] = min(dp[i][j], dp[i][mid] + dp[mid+1][j] + pre[j] - pre[i-1]);
            }
        }
    }
    cout<<dp[1][n]<<endl;
    return 0;
}
```

### 祖玛游戏

[B-吃糖果_华东交通大学2023年ACM"双基"程序设计竞赛 (nowcoder.com)](https://ac.nowcoder.com/acm/contest/69035/B)

这题区间dp的区间转移有一点难想到，就是最后两步，可能是分为左右两个区间，也可能是从中间吃一个区间，再全部吃，针对后者，又可以用`i 到 j-1`和 `i+1 到 j`两个区间的min来优化。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define ll long long
#define endl "\n"
const int N = 1005;
int dp[N][N];

void solve(){
    int n,k;
    cin>>n>>k;
    string s;
    cin>>s;
    s = " " + s;
    for(int i=1;i<=n;i++) dp[i][i] = 1;
    for(int len=2;len<=n;len++){
        for(int i=1;i<=n;i++){
            int j = i + len - 1;
            if(j > n) break;
            dp[i][j] = 2e9;
            if(s[i] == s[j]) dp[i][j] = min({dp[i][j], dp[i+1][j], dp[i][j-1]});
            for(int mid = i;mid<j;mid++){
                dp[i][j] = min(dp[i][j], dp[i][mid] + dp[mid+1][j]);
            }
            
            // cout<<i<<" "<<j<<" "<<dp[i][j]<<endl;
        }
    }
    if(dp[1][n] > k ) cout<<"NO\n";
    else cout<<"YES\n";
}

int main()
{
    int t;
    cin>>t;
    // t = 1;
    while(t--){
        solve();
    }
    return 0;
}
```

## 树形dp

树形dp其实就是在树上（或者把图看成树进行操作）进行递推，用子节点更新父节点，用父节点更新子节点

### 用子节点更新父节点：

[1072. 树的最长路径 - AcWing题库](https://www.acwing.com/problem/content/1074/)

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 1E4+5, M = 2 * N;
int e[M], ne[M], w[M], h[N], idx;
void add(int a, int b, int c)
{
    e[idx] = b, w[idx] = c, ne[idx] = h[a], h[a] = idx++;
}
int ans = 0;
int dfs(int u, int fa)
{
    int d1 = 0, d2 = 0;
    for(int i=h[u];i!=-1;i=ne[i])
    {
        int j = e[i];
        if(j == fa) continue;
        int dist = dfs(j, u) + w[i];
        if(dist > d1) d2 = d1, d1 = dist;
        else if(dist > d2) d2 = dist;
    }
    ans = max(ans, d1 + d2);
    return d1;
}
int main()
{
    int n;
    cin>>n;
    memset(h, -1, sizeof h);
    for(int i=1;i<=n-1;i++)
    {
        int a, b, c;
        cin>>a>>b>>c;
        add(a, b, c), add(b, a, c);
    }
    dfs(1, -1);
    cout<<ans<<endl;
    return 0;
}
```

### 用子节点更新父节点，同时用父节点更新子节点

这题其实就是我们先把图当做树来分析，假定1号点为根节点，那么对于每个点，往下有一个`d1[i]`, 和一个`d2[i]`分别表示在当前树下，以`i`为根节点往下的最长路和次长路， 还有一个`up[i]` 表示从当前`i` 点往上走的最长路， 对于前两者我们可以用子节点更新父节点的方法计算出来， 对于后者我们可以在已经计算出前两者的情况下用父节点更新子节点的方式计算出来。

用父节点更新子节点的时候因为是dfs从根节点下来的，所以上一层的状态都已经被计算过了，所以可以直接用父节点的up来更新子节点的up

[1073. 树的中心 - AcWing题库](https://www.acwing.com/problem/content/1075/)

```cpp
#include <bits/stdc++.h>

using namespace std;
const int N = 1e4+5, M = 2 * N;
int h[N], e[M], w[M], ne[M], idx;
void add(int a, int b, int c)
{
    e[idx] = b, w[idx] = c, ne[idx] = h[a], h[a] = idx++;
}
int d1[N], d2[N], p[N], up[N];
int dfs_d(int u, int f)
{
    for(int i=h[u];i!=-1;i=ne[i])
    {
        int j = e[i];
        if(j == f) continue;
        int tmp = dfs_d(j , u) + w[i];
        if(tmp > d1[u]) d2[u] = d1[u], d1[u] = tmp, p[u] = j;
        else if(tmp > d2[u]) d2[u] = tmp;
    }
    return d1[u];
}
void dfs_u(int u, int f)
{
    // 以当前点为父节点，更新所有子节点的值
    for(int i=h[u];i!=-1;i=ne[i])
    {
        int j = e[i];
        if(j == f) continue;
        if(p[u] != j) up[j] = max(d1[u], up[u])+w[i];
        else up[j] = max(d2[u], up[u])+w[i];
        dfs_u(j, u);
    }
}
int main()
{
    int n;
    cin>>n;
    memset(h, -1, sizeof h);
    for(int i=1;i<n;i++)
    {
        int a, b, c;
        cin>>a>>b>>c;
        add(a, b, c), add(b, a, c);
    }
    dfs_d(1, -1);
    dfs_u(1, -1);
    int res = d1[1];
    // for(int i=1;i<=n;i++)
    // {
    //     cout<<d1[i]<<" "<<d2[i]<<" "<<up[i]<<endl;
    // }
	//这里注意叶子结点只有up[i]， 根节点只有d1[i]和d2[i]
    for(int i=2;i<=n;i++)
    {
       if(h[i] == -1) res = min(res, up[i]);
       else res = min(res, max(up[i], d1[i]));
    }
    cout<<res<<endl;
    return 0;
}
```

## 数位dp

技巧1 ： 把区间`[x, y]` 转化为 `f[y] - f[x-1]`

技巧2 ：从树的角度去考虑

数位dp的题目，一般都是给定一个区间，然后可以从数的位数来进行思考

数位dp模板：

```cpp
int dp(int n){
    //判断边界
    if(!n) return 0; 
    vector<int>v;
    //进制转换，转换成多少位，没有要求就转换成10进制
    while(n){
        v.push_back(n%b);
        n /= b;
    }
    //last为之前位数的影响
    int ans = 0, last = 0;
    for(int i=v.size()-1;i>=0;i--){
        int x = v[i];
        //枚举左边
        for(int i=0;i<=x-1;i++)
        //处理右边x
        .......
   
        if(i == 0 && .....){
            //处理最右边
        }
    }
    return ans;
}
```

[1081. 度的数量 - AcWing题库](https://www.acwing.com/problem/content/1083/)

这题从树的角度去考虑，对数的位数进行操作。把数化为n进制，然后对每一位进行分析。

![配图](/images/posts/algo-dp/image-01.png)

```cpp
#include<bits/stdc++.h>

using namespace std;
const int N = 35;
int l, r, k, b;

int c[N][N];
//预处理求组合数
void init(int n){
    for(int i=0;i<=n;i++){
        for(int j=0;j<=i;j++){
            if(j == 0) c[i][j] = 1;
            else c[i][j] = c[i-1][j-1] + c[i-1][j];
        }
    }
}
int dp(int n){
    vector<int>v;
    while(n){
        v.push_back(n%b);
        n /= b;
    }
    //last为之前位数的影响，这里是已经确定的1的个数
    int ans = 0, last = 0;
    for(int i=v.size()-1;i>=0;i--){
        
        int x = v[i];
        //左侧（0 - x-1）大于0才有贡献
        if(x){
            //左侧算0的贡献
            ans += c[i][k-last];
            if(x > 1){
                //左侧算1的贡献
                if(k - last - 1 >= 0) ans += c[i][k-last-1];
                break;
            }else{
                //右侧如果为1才可以继续，这里的贡献继续划分，所以不用加
                last++;
                if(last > k) break;
            }
        }
        // 最右边不划分了，这里要加贡献
        if(!i && last == k) ans++;
    }
    return ans;
}
int main()
{
    cin>>l>>r>>k>>b;
    // cin>>r;
    init(33);
    cout<<dp(r) - dp(l-1);
    return 0;
}
```

[1082. 数字游戏 - AcWing题库](https://www.acwing.com/problem/content/1084/)

这道题一样换成树去考虑，左边分为 last 到 x-1，右边分为x，last 到 x - 1的含义是第一位，后面的位数随便填，这里采用了线性dp来写，然后右边 x ，再考虑第二位，如果第二位比 x 小，直接break，循环下去。

![配图](/images/posts/algo-dp/image-02.png)

```cpp
#include<bits/stdc++.h>

using namespace std;
#define endl "\n"
int f[35][12];
int dp2(int fir, int n){
	if(n == 0){
		return 1;
	}
	memset(f, 0, sizeof f);
	for(int i=fir;i<=9;i++) f[1][i] = 1;
	for(int i=2;i<=n;i++){
		for(int j=0;j<=9;j++){
			for(int k=0;k<=j;k++){
				f[i][j] += f[i-1][k];
			}
		}
	}
	int ans = 0;
	for(int i=0;i<=9;i++){
		ans += f[n][i];
	}
	return ans;
}
int dp1(int n){
	if(!n) return 1;
	vector<int>v;
	while(n){
		v.push_back(n % 10);
		n /= 10;
	}
	int ans = 0, last = 0;
	for(int i=v.size()-1;i>=0;i--){
		int x = v[i];
		if(x < last) break;
		for(int num=0;num<x;num++){
			if(num >= last) ans += dp2(num, i);
		}
		if(i == 0 && last <= x) ans++;
		last = x;
	}
	return ans;
}

int main(){
	int a,b;
	while(cin>>a && cin >> b){
//		cout<<dp1(b) <<endl<<dp1(a-1)<<endl;
		cout<<dp1(b) - dp1(a-1)<<endl;
	}
	return 0;
}
```
