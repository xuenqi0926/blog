---
title: ABC 486 题解
published: 2026-11-29
tags: [ABC, AtCoder, 模拟赛]
category: AtCoder
draft: false
---

# 一，思路
## [A - Phonetic Alphabet](https://atcoder.jp/contests/abc486/tasks/abc486_a)
略。
## [B - Player Substitution](https://atcoder.jp/contests/abc486/tasks/abc486_b)
略。
## [C - Skip Lighting](https://atcoder.jp/contests/abc486/tasks/abc486_c)
似乎是类模拟题。显然可以同时删除的数字 $\bmod k$ 的值应该相等。于是按照 $\bmod k$ 的值进行分组，对于每一个求出连通块的个数即可（题目要求一定要连续的选择间隔为 $k$ 的数）。
## [D - Monsters](https://atcoder.jp/contests/abc486/tasks/abc486_d)
注意到 $n \le 6000$，于是可以进行 $O(n^2)$ 的 DP。由于 $n$ 关最多只会到 $n+1$ 级，所以定义 $\text{dp}[i][j]$ 表示经历前 $i$ 个怪兽，经验到达 $j$ 级的最少体力值消耗。此时，我们只需要跑前 $n-1$ 关，第 $n$ 关我们从 $\text{dp}[n-1]$ 中选择即可。状态转移甚易，分打怪兽和跳过两种情况即可，可见代码。
## [E - Increasing Walk](https://atcoder.jp/contests/abc486/tasks/abc486_e)
我们可把**图上问题转化为线性问题**，这是一个很常见的 trick。转化后，即选出一个边序列 $e_1,e_2,\dots,e_k$，满足 $w(e_i)<w(e_{i+1})$ 并且 $e_i$ 与 $e_{i+1}$ 有公共点，求 $\sum w(e_i)$ 的最大值。

我们定义 $\text{dp}[v]$ 表示以 $v$ 结尾的合法边权序列的最大权值和，按照 $w$ 从小到达排序处理边，对于 $(u,v,w)$，它可以接在以 $u$ 结尾的序列后面（要求边权 $<w$），形成以 $v$ 结尾的新序列，权值和为 $\text{dp}[u] + w$；它可以接在以 $v$ 结尾的序列后面，形成以 $u$ 结尾的新序列，权值和为 $\text{dp}[v]+w$。

所以转移方程为 $\text{ndp}[u]=\max \{ \text{dp}[v]+w,w \}$，$\text{ndp}[v]=\max \{ \text{dp}[u]+w,w \}$。

但是，对于权值相同的边，我们不能互相转移，所以必须按照 $w$ 分组。 对于 $w$ 相同的边，我们皆按照之前的 $\text{dp}$ 值转移（不能互相转移），这也就是 $\text{ndp}$ 数组的意义。

注意直接写时间复杂度是 $O(nm)$ 的，我们只更新目标范围内的 $(u,v)$，其余的不用动。
## [F - Increasing Diversity](https://atcoder.jp/contests/abc486/tasks/abc486_f)
二分答案。可是二分的不是答案（？），我们不妨二分这个“最大移动距离“，也就是操作次数最多的元素最多移动几次。那么，对于 `check(x)`，我们需要计算出，最多移动 $x$ 次，最终的新元素数量和花费的总代价。我们聚焦 `check(x)` 的实现。

首先，我们不难想到一个贪心，一个元素肯定要移动到离它最近的”空位“上，这里的空位指 $(a_i,a_{i+1})$ 这些元素。我们不妨用一个栈来存储空位区间，那么当 `a[i].first + x >= s.top().first` 的时候，显然是可以放在空位里面的，放到放满/没有副本为止。然后如果没有放满，那么就把这个区间再次压入栈中。之所以用栈，是因为栈满足栈顶的一定是目前左端点最小的，于是，每个元素就被匹配到了离它最近的空位。

这里注意倒序循环，这样才能保证栈顶是最小的区间。还有别忘了 `__int128`。

然后，我们把长度为 $x$ 的放置完毕了，就要放置 $x+1$ 的了，这个很显然用向下取整就可以算出来。具体可见代码。
## [G - Automaton Testing](https://atcoder.jp/contests/abc486/tasks/abc486_g)
滚木。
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
    while (n--) {
    	char ch;
    	cin >> ch;
    	if (ch == 'A') cout << "Alpha ";
    	else if (ch == 'B') cout << "Bravo ";
    	else cout << "Charlie ";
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
## B
```cpp
#include<bits/stdc++.h>
#define ll long long
#define int long long
#define i128 __int128
#define INF 1e18
using namespace std;

const int N = 110;

int n, m, a[N];

void solve() {
    cin >> n >> m;
    for (int i = 1; i <= n; i++)
    	cin >> a[i];

    while (m--) {
    	int x, y;
    	cin >> x >> y;
    	for (int i = 1; i <= n; i++) {
    		if (a[i] == x) {
    			a[i] = y;
    			break;
    		}
    	}
    }

    sort(a + 1, a + n + 1);

    for (int i = 1; i <= n; i++)
    	cout << a[i] << " ";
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

const int N = 3e5 + 10;

int n, k, s[N];
vector<int> gp[N];

// 求 vec 的连通块个数
int calc(vector<int> &vec) {
	int cnt = 0;
	for (int i = 0; i < vec.size(); i++) {
		if (vec[i] == 1 && (i == 0 || vec[i - 1] == 0)) {
			cnt++;
		}
	}
	return cnt;
}

void solve() {
    cin >> n >> k;
    for (int i = 1; i <= n; i++) {
    	char ch;
    	cin >> ch;
    	s[i] = (ch == 'o');
    }

    for (int i = 1; i <= n; i++) {
    	gp[i % k].push_back(s[i]);
    }

    int ans = 0;
    for (int i = 0; i < k; i++) {
    	ans += calc(gp[i]);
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

const int N = 6010;

// 打败 n 个怪兽，经验最多升 n 级
// dp[i][j]：到前 i 个怪兽，经验到 j 级的最少耐力消耗
int n, l[N], p[N], dp[N][N];

void solve() {
    cin >> n;
    for (int i = 1; i <= n; i++)
    	cin >> l[i] >> p[i];

    if (n == 1) {
    	if (l[1] > 1) cout << -1 << "\n";
    	else cout << p[1] << "\n";
    	return;
    }

    for (int i = 0; i <= n; i++)
    	for (int j = 0; j <= n + 1; j++)
    		dp[i][j] = INF;

    for (int i = 0; i <= n; i++)
    	dp[i][1] = 0;

    for (int i = 1; i <= n - 1; i++) {
    	for (int j = 2; j <= n + 1; j++) {
    		if (dp[i - 1][j - 1] != INF && j - 1 >= l[i]) dp[i][j] = min(dp[i][j], dp[i - 1][j - 1] + p[i]);
    		if (dp[i - 1][j]) dp[i][j] = min(dp[i][j], dp[i - 1][j]);
    	}
    }

    // for (int i = 1; i <= n - 1; i++) {
    // 	for (int j = 2; j <= n + 1; j++) {
    // 		if (dp[i][j] == INF) cout << "inf ";
    // 		else cout << dp[i][j] << " ";
    // 	}
    // 	cout << "\n";
    // }

    int ans = INF;
    for (int j = 1; j <= n + 1; j++) {
    	if (j < l[n]) continue;
    	ans = min(ans, dp[n - 1][j] + p[n]);
    }

    if (ans == INF) cout << -1 << "\n";
    else cout << ans << "\n";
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

void solve() {
    int n, m;
    cin >> n >> m;

    vector<tuple<int, int, int>> edges(m);
    for (int i = 0; i < m; i++) {
        int u, v, w;
        cin >> u >> v >> w;
        edges[i] = {w, u, v};
    }

    sort(edges.begin(), edges.end());

    vector<int> dp(n + 1, 0), ndp(n + 1, 0);
    vector<int> mk(n + 1, 0), vis;

    int i = 0;
    while (i < m) {
        int j = i;
        while (j < m && get<0>(edges[j]) == get<0>(edges[i])) j++;

        vis.clear();

        for (int k = i; k < j; k++) {
            auto [w, u, v] = edges[k];
            if (!mk[u]) { mk[u] = 1; vis.push_back(u); }
            if (!mk[v]) { mk[v] = 1; vis.push_back(v); }
            ndp[u] = max(ndp[u], dp[v] + w);
            ndp[v] = max(ndp[v], dp[u] + w);
        }

        for (int x : vis) {
            dp[x] = max(dp[x], ndp[x]);
            ndp[x] = 0;
            mk[x] = 0;
        }

        i = j;
    }

    int ans = -INF;
    for (int i = 1; i <= n; i++) {
        ans = max(ans, dp[i]);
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
## F
```cpp
#include<bits/stdc++.h>
#define ll long long
#define int long long
#define i128 __int128
#define INF 1e18
using namespace std;

void solve() {
	int n, m;
	cin >> n >> m;

	vector<pair<int, int>> a(n);
	for (int i = 0; i < n; i++)
		cin >> a[i].first >> a[i].second;

	sort(a.begin(), a.end());
	a.emplace_back(INF, 0);

	auto check = [&](int x) -> pair<int, int> {
		int cnt = 0; i128 sum = 0;
		stack<pair<int, int>> stk;

		for (int i = n - 1; i >= 0; i--) {
			if (a[i].first + 1 < a[i + 1].first) 
				stk.push({a[i].first + 1, a[i + 1].first - 1});

			int rem = a[i].second - 1;
			while (rem > 0 && !stk.empty() && a[i].first + x >= stk.top().first) {
				auto [l, r] = stk.top(); stk.pop();
				int r2 = min({r, l + rem - 1, a[i].first + x});

				int len = r2 - l + 1;
				rem -= len, cnt += len;
				sum += i128(l - a[i].first + r2 - a[i].first) * i128(len) / 2;

				if (r2 < r) stk.push({r2 + 1, r});
			}			
		}

		int sum0 = min<i128>(sum, LLONG_MAX);
		return {cnt, sum0};
	};

	int l = 0, r = 1e15, ans = -1;
	while (l <= r) {
		int mid = (l + r) >> 1;
		if (check(mid).second <= m) {
			ans = mid;
			l = mid + 1;
		} else {
			r = mid - 1;
		}
	}

	int sum = 0;
	for (int i = 0; i < n; i++)
		sum += a[i].second;

	auto [Cnt, Sum] = check(ans);
	int Ans = min(sum, Cnt + n + (m - Sum) / (ans + 1));
	cout << Ans << "\n";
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
