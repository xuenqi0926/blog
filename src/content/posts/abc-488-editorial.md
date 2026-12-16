---
title: ABC 488 题解
published: 2026-12-16
tags: [ABC, AtCoder, 模拟赛]
category: AtCoder
draft: false
---

# 一，思路
## [A - AB](https://atcoder.jp/contests/abc488/tasks/abc488_a)
略。
## [B - Abstract](https://atcoder.jp/contests/abc488/tasks/abc488_b)
略。
## [C - Swap to Gather 2](https://atcoder.jp/contests/abc488/tasks/abc488_c)
显然可以滑动窗口全 `1` 段，然后对于 $[l,r]$，需要的交换次数即把区间内所有的 `0` 都换成 `1`，代价就是 `o` 的个数，前缀和求即可。
## [D - Moving Rooms](https://atcoder.jp/contests/abc488/tasks/abc488_d)
一道很神秘的题目。我们发现，能够在同一个房间的人，经过最多 $n$ 步就会在同一个房间，于是我们考虑构建倍增表，`f[i][j]` 表示从 $i$ 开始走 $2^j$ 步到达的房间。我们只需要让 $2^j \ge n$，然后按照不动的房间分组，设第 $k$ 组有 $x$ 个，那么这组的贡献即 $\binom{x}{2}$。全部累加即可。
## [E - High Average Segments](https://atcoder.jp/contests/abc488/tasks/abc488_e)
题目即求第 $k$ 小的平均数，不妨考虑二分。

`check(x)` 即第 $k$ 小的平均数能否 $\ge m$。即
$$
\frac{\sum_{i=l}^ra_i}{r-l+1} \ge m
$$
经过代数变形得到
$$
\sum_{i=l}^r(a_i-m) \ge 0
$$
于是，我们令 $b_i=a_i-m$，看看有多少个 $b_i \ge 0$ 的区间即可。注意这里假设我们求出了 $s$ 个 $\ge m$ 的平均值，我们设 $M=\frac{n(n+1)}{2}$ 个平均值排列为 $x_1 \le x_2 \le \dots \le x_M$，求 $\lfloor x_k \rfloor$，即最大的整数 $m$ 满足 $x_k \ge m$。但是我们求的 $s$ 是从大到小排的，所以实际上有 $M-s+1$ 个下标满足 $x_i \ge m$。如果这个值 $\le k$ 的话，我们找更大的 $m$；否则找更小的。

这里可以用前缀和+值域线段树来做，和 [E - Subsegment Sum Finder](https://atcoder.jp/contests/abc484/tasks/abc484_e) 很像，~~可以把代码复制过来做~~。            

本做法由 [gmk](https://www.luogu.com.cn/user/1046434) 提供。
## [F - Visible Numbers](https://atcoder.jp/contests/abc488/tasks/abc488_f)
推式子题。令 $x_i$ 为 $i$ 是否被选中（$x_i \in \{0,1\}$），其中 $1 \le i \le 2n$。所以，答案即 $E[(\sum x_i)^2] = \sum E(x_i) + 2\sum_{i<j} E(x_ix_j)$。（注意 $x_i^2=x_i$，不能平方，在代码层面由于逆元会出错）

先考虑 $E(x_i)$ 的值。记 $d_i$ 为 $i$ 出现的次数，$t_i \in \{ 0,1 \}$ 为 $i$ 是否在同一行出现了两次。则有
$$
E(x_i)=1-\frac{1}{2^{d_i}}
$$
（若 $s_i>0$ 则 $E(x_i)=1$）。

然后考虑不正确的地方。这里 $i$ 和 $j$ 有可能出现在同一行，此时 $E(x_i)$ 和 $E(x_j)$ 就不是独立事件，需要重新计算。假设有 $w$ 行同时出现了 $i$ 和 $j$，我们分三种情况讨论联合期望 $E(x_ix_j)$：
- 若这 $w$ 行都选了 $i$，且其余行让 $x_j=1$：$\frac{1}{2^w} \times (1-\frac{1}{2^{d_j-w}})$；
- 若这 $w$ 行都选了 $j$，且其余行让 $x_i=1$：$\frac{1}{2^w} \times (1-\frac{1}{2^{d_i-w}})$；
- 如果是混杂着选择的（即 $i$ 和 $j$ 都有）：$1-\frac{1}{2^{w-1}}$。

注意这里 $1-\frac{1}{2^{d_j-w}}$ 和 $1-\frac{1}{2^{d_i-w}}$ 相当于是概率，如果 $t_i=1$ 的话这个概率依旧等于 $1$#

实现的时候可以先假设所有点对独立（用 $\sum E(x_i) + (\sum E(x_i))^2 - \sum E(x_i)^2$ 计算），然后遍历连边点对修正即可。

本做法由 [gmk](https://www.luogu.com.cn/user/1046434) 提供。
# 二，代码
## A
```cpp
#include<bits/stdc++.h>
#define ll long long
#define int long long
#define i128 __int128
#define INF 1e18
using namespace std;

string x, y, u;

void solve() {
    cin >> x >> y >> u;
    bool fg1 = (u[0] == x[0] || u[0] == x[1]);
    bool fg2 = (u[1] == y[0] || u[1] == y[1]);
    if (fg1 && fg2) cout << "Yes\n";
   	else cout << "No\n";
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

string s;
set<char> c;

void solve() {
    cin >> s;
    for (char ch : s) c.insert(ch);
   	for (char ch : c) cout << ch;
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

const int N = 5e5 + 10;

int n, a[N], s[N];

void solve() {
    cin >> n;
    for (int i = 1; i <= n; i++) {
    	char ch; cin >> ch;
    	a[i] = ch - '0';
    }

    for (int i = 1; i <= n; i++)
    	s[i] = s[i - 1] + a[i];

    int ans = INF;
    for (int l = 1, r = s[n]; r <= n; l++, r++) {
    	ans = min(ans, s[n] - (s[r] - s[l - 1]));
    }

    cout << ans << "\n";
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
const int LOG = 20;

int n, a[N], f[N][LOG];

void solve() {
    cin >> n;
    for (int i = 1; i <= n; i++) 
        cin >> a[i];

    for (int i = 1; i <= n; i++)
        f[i][0] = a[i];

    for (int k = 1; k < LOG; k++) {
        for (int i = 1; i <= n; i++) {
            f[i][k] = f[f[i][k - 1]][k - 1];
        }
    }

    map<int, int> mp;
    for (int i = 1; i <= n; i++)
        mp[f[i][LOG - 1]]++;

    int ans = 0;
    for (auto [y, x] : mp) {
        ans += x * (x - 1) / 2;
    }

    cout << ans << "\n";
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
#define ll long long
#define int long long
#define i128 __int128
#define INF 1e18
using namespace std;

const int N = 1e5 + 10;
const int M = N * 60;
const int K = INF + 10;

int n, k, a[N], b[N], s[N];
int ls[M], rs[M], val[M], tot = 0;

void push_up(int p) {
    val[p] = val[ls[p]] + val[rs[p]];
}

void update(int &p, int l, int r, int pos, int v) {
    if (!p) {
    	p = ++tot;
    	ls[p] = rs[p] = val[p] = 0;
    }
    if (l == r) {
        val[p] += v;
        return;
    }
    int mid = (l + r) >> 1;
    if (pos <= mid) update(ls[p], l, mid, pos, v);
    else update(rs[p], mid + 1, r, pos, v);
    push_up(p);
}

int query(int p, int l, int r, int ql, int qr) {
    if (!p) return 0;
    if (ql <= l && r <= qr) return val[p];
    int mid = (l + r) >> 1, res = 0;
    if (ql <= mid) res += query(ls[p], l, mid, ql, qr);
    if (qr > mid) res += query(rs[p], mid + 1, r, ql, qr);
    return res;
}

bool check(int m) {
	for (int i = 1; i <= n; i++)
		b[i] = a[i] - m;

	for (int i = 1; i <= n; i++)
		s[i] = s[i - 1] + b[i];

	tot = 0;

	int ans = 0, rt = 0;
	update(rt, -K, K, 0, 1);

	for (int i = 1; i <= n; i++) {
		ans += query(rt, -K, K, s[i] - K, s[i]);
		update(rt, -K, K, s[i], 1);
	}

	return (n * (n + 1) / 2 - ans + 1 <= k);
}

void solve() {
    cin >> n >> k;
    for (int i = 1; i <= n; i++)
    	cin >> a[i];

    int l = 1, r = 1e9, ans = -1;
    while (l <= r) {
    	int mid = (l + r) >> 1;
    	if (check(mid)) {
    		ans = mid;
    		l = mid + 1;
    	} else {
    		r = mid - 1;
    	}
    }

    cout << ans << "\n";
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
## F
```cpp
#include<bits/stdc++.h>
#define ll long long
#define int long long
#define i128 __int128
#define INF 1e18
using namespace std;

const int N = 2e5 + 10;
const int mod = 998244353;

int pow2[N], inv2[N];
int n, a[N], b[N];
int d[2 * N], E[2 * N], vis[2 * N];

int qpow(int a, int b) {
	int res = 1;
	while (b) {
		if (b & 1) res = res * a % mod;
		a = a * a % mod;
		b >>= 1;
	}
	return res;
}

void init() {
	pow2[0] = 1;
	for (int i = 1; i < N; i++)
		pow2[i] = pow2[i - 1] * 2 % mod;
	for (int i = 0; i < N; i++)
		inv2[i] = qpow(pow2[i], mod - 2);
}

void solve() {
    cin >> n;
    for (int i = 1; i <= n; i++)
    	cin >> a[i] >> b[i];

    init();

    for (int i = 1; i <= n; i++) {
    	if (a[i] == b[i]) {
    		vis[a[i]] = 1;
    	} else {
    		d[a[i]]++;
    		d[b[i]]++;
    	}
    }

    for (int i = 1; i <= 2 * n; i++) 
    	E[i] = (1 - inv2[d[i]] + mod) % mod;

    for (int i = 1; i <= n; i++) {
    	if (a[i] == b[i])
    		E[a[i]] = 1;
    }

    int ans = 0, sumE2 = 0;
    for (int i = 1; i <= 2 * n; i++) {
    	ans = (ans + E[i]) % mod;
    	sumE2 = (sumE2 + E[i] * E[i]) % mod;
    }

    int sumE = ans;  ans = ans * ans % mod;
    ans = (ans - sumE2 + sumE + mod) % mod;

    map<pair<int, int>, int> mp;
    for (int i = 1; i <= n; i++) {
    	mp[{min(a[i], b[i]), max(a[i], b[i])}]++;
    }

    for (auto [x, w] : mp) {
    	auto [u, v] = x;
    	if (u == v) continue;

    	int res = 0;

    	int pv = vis[v] ? 1 : (1 - inv2[d[v] - w] + mod) % mod;
    	int pu = vis[u] ? 1 : (1 - inv2[d[u] - w] + mod) % mod;

    	res = (res + inv2[w] * pv % mod) % mod;
    	res = (res + inv2[w] * pu % mod) % mod; 	
    	res = (res + 1 - inv2[w - 1] + mod) % mod;
    	
    	ans = (ans - 2 * E[u] * E[v] % mod + mod) % mod;
    	ans = (ans + 2 * res % mod + mod) % mod;
    }

    cout << ans << "\n";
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
