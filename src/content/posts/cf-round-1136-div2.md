---
title: CF Round 1136 Div. 2 题解
published: 2026-12-21
tags: [Codeforces, "Div. 2", 模拟赛]
category: Codeforces
draft: false
---

# 一，思路
## [A. Youmu Konpaku and the Duel](https://codeforces.com/contest/2288/problem/A)
首先，最优情况应该是，先蓄力到一个值，然后连续攻击。这个贪心的证明也不难，证明重新蓄力必然更劣即可。你现在是 $k$ 的攻击力，如果重新蓄力再攻击一次，两次行动即 $k+1$ 点；直接攻击两次，即 $(k-1)+(k-2) > k+1$。

假设你现在蓄力到 $r$，要进行 $(r-l+1)$ 次攻击，也就是攻击区间为 $[l,r]$，则：
$$
\frac{(l+r)(r-l+1)}{2} \ge x
$$
整理，以 $l$ 为主元：
$$
l^2-l+(2x-r^2-r) \le 0
$$
用求根公式即可，注意这里 $1 \le l \le r$。
## [B1. Yukari Yakumo and the Boundary Stones (Easy Version)](https://codeforces.com/contest/2288/problem/B1)
~~boundary stone 疆界石。~~

简单 DP。$\text{dp}[i][j][k]$ 表示已经处理了前 $i$ 个字符，有 $j$ 个 $1$，$k$ 个 $2$ 是否可达，$\text{dp}[i][j][k] \in \{0,1\}$。

初始化即 $\text{dp}[0][x][y]=1$。对于状态转移，我们只需要分四种情况，对 $1/2$ 进行 $+1/-1$ 的操作即可。检查上一个状态是否可达，从而得到当前状态是否可达。

详见代码。代码并不是最优空间复杂度做法，理论上可以~~滚木~~滚动数组优化。
## [B2. Yukari Yakumo and the Boundary Stones (Hard Version)](https://codeforces.com/contest/2288/problem/B2)
神秘的妙妙交互题。我们先把规则稍微化简：设当前有 $n$ 个石头，$h$ 个能量为 $2$ 的。在最优操作下：
- 遇到 `+`：若 $h>0$，则复制，$n+1$，$h+1$；若 $h=0$，则 $1$ 变 $2$，$n$ 不变，$h+1$；
- 遇到 `-`：若 $h>0$，则 $2$ 变 $1$，$n$ 不变，$h-1$；若 $h=0$，则消失，$n-1$，$h=0$。

所以这个 $h$ 相当于“还能白嫖多少次 `-` 而不减少石头数量”。若初始有 $c$ 块能量为 $2$ 的，初始 $h=c$，答案即 $2c+(n-c)=n+c$。任务：通过 $k$ 求出 $c$。

这是一个一次的交互，我们要设计一个序列。想通过 $k$ 求出 $c$，核心思想即让 $k$ 随 $c$ 均匀往右移。所以要设计一个重复的周期。那么对于一个周期，要做到：在某个位置让石头数很高；并且周期结束后，$c-1$。因此，设计出 `+--` 的周期：我们一个个分析，若 $h>0$，净效果为 $n+1$，$h-1$；若 $h=0$，净效果为 $n-1$。

初始有 $c$ 个 $2$。前 $c$ 个周期，最大值从 $n$ 逐步增加到 $n+c$；在第 $c$ 个周期的 `+` 执行完毕后，达到最大值 $n+c$；之后石头数下降。第 $c$ 个 `+` 在第 $3c-2$ 个位置，于是，$k=3c-2$，$c=\lfloor \frac{k+2}{3} \rfloor$。

人类智慧。
## [C. Reimu Hakurei and the Youkai](https://codeforces.com/contest/2288/problem/C)
~~最少消耗多少张滚木卡。~~

属于思路简单，实现难度较高的题目。思路很容易，保留一只怪物即最大的那只，其他的都杀掉。我们定义 $c_i$ 为杀掉怪物 $i$ 的次数，即 $c_i=\lceil \frac{a_i}{x} \rceil$。我们用 `map` 存储，如果有 $c_i \le 1$ 的，那么就可以免费杀掉这只并且把后面 $c_i>1$ 的元素都 $-1$；否则，我们把最小的元素磨到 $c_i=1$，这里是唯一要付费的地方。

然后暴力做会 TLE，我们不妨用一个偏移量 `diff` 来维护，因为最优情况肯定是整个数组平移。实现上有较多细节。
## [D. Satori Komeiji and the Metro](https://codeforces.com/contest/2288/problem/D)
如果要最优解，那么每一站都必须有车停。因为如果有一个站两列车都不停，那么肯定有要走 $10^{100}$ 的乘客。所以，我们有一个很自然的想法：让 A 列车停每一个站，这样子任何人都能做 A。

对于 B，显然我们要跳过一些站。如果起点/终点被 B 跳过了，就做 A；否则做 B。那么，我们思考，最坏情况由哪些东西决定？设跳过的集合为 $S$，分两种情况：若做 A，那么最坏情况（距离最长），即从 $1$ 做到 $i$ 或者从 $i$ 做到 $n$（$i \in S$），也就是前缀和 $\text{pre}[i]$ 与后缀和 $\text{suf}[i]$ 的最大值；若做 B，那么最坏情况肯定是 B 线路从头做到尾。于是最大时间 $x$ 表示为：
$$
x(S) = \max\{ \max_{i \in S} \text{pre}[i], \max_{i \in S} \text{suf[i]},\sum_{i \notin S} a_i\}
$$

然后，我们可以看一个直觉，这三个值取决于什么？$\max \text{pre}[i]$ 只看最右边的跳过的站，$\max \text{suf}[i]$ 只看最左边的跳过的站，而 $\sum a_i$ 看的是站的数量。如果我们在中间补站，那么前两项是不变的，$\sum a_i$ 越来越少，那么结果也就自然越来小了。所以，$S=[l,r]$，$S$ 应为连续一段。

带入 $S = [l,r]$：
$$
x(l,r)=\max\{ \text{pre}[r], \text{suf[l]}, \text{pre}[n] - \text{pre}[r] + \text{pre}[l-1] \}
$$
使得 $x(l,r) \le x$，拆成三个条件：
- $\text{pre}[r] \le x$：$r$ 不能太大；
- $\text{suf}[l] \le x$：$l$  不能太小；
- $\text{pre}[n] - \text{pre}[r] + \text{pre}[l-1] \le x$：移项得到 $\text{pre}[r] - \text{pre}[l-1] \ge \text{pre}[n] - x$，跳过这段的和 $\ge \text{pre}[n] - x$。

然后进行双指针即可，从左到右枚举 $r$，对于每个 $r$，找到最下的合法 $l$，只要存在就成立。这里 $l$ 是单调的，时间复杂度 $O(n)$。

但是这里有一个 $O(\log n)$ 的做法，也就是你想要 $r$ 越大越好，$l$ 越小越好，于是找到最大的那个 $r$ 和最小的那个 $l$，然后判断是否满足即可。（其实找 $l$ 除了二分暴力也是可以的）

注意边界，B 也一站都不停，$\text{pre}[n]$ 也是一种情况。
## [E. Cirno and the Math Problem](https://codeforces.com/contest/2288/problem/E)
祝大家圣诞快乐。
![判题状态：Happy New Year](/blog/happy-new-year-1136.png)
# 二，代码
## A
```cpp
#include<bits/stdc++.h>
#define ll long long
#define int long long
#define i128 __int128
#define INF 1e18
using namespace std;

pair<double, double> calc(double a, double b, double c) {
	double delta = b * b - 4 * a * c;
	if (delta < 0.0) return {-1.0, -1.0};
	double sqt = sqrt(delta);
	double x1 = (-b + sqt) / (2.0 * a), x2 = (-b - sqt) / (2.0 * a);
	return {min(x1, x2), max(x1, x2)};
}

void solve() {
	int x;
	cin >> x;

	if (x == 1) {
		cout << 1 << "\n";
		return;
	}

	int ans = INF;
	for (int r = 2; r <= x; r++) {
		auto [x1, x2] = calc(1.0, -1.0, 2 * x - r * r - r);
		if (x1 == -1.0 && x2 == -1.0) continue;
		int L = ceil(x1), R = floor(x2);
		L = max(1LL, L), L = min(L, r);
		R = max(1LL, R), R = min(R, r);
		ans = min(ans, r - 1 + r - R + 1);
	}	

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
## B
```cpp
#include<bits/stdc++.h>
#define ll long long
#define int long long
#define i128 __int128
#define INF 1e18
using namespace std;

void solve() {
	int x, y, m;
	cin >> x >> y >> m;

	string s;
	cin >> s; s = " " + s;

	int ans = 0;
		
	// dp[i][j][k]：执行完前 i - 1 位，有 j 个 1，k 个 2 的状态是否可达
	vector<vector<vector<bool>>> dp(m + 1, vector<vector<bool>>(210, vector<bool>(210, false)));
	dp[0][x][y] = true;

	for (int i = 1; i <= m; i++) {
		for (int j = 0; j < 210; j++) {
			for (int k = 0; k < 210; k++) {
				if (s[i] == '+') {
					// 对 1 进行 + 1
					if (j + 1 < 110 && k - 1 >= 0 && dp[i - 1][j + 1][k - 1]) dp[i][j][k] = true;
					// 对 2 进行 + 1
					if (k - 1 >= 1 && dp[i - 1][j][k - 1]) dp[i][j][k] = true;
				} else {
					// 对 1 进行 - 1
					if (j + 1 < 110 && dp[i - 1][j + 1][k]) dp[i][j][k] = true;
					// 对 2 进行 - 1
					if (j - 1 >= 0 && k + 1 < 110 && dp[i - 1][j - 1][k + 1]) dp[i][j][k] = true;
				}
			}
		}
	}

	for (int j = 0; j < 210; j++) {
		for (int k = 0; k < 210; k++) {
			bool fg = false;
			for (int i = 0; i <= m; i++) {
				if (dp[i][j][k]) { fg = true; break; }
			}
			if (fg) ans = max(ans, j + k);
		}
	}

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
## C
```cpp
#include<bits/stdc++.h>
#define ll long long
#define int long long
#define i128 __int128
#define INF 1e18
using namespace std;

void solve() {
	int n;
	scanf("%lld", &n);

	string s;
	while (s.size() <= 996)
		s += "+--";

	printf("%s\n", s.data());
	fflush(stdout);

	int k;
	cin >> k;

	int c = (k + 2) / 3;
	printf("%lld\n", n + c);
	fflush(stdout);
}

signed main() {
	int T;
	scanf("%lld", &T);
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

void solve() {
	int n, x;
	cin >> n >> x;

	vector<int> a(n + 1);
	for (int i = 1; i <= n; i++) 
		cin >> a[i];

	int max_val = 0, max_id = -1;
	for (int i = 1; i <= n; i++) {
		if (a[i] > max_val) {
			max_val = a[i];
			max_id = i;
		}
	}

	map<int, int> mp;

	for (int i = 1; i <= n; i++) {
		if (i == max_id) continue;
		mp[(a[i] + x - 1) / x]++;
	}

	int diff = 0, ans = 0;
	// 实际值是 val - diff

	while (!mp.empty()) {
	    int val = mp.begin()->first;
	    int cnt = mp.begin()->second;

	    if (val <= diff + 1) {
	        mp.erase(mp.begin());
	        diff += cnt;
	    } else {
	        int gap = val - diff - 1;
	        diff += gap;
	        ans += gap;
	    }
	}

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
## E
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

	vector<int> a(n + 1);
	for (int i = 1; i <= n; i++)
		cin >> a[i];

	vector<int> pre(n + 1, 0), suf(n + 1, 0);

	pre[0] = 0;
	for (int i = 1; i <= n; i++)
		pre[i] = pre[i - 1] + a[i];

	suf[n] = a[n];
	for (int i = n - 1; i >= 1; i--)
		suf[i] = suf[i + 1] + a[i];

	auto check = [&](int x)->bool {
		int l = 1; while (suf[l] > x) l++;
		int r = n; while (pre[r] > x) r--;
		if (l > n || r < l) return false;
		return (pre[r] - pre[l - 1] >= pre[n] - x);
	};

	int l = 0, r = pre[n], ans = pre[n];
	while (l <= r) {
		int mid = (l + r) >> 1;
		if (check(mid)) {
			ans = mid;
			r = mid - 1;
		} else {
			l = mid + 1;
		}
	}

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
