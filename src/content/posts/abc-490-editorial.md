---
title: ABC 490 题解
published: 2026-12-27
tags: [ABC, AtCoder, 模拟赛]
category: AtCoder
draft: false
---

# 一，思路
## [A - Checkout for Merchandise](https://atcoder.jp/contests/abc490/tasks/abc490_a)
略。
## [B - Ring of Can Badges](https://atcoder.jp/contests/abc490/tasks/abc490_b)
略。
## [C - Belt's Can Badge](https://atcoder.jp/contests/abc490/tasks/abc490_c)
简单的一个 DP。$\text{dp}[i][0/1][0/1]$ 表示第 $i$ 列，第 $1/2$ 行选/不选的最大可能个数。对于状态转移，如果这个位置支持选择，那么就转移；否则继承上一步的状态即可。
## [D - Colored Passage Seals](https://atcoder.jp/contests/abc490/tasks/abc490_d)
由于 $1<c_i<8$，那么买票的不同方案数总共就 $2^8=256$ 种，可以状压。对于每一种，我们只保留对应 $c_i$ 可以走的边，然后跑最短路即可。然后判断的时候，先判价格，再判是否能走到，取最小值即可。
## [E - Buying in Bulk, Little by Little](https://atcoder.jp/contests/abc490/tasks/abc490_e)
如果你站在第 $i$ 列，前 $i-1$ 列全部处理完了，那么我们有一个关键事实：如果一个区间 $[l,r]$ 左端点在 $i$ 的左边，那么它最多延伸到 $l+k-1$，当它够不着 $i$ 的时候，就对 $i$ 之后的列彻底没贡献了。要使得它够的尽可能远，那么新的需求只能靠 $i$ 为左端点新开区间来补，这是贪心的精髓。

到 $i$ 的时候，设此时还有多少个能覆盖到 $i$ 的区间的数量为 $s$。那么第 $i$ 列还差 $a_i-s$ 次没有覆盖，若 $a_i-s>0$，那么就新开这么多区间；$a_i-s =0$，什么都不做，$a_i-s<0$，那么我们必须砍掉 $s-a_i$ 个区间，让他们在 $i$ 之前停下。这里要砍掉的区间，显然砍最早过期的，即左端点最小的。这里用队列实现。
## [F - Circular Lights](https://atcoder.jp/contests/abc490/tasks/abc490_f)
首先我们把题意翻译成数学语言。对于 $i$ 操作 $x_i$ 次，等价于 $[i,i+k-1]$ 中每个数都加 $x_i$。那么反过来，对于 $j$，起点落在 $[j-k+1,j]$ 的 $i$ 可以覆盖到它。令 $d_j=b_j-a_j$，所以得到方程：
$$
\sum_{t=0}^{k-1} x_{j-t} \equiv d_j (\bmod 8)
$$
目标即求最小的 $x_i$，使得满足方程且 $\sum x_i$ 最小。

然后我们可以简单差分一下，令
$$
s_j=\sum_{i=0}^{k-1} x_{j-t}
$$
于是相邻两项相减得到 $s_j-s_{j-1}=x_j-x_{j-k}$。代入 $s_j \equiv d_j$：
$$
x_j-x_{j-k} \equiv d_j-d_{j-1}(\bmod 8)
$$
所以最终的 $x$ 降为成了跨度为 $k$ 的两个变量的差。我们可以按照 $g=\gcd(n,k)$ 分成若干条链，这些链互不干扰，每条长 $n \div g$。对于一条链，我们发现相邻两个的差被锁死，所以只要定死一个值，那么所有的 $x$ 在模 $8$ 意义下的值全部被确定。

那么我们把同一个链里的所有的数加起来，做一个求和，容易得到 $x_j-x_{j-k}$ 的和为 $0$，所以 $d_j-d_{j-1}$ 的和也为 $0$。这就是判断是否可行的方法。

但是，我们的差分只保证了 $s_j-d_j \equiv s_{j-1}-d_{j-1}$，也就是 $s_j - d_j \equiv C$，并没有保证题目要求的 $s_j \equiv d_j$。所以对于所有的链都有一个固定的偏移量。

我们不妨对每条链枚举偏移量。首先为了方便，我们把链表示为：$y_0=r,y_{t+1}=(y_t+k) \bmod n$，链的长度为 $L=n \div g$，我们固定 $x_{y_0}=a(0<a<7)$。于是，我们遍可以递推，$x_{y_{t+1}}=x_{y_t}+d_{y_{t+1}}-d_{y_{t+1}-1}$。对于一条链，我们需要计算出总成本 $\sum x_y$，和对灯 $1$ 的贡献。

> 这里解释一下对灯 $1$ 的贡献。我们为了求出 $C$，可以任选一盏灯来考察，假设选 $1$。一条链对 $1$ 的贡献，即所有的 $1-k+1 \le y_{t} \le 1$ 的 $x$ 的总和。

这样子，我们对于没一条链的每个 $a$ 就有了两个数据 $\text{cost}(i,a)$ 和 $\text{contri}(i,a)$（认识一个英语单词，贡献是 contribution）。

那么我们可以得到灯 $1$ 的总操作次数，那么题目要求灯 $1$ 从 $a_1$ 变成 $b_1$，即
$$
\sum_{i=1}^g \text{contri}(i,a_i) \equiv b_1-a_1(\bmod 8)
$$
总操作次数则是
$$
\sum_{i=1}^g \text{cost}(i,a_i)
$$

然后我们进行 DP 合并。定义状态 $\text{dp}[v]$ 为，处理完若干条链后，累计对灯 $1$ 的操作次数模 $8$ 为 $v$ 的最小总成本。

初始化 $\text{dp}[0]=0$，其余为无穷大。转移的时候枚举每条链的 $a$：
$$
\text{ndp}[(v+\text{contri(i,a)}) \bmod8]=\min \{ \text{dp}[v] + \text{cost}(i,a) \}
$$
答案即 $\text{dp}[(b_i-a_i) \bmod 8]$，注意特判 $-1$。
## [G - Line of 8 Colors](https://atcoder.jp/contests/abc490/tasks/abc490_g)

# 二，代码
## A
```cpp
#include<bits/stdc++.h>
#define ll long long
#define int long long
#define i128 __int128
#define INF 1e18
using namespace std;

int a, b, x, y;

void solve() {
	cin >> a >> b >> x >> y;
	cout << a * x + b * y << "\n";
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

int n, a[N], b[N];

void solve() {
    cin >> n;
    for (int i = 1; i <= n; i++)
    	cin >> a[i];
    for (int i = 1; i <= n; i++)
    	cin >> b[i];

    int ans = 0;

    for (int i = 1; i <= n; i++) {
    	int cnt = 0;

    	int l = 1, r = i;
    	for (int j = 1; j <= n; j++) {
    		if (a[l] == b[r]) cnt++;
    		l++; r++;
    		if (l == n + 1) l = 1;
    		if (r == n + 1) r = 1;
    	}

    	ans = max(ans, cnt);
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
## C
```cpp
#include<bits/stdc++.h>
#define ll long long
#define int long long
#define i128 __int128
#define INF 1e18
using namespace std;

const int N = 2e5 + 10;

int n, dp[N][2][2];
char a[N][3];
// dp[i][0/1]：第 i 列，上面一行/下面一行选/不选的最大可能

void solve() {
    cin >> n;
    for (int i = 1; i <= 2; i++)
    	for (int j = 1; j <= n; j++)
    		cin >> a[j][i];

    if (a[1][1] == '.') dp[1][1][0] = 1; 
    if (a[1][2] == '.') dp[1][0][1] = 1;

    for (int i = 2; i <= n; i++) {
    	if (a[i][1] == '.') dp[i][1][0] = max({dp[i - 1][0][1], dp[i - 1][0][0]}) + 1;
    	else dp[i][1][0] = max({dp[i - 1][1][0], dp[i - 1][0][1], dp[i - 1][0][0]});

    	if (a[i][2] == '.') dp[i][0][1] = max({dp[i - 1][1][0], dp[i - 1][0][0]}) + 1;
    	else dp[i][0][1] = max({dp[i - 1][1][0], dp[i - 1][0][1], dp[i - 1][0][0]});

    	dp[i][0][0] = max({dp[i - 1][1][0], dp[i - 1][0][1], dp[i - 1][0][0]});
    }

    cout << max({dp[n][0][0], dp[n][1][0], dp[n][0][1]}) << "\n";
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

const int N = 5010;

int n, m, y, p[10], len[1 << 10];
vector<tuple<int, int, int>> edges; 

int dis[N];
vector<int> g[N];

void solve() {
    cin >> n >> m >> y;
    for (int i = 0; i < 8; i++)
    	cin >> p[i];
    for (int i = 1; i <= m; i++) {
    	int u, v, c;
    	cin >> u >> v >> c; c--;
    	edges.push_back({u, v, c});
    }

    for (int mask = 0; mask < (1 << 8); mask++) {
    	for (int i = 1; i <= n; i++)
    		dis[i] = -1, g[i].clear();

    	for (auto [u, v, c] : edges) {
    		if (mask & (1 << c)) {
    			g[u].push_back(v);
    			g[v].push_back(u);
    		}
    	}

    	queue<int> q;
    	q.push(1); dis[1] = 0;

    	while (!q.empty()) {
    		int u = q.front();
    		q.pop();
    		for (int v : g[u]) {
    			if (dis[v] == -1) {
    				dis[v] = dis[u] + 1;
    				q.push(v);
    			}
    		}
    	}

    	len[mask] = dis[n];
    }

    int ans = INF;

    for (int mask = 0; mask < (1 << 8); mask++) {
    	int cost = 0;
    	for (int i = 0; i < 8; i++) {
    		if (mask & (1 << i)) 
    			cost += p[i];
    	}

    	if (cost > y) continue;
    	if (len[mask] == -1) continue;

    	ans = min(ans, len[mask]);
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

const int N = 2e5 + 10;

int n, k, a[N];

void solve() {
    cin >> n >> k;
    for (int i = 1; i <= n; i++)
        cin >> a[i];

    deque<pair<int, int>> q; // {区间起点，区间个数} 
    int sum = 0, ans = 0;

    for (int i = 1; i <= n; i++) {
        while (!q.empty() && q.front().first + k - 1 < i) {
            sum -= q.front().second;
            q.pop_front();
        }

        if (sum < a[i]) { // 新开区间
            ans += a[i] - sum;
            q.push_back({i, a[i] - sum});
            sum = a[i];
        } else if (sum > a[i]) {
            int ex = sum - a[i]; // 超出的

            while (ex > 0) {
                auto &[l, cnt] = q.front();
                if (ex >= cnt) {
                    ex -= cnt;
                    q.pop_front();
                } else { // ex < cnt
                    cnt -= ex;
                    ex = 0;
                }
            }

            sum = a[i];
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

int n, k, a[N], b[N], d[N], cost[N][10], contri[N][10];
int g, L, dp[8]; vector<int> lst[N];

void solve() {
    cin >> n >> k;
    for (int i = 1; i <= n; i++)
    	cin >> a[i];
    for (int i = 1; i <= n; i++)
    	cin >> b[i];

    for (int i = 1; i <= n; i++)
    	d[i] = (b[i] - a[i] + 8) % 8;
    d[0] = d[n];

	g = __gcd(n, k);
	L = n / g;

	for (int i = 1; i <= g; i++) {
		int cur = i;
		for (int j = 0; j < L; j++) {
			lst[i - 1].push_back(cur);
			cur = (cur + k - 1) % n + 1;
		}
	}

	// for (int i = 0; i < g; i++) {
	// 	for (int j = 0; j < L; j++) {
	// 		cout << lst[i][j] << " ";
	// 	}
	// 	cout << "\n";
	// }

	for (int i = 0; i < g; i++) {
		int sum = 0;
		for (int j = 0; j < L; j++) 
			sum = (sum + d[lst[i][j]] - d[lst[i][j] - 1] + 16) % 8;

		if (sum) {
			cout << -1 << "\n";
			return;
		}

		for (int a0 = 0; a0 < 8; a0++) {
			vector<int> x(L); x[0] = a0;
			for (int j = 1; j < L; j++) 
				x[j] = (x[j - 1] + d[lst[i][j]] - d[lst[i][j] - 1] + 16) % 8;

			for (int j = 0; j < L; j++) cost[i][a0] += x[j];
			for (int j = 0; j < L; j++) {
				if (lst[i][j] == 1 || lst[i][j] >= n - k + 2) {
					contri[i][a0] = (contri[i][a0] + x[j]) % 8;
				}
			}
		}
	}

	dp[0] = 0, dp[1] = dp[2] = dp[3] = dp[4] = dp[5] = dp[6] = dp[7] = INF;

	for (int i = 0; i < g; i++) {
		int ndp[10];
		for (int j = 0; j < 10; j++) ndp[j] = INF;
		for (int j = 0; j < 8; j++) {
			for (int a0 = 0; a0 < 8; a0++) {
				ndp[(j + contri[i][a0]) % 8] = min(ndp[(j + contri[i][a0]) % 8], dp[j] + cost[i][a0]); 
			}
		}
		for (int j = 0; j < 8; j++) dp[j] = ndp[j];
	}

	if (dp[d[1]] == INF) cout << -1 << "\n";
	else cout << dp[d[1]] << "\n";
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
