---
title: ABC 489 题解
published: 2026-12-21
tags: [ABC, AtCoder, 模拟赛]
category: AtCoder
draft: false
---

# 一，思路
## [A - Advent Calendar](https://atcoder.jp/contests/abc489/tasks/abc489_a)
略。
## [B - Matchups](https://atcoder.jp/contests/abc489/tasks/abc489_b)
略。
## [C - Meeting Room Reservation](https://atcoder.jp/contests/abc489/tasks/abc489_c)
容易知道，一个符合条件的区间 $[l_i,r_i)$ 必定满足要么在 $[s,e)$ 的左边，要么在 $[s,e)$ 的右边，若左边，那么 $r_i \le s$；若右边，那么 $e \le l_i$。即找第一个小于等于 $s$ 的 $r$ 和第一个大于等于 $e$ 的 $l$，用二分+排序即可。
## [D - Christmas Wish Exchange](https://atcoder.jp/contests/abc489/tasks/abc489_d)
首先显然要建图，$i \rightarrow a_i$。图是一个基环树，我们这里学习一个技巧：基环树上找环，只需要对其进行拓扑排序，就把非环的脱掉了。那么这些非环的就是必须拿到 $i$ 的，其余环上的就可以进行一个合法的轮换，答案即总数 - 非环的 = 环上的。
## [E - Two Santas](https://atcoder.jp/contests/abc489/tasks/abc489_e)
设第 $i$ 个计划的圆上区间为 $I_i$，那么我们可以定义一个非空的补区间 $C_i=\complement_{[1,m]}^{I_i}$。两个区间的并集等于整个圆，等价于 $C_i \subseteq I_j$，$C_j \subseteq  I_i$。因此问题变成：对于每一个 $i$，有多少个 $j$ 使得 $I_j$ 包含 $C_i$。但是这样子一对合法方案会被数两次，$\div 2$。

然后我们想办法计算补区间。计划最后一个房子是 $S+L-1$，在圆上，它的下一个房子就是补区间的起点，即 $(S+L-1) \bmod M + 1$。又补区间的长度是 $M-L$，所以补区间的终点即 $(S+L-1) \bmod M + 1+(M-l)-1=(S+L-1) \bmod M + M-L$。

但是补区间显然有可能跨环。我们可以把圆拉成一条无限长的直线，这样子一个点 $x$，有无限个副本 $x+kM$。所以，我们给所有没有跨环的区间整体 $+M$ 即可。这样子范围就统一了。

然后，问题就转化为了一个包含计数问题。有原始区间 $C_j=[l_j,r_j]$，以及一个查询区间 $Q=[L,R]$，求多少个原始区间满足 $l_j \le L$ 且 $R \le r_j$。二维偏序的处理方法是对一维先排序，我们把 $l_j$ 和 $L$ 分别从小到大排序，当扫描到 $Q$ 的时候，前面已经加入的都满足第一个条件，看看有多少满足第二个条件即可。
## [F - Koch Curve](https://atcoder.jp/contests/abc489/tasks/abc489_f)
吓哭了。
## [G - LCA Hash](https://atcoder.jp/contests/abc489/tasks/abc489_g)
题外话：我上次打 Christmas ABC 还是在上次。
# 二，代码
## A
```cpp
#include<bits/stdc++.h>
#define ll long long
#define int long long
#define i128 __int128
#define INF 1e18
using namespace std;

void solve() {
    int d;
    cin >> d;
    cout << 24 - d << "\n";
}

signed main() {
    ios::sync_with_stdio(0);
    cin.tie(0), cout.tie(0);
    int T;
    // cin >> T;
    T = 1;
    while (T--) solve();
    return 0;
}
```
## B
```cpp
#include<bits/stdc++.h>
#define ll long long
#define int long long
#define i128 __int128
#define INF 1e18
using namespace std;

int n, m;
map<pair<int, int>, int> mp;

void solve() {
    cin >> n >> m;
    for (int i = 1; i <= m; i++) {
    	int a, b;
    	cin >> a >> b;
    	if (a > b) swap(a, b);
    	mp[{a, b}]++;
    }

    cout << mp.size() << "\n";
}

signed main() {
    ios::sync_with_stdio(0);
    cin.tie(0), cout.tie(0);
    int T;
    // cin >> T;
    T = 1;
    while (T--) solve();
    return 0;
}
```
## C
```cpp
#include<bits/stdc++.h>
#define ll long long
#define int long long
#define i128 __int128
#define INF 1e18
using namespace std;

const int N = 2e5 + 10;

int n, q;
int l[N], r[N];

void solve() {
    cin >> n >> q;
    for (int i = 1; i <= n; i++)
        cin >> l[i] >> r[i];

    sort(l + 1, l + n + 1);
    sort(r + 1, r + n + 1);

    while (q--) {
        int s, e;
        cin >> s >> e;

        int left = upper_bound(r + 1, r + n + 1, s) - r - 1;
        int right = n - (lower_bound(l + 1, l + n + 1, e) - l) + 1;
        cout << max(0LL, left) + max(0LL, right) << "\n";
    }
}

signed main() {
    ios::sync_with_stdio(0);
    cin.tie(0), cout.tie(0);
    int T;
    // cin >> T;
    T = 1;
    while (T--) solve();
    return 0;
}
```
## D
```cpp
#include<bits/stdc++.h>
#define ll long long
#define int long long
#define i128 __int128
#define INF 1e18
using namespace std;

const int N = 2e5 + 10;

int n, a[N], in_deg[N];
vector<int> g[N];

void solve() {
    cin >> n;
    for (int i = 1; i <= n; i++) {
    	cin >> a[i];
    	g[i].push_back(a[i]);
    	in_deg[a[i]]++;
    }

    queue<int> q;
    int cnt = 0;

    for (int i = 1; i <= n; i++) {
    	if (!in_deg[i]) q.push(i);
    }

    while (!q.empty()) {
    	int u = q.front();
    	q.pop(); cnt++;
    	for (int v : g[u]) {
    		if (!--in_deg[v]) {
    			q.push(v);
    		}
    	}
    }

    cout << n - cnt << "\n";
}

signed main() {
    ios::sync_with_stdio(0);
    cin.tie(0), cout.tie(0);
    int T;
    // cin >> T;
    T = 1;
    while (T--) solve();
    return 0;
}
```
## E
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;

const int N = 2e5 + 10;
const int M = 8e5 + 10;

int n, m, s[N], l[N];
pair<int, int> I[N];
vector<pair<int,int>> d;
int bit[M];

int lowbit(int x) { return x & (-x); }

void add(int p, int x) {
    while (p <= 2 * m) {
        bit[p] += x;
        p += lowbit(p);
    }
}

int query(int p) {
    int res = 0;
    while (p > 0) {
        res += bit[p];
        p -= lowbit(p);
    }
    return res;
}

void solve() {
    cin >> n >> m;
    for (int i = 1; i <= n; i++) {
        cin >> s[i] >> l[i];
        I[i] = {s[i], s[i] + l[i] - 1};

        int p = (s[i] + l[i] - 1) % m + 1, q = p + m - l[i] - 1;
        d.push_back({p, q});
        if (q <= m) d.push_back({p + m, q + m});
    }

    sort(I + 1, I + n + 1);
    sort(d.begin(), d.end());

    int ans = 0, pos = 1;
    for (auto x : d) {
        while (pos <= n && I[pos].first <= x.first) {
            add(I[pos].second, 1);
            pos++;
        }
        ans += (pos - 1) - query(x.second - 1);
        // 注意这里 pos 多加了一位，所以已经加了 pos - 1 个
        // 而 query(x.second - 1) 就是 < x.second 的
        // 相减，得到的就是 >= x.second 的
    }

    cout << ans / 2 << "\n";
}

signed main() {
    ios::sync_with_stdio(0);
    cin.tie(0), cout.tie(0);
    int T = 1;
    while (T--) solve();
    return 0;
}
```
