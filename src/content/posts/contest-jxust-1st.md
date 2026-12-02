---
title: "江西理工大学第一届程序设计竞赛题解（A-K）"
description: "牛客江西理工大学第一届程序设计竞赛 A 至 K 题完整题解与 C++ 代码记录。"
date: "2024-03-07T21:40:00+08:00"
topic: "算法题目"
tags: ["牛客","校赛","模拟","算法题"]
---

网址：[https://ac.nowcoder.com/acm/contest/29357#question](https://ac.nowcoder.com/acm/contest/29357#question)

## A题
用php输出
`Hello World!`
## B题
因为递归会爆栈所以采取递推
```cpp

#include<iostream>
using namespace std;
const int maxn = 1e5 + 100;
const int mod = 1e9 + 7; //取模
#define ll long long
ll f[maxn];  
int main()
{
	f[0] = 1, f[1] = 2, f[2] = 3, f[3] = 4;
	int x;
	scanf("%d", &x);
	if (x ==0)
		printf("1");
	else if (x == 1)
		printf("2");
	else if (x == 2)
		printf("3");
	else if (x == 3)
		printf("4");
	else
	{
		for (int i = 4; i <= x; i++)
		{
			f[i] = (f[i - 1] + f[i - 3])%mod;//从第四个开始填一直填到所需值
		}
		printf("%lld", f[x]);
	}
	return 0;
}
```
## C题
用结论写,2-4符合条件输出YES，其余情况输出NO
```cpp
#include<iostream>
using namespace std;
int main()
{
	int n;
	scanf("%d", &n);
	if (n >= 2 && n <= 4)
	{
		printf("NO");
	}
	else
		printf("YES");
	return 0;
}
```
## D题
比赛的时候我的想法是既然要判断最后两个字符，那就一个个字符的输入（所以因为回车的问题卡了很久），用栈后进先出的特点来判断最后两个字符是否为AK。为AK则通过数组输出。所以我的代码为：
```cpp
#include<iostream>
#include<string>
#include<stack>
#include<cstring>
using namespace std;
int main()
{
	stack<char>s;
	char ch[110];
	int n,size,t=0;
	char j1, j2;
	scanf("%d",&n);
	getchar();
	for (int i = 0; i < n; i++)
	{
		t = 0;
		memset(ch, '\0', sizeof(ch));
		while (1)
		{
			scanf("%c",&ch[t]);
			if (ch[t] != '\n')
			{
				s.push(ch[t]);
				t++;
			}
			else
				break;
		}
		j1 = s.top();
		s.pop();
		j2 = s.top();
		s.pop();
		if (j1 == 'K' && j2 == 'A')
		{
			size = s.size();
			for (int i = 0; i < size; i++)
			{
				printf("%c",ch[i]);
			}
			while (!s.empty())
				s.pop();
			return 0;
		}
		while(!s.empty())
			s.pop();
	}
	return 0;
}
```
之后了解到了substr函数的妙用重写了一遍，这次每次输入字符串，定义一个string数组保存每次输入的最后两个字符，如果判断为AK则输出该字符串。代码如下：
```cpp
#include<iostream>
#include<string>
using namespace std;
const int maxn = 1000;
string a[maxn];
int main()
{
	int n;
	cin>>n;
	for (int i = 1; i <= n; i++)
		cin>>a[i];
	for (int i = 1; i <= n; i++)
	{
		int len = a[i].size();
		string ch = a[i].substr(len - 2, 2);
		if (ch == "AK")
		{
			for (int j = 0; j < len - 2; j++)
			{
				cout << a[i][j];
			}
			cout << endl;
			return 0;
		}
	}
	return 0;
}
```
大大简化了代码量。不过需注意对于string类型的数组赋值只能只用cin。

## E题
本题为一道很经典的求最大连通块类型的题目，对每一个斩击位置求连通块数，用maxsum保存每次的最大值。

```cpp
#include<iostream>
#include<string>
#include<stack>
#include<queue>
#include<cstring>
#include<algorithm>
using namespace std;
char map[110][110];  //记录地图
bool f[110][110];    //判断是否重复
int n, m,sum;
int ci[4] = { 1,-1,0,0 };
int cj[4] = { 0,0,1,-1 };
int maxsum;
void dfs(int i, int j)
{
	f[i][j] = 1;
	sum++;
	int di, dj;
	for (int k = 0; k< 4; k++) //走四次
	{
		di = i + ci[k]; dj = j + cj[k];
		if (di<0 || di>=n || dj<0 || dj>=m || f[di][dj] == 1)
 			continue;  // 不符合条件回到之前那一步走下一步
		else
			dfs(di, dj); // 符合条件则确定这一步开始走下一步
	}
	return;
}
int main()
{
	scanf("%d%d", &n, &m);
	for (int i = 0; i <n; i++)
	{
		scanf("%s", map[i]);
		for (int j = 0; j < m; j++)
		{
			if (map[i][j] == '#')
				f[i][j] = 1;
		}
	}
	for (int i = 0; i <n; i++)
	{
		for (int j = 0; j < m; j++)
		{
			if (map[i][j] == '*'&&!f[i][j])
			{
				dfs(i, j);
				maxsum = max(maxsum, sum); // 取最大值
				sum = 0;
			}
		}
	}
	printf("%d", maxsum);
	return 0;
}

```
## F题
用一个vector容器存放每次输入的数组，然后放入set容器中去重，最后输出set.size()
```cpp
#include<bits/stdc++.h>
using namespace std;
int main()
{
	int n;
	cin>>n;
	vector<int> a;
	set<vector<int>>s;
	while (n--)
	{
		a.clear();
		int m;
		cin >> m;
		for (int i = 0; i < m; i++)
		{
			int x;
			scanf("%d", &x);
			a.push_back(x);
		}
		s.insert(a);
	}
	cout << s.size() << endl;
	return 0;
}
```
## G题
用优先队列从小到大排序每次对队头值使用魔法。
```cpp
#include<iostream>
#include<string>
#include<stack>
#include<queue>
#include<cstring>
#include<vector>
#include<algorithm>
using namespace std;
priority_queue<int, vector<int>, greater<int>>q;
int main()
{
	int n, k;
	scanf("%d%d", &n, &k);
	int a;
	for (int i = 1; i <= n; i++)
	{
		scanf("%d",&a);
		q.push(a);
	}
	for (int j = 1; j <= k; j++)
	{
		int b = q.top();
		b++;
		q.pop();
		q.push(b);
	}
	printf("%d", q.top());
	while (!q.empty())
		q.pop();
	return 0;
}
```
## H题
刚开始因为不知道会有后面的日期小于前面的日期的情况一直wa。这里采用了相当易懂的方法，多个if把每种情况列举出来，然后计算总和。因为直接计算的是两个日期中间的值，所以数据只需要开int就行了。
```cpp
#include<bits/stdc++.h>
using namespace std;
int pdays[14] = { 0,40,28,31,30,31,30,40,31,30,40,30,31 };
int rdays[14] = { 0,40,29,31,30,31,30,40,31,30,40,30,31 };
// 记录下来平年和闰年每个月的天数
bool check(int years)
{
	if (years % 4 == 0 && years % 100 != 0)
		return true;
	else if (years % 400 == 0)
		return true;
	else 
		return false;
} //判断是否为闰年
int main()
{
	int y1, y2, m1, m2, d1, d2;
	scanf("%d/%d/%d %d/%d/%d", &y1, &m1, &d1, &y2, &m2, &d2);
	if (y1 > y2)   //如果后面的日期更小就交换两个日期
	{
		int change1 = y2;
		y2 = y1;
		y1 = change1;
		int change2 = m2;
		m2 = m1;
		m1 = change2;
		int change3 = d2;
		d2 = d1;
		d1 = change3;
	}
	int gap1, gap2, gap3;  //年份月份日数之间的差距
	gap1 = y2 - y1;
	gap2 = m2 - m1;
	gap3 = d2 - d1;
	int ans=0;
	if (gap1 > 1)
	{
		for (int i = 1; i < gap1; i++)
		{
			if (check(y1 + i))  //中间每一年份相加
				ans += 393;
			else
				ans += 392;
		}
		int sum1 = 0, sum2=0;
		if (!check(y1))
		{
			for (int i = 1; i <= m1 - 1; i++)
				sum1 += pdays[i];  
			sum1 += d1;
			ans += 392 - sum1;
		}
		else
		{
			for (int i = 1; i <= m1 - 1; i++)
				sum1 += rdays[i];
			sum1 += d1;
			ans += 393 - sum1;
		}
		if (!check(y2))
		{
			for (int i = 1; i <= m2 - 1; i++)
				sum2 += pdays[i];
			sum2 += d2;
			ans +=  sum2;
		}
		else
		{
			for (int i = 1; i <= m1 - 1; i++)
				sum2 += rdays[i];
			sum2 += d2;
			ans += sum2;
		}
	}
	else if(gap1==1)
	{
		int sum1 = 0, sum2 = 0;
		if (!check(y1))
		{
			for (int i = 1; i <= m1 - 1; i++)
				sum1 += pdays[i];
			sum1 += d1;
			ans += 392 - sum1;
		}
		else
		{
			for (int i = 1; i <= m1 - 1; i++)
				sum1 += rdays[i];
			sum1 += d1;
			ans += 393 - sum1;
		}
		if (!check(y2))
		{
			for (int i = 1; i <= m2 - 1; i++)
				sum2 += pdays[i];
			sum2 += d2;
			ans += sum2;
		}
		else
		{
			for (int i = 1; i <= m2 - 1; i++)
				sum2 += rdays[i];
			sum2 += d2;
			ans += sum2;
		}
	}
	else
	{
		if (gap2 > 1)
		{
			if (check(y1))
			{
				for (int i = 1; i < gap2; i++)
				{
					ans += rdays[m1 + i];
				}
				ans += rdays[m1] - d1;
				ans += d2;
			}
			else
			{
				for (int i = 1; i < gap2; i++)
				{
					ans += pdays[m1 + i];
				}
				ans += pdays[m1] - d1;
				ans += d2;
			}
		}
		else if (gap2 == 1)
		{
			if (check(y1))
			{
				ans += rdays[m1] - d1;
				ans += d2;
			}
			else
			{
				ans += pdays[m1] - d1;
				ans += d2;
			}
		}
		else
			ans += gap3;
	}
	printf("%d", ans);
	return 0;
}
```
但这种方法比较复杂，另一种方法直接采用模拟暴力过。因为要计算每个日期的天数，可能会超出int的数据范围，比如k取1e9，取之前每年的天数约为（1e9-1）*365超出了int，所以要改为long long类型。
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
int sum[14] = {0, 40, 28, 31, 30, 31, 30, 40, 31, 30, 40, 30, 31};
ll countdays(ll y, int m, int d){
    int tmp = 0;
    if((y % 4 == 0 && y % 100 != 0) || y % 400 == 0){
        if(m <= 2) tmp = 1;   
    }
    return 1ll * 392 * (y - 1)    //1ll的作用是把数据转化为long long 类型
        + y/4 - y/100 + y/400 
        + sum[m - 1] + d - tmp;   //如果是闰年但是不需要加上多的一天就减去这一天
}
int main(){	
    for(int i = 1; i <= 12; ++i)
        sum[i] += sum[i - 1];   //计算前缀和以计算多出来的月份的天数
    ll ya, yb;
    int ma, da, mb, db;
    scanf("%lld/%d/%d %lld/%d/%d", &ya, &ma, &da, &yb, &mb, &db);
    printf("%lld\n", abs(countdays(ya, ma, da) - countdays(yb, mb, db)));   // 直接计算每一个日期有多少天然后作差取绝对值
    return 0;
}
```
## I题
一次性把所有的毒气位置入队列，记录所有毒气到达每个位置的最短时间，再判断人走到每个位置的时间与毒气到达的时间，如果人用时短则可以走，用时长则不可以走。
```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn = 1005;
#define INF 0x3f3f3f3f
char mp[maxn][maxn];
int mov[4][2] = { {1,0 }, {0, 1}, {-1, 0}, {0, -1} };
int tmi[maxn][maxn];
int tmi_man;
int mark[maxn][maxn];
vector<pair<int, int>>v1;
int n, m;
int x, y;
struct zhx
{
	int x, y, t;
}st,ed;
queue<zhx>q;
void bfs_g()  //
{
	for (int i = 0; i < n; i++)
		for (int j = 0; j < m; j++)
			tmi[i][j] = INF;
	while (v1.size() > 0)   
	{
		st.x = v1.back().first;
		st.y = v1.back().second;
		st.t = 0;
		tmi[st.x][st.y] = 0;
		q.push(st);
		v1.pop_back();
	}
	while(!q.empty())
	{
		st = q.front();
		q.pop();
		for (int i = 0; i < 4; i++)
		{
			ed.x = st.x + mov[i][0];
			ed.y = st.y + mov[i][1];
			ed.t = st.t + 1;
			if (ed.x >= 0 && ed.y >= 0 && ed.x < m && ed.y<n && mp[ed.x][ed.y] != '#' && tmi[ed.x][ed.y]>ed.t)
			{
				tmi[ed.x][ed.y] = ed.t;
				q.push(ed);
			}
		}
	}
}
bool bfs_m()
{
	bool flag = 0;
	tmi_man = INF;  
	st.x = x; st.y = y; st.t = 0;
	mark[st.x][st, y] = 1;  //一系列初始化
	q.push(st);
	while (!q.empty())
	{
		st = q.front();
		q.pop();
		if (st.x == 0 || st.y == 0 || st.x == n - 1 || st.y == m - 1)
		{
			flag = 1;
			tmi_man = min(tmi_man, st.t);
			continue;
		}
		for (int i = 0; i < 4; i++)
		{
			ed.x = st.x + mov[i][0];
			ed.y = st.y + mov[i][1];
			ed.t = st.t + 1;
			if (ed.x >= 0 && ed.y >= 0 && ed.x < n && ed.y < m && mp[ed.x][ed.y] != '#' && mark[ed.x][ed.y] == 0 && ed.t < tmi[ed.x][ed.y])
			{
				mark[ed.x][ed.y] = 1;
				q.push(ed);
			}
		}
	}
	return flag;
}
int main()
{
	scanf("%d %d\n", &n, &m); //输入格式需要注意一下，防止scanf读入空格和回车
	pair<int, int>gas;
	for (int i = 0; i < n; i++)
	{
		for (int j = 0; j < m; j++)
		{
			scanf("%c", &mp[i][j]);
			if (mp[i][j] == 'C')
			{
				x = i, y = j;
			}
			else if(mp[i][j]=='*')
			{
				gas.first = i;
				gas.second = j;
				v1.push_back(gas);
			}
		}
		getchar();   //读入回车
	}
	bfs_g();
	if (bfs_m())
		printf("%d\n", tmi_man + 1);//到达边界处还需等待一分钟
	else
		printf("NO\n");
	return 0;
}
```
## J题
采用双指针写法，l为左指针从第一个字符枚举到最后一个字符，r指针从一个满足符合条件即大于等于三个不同类别字符的位置开始往右移动，用min比较n-r和R-(r-l+1)的最小值便于相加。用一个数组记录不同类别字符的个数。
```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn = 1e5 + 10;
int flag[5];
char s[maxn];
int P(int x) {
    if (s[x] >= 'A' && s[x] <= 'Z')return 1;
    if (s[x] >= 'a' && s[x] <= 'z')return 2;
    if (s[x] >= '0' && s[x] <= '9')return 3;
    return 4;
}
int main() {
    int n, L, R;
    scanf("%d %d %d", &n, &L, &R);
    scanf("%s", s + 1);
    int l = 1, r = 0;
    int cnt = 0;
    while (l <= n) {
        while (r - l + 1 <= R && r < n) {
            int p = P(++r);
            if (flag[p] == 0)flag[0]++; //flag[0]用来存储不同类别的个数
            flag[p]++;
            if (flag[0] >= 3 && r - l + 1 >= L) {
                cnt += min(n - r + 1, R - (r - l + 1) + 1);   //加一是因为还要计算上本身
                break;
            }
        }
        r = l;
        l++;
        memset(flag, 0, sizeof(flag)); //一系列初始化操作
    }
    printf("%d\n", cnt);
    return 0;
}
```
## K题
利用前缀和与后缀和计算出不释放大招的时候所需的轰拳次数，然后再模拟从前往后在每两个位置释放大招取最小值。注意本题既可以从前面开始蓄意轰拳也可以从后面开始进行。
```cpp
#include<bits/stdc++.h>
using namespace std;
int  a[1000100] ;
int  b[1000100] ;
long long   ms[1000100] ; //1e6*1e9超过了int的数据范围
long long   ks[1000100] ;
int main ()
{
    ios::sync_with_stdio(false);cin.tie(0);
    int n ;
    cin >> n ;
    for (int i = 1 ; i <= n ; i++ )
    {
        cin >> a[i] ;
        b[i] = a[i] ;
    }
    if ( n <= 2 )
    {
        cout << "0\n" ;
        return 0 ;
    }
    for ( int i = 1 ; i <= n ; i++ )
    {
        if ( a[i] > 0 )
        {
            ms[i] = a[i] + ms[i-1] ; //计算前缀和
            a[i+1] -= a[i] ;  
            a[i+2] -= a[i] ;  //第一个位置的后面二三个位置分别减去第一个位置的敌人的血量。
        }else
            ms[i] = ms[i-1] ;  //用ms[i]来存储前i次共需要多少次轰拳
    }
    for (int i = n ; i >= 2 ; i-- )
    {
        if ( b[i] > 0 )
        {
            ks[i] = ks[i+1] + b[i] ;
            b[i-1] -= b[i] ;
            b[i-2] -= b[i] ;
        }else
            ks[i] = ks[i+1] ; //同理用ks[i]来存储后n-i+1次共需要多少次轰拳
    }
    long long ans = ms[n] //先赋最大值
    for ( int i = 1 ; i <= n ; i++ )
    {
        ans = min( ms[i-1] + ks[i+2] , ans  ) ; //模拟从对前两个敌人使用大招开始一直到对最后两个敌人使用大招结束的过程，取最小次数
    }
    cout << ans << "\n" ;
    return 0 ;
}
```
