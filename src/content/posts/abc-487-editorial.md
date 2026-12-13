---
title: ABC 487 题解
published: 2026-12-13
tags: [ABC, AtCoder, 模拟赛]
category: AtCoder
draft: false
---

# 一，思路
## [A - Inch](https://atcoder.jp/contests/abc487/tasks/abc487_a)
略。
## [B - D/vided by 2](https://atcoder.jp/contests/abc487/tasks/abc487_b)
略。
## [C - Melonpan](https://atcoder.jp/contests/abc487/tasks/abc487_c)
一道简单的搜索题。由于本题需要知道步数的奇偶性，于是，我们多开一个状态来表示。然后进行很常规的搜索即可。
## [D - Two stamps](https://atcoder.jp/contests/abc487/tasks/abc487_d)
一道巧妙的思维题。~~又称人类智慧题。~~

我们先对点对进行大小比较的定义，规定 $(x_1,y_1)<(x_2,y_2)$ 的充要条件为 $x_1<x_2$ 或 $x_1=x_2$ 且 $y_1<y_2$。向量的大小比较同理。

我们观察一个性质：$T$ 的最小点，一定由 $S$ 的最小点平移一个向量 $\vec{v}$ 得到；同理，$T$ 的最大点，一定由 $S$ 的最大点平移一个向量 $\vec{v}$ 得到。

于是，得 $\min(T)=\min\{\min(S+\vec{v_1}),\min(S+\vec{v_2})\}$。 又由于显然 $\min(S+\vec{v_1})=\min(S)+\vec{v_1}$，所以 $\min(T)=\min(S)+\min(\vec{v_1},\vec{v_2})$。不妨钦定 $\vec{v_1} \le \vec{v_2}$，于是$\vec{v_1}=\min(T)-\min(S)$。同理，经过推导，可得 $\vec{v_2}=\max(T)-\max(S)$。

注意显然有无解情况，计算出后需要验证。
## [E - D//v//sible](https://atcoder.jp/contests/abc487/tasks/abc487_e)
本题中要运用**乘法阶**的概念，这里先入门一下。设 $a$ 和 $m$ 为正整数，满足 $\gcd(a,m)=1$。定义 $a$ 在模 $m$ 意义下的乘法阶 $d$ 为：最小的满足 $a^d \bmod m=1$ 的正整数。所以，任何 $a^k \bmod m = 1$ 的条件，都可以转化为 $d \mid k$。然后讲一下如何求出乘法阶。由欧拉定理可得 $a^{\phi(m)} \bmod m = 1$，所以我们只需要从小到大枚举 $\phi(m)$ 的因数，最小的即 $d=\text{ord}_m(a)$。

于是就很好做了。题目转化为：找到第 $k$ 个满足 $a \mid 10^n-1$ 且 $b \nmid 10^n-1$ 的 $n$。

即 $10^n \bmod a = 1$，$10^n \bmod b \ne 1$。所以，$\text{ord}_a(10) \mid n$，$\text{ord}_b(10) \nmid n$。令 $d_1=\text{ord}_a(10)$，$d_2=\text{ord}_b(10)$。我们令 $n= jd_1(j=1,2,\dots)$，那么对于 $d_2 \mid jd_1$ 的 $j$ 不满足，即在 $L=\frac{\text{lcm}(d_1,d_2)}{d_1}$ 个 $j$ 中有 $1$ 个不满足。这样子很好计数，容易得到第 $k$ 个 $n$。
## [F - Uninchet](https://atcoder.jp/contests/abc487/tasks/abc487_f)
一道比较显然的树形 DP。$\text{dp}[u][0]$ 表示要从 $u$ 的**子树**中选择若干条边进行染色，并且不染与父亲节点那条边的最小代价；$\text{dp}[u][1]$ 表示要从 $u$ 的子树中选择若干条边进行染色，并且加染一条与父亲节点的那条边的最小代价。

我们先考虑，如果我们什么都不做，让 $u$ 的子节点自己染它们与 $u$ 的边，那么基准代价就是 $\text{base}=\sum \text{dp}[v][1]$。如果我们用 $u$ 染色，会省下一些代价，我们记 $\text{save}[t]$ 表示从 $u$ 的子树中选择 $t$ 条边进行染色后剩下的代价，即 $\text{dp}[v][1] - \text{dp}[v][0]$ 的和。

显然我们要让 $\text{save}[t]$ 最大化，于是把 $\text{dp}[v][1] - \text{dp}[v][0]$ 从大到小排序，最后进行前缀和即可。转移方程：
$$
\text{dp}[u][0] = \min \{ \lceil \frac{t}{k} \rceil \times c_u + \text{base} - \text{save}_t\}
$$
$$
\text{dp}[u][1] = \min \{ \lceil \frac{t +1}{k} \rceil \times c_u + \text{base} - \text{save}_t\}
$$
# 二，代码
## A
```cpp
#include<bits/stdc++.h>
#define ll long long
#define int long long
#define i128 __int128
#define INF 1e18
using namespace std;

float a, b;

void solve() {
    cin >> a >> b;
    if (a * 2.54 > b) {
    	cout << "A\n";
    } else {
    	cout << "B\n";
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

double a, b;

void solve() {
    cin >> a >> b;

    if (2 * a <= b) {
    	cout << -1 << "\n";
    	return;
    }

    int cnt = 0;
    double sum = 0;

    while (sum <= 100) {
    	sum += a;
    	a = a / 2.0;
    	cnt++;
    	if (sum >= b) break;
    }

    if (sum >= b) cout << cnt << "\n";
    else cout << -1 << "\n";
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

const int N = 510;
const int dir[4][2] = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};

int n, a[N][N];
int vis[N][N][2], dis[N][N][2]; // 0 偶 1 奇

void solve() {
    cin >> n;
    for (int i = 1; i <= n; i++)
    	for (int j = 1; j <= n; j++)
    		cin >> a[i][j];

    queue<tuple<int, int, int>> q;

    vis[1][1][1] = 1;
    dis[1][1][1] = 1;
    q.push({1, 1, 1});

    while (!q.empty()) {
    	auto [x, y, t] = q.front(); q.pop();
    	if (x == n && y == n) break;
    	for (int i = 0; i < 4; i++) {
    		int nx = x + dir[i][0], ny = y + dir[i][1], nt = 1 - t;
    		if (nx >= 1 && nx <= n && ny >= 1 && ny <= n && ((nt & 1) ? (a[nx][ny] > a[x][y]) : (a[nx][ny] < a[x][y])) && !vis[nx][ny][nt]) {
    			vis[nx][ny][nt] = 1;
    			dis[nx][ny][nt] = dis[x][y][t] + 1;
    			q.push({nx, ny, nt});
    		}
    	}
    }

    if (!vis[n][n][0] && !vis[n][n][1]) cout << -1 << "\n";
    else if (vis[n][n][0] && !vis[n][n][1]) cout << dis[n][n][0] << "\n";
    else if (!vis[n][n][0] && vis[n][n][1]) cout << dis[n][n][1] << "\n";
    else cout << min(dis[n][n][0], dis[n][n][1]) << "\n";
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
#define INF 0x3f3f3f3f
using namespace std;

const int N = 2e5 + 10;

int n, m;

struct Point {
    int x, y;
    bool operator<(const Point &other) {
        if (x != other.x) return x < other.x;
        else return y < other.y;
    }
} a[N], b[N];

void solve() {
    cin >> n >> m;
    for (int i = 1; i <= n; i++)
        cin >> a[i].x >> a[i].y;
    for (int i = 1; i <= m; i++)
        cin >> b[i].x >> b[i].y;

    sort(a + 1, a + n + 1);
    sort(b + 1, b + m + 1);

    int v1[2] = {b[1].x - a[1].x, b[1].y - a[1].y};
    int v2[2] = {b[m].x - a[n].x, b[m].y - a[n].y};

    set<pair<int, int>> s1, s2;
    
    for (int i = 1; i <= n; i++) {
        s1.insert({a[i].x + v1[0], a[i].y + v1[1]});
        s1.insert({a[i].x + v2[0], a[i].y + v2[1]});
    }

    for (int i = 1; i <= m; i++) {
        s2.insert({b[i].x, b[i].y});
    }

    if (s1 != s2) {
        cout << -1 << "\n";
        return;
    }

    cout << 2 << "\n";
    cout << v1[0] << " " << v1[1] << "\n";
    cout << v2[0] << " " << v2[1] << "\n";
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

const int mod = 998244353;

int a, b, k;

int qpow(int a, int b, int m) {
    int res = 1;
    while (b) {
        if (b & 1) res = res * a % m;
        a = a * a % m;
        b >>= 1;
    }
    return res;
}

int phi(int n) {
    int res = n;
    for (int i = 2; i * i <= n; i++) {
        if (n % i == 0) {
            res = res / i * (i - 1);
            while (n % i == 0) n /= i;
        }
    }
    if (n > 1) res = res / n * (n - 1);
    return res;
}

int ord(int a, int m) {
    int ph = phi(m);

    vector<int> prs;
    int tmp = ph;
    for (int i = 2; i * i <= tmp; i++) {
        if (tmp % i == 0) {
            prs.push_back(i);
            while (tmp % i == 0) tmp /= i;
        }
    }
    if (tmp > 1) prs.push_back(tmp);

    int d = ph;
    for (int p : prs) {
        while (d % p == 0 && qpow(a, d / p, m) == 1) {
            d /= p;
        }
    }

    return d;
}

void solve() {
    cin >> a >> b >> k;

    if (a % 2 == 0 || a % 5 == 0) {
        cout << -1 << "\n";
        return;
    }

    int d1 = ord(10, a);
    int n = 0;

    if (b % 2 == 0 || b % 5 == 0) {
        n = k * d1;
    } else {
        int d2 = ord(10, b);
        int L = d2 / __gcd(d1, d2);
        if (L == 1) {
            cout << -1 << "\n";
            return;
        }

        int g = k / (L - 1);
        n = (k - 1) / (L - 1) * d1 * L + ((k - 1) % (L - 1) + 1) * d1;
    }

    cout << (qpow(10, n, mod) - 1 + mod) % mod << "\n";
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

int n, k, c[N], dp[N][2];
vector<int> g[N];

void dfs(int u, int fa) {
	vector<int> diffs;
	int base = 0;

	for (int v : g[u]) {
		if (v == fa) continue;
		dfs(v, u);
		base += dp[v][1];
		diffs.push_back(dp[v][1] - dp[v][0]);
	}

	sort(diffs.rbegin(), diffs.rend());
	vector<int> save(diffs.size() + 1, 0);
	for (int i = 0; i < diffs.size(); i++) {
		save[i + 1] = save[i] + diffs[i];
	}	

	dp[u][0] = dp[u][1] = INF;
	for (int t = 0; t <= diffs.size(); t++) {
		dp[u][0] = min(dp[u][0], (t + k - 1) / k * c[u] + base - save[t]);
		dp[u][1] = min(dp[u][1], (t + 1 + k - 1) / k * c[u] + base - save[t]);
	}	
}

void solve() {
    cin >> n >> k;
    for (int i = 1; i < n; i++) {
    	int u, v;
    	cin >> u >> v;
    	g[u].push_back(v);
    	g[v].push_back(u);
    }
    for (int i = 1; i <= n; i++)
    	cin >> c[i];

    dfs(1, -1);
    cout << dp[1][0] << "\n";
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
