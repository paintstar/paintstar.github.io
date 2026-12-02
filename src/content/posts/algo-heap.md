---
title: "手写堆与模拟堆模板"
description: "整理完全二叉树小根堆/大根堆的 down 与 up 维护操作，包含堆排序与支持第 k 个插入元素修改删除的模拟堆模板。"
date: "2024-03-07T22:30:00+08:00"
topic: "算法基础"
tags: ["堆","数据结构","二叉树","AcWing"]
---

## 堆：特殊的完全二叉树
小根堆：根比左右儿子都要小，根节点最小
大根堆：根比左右儿子都要大，根节点最大
下标从1开始，设根的下标为x：
左儿子：2x， 右儿子：2x+1；

down函数和up函数是关键，需要注意down函数和up函数中的参数传递的是**下标**
![配图](/images/posts/algo-heap/image-01.png)  

[838. 堆排序 - AcWing题库](https://www.acwing.com/problem/content/840/)

普通堆，一个一个插入数的话只需要down函数维护堆就可以了

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 1e5 + 10;
int a[N], cnt;
int n, m;
void down(int x)
{
    int t = x;
    if (2 * x <= cnt && a[2 * x] < a[t]) t = 2 * x; // 这里注意是cnt不是n
    if (2 * x + 1 <= cnt && a[2 * x + 1] < a[t]) t = 2 * x + 1;
    // 找到当前值和左右儿子的最小值的下标
    if (t != x) //发现可以交换
    {
        swap(a[x], a[t]);
        down(t); //交换完之后可能还可以交换过去的值还可以down
    }
}
int main()
{
    cin >> n >> m;
    cnt = n;
    for (int i = 1; i <= n; i++) cin >> a[i];
    for (int i = n / 2; i; i--) down(i); 
    //完全二叉树的叶子结点数是n+1/2，只需要down非叶子结点即可维护小根堆
    //这里时间复杂度变成了O(n)
    while (m--)
    {
        cout << a[1] << ' ';
        a[1] = a[cnt--];//删除最小值操作
        down(1); //这里参数是下标
    }
    cout<<endl;
    return 0;
}

```

[839. 模拟堆 - AcWing题库](https://www.acwing.com/problem/content/841/)

这里因为要对第k个数操作，所以要新定义heap_swap函数来替换swap函数。

这里pb[i] 表示第i个结点在堆中的位置， hb[i]表示第堆中的第i个结点对应的是第几个结点。

为什么这里需要用到两个数组：因为我如果想要对第k个数进行修改，我就必须知道儿子结点或者父节点是第几个结点，所以需要hb数组（堆中的关系）， 同时我还要知道这第k个数在树中的位置（给出顺序的关系）。

大致就是， 需要更改第k个数， 那么我通过pb[k]找到堆中位置， 在通过hb[k<<1] 、hp[k<<1|1]、hp[k>>1]找到相邻结点的是第几个数，然后再进行交换。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 1e5 + 10;
int h[N], cnt;
int pb[N], hb[N], sum;
void heap_swap(int a, int b)
{
    swap(pb[hb[a]], pb[hb[b]]);
    swap(hb[a], hb[b]);
    swap(h[a], h[b]);
}
void down(int u)   //前面的结点变大了需要往下移
{
    int t = u;
    if (2 * u <= cnt && h[2 * u] < h[t]) t = 2 * u;
    if (2 * u + 1 <= cnt && h[2 * u + 1] < h[t]) t = 2 * u + 1;
    if (t != u)
    {
        heap_swap(t, u);
        down(t);
    }
}
void up(int u)     //后面的结点变小了需要往上移
{
    while (u / 2 && h[u / 2] > h[u])
    {
        heap_swap(u, u / 2);
        u >>= 1;
    }
}

int main()
{
    int T;
    cin >> T;
    while (T--)
    {
        string s;
        cin >> s;
        if (s == "I")
        {
            int x;
            cin >> x;
            cnt++;
            sum++;
            pb[sum] = cnt;
            hb[cnt] = sum;
            h[cnt] = x;
            up(cnt);
        }
        else if (s == "PM")
        {
            cout << h[1] << endl;
        }
        else if (s == "DM")
        {
            heap_swap(1, cnt);
            cnt--;
            down(1);
        }
        else if (s == "D")
        {
            int k;
            cin >> k;
            k = pb[k];
            heap_swap(k, cnt);
            cnt--;
            up(k);
            down(k);
        }
        else if (s == "C")
        {
            int k, x;
            cin >> k >> x;
            k = pb[k];
            h[k] = x;
            up(k);
            down(k);
        }
    }
    return 0;
}
```
