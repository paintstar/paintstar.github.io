---
title: "Trie 字典树与最大异或问题"
description: "总结 Trie 字典树的数组实现方式，涵盖字符串统计以及基于 01-Trie 的最大异或对、最大异或和问题模板。"
date: "2023-02-28T12:14:41+08:00"
topic: "算法基础"
tags: ["Trie","数据结构","字符串","位运算","AcWing"]
---

## 1.trie树是用来**存储和查询字符串**的数据结构

基本用法：开一个`son[N][26]`数组来存储每一个结点a,b,c,d,...z的儿子是哪一个结点，然后cnt数组标记以`cnt[i]`结尾的字符串的个数。

[AcWing 835. Trie字符串统计 - AcWing](https://www.acwing.com/activity/content/problem/content/883/)

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 1e5 + 10;

int son[N][26],cnt[N], idx; // idx为每一个字符的编号,cnt[i]存储的是每个以i结尾的字符的个数
// son[i][j]存储的是每个i字符的第j个儿子的编号
// 0同时代表根节点和空节点
void insert(string s) 
{
    int p = 0; // p理解成指针，刚开始指向根节点
    for(int i = 0;i<s.size();i++)
    {
        int u = s[i]-'a';
        if(!son[p][u]) son[p][u] = ++idx; // 没找到就新建一个结点
        p = son[p][u]; // 指针移动
    }
    cnt[p]++; // p指向了末尾节点
}
int query(string s)
{
    int p = 0;
    for(int i = 0;i<s.size();i++)
    {
        int u = s[i] -'a';
        if(!son[p][u]) return 0; //与插入基本一致，只是从新建结点变成了返回0
        p = son[p][u];
    }
    return cnt[p]; //p结点到了最后一个结点，返回以p结点为结尾的字符串个数
}
void solve() 
{
    char c;
    cin>>c;
    string s;
    cin>>s;
    if(c == 'I') insert(s);
    else cout<<query(s)<<endl;
}
int main()
{
    int T;
    cin>>T;
    while(T--) solve();
    return 0;
}
```

## 2.求最大异或对

把数变成2进制串丢进去,  从高往低找， 因为最多只有两个儿子，所有只有两种情况，有不同就走不同， 没有不同就走相同，只要把2进制的数从高位开始存储就可以保证最后的答案最大。

注意**son里面的第一维度是点的数量**。

[AcWing 143. 最大异或对（算法基础课） - AcWing](https://www.acwing.com/activity/content/problem/content/8090/)

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 1E5+5, M = 31 * N;
int a[N], son[M][2], idx; // 这里注意son的第一维是点的数量
// 这题数有1e5个， 每个拆成二进制有31个， 所以M = 31 * N 
void insert(int x)
{
    int p = 0;
    for(int i=30;i>=0;i--)
    {
        int u = (x >> i) & 1;
        if(!son[p][u]) son[p][u] = ++idx;
        p = son[p][u];
    }
}
int query(int x)
{
    int p = 0;
    int tmp = 0;
    for(int i=30;i>=0;i--)
    {
        int u = (x >> i) & 1;
        if(son[p][!u])  tmp += 1<<i, p = son[p][!u];
        else p = son[p][u];
    }
    return tmp;
}
int main()
{
    int n;
    cin>>n;
    for(int i=1;i<=n;i++)
    {
        cin>>a[i];
        insert(a[i]);
    }
    int ans = 0;
    for(int i=1;i<=n;i++) ans = max(ans, query(a[i]));
    cout<<ans<<endl;
    return 0;
}
```

[Problem - 1285D - Codeforces](https://codeforces.com/problemset/problem/1285/D)

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long 
const int N = 1e5 + 10;
int son[30 * N][2], idx;

void insert(int x)
{
    int p = 0;
    for (int i = 29; i >= 0; i--)
    {
        int u = x >> i & 1;
        if (!son[p][u]) son[p][u] = ++idx;
        p = son[p][u];
    }
}
int merge(int p, int k)
{
    if (k < 0) return 0;
    if (!son[p][0]) return merge(son[p][1], k - 1);
    else if (!son[p][1]) return merge(son[p][0], k - 1);
    else
        return (1 << k) + min(merge(son[p][0], k - 1), merge(son[p][1], k - 1));
}
void solve()
{
    int n;
    cin >> n;
    for (int i = 1; i <= n; i++)
    {
        int x;
        cin >> x;
        insert(x);
    }
    int ans = merge(0, 29);
    cout << ans << endl;
}
int main()
{
    ios::sync_with_stdio(false); cin.tie(0); cout.tie(0);
    solve();
    return 0;
}
```

## 3. 求最大异或和

这题可以转化为 有长度限制的 最大连续子段和 问题， 不过有长度限制的最大连续子段和是用**单调队列**来维护， 这题则是用**trie树**来维护。 当我们把问题转化为了在区间中挑一个数 与 当前数 进行异或运算使得 和最大的时候， 问题就变成了最大异或对问题。 综合有长度限制的 最大连续子段和 问题 和最大异或对问题 就可以得出本题思路。

[3485. 最大异或和 - AcWing题库](https://www.acwing.com/problem/content/3488/)

```cpp
#include<bits/stdc++.h>
using namespace std;
#define endl "\n"
const int N = 1e5+5 , M = 31 * N; // 注意M要乘以31
int son[M][2], cnt[M], idx;
// 可持续化的trie树用cnt[M] 来维护，cnt[i] > 0 代表该结点有值， cnt[i] <= 0 代表该结点无值
// 在insert 函数 中 加一个 v 来实现 删除数操作
void insert(int x,int v)
{
    int p = 0;
    for(int i=30;i>=0;i--)
    {
        int u = x >> i & 1;
        if(!son[p][u]) son[p][u] = ++idx;
        p = son[p][u];
        cnt[p] += v;
    }
}
int query(int x)
{
    int p = 0;
    int tmp = 0;
    for(int i=30; i>=0; i--)
    {
        int u = x >> i & 1;
        if(cnt[son[p][!u]] > 0) tmp += 1<<i, p = son[p][!u];
        else p = son[p][u];
    }
    return tmp;
}
int main()
{
    ios::sync_with_stdio(false);cin.tie(nullptr);
    int n, m ;
    cin>>n>>m;
    vector<int>a(n+1), sum(n+1);
    for(int i=1;i<=n;i++) cin>>a[i], sum[i] = sum[i-1] ^ a[i];
    insert(sum[0], 1);
    int ans = 0;
    for(int i=1;i<=n;i++)
    {
        if(i > m) insert(sum[i-m-1], -1); // 注意区间范围， 我是从i-m-1 到 i-1 挑数
        int cnt = query(sum[i]);
        ans = max(ans, cnt);
        insert(sum[i], 1);
    }
    cout<<ans<<endl;
    return 0;
```
