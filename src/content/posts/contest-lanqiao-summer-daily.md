---
title: "暑假每日一题（备战蓝桥杯）题解整理"
description: "整理备战蓝桥杯期间 AcWing 每日一题的四道经典练习：Dijkstra 序列判定、双栈中缀表达式求值、链表合并与表达式树后缀表达式。"
date: "2024-03-07T21:45:00+08:00"
topic: "算法题目"
tags: ["蓝桥杯","AcWing","Dijkstra","栈","链表","二叉树","算法题"]
---

## AcWing 4278 Dijkstra 序列

[AcWing dijkstra](https://www.acwing.com/problem/content/4278/)

### 一定不要把dijkstra和prim搞混了！！

#### 本题给一个序列判断是否为dj序列
##### dj序列的特性：每个点到起始点的距离递增；
#### AC代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn=1010,inf=0x3f3f3f3f;
bool st[maxn];
int dis[maxn],g[maxn][maxn];
int q[maxn];
bool dj(int n)
{
    memset(dis,0x3f,sizeof dis);
    memset(st,0,sizeof st);
    dis[q[1]]=0; 
    for(int i=1;i<=n;i++)
    {
        int t=q[i];    // 因为已经找到了t所以这一步从找t变成判断t是否正确
        for(int j=1;j<=n;j++)
        {
            if(!st[j]&&dis[j]<dis[t])  //dis[t]一定是不在st中的点距离起始点的最小距离
                return false;
        }
        st[t]=true;
        for(int j=1;j<=n;j++) 
        dis[j]=min(dis[j],dis[t]+g[t][j]); // 其他步骤基本没变，一样的松弛，并入st集合
    }
    return true;

}
int main()
{
    memset(g,0x3f,sizeof g);
    int n,m;
    cin>>n>>m;
    while(m--)
    {
        int a,b,c;
        cin>>a>>b>>c;
        g[a][b]=g[b][a]=c;
    }
    int t;
    cin>>t;
    while(t--)
    {
        for(int i=1;i<=n;i++) cin>>q[i];
        if(dj(n)) puts("Yes");
        else puts("No");
    }
    return 0;
}

```

## AcWing 3305 中缀表达式求值

用两个栈 一个存数一个存操作符，如果当前运算符的优先级大于栈顶 运算符那没事直接压栈，如果当前运算符的优先级<=栈顶，好家伙，我比你优先级高我都还没算轮得到你？这个时候把栈顶运算符拿出来运算，再压栈
[Acwing 例题 中缀表达式求值](https://www.acwing.com/problem/content/3305/)
```cpp
#include<iostream>
#include<algorithm>
#include<stack>
#include<unordered_map>

using namespace std;
stack<int>num;
stack<char>oper;
void eval()
{
    int b = num.top();
    num.pop();
    int a = num.top();
    num.pop();
    char c = oper.top();
    oper.pop();
    int x = 0;
    if(c == '+') x = a+b; 
    else if( c == '-') x = a-b;  // 栈顶元素是b下一个才是a
    else if(c == '*') x= a*b;
    else x= a/b; 
    num.push(x);
}
unordered_map<char,int>mp{ {'+',1},{'-',1},{'*',2},{'/',2}}; // 存储运算符优先级
int main()
{
    string s;
    cin>>s;
    for(int i =0;i<s.size();i++)
    {
        if(isdigit(s[i]))
        {
            int j = i;
            int x = 0;
            while(j< s.size() && isdigit(s[j])) // 注意边界
            {
                x = x*10 + s[j++] - '0';
            }
            num.push(x);
            i = j-1;
        }
        else if(s[i] == '(')  oper.push(s[i]);
        else if(s[i] == ')')  
        {
            while(oper.top() != '(') eval();
            oper.pop();
        }
        else
        {
            while (!oper.empty() && mp[oper.top()] >= mp[s[i]]) eval();  //  注意边界
            oper.push(s[i]);
        }
    }
    while(!oper.empty())
    {
        eval();
    }
    cout<<num.top()<<endl;
    return 0;
}
```

## AcWing 4276 链表合并

[ACwing 链表合并](https://www.acwing.com/problem/content/4276/)
### AC代码：（把链表转化为数组来做）
```cpp
#include<bits/stdc++.h>
using namespace std;
#define pii pair<int,int>
#define x first
#define y second
const int maxn=1e5+5;
int h1,h2,n; //h1，h2分别为第一第二个链表的头结点
int v[maxn],ne[maxn];
//v数组存贮值，ne存储下一个结点的地址
int main()
{
    ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
    cin>>h1>>h2>>n;
    for(int i=1;i<=n;i++)
    {
        int addr,val,next;
        cin>>addr>>val>>next;
        v[addr]=val,ne[addr]=next;
        //存储 值和 下一个 结点的地址
    }
    vector<pii>a,b;
    for(int i=h1;i!=-1;i=ne[i]) a.push_back({i,v[i]});  //将第一个链表的地址和值存入a 中
    for(int i=h2;i!=-1;i=ne[i]) b.push_back({i,v[i]});  //将第二个链表的地址和值存入b 中
    if(a.size()<b.size()) swap(a,b); //确保b是需要逆置的链表
    vector<pii>c;
    for(int i=0,j=b.size()-1;i<a.size();i+=2,j--)
    {
        c.push_back(a[i]);
        if(i+1<a.size()) c.push_back(a[i+1]);
        if(j>=0) c.push_back(b[j]);
    } //a插两个b倒序插一个
    for(int i=0;i<c.size();i++)
    {
        printf("%05d %d ",c[i].x,c[i].y);
        if(i+1<c.size()) printf("%05d\n",c[i+1].x);
        else puts("-1");
    } //%05d为向右对齐占五个位置，空余位置补0
    return 0;
}
```

## AcWing 4277 后缀表达式

[ACwing 后缀表达式](https://www.acwing.com/problem/content/4277/)

> 表达式树的先序遍历、中序遍历、后序遍历分别对应前缀表达式、中序表达式和后续表达式（对于二元运算符）
> 如果一个 - 只有右儿子没有左儿子 那么他是一个负号，需要先考虑- 再考虑右儿子 
 
>后缀表达式的计算与前缀表达式计算的唯一不同点就在于后缀表达式栈顶元素位于 符号 **右侧**而前缀表达式 的栈顶元素位于 符号 **左侧** 

### AC代码：
```cpp
#include<bits/stdc++.h>
using namespace std;

const int maxn=25;
string v[maxn];  //当前结点值
int l[maxn],r[maxn]; // 左结点，右结点
bool st[maxn];  //判断是否有父节点
void dfs(int u) //后序遍历树
{
    cout<<'(';      //对于每个结点内容先输出（）
    if(l[u]!=-1&&r[u]!=-1) //后序遍历 左右中
    {
        dfs(l[u]);
        dfs(r[u]);
        cout<<v[u];
    }
    else if(l[u]==-1&&r[u]==-1) // 没有左右儿子
    cout<<v[u];
    else   // 当前结点有右儿子没有左儿子，为负号
    {
        cout<<v[u];  //负号先中后右
        dfs(r[u]);
    }
    cout<<')';
}
int main()
{
    int n;
    cin>>n;
    for(int i=1;i<=n;i++)
    {
        cin>>v[i]>>l[i]>>r[i];
        if(l[i]!=-1)st[l[i]]=true;
        if(r[i]!=-1)st[r[i]]=true;
    }
    int root;
    for(int i=1;i<=n;i++)
    if(!st[i]) root=i; // 确定父节点
    dfs(root);
    return 0;
}
```
