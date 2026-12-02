---
title: "二叉树性质与遍历还原汇总"
description: "汇总一般二叉树与完全二叉树的核心性质，以及由前序/中序、后序/中序遍历还原二叉树并输出层次遍历的模板。"
date: "2023-03-15T20:06:20+08:00"
topic: "算法基础"
tags: ["二叉树","递归","bfs","图论","PTA"]
---

## 二叉树的性质

**性质1：在二叉树的第i层上至多有$2^{i-1}$个结点（i>=1）。**

**性质2：深度为k的二叉树至多有$2^k - 1$个结点（k>=1）。**

如果有一层，至多有1=$2^1 - 1$个结点。
如果有二层，至多有1+2=3=$2^2 - 1$个结点。
如果有三层，至多有1+2+4=7=$2^3 - 1$个结点。

**性质3：对于任何一颗二叉树T，度为0的结点个数等于度为2的结点个数+1**

n0 + n1 + n2 = n1 + 2*n2 + 1= 结点数  推出 n0 = n2 + 1

**性质4：对于任何一颗树，度数和+1等于结点数**

**性质5： 当二叉树的总节点数为奇数时，n1 = 0，当二叉树的总节点数为偶数时，n1 = 1**

结点数为2019的二叉树，叶子结点最多为：

n1 + 2n2  = 2018

n1 = 0, n2 = 1009 , n0 = 2010

## 完全二叉树的性质

具有**n**个结点的完全二叉树的深度为：$\left \lfloor \log_{2}{n}  \right \rfloor$

第 **i** 层上至多有   **$2^{i-1}$**个   节点（**i>=1**）

## 已知前序、中序遍历求层次遍历

[题目详情 - L2-011 玩转二叉树 (pintia.cn)](https://pintia.cn/problem-sets/994805046380707840/exam/problems/994805065406070784)

```cpp
#include<bits/stdc++.h>
using namespace std;
#define endl "\n"
const int N = 35;
int preorder[N], inorder[N], lson[N], rson[N];
map<int,int>mp;
int dfs(int il, int ir, int pl, int pr)
{
    // 咱讲究的就是一个区间对应，inorder的区间和preorder的区间对应好了相互自治的意思
    int root = preorder[pl], k = mp[root];
    if(il < k) lson[root] = dfs(il, k-1, pl+1, pl+1+k-il);
    if(ir > k) rson[root] = dfs(k+1, ir, pl+1+k-il, pr);
    return root;
}

int main()
{
    int n;
    cin>>n;
    for(int i=1;i<=n;i++) cin>>inorder[i], mp[inorder[i]] = i;
    for(int i=1;i<=n;i++) cin>>preorder[i];
    int root = dfs(1,n,1,n);
    queue<int>q;
    q.push(root);
    while(q.size())
    {
        int t = q.front();
        q.pop();
        cout<<t;
        if(rson[t]) q.push(rson[t]);
        if(lson[t]) q.push(lson[t]);
        if(q.size()) cout<<" ";
    }
    return 0;
}
```

## 已知后序、中序遍历求层次遍历

[题目详情 - L2-006 树的遍历 (pintia.cn)](https://pintia.cn/problem-sets/994805046380707840/exam/problems/994805069361299456)

容易想到确定区间，如果知道了区间，那么区间最后一个就是根节点，推演发现，在已经知道根节点的情况下，mp得到根节点在中序遍历中的位置，有点难以确认根节点左边多少个值为左子树，根节点右边多少个值为右子树。所以我们这里设置两个区间，一个是在后序中的区间，一个是在中序中的区间（其实就是让我们知道左子树个数和右子树个数的区间）

如果是求先序遍历的话不需要bfs， 层次遍历的话就bfs一下

等于是我求的是根节点的顺序，如果是先序遍历的话直接记录一下就好了

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 35;
int postorder[N], inorder[N];
map<int, int>mp;
int lson[N], rson[N];
int dfs(int il, int ir, int pl, int pr)
{
    //il - ir 是中序中还可以使用的区间
    //pl - pr 是后序中还可以使用的区间
    int root = postorder[pr];
    int k = mp[root];
    if (il < k) lson[root] = dfs(il, k - 1, pl, pl + k - 1 - il);
    if (ir > k) rson[root] = dfs(k + 1, ir, pl + k - il, pr-1);//注意这里是pr-1
    return root;
}

int main()
{
    int n;
    cin >> n;
    for (int i = 1; i <= n; i++) cin >> postorder[i];
    for (int i = 1; i <= n; i++) cin >> inorder[i], mp[inorder[i]] = i;
    int root = dfs(1, n, 1, n);
    queue<int>q;
    q.push(root);
    while (!q.empty())
    {
        int tmp = q.front();
        q.pop();
        cout << tmp;
        if (lson[tmp]) q.push(lson[tmp]);
        if (rson[tmp]) q.push(rson[tmp]);
        if(!q.empty()) cout << " ";
    }
    return 0;
}
```
