---
title: "国庆欢乐 AK 场题解（B/C/E/F/G/H）"
description: "国庆欢乐 AK 场 B、C、E、F、G、H 题解题思路与 C++ AC 代码整理。"
date: "2022-10-03T20:00:00+08:00"
topic: "算法题目"
tags: ["模拟","字符串","贪心","算法题"]
---

## A D I  题
在这里：[https://blog.csdn.net/m0_65907991/article/details/127150872](https://blog.csdn.net/m0_65907991/article/details/127150872)
## B：艾艾的彩票
简单题，我们只需要把给出的字符串逆置，然后再找到和已经逆置成功的字符串一样的字符串就可以了。

#### AC代码：
```cpp

#include<bits/stdc++.h> 
using namespace std; 
int main()
{
    string ans; // 定义字符串变量ans
    cin >> ans;
    reverse(ans.begin(), ans.end()); // 逆置ans字符串，第一个参数为字符串首地址，第二个参数为字符串末尾地址
    int n;
    cin >> n;
    int ff = 0;
    for (int i = 1; i <= n; i++)
    {
        string s;
        cin >> s;
        if (s == ans) ff = i;
    }
    cout << ff << endl;
    return 0;
}
```
## C：ご注文はうさぎですか？（你要来点兔子吗？）
这一题输出error 也就是答案不存在的情况只有n与所给字符串字符数不同的时候。所以我们现在开头特判一下该情况。然后我们统计一下字符串中l和r的个数，每往左或往右移动一次实际上相当于往左或者往右移动了0.5格，我们设起点为中间位置，算出来究竟移动了多少个就可以了。

#### AC代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
int main()
{
    ios::sync_with_stdio(false); cin.tie(0); cout.tie(0);
    int n;
    cin >> n;
    string s;
    cin >> s;
    double l, r;
    l = r = 0;
    int m = s.size();
    if (n != m) //特判不可能情况
    {
        cout << "error!\n";
        return 0;
    }
    for (int i = 0; i < n; i++) // 统计l和r的个数
    {
        if (s[i] == 'l') l++;
        else r++;
    }
    if (n & 1) // 如果n是奇数，这里&1是位运算中判断是否为奇数的常见方法，一个数如果是奇数，那么这个数&1一定不等于0，而如果一个数是偶数 ，那么这个数&1一定是0，此处非0为真，所以可以判断是否为奇数
    {
        double mid = (n+2) / 2.0; // 设置起点mid为中间值
        // 计算会偏向哪里
        if (l > r)
        {
            cout << int(mid - (l - r) * 0.5) << endl;
        }
        else
            cout << int(mid + (r - l) * 0.5) << endl;
    }
    else // 如果n是偶数的情况，与上面类似，多了一种l==r的情况
    {
        double mid = (n + 2) / 2.0;
        if (l == r)
        {
            cout << int(mid) << endl;
        }
        else if (l > r)
        {
            cout << int(mid - (l - r) * 0.5) << endl;
        }
        else
            cout << int(mid + (r - l) * 0.5) << endl;
    }
    return 0;
}
```
## E：聪明的大脑
这题很有意思，难度是有的，新生不易理解，可跳过。
做这题需要想到从奇偶性的方向入手，还需要对位运算，按位异或^有一定的了解。
我们知道一个奇数 + 奇数 一定是偶数，奇数 ^ 奇数 也一定是偶数，同时偶数 + 奇数 一定是奇数，偶数 ^ 奇数 也一定是奇数，那么我们可以猜测，每遇到一个奇数，我们所有的两个数的奇偶性都会发生改变，而每遇到一个偶数，我们所有的两个数的奇偶性是不会改变的。

#### AC代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long

int a[500005];
int main()
{
    ios::sync_with_stdio(false); cin.tie(0); cout.tie(0);
    int t, x, y;
    cin >> t >> x >> y;
    int odd = 0, even = 0;
    int a, b;
    if (x % 2 == 0) a = 0, b = 1;
    else a = 1, b = 0;
    // 我这里用0代表偶数，1代表奇数，所给的两个数的奇偶性一定是不一样给的
    while (t--)
    {
        int tmp;
        cin >> tmp;
        if (tmp & 1) // 如果遇到了奇数，那么两个数的奇偶性都要发生改变
        {
            a ^= 1;
            b ^= 1;
        }
        
    }
    // 最后就是对答案的判断，奇偶性相符合则为答案（实际上这题数据有点问题，只是满足了奇偶性qwq）
    if (y & 1 && a & 1) cout << "Alice\n";
    else if (y & 1 && b & 1) cout << "Bob\n";
    else
    {
        if (a % 2 == 0) cout << "Alice\n";
        else cout << "Bob\n";
    }
    return 0;
    
}
```
## F:生日礼物
这题也很简单，只需要枚举天数，有买得起的一天就ok，没有的话就输出-1。
#### AC代码：
```cpp
#include<bits/stdc++.h> 
using namespace std; 
#define ll long long
int a[1000005];
int main()
{
    int n, m,k;
    cin >> n >> m >> k;
    for (int i = 1; i <= n; i++) cin >> a[i];
    ll sum = m; // 借助宏定义把long long 简写成 ll
    for (int i = 1; i <= n; i++)
    {
        sum += a[i];
        if(sum>=k)
        {
            cout << i << endl;
            return 0;
        }
    }
    cout << "-1\n";
    return 0;
}
```
## G：反方向的数
这里用到了我们的新朋友逆置函数，需要注意的是如果包含了前导0，我们是需要删除的，比如说100逆置之后变成了001，我们只输出1，因为正常的数字是不会有前导0的。如何删去呢？我们找到第一个不为0的数，然后输出就行了。这里要注意全是0的情况。
#### AC代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
int a[1000005];
int main()
{
    ios::sync_with_stdio(false); cin.tie(0); cout.tie(0);
    int t;
    cin >> t;
    while (t--)
    {
        int n;
        cin >> n;
        string s;
        cin >> s;
        reverse(s.begin(), s.end());
        int sum = 0;
        int k = 0;
        for (int i = 0; i < n; i++)
        {
            if (s[i] == '0') sum++;
            else
            {
                k = i;
                break;
            }
        }
        if (sum == n)
        {
            cout << "1\n";
            cout << "0";
        }
        else
        {
            cout << n - sum << "\n";
            for (int i = k; i < n; i++)
                cout << s[i];
        }
        cout << "\n";
    }
          
}
```

## H ；艾的异世界之旅

究极简单签到题，需要注意输出的数是N0不是NO

#### AC代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
priority_queue<int>q;

int a[1000005];
int main()
{
    ios::sync_with_stdio(false); cin.tie(0); cout.tie(0);
    int t;
    cin >> t;
    while (t--)
    {
        string s;
        cin >> s;
        //2的3次方，8中情况。
        if (s == "yES" || s == "Yes" || s == "yes" || s == "YES"||s=="YEs"||s=="yEs"||s=="yeS"||s=="YeS")
        {
            cout << "YE5\n";
        }
        else
            cout << "N0\n";
    }
    return 0;
}
```
