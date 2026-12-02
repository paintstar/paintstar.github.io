---
title: "C++ 算法常用 STL 容器、函数与输入输出积累"
description: "整理算法竞赛中常用的 C++ STL（queue、priority_queue、set、map 自定义结构体）、排列函数、字符串处理、取整函数、随机数与输入输出技巧。"
date: "2024-03-07T21:50:00+08:00"
topic: "学习记录"
tags: ["C++","STL","字符串","学习记录"]
---

## 队列与优先队列（queue / priority_queue）

- 1. push
队列中由于是先进先出，push即在队尾插入一个元素
- 2. pop
将队列中最靠前位置的元素拿掉，是没有返回值的void函数
- 3. size
返回队列中元素的个数，返回值类型为unsigned int
- 4. empty
判断队列是否为空的，如果为空则返回true。
- 5. front
返回值为队列中的第一个元素，也就是最早、最先进入队列的元素。注意这里只是返回最早进入的元素，并没有把它剔除出队列。
- 6. back
返回队列中最后一个元素，也就是最晚进去的元素。
优先队列：

### `priority_queue<Type, Container, Functional>`
（Type 就是数据类型，Container 就是容器类型（Container必须是用数组实现的容器，比如vector,deque等等，但不能用 list。STL里面默认用的是vector），Functional 就是比较的方式，当需要用自定义的数据类型时才需要传入这三个参数，使用基本数据类型时，只需要传入数据类型，默认是大顶堆）
- top 访问队头元素
- empty 队列是否为空
- size 返回队列内元素个数
- push 插入元素到队尾 (并排序)
- emplace 原地构造一个元素并插入队列
- pop 弹出队头元素
- swap 交换内容
  
//升序队列
`priority_queue <int,vector<int>,greater<int> > q;`
//降序队列
`priority_queue <int,vector<int>,less<int> >q;`

 //对于基础类型 默认是大顶堆
 `priority_queue<int> a; `
 //等同于 `priority_queue<int, vector<int>, less<int> > a;`

## set 容器常用方法

1、set中的元素都是排好序的
2、set集合中没有重复的元素
3、创建 `set<elementype> a;`

### set 中常用的方法
**begin() 　返回set容器第一个元素的迭代器**

**end() 　　返回一个指向当前set末尾元素的下一位置的迭代器.**

**clear() 　  删除set容器中的所有的元素**

**empty() 　　判断set容器是否为空**

**max_size() 　 返回set容器可能包含的元素最大个数**

**size() 　　　返回当前set容器中的元素个数**

**rbegin()　　返回的值和end()相同**

**rend()　　    返回的值和begin()相同**

**lower_bound(key_value)** ，返回第一个大于等于key_value的定位器

**upper_bound(key_value)** ，返回最后一个大于等于key_value的定位器

**insert(key_value);** 将key_value插入到set中 ，返回值是`pair<set<int>::iterator, bool>`，bool标志着插入是否成功，而iterator代表插入的位置，若key_value已经在set中，则iterator表示的key_value在set中的位置。

**inset(first,second);**  将定位器first到second之间的元素插入到set中，返回值是void.
示例代码：
```cpp
#include <iostream>
#include <set>
 
using namespace std;
 
int main()
{
     int a[] = {1,2,3};
     set<int> s;
     set<int>::iterator iter;
     s.insert(a,a+3);
     for(iter = s.begin() ; iter != s.end() ; ++iter)
     {
         cout<<*iter<<" ";
     }
     cout<<endl;
     pair<set<int>::iterator,bool> pr;
     pr = s.insert(5);
     if(pr.second)
     {
         cout<<*pr.first<<endl;
     }
     return 0;
}
```
运行结果
`1 2 3`
` 5`

## map 嵌套结构体自定义排序

map 中套结构体需要重载 < 运算符， 而且每一个都需要比到

例如：

```cpp
struct node {
    int a, b;
    string op;
    bool operator < (const node& k) const
    {
        if (a < k.a) return 1;
        else if (a == k.a)
        {
            if (b < k.b) return 1;
            else if (b == k.b)
            {
                return op < k.op;
            }
        }
        return 0;
    }
};
```

## 全排列函数（next_permutation / prev_permutation）

algorithm 提供了
`next_permutation` 和 `prev_permutation`函数
前者 按下个字典序排列，后者按上一个字典序排序
**记得用do-while的时候要先排序**
### 例1
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define endl "\n"
#define inf 0x3f3f3f3f
#define pii pair<int,int>
const int N = 2e5 + 5;
map<int, int>mp;
set<int>st;
vector<pii>ans;
int a[200];
int main()
{
	int n;
	cin >> n;
	for (int i = 1; i <= n; i++)  cin>>a[i];
	do{
		for (int i = 1; i <= n; i++) cout << a[i];
		cout << endl;
	} while (next_permutation(a + 1, a + 1 + n));
	return 0;
}
```
输出结果：
```text
3
1 2 3
123
132
213
231
312
321
```

### 例2
```cpp
#include<bits/stdc++.h>
int a[105];
#define ll long long 
using namespace std;

int main()
{
    ios::sync_with_stdio(false); cin.tie(0); cout.tie(0);
    int n;
    cin >> n;
    for (int i = 1; i <= n; i++) cin>>a[i];
    prev_permutation(a + 1, a + 1 + n);
    for (int i = 1; i <= n; i++) cout << a[i] << ' ';
    return 0;
}
```
输入：
```text
3
3 1 2
```
输出：
```text
2 3 1
```

[例题 1 Acwing 全排列字符串](https://www.acwing.com/problem/content/3432/)
[例题 2 AcWing ](https://www.acwing.com/problem/content/1539/)

## string::find 查找子串

```cpp
string s1;
string s2="zhx加油";
getline(cin,s1);
int temp=s1.find(s2); //find函数如果查找成功，返回按照查找规则
//找到的第一个字符或者子串的位置
//值得一提的是实际上find返回是一个string::sizetype类型的变量
//不过一般都用int转换该变量，使之成为下标
if(temp!=s1.npos)
{
    cout<<"s1中存在s2";
}//此时temp=s1中s2的第一个字符的下标
else
cout<<"s1中不存在s2"；
```

## string::substr 截取子串

1. substr函数定义于头文件 `<string>`

3. 参数为（开始位置，结束位置）	
	`string a[maxn],b[maxn];`
	`b=a[i].substr(pos,n)`
返回一个string，包含s中从pos开始的n个字符的拷贝。
4. 参数pos的默认值是0，n的默认值是s.size() - pos。

## std::to_string 数值转字符串

```cpp
std::to_string
string to_string (int val);
string to_string (long val);
string to_string (long long val);
string to_string (unsigned val);
string to_string (unsigned long val);
string to_string (unsigned long long val);
string to_string (float val);
string to_string (double val);
string to_string (long double val);
```

to_string 是不可以把字符型（char）转化成string的，而是会先把char 转化成 int 再转为string

## floor 与 round 浮点取整

函数应用：floor(x);

 举例：
```cpp
 #include<iostream>
 #include<cmath>
using namespace std;
int main()
{
	double t;
	cin >> t;
	cout << floor(t) << "\n";
	return 0;
}
```
**结果：**

输入：
` 112.08`
输出：
`112`

### round函数的使用
```cpp
double column;
int row =round( column / 2.0);
```
可把浮点数column转化为整数(四舍五入)

## 按空格分隔读入整行字符串

```cpp
#include<bits/stdc++.h>
using namespace std;

int main()
{
    string s, out;
    getline(cin, s); //使用getline之前记得 getchar吞掉
    istringstream str(s);
    vector<string>v;
    while (str >> out) v.push_back(out);
    for(auto &i:v) cout<<i<<endl;
    return 0;
}
```

## 连续输入整数遇到回车停止

```cpp
while (1)
{
	int a;
	cin >> a;
	k.push_back(a); //k为一个vector
	if (cin.get() == '\n') break; 
}
```

## 生成指定范围随机数

```cpp
#include<bits/stdc++.h>

using namespace std;

unsigned int seed = time(0);
const int rand_begin = 0, rand_end = 1000; //直接在这里设置最小值和最大值即可
int gen_rand(){
    // rand_end - rand_begin + 1是在找到区间长度，就是最大和最小值之间有多少个数
    return rand() % (rand_end - rand_begin + 1) + rand_begin;
}
int main()
{
    srand(seed); // 用当前时间来初始化随机数种子
    for(int i=0;i<=10;i++){
        cout<<gen_rand()<<endl;
    }
    return 0;
}

```
