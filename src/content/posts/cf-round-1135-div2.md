---
title: CF Round 1135 Div. 2 题解
published: 2026-12-13
tags: [Codeforces, "Div. 2", 模拟赛]
category: Codeforces
draft: false
---

> 注意：本场比赛含有极多的人类智慧。
# 一，思路
## [A. Composite Permutation](https://codeforces.com/contest/2285/problem/A)
容易想到使得 $p_i=i$。这样子，只有 $1$ 不满足变成合数。于是把 $1$ 和某个合数的位置交换一下即可。注意 $n \le 3$ 无解。
## [B. Diverse String](https://codeforces.com/contest/2285/problem/B)
这里先给出我的思考过程，然后再给出证明。

首先，经过一些观察，我们猜测最终的”多样性“只和 $n$，$c_0$，$c_1$ 有关。然后，根据样例 2 的结果为全 1 串，我们可以推测并证明全一串的”多样性“为 $1+\frac{n(n+1)}{2}$。然后，根据一些合理的猜测和样例验证，得到有 $c_0$ 个 0，$c_1$ 个 1 的串的”多样性为“ $1+\frac{c_0(c_0+1)}{2}+\frac{c_1(c_1+1)}{2}$。~~然后做完了。~~ 

对于证明，其实可以通过直觉来看。对于所有选取 $x=1$ 的操作，我们有 $c_0$ 个 0 可以变成 1，选取 $1$ 个有 $c_0$ 个操作，$2$ 个有 $c_0-1$ 个操作，所以最终总和即 $\frac{c_0(c_0+1)}{2}$。1 同理。
## [C. Max Substitution](https://codeforces.com/contest/2285/problem/C)
首先，我们~~通过人类智慧~~观察到一件事，就是数组从大到小排序，设 $k$ 为出现次数 $\ge 2$ 的最大数，那么所有 $\le k$ 的数字一定不可以被操作到。所以，我们只需要管 $>k$ 的元素即可。

我们还能观察到一件事，假如要修改 $i$ 号元素 $a_i$，那么前 $i-1$ 个元素一定要被修改到 $a_i-1$ 以下，此时的方案数即 $(a_i-1)^{i-1}$。同理，$a_i$ 也可以被修改到 $a_{i}-1$ 以下，所以对于一个 $a_i$，它的总方案数为 $(a_i-1)^i$，这里只需要累加即可。别忘了自己也算一种方案。
## [D. Reverse Partition](https://codeforces.com/contest/2285/problem/D)
~~1800 就有青了吗？？？我怎么区到连 1800 都切不掉。~~

题目涉及到区间和，不妨先进行一个前缀和。设 $\text{pre}[i]$ 表示前 $i$ 个元素的和。题目要求划分后正序和倒序的段和数组相等，即对称段和相等。这等价于（~~怎么想的？人类智慧。~~）每个切点 $s$ 满足：前 $s$ 个数的和等于后 $s$ 个数的和。于是 $\text{pre}[s] = \text{pre}[n] - \text{pre}[n-s]$。移项得
$$
F_s = \text{pre}[s] + \text{pre}[n-s] - \text{pre}[n]
$$

一个切点 $s$ 合法当且仅当 $F_s = 0$。

设合法的切点总数为 $Z$。划分 $m$ 段需要 $m-1$ 个合法切点，相当于从 $Z$ 个合法切点中选 $m-1$ 个，方案数为
$$
\binom{Z}{m-1}
$$

注意询问互相独立。对于每次询问，将 $a_i$ 加上 $v$（临时），发现只有一段切点的 $F_s$ 会变：
- 若 $i \le n-i$，则 $s \in [i, n-i]$ 内的 $F_s$ 整体加 $v$；
- 若 $i > n-i$，则 $s \in [n-i+1, i-1]$ 内的 $F_s$ 整体减 $v$。

这里给出直观表格展示：
$$
\begin{array}{c|c|c|c|c}
s & \text{pre}[s] & \text{pre}[n-s] & -S & \text{净} \\
\hline
s<i & 0 & +v & -v & 0 \\
i\le s\le n-i & +v & +v & -v & +v \\
s>n-i & +v & 0 & -v & 0
\end{array}
$$

受影响区间内：
- 原来 $F_s = 0$ 的切点不再合法，减去；
- 整体加 $v$ 时，原来 $F_s = -v$ 的切点变为 $0$，加上；
- 整体减 $v$ 时，原来 $F_s = v$ 的切点变为 $0$，加上。

可以用 `map` 以及二分进行简单维护。
## [E. Arithmetic Subarray](https://codeforces.com/contest/2285/problem/E)
2500？蓝？！滚木。让游客 [jojo222]([jojo222 - 个人中心 - 洛谷](https://www.luogu.com.cn/user/1046434)) 教我吧。以后补。
## [F. Mooclear Reactor 3](https://codeforces.com/contest/2285/problem/F)
紫题？！2600？。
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
	int n;
	cin >> n;

	if (n <= 3) {
		cout << -1 << "\n";
		return;
	}

	vector<int> p(n + 1);
	for (int i = 1; i <= n; i++) 
		p[i] = i;

	for (int i = 4; i <= n; i++) {
		bool fg = false;
		for (int j = 2; j * j <= n; j++) {
			if (i % j == 0) {
				fg = true;
				break;
			}
		}
		if (fg) {
			swap(p[1], p[i]);
			break;
		}
	}

	for (int i = 1; i <= n; i++)
		cout << p[i] << " ";
	cout << "\n";
}

signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	int T;
	cin >> T;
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

void solve() {
	int n, k;
	cin >> n >> k;

	int c0 = 0, c1 = 0;
	for (int i = 1; i <= n; i++) {
		char x;
		cin >> x;
		if (x == '0') c0++;
		else c1++;
	}

	if (c0 < c1) swap(c0, c1);
	c0 = min(n, c0 + min(c1, k));

	cout << 1 + c0 * (c0 + 1) / 2 + (n - c0) * (n - c0 + 1) / 2 << "\n";
}

signed main() {
    ios::sync_with_stdio(0);
    cin.tie(0), cout.tie(0);
    int T;
    cin >> T;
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

const int mod = 1e9 + 7;

int qpow(int a, int b) {
	int res = 1;
	while (b) {
		if (b & 1) res = res * a % mod;
		a = a * a % mod;
		b >>= 1;
	}
	return res;
}

void solve() {
	int n;
	cin >> n;

	vector<int> a(n);
	for (int i = 0; i < n; i++)
		cin >> a[i];

	sort(a.rbegin(), a.rend());

	vector<pair<int, int>> st;
	for (int i = 0; i < n; i++) {
		if (st.empty() || st.back().first != a[i]) {
			st.push_back({a[i], 1});
		} else {
			st.back().second++;
		}
	}

	// for (auto [x, y] : st)
	// 	cout << x << " " << y << "\n";
	// cout << "\n";

	int k = st.size();
	for (int i = 0; i < st.size(); i++) {
		if (st[i].second >= 2) {	
			k = i;
			break;
		}
	}

	int ans = 1;
	for (int i = 0; i < k; i++)
		ans = (ans + qpow(st[i].first - 1, i + 1)) % mod;

	cout << ans << "\n";
}

signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	int T;
	cin >> T;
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

const int mod = 1e9 + 7;
const int N = 2e5 + 10;

int fac[N], inv[N];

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
	fac[0] = 1;
	for (int i = 1; i < N; i++)
		fac[i] = fac[i - 1] * i % mod;
	inv[N - 1] = qpow(fac[N - 1], mod - 2);
	for (int i = N - 2; i >= 0; i--)
		inv[i] = inv[i + 1] * (i + 1) % mod;
}

int C(int n, int m) {
	if (m < 0 || m > n) return 0;
	return fac[n] * inv[m] % mod * inv[n - m] % mod;
}

void solve() {
	int n, m, q;
	cin >> n >> m >> q;

	vector<int> a(n + 1);
	for (int i = 1; i <= n; i++)
		cin >> a[i];

	vector<int> pre(n + 1);
	for (int i = 1; i <= n; i++)
		pre[i] = pre[i - 1] + a[i];

	map<int, vector<int>> mp; // {值，下标列表}
	for (int s = 1; s < n; s++) {
		int F = pre[s] + pre[n - s] - pre[n];
		mp[F].push_back(s);
	}

	int Z = (mp.count(0) ? mp[0].size() : 0);

	while (q--) {
		int i, v;
		cin >> i >> v;

		int l, r, tgt;
		if (i <= n - i) {
			l = i, r = n - i;
			tgt = -v;
		} else {
			l = n - i + 1, r = i - 1;
			tgt = v;
		}

		int cnt_zero = 0, cnt_tgt = 0;
		
		// 先找到区间内原来为 0 的点，现在不为 0
		if (mp.count(0)) {
			cnt_zero = upper_bound(mp[0].begin(), mp[0].end(), r) 
			         - lower_bound(mp[0].begin(), mp[0].end(), l);
			cnt_zero = max(cnt_zero, 0LL);
		}

		// 然后找出区间内原来为 tgt 的点，现在为 0
		if (mp.count(tgt)) {
			cnt_tgt = upper_bound(mp[tgt].begin(), mp[tgt].end(), r) 
			        - lower_bound(mp[tgt].begin(), mp[tgt].end(), l);
			cnt_tgt = max(cnt_tgt, 0LL);
		}

		int nZ = Z - cnt_zero + cnt_tgt;
		cout << C(nZ, m - 1) << "\n";
	}
}

signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	init();
	int T;
	cin >> T;
	while (T--) solve();
	return 0;
}
```
