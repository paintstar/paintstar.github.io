---
title: "最近公共祖先（LCA）倍增模板"
description: "使用链式前向星存图结合 DFS 预处理倍增数组求解树上最近公共祖先（LCA），附洛谷 P3379 与训练赛例题代码。"
date: "2024-03-07T22:20:00+08:00"
topic: "算法基础"
tags: ["LCA","倍增","图论","洛谷"]
---

初次尝试LCA
[洛谷LCA模板题](https://www.luogu.com.cn/problem/P3379)
### AC代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
#define endl "\n"
#define ll long long
const int N = 5e5 + 5; 
int ne[2*N], e[2*N], head[N],idx; //无向图边数乘以二
int dep[N];
int f[N][22];
void add(int x, int y)
{
	e[idx] = y;
	ne[idx] = head[x];
	head[x] = idx++;
} //链式前向星存图
void dfs(int root, int pre) // dfs 预处理所有的上升情况
{
	int x = root;
	dep[x] = dep[pre] + 1;
	f[x][0] = pre;
	for (int i = 1; i< 22; i++)
		f[x][i] = f[f[x][i - 1]][i - 1];
	for (int i = head[x]; i != -1; i = ne[i])
	{
		int v = e[i]; // 无向图可能会有一条路径连到父节点，不存在由父节点到子节点的情况
		if (v != pre) dfs(v, x);
	}
}
ll up(int x, int d) //调整到相同位置
{
	ll res = x;
	for (int i = 0; i < 22; i++)
	{
		if ((1 << i) & d) res = f[res][i];
	}
	return res;
}
int lca(ll x, ll y)
{
	if (dep[x] < dep[y]) swap(x, y);
	x = up(x, dep[x] - dep[y]);
	if (x == y) return x;
	for (int i = 21; i >= 0; i--)
	{
		if (f[x][i] != f[y][i]) // 不相同就跳，相同就不跳
			x = f[x][i], y = f[y][i];
	}
	return f[x][0];
}
int main()
{
	memset(head, -1, sizeof head);
	int n, m, root;
	cin >> n >> m >> root;
	for (int i = 1; i <= n - 1; i++)
	{
		int a, b;
		cin >> a >> b;
		add(b, a);
		add(a, b); //无向图
	}
	dfs(root, 0);
	while (m--)
	{
		ll x, y;
		cin >> x >> y;
		cout << lca(x, y) << endl;
	}
	return 0;
}
```
[训练赛 LCA](https://vjudge.csgrandeur.cn/contest/507820#problem/F)

> 思路：问题在于如何计算出两个点之间的路径，可以求出两个点之间的lca，然后两个点分别到lca 的路径 就是两个点之间的路径。这里注意将ques从大到小排序，然后每次我要放一个或者有相同的就可以不放。
## AC代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
#define pii pair<int,int>
#define endl "\n"
const int N = 5005;
int ne[2 * N], e[2 * N], head[N],idx;
int dep[N], f[N][13];
int w[N][N];
struct q
{
	int a, b, k;
}ques[N];
bool cmp(q x, q y)
{
	return x.k > y.k;
}
void add(int x, int y)
{
	e[idx] = y, ne[idx] = head[x], head[x] = idx++;
}
void dfs(int root, int pre)
{
	dep[root] = dep[pre] + 1;
	f[root][0] = pre;
	for (int i = 1; i < 13; i++)
		f[root][i] = f[f[root][i - 1]][i - 1];
	for (int i = head[root]; i != -1; i = ne[i])
	{
		if (e[i] != pre) dfs(e[i], root);
	}
}
int up(int x, int d)
{
	for (int i = 0; i < 13; i++)
	{
		if ((1 << i) & d) x = f[x][i];
	} 2527 xcz!Q7
	return x;
}
int lca(int x, int y)
{
	if (dep[x] < dep[y]) swap(x, y);
	x = up(x, dep[x] - dep[y]);
	if (x == y) return x;
	for (int i = 12; i >= 0; i--)
	{
		if (f[x][i] != f[y][i])
			x = f[x][i], y = f[y][i];
	}
	return f[x][0];

}
vector<pii>v[5005];
int main()
{
	ios::sync_with_stdio(false); cin.tie(0); cout.tie(0);
	int n;
	cin >> n;
	memset(head, -1, sizeof head);
	for (int i = 1; i < n; i++)
	{
		int a, b;
		cin >> a >> b;
		add(a, b);
		add(b, a);
		v[i].push_back({ a,b });
		v[i].push_back({ b,a });
	}
	dfs(1, 0);
	int t;
	cin >> t;
	for (int i = 1; i <= t; i++)
		cin>>ques[i].a >>ques[i].b>>ques[i].k;
	sort(ques+1, ques +1+ t, cmp);
	bool ff = true;
	for (int i = 1; i <= t; i++)
	{
		int res = lca(ques[i].a, ques[i].b);
		int a = ques[i].a, b = ques[i].b,k=ques[i].k;
		int cnt = 0;
		if (a != res)
		{
			while (1)
			{
				if (a == res) break;
				int fa = f[a][0];
				if (!w[a][fa]||w[a][fa]==k)
				{
					cnt++;
					w[a][fa] = k;
				}
				a = fa;
			}
		}
		if (b != res)
		{
			while (1)
			{
				if (b == res) break;
				int fa = f[b][0];
				if (!w[b][fa]||w[b][fa]==k)
				{
					cnt++;
					w[b][fa] = k;
				}
				b = fa;
			}
		}
		if (cnt == 0)
		{
			ff = false;
			cout << "-1\n";
			break;
		}
		else ff = true;
	}
	if (ff)
	{
		for (int i = 1; i <= n - 1; i++)
		{
			int ans = w[v[i][0].first][v[i][0].second];
			if (ans) cout << ans << ' ';
			else
			{
				int ans = w[v[i][1].first][v[i][1].second];
				if (ans)cout << ans << ' ';
				else cout << "1 ";
			}

		}
	}
	return 0;
}
```
