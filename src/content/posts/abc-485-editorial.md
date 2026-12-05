---
title: ABC 485 题解
published: 2026-12-05
tags: [ABC, AtCoder, 模拟赛]
category: AtCoder
draft: false
---

# 一，思路
## [A - Same Side](https://atcoder.jp/contests/abc485/tasks/abc485_a)
略。
## [B - Faucets and Drains](https://atcoder.jp/contests/abc485/tasks/abc485_b)
略。
## [C - Different Neighbor](https://atcoder.jp/contests/abc485/tasks/abc485_c)
根据数据范围可以推测，时间复杂度大概在 $O(n \log n)$。然后我们发现这个答案是可二分的，也就是对于一个距离 $d$，倘若满足条件，那么对于一个 $d' > d$，$d'$ 也一定满足条件。然后对于二分内部的判断，即判断 $[i-d,i+d]$ 区间中是否存在一个与 $c_i$ 不相同的颜色，也就是这个区间不能全是 $c_i$，转化为判断这个区间中 $c_i$ 的个数是否是 $l$。这个问题可以按照颜色分类，然后二分即可。最终时间复杂度 $O(n \log^2n)$。
## [D - ABC|ABC|ABC](https://atcoder.jp/contests/abc485/tasks/abc485_d)
首先，由乘法原理，我们只需要划定两条线即可。我们记 $\text{st}_i$ 为从 $i$ 开始最少要多少个元素才能使得这个区间同时有 ABC。于是，我们可以枚举第一个分界点，那么第二个分界点就被限制在 $[\text{st}_i,\text{ed}-1]$（$\text{ed}$ 为从尾部开始划分最少要多少个元素才能使得这个区间包含 ABC）。其中 $\text{st}_i$ 可以用二分+前缀和求出。时间复杂度 $O(n \log n)$。
## [E - Colorful Route](https://atcoder.jp/contests/abc485/tasks/abc485_e)
首先，我们不难想到用 `map` 记录所有的状态，并且直接跑 BFS。我们构造一个最坏的情况，从 $1$ 连 $m/2$ 条边到 $2$，从 $2$ 连 $m/2$ 条边到 $3$，那么总共最多 $O(m)$ 个状态，每一个跑 $O(m)$ 的循环，时间复杂度 $O(m^2)$，显然超时。于是，我们考虑优化。

现在考虑从 $(u,c)$ 走一条出边 $e=(u \rightarrow v, w)$，其中 $w \ne c$。我们用队列更新了 $(v,w)$，并且把 $(v,w)$ 入队，这条边被使用了一次。如果以后有一个 $(u,c')$ 被处理，显然不可以用这条边来优化 $(v,w)$！所以，以后再用 $e$，得到的一定不会比第一次短，所以 $e$ 可以安全的从邻接表中删除。

所以得到结论：把图中所有 $w \ne c$ 的边删除。
## [F - Big Bridge](https://atcoder.jp/contests/abc485/tasks/abc485_f)
首先，我们考虑分段做，因为每一段中价格为 $0$ 的物品个数都是相同的。显然所有价格为 $0$ 的物品（免费赠送）要全部买下，于是我们用一个 `sum` 来维护其总价格。

然后我们做一个关键的转化——“每个物品价格减去”转化为“总价格增加”。

我们定义 $\text{dp}[i][j]$ 表示买了 $i$ 个物品，总价格为 $j$ 的时候的最大总和。遍历 $i=1,2,\dots,n$，对于第 $i$ 段，我们依次执行：
- 把物品加入背包：第 $i$ 个物品此时价格为 $0$，于是转移方程 `dp[j][k] = max(dp[j][k], dp[j - 1][k] + a[i].second)`；
- 统计答案：我们枚举“相对的” $j$，也就是这一段之内偏移的量。枚举选择的物品个数 $k$，定义 $S$ 为选中的物品相当于基准价格的“相对价格”之和，即
$$
S=\sum_{x \text{被选中}} d_x
$$
其中 $d_x$ 是原来价格与选中的时候的价格的差值，于是还原有 $S+j \times k \le m$，于是 $S \le m - j \times k$，那么查询所有这样子的 `dp[k][m - j * k]` 即可，要加上价格为 $0$ 的总价值 `sum`。
- 平移：令 $x$ 为这一段的差值。那么此时相当于 $j$（题目含义）减少了 $x$，那么此时新的 $\text{dp}[j][k]$ 就和 $\text{dp}[j][k - x \times j]$ 完全等价，所以直接平移过来。但是还有 $k < x \times j$ 的情况，这个时候因为 $j$ 减少了，折扣少了，相当于无法支出这一部分的钱，所以设置为 $0$ 即可。

于是，就做到了 $O(n^2m)$ 的时间复杂度。具体见代码。
## [G - Similar Adjacent Subarrays](https://atcoder.jp/contests/abc485/tasks/abc485_g)
。
# 二，代码
## A
```cpp
#include<bits/stdc++.h>
#define ll long long
#define int long long
#define i128 __int128
#define INF 1e18
using namespace std;

int a, b;

void solve() {
    cin >> a >> b;
    cout << (a * b > 0 ? "Yes" : "No") << "\n";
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

int n, m;
char s[N][N];

void solve() {
    cin >> n >> m;
    for (int i = 1; i <= n; i++) {
    	for (int j = 1; j <= m; j++) {
    		cin >> s[i][j];
    	}
    }

    int ans = -1;

    for (int i = 1; i <= n; i++) {
    	bool fg = true;
    	for (int j = 1; j <= m; j++) {
    		if (s[i][j] == 'o') {
    			fg = false;
    			break;
    		}
    	}
    	if (fg) {
    		ans = i;
    		break;
    	}
    }

    if (ans != -1) {
    	cout << "Faucet " << ans << "\n";
    	return;
    }

    for (int j = 1; j <= m; j++) {
    	bool fg = true;
    	for (int i = 1; i <= n; i++) {
    		if (s[i][j] == 'o') {
    			fg = false;
    			break;
    		}
    	}
    	if (fg) {
    		ans = j;
    		break;
    	}
    }

    if (ans != -1) {
    	cout << "Drain " << ans << "\n";
    	return;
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
## C
```cpp
#include<bits/stdc++.h>
#define ll long long
#define int long long
#define i128 __int128
#define INF 1e18
using namespace std;

const int N = 3e5 + 10;

int n, c[N];
vector<int> gp[N];

bool check(int x, int i, int c) {
	int L = max(1LL, i - x);
	int R = min(n, i + x);
	// 查询 [L, R] 中颜色为 c 的点的数量
	int st = lower_bound(gp[c].begin(), gp[c].end(), L) - gp[c].begin() - 1;
	int ed = upper_bound(gp[c].begin(), gp[c].end(), R) - gp[c].begin();
	if (ed - st - 1 < R - L + 1) {
		return true;
	} else {
		return false;
	}
}

void solve() {
    cin >> n;
    for (int i = 1; i <= n; i++)
    	cin >> c[i];

    for (int i = 1; i <= n; i++) {
    	gp[c[i]].push_back(i);
    }

    for (int i = 1; i <= n; i++) {
    	int l = 1, r = n, ans = -1;
    	while (l <= r) {
    		int mid = (l + r) >> 1;
    		if (check(mid, i, c[i])) {
    			ans = mid;
    			r = mid - 1;
    		} else {
    			l = mid + 1;
    		}
    	}
    	cout << ans << " ";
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

const int N = 3e5 + 10;

int n, a[N], b[N], c[N], st[N], ed;
string s;

bool check(int l, int r) {
	// 查询 [l, r] 是否都有 A, B, C
	return (a[r] - a[l - 1] > 0 && b[r] - b[l - 1] > 0 && c[r] - c[l - 1] > 0); 
}

void solve() {
    cin >> n >> s;
 	s = " " + s;

 	for (int i = 1; i <= n; i++) {
 		a[i] = a[i - 1] + (s[i] == 'A');
 		b[i] = b[i - 1] + (s[i] == 'B');
 		c[i] = c[i - 1] + (s[i] == 'C');
 	}

 	for (int i = 1; i <= n; i++) {
 		int l = i, r = n, ans = -1;
 		while (l <= r) {
 			int mid = (l + r) >> 1;
 			if (check(i, mid)) {
 				ans = mid;
 				r = mid - 1;
 			} else {
 				l = mid + 1;
 			}
 		}
 		st[i] = ans;
 	}

 	int cnta = 0, cntb = 0, cntc = 0;
 	for (int i = n; i >= 1; i--) {
 		if (s[i] == 'A') cnta++;
 		if (s[i] == 'B') cntb++;
 		if (s[i] == 'C') cntc++;
 		if (cnta > 0 && cntb > 0 && cntc > 0) {
 			ed = i;
 			break;
 		}
 	}

 	// for (int i = 1; i <= n; i++)
 	// 	cout << st[i] << " ";
 	// cout << "\n" << ed << "\n";

 	int ans = 0;
 	for (int i = st[1] + 1; i <= ed - 1; i++) { // 枚举第一个分割点
 		// 第二个分割点从 i 开始，最早要在 j = st[i] 结束
 		// 同时第三个分割点的起始位置 j + 1 必须小于等于 ed
 		// 也就是第二个分割点 j 的最早结束位置为 st[i]，最晚结束位置为 ed - 1
 		ans += max(0LL, ed - 1 - st[i] + 1);
 		// cout << i << " " << max(0LL, ed - 1 - st[i] + 1) << "\n";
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
#define TP tuple<int, int, int>
#define i128 __int128
#define INF 1e18
using namespace std;

const int N = 5e5 + 10;

int n, m;
map<int, int> dis[N]; // dis[i][j]：到节点 i 走过的边颜色为 j 的最短路径
vector<pair<int, int>> g[N];

void solve() {
    cin >> n >> m;
    for (int i = 1; i <= m; i++) {
        int u, v, w;
        cin >> u >> v >> w;
        g[u].push_back({v, w});
    }

    queue<pair<int, int>> q;
    q.push({1, -1});
    dis[1][-1] = 0;

    while (!q.empty()) {
        auto [u, c] = q.front();
        q.pop();

        for (auto [v, w] : g[u]) {
            if (w == c) continue;
            if (!dis[v].count(w)) {
                dis[v][w] = dis[u][c] + 1;
                q.push({v, w});
            } else if (dis[v][w] > dis[u][c] + 1) {
                dis[v][w] = dis[u][c] + 1;
                q.push({v, w});
            }
        }

        // 优化：删掉所有 w != c 的边
        // 原因：现在当前状态 (u, c) 是一个最优解，如果以后有状态 (u, c')（c' != c），
        // 那么保证 dis[u][c'] >= dis[u][c]，所以这个 (u, c') 是没有用的了，所以 != c 的都要删掉

        vector<pair<int, int>> tmp;
        for (auto [v, w] : g[u]) {
            if (w == c) {
                tmp.push_back({v, w});
            }
        }

        g[u] = tmp;
    }

    int ans = INF;
    for (auto [A, B] : dis[n]) {
        ans = min(ans, B);
    }

    if (ans == INF) ans = -1;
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

const int N = 110;
const int M = 1e4 + 10;

int n, m, dp[N][M];
pair<int, int> a[M];
vector<int> ans;

void solve() {
    cin >> n >> m;
    for (int i = 1; i <= n; i++) {
        cin >> a[i].first >> a[i].second;
    }

    sort(a + 1, a + n + 1, greater<pair<int, int>>());
    a[n + 1] = {0, 0};

    int sum = 0; // 维护全 0 的商品
    for (int i = 1; i <= n; i++)
        sum += a[i].second;

    // 处理 a[1]~m 的情况，此时 j >= 最大价格，全 0
    for (int i = a[1].first; i <= m; i++) {
        ans.push_back(sum);
    }

    for (int i = 1; i <= n; i++) { // 处理段 a[i].first-1 ~ a[i + 1].first
        // 我们定义一个”相对基准“为 a[i].first
        // 相当于把所有的东西都映射到这个相对基准上去
        sum -= a[i].second; // 不再变成 0 商品
        int x = a[i].first - a[i + 1].first; // 段长度

        for (int j = n; j >= 1; j--) {
            for (int k = 0; k <= m; k++) {
                dp[j][k] = max(dp[j][k], dp[j - 1][k] + a[i].second);
                // 当前的 a[i] 的”相对价格“为 0，可以不花费代价地加入背包
            }
        }

        // 回答这段区间内部的询问
        for (int j = 1; j <= x; j++) {
            int res = 0;
            for (int k = 1; k <= n; k++) // 选择的物品个数
                if (j * k <= m) 
                    res = max(res, dp[k][m - j * k]);
            ans.push_back(res + sum);
        }

        for (int j = 1; j <= n; j++) {
            // 每个物品的价格上升了 x，所以此时新的一轮中 k 的价格和旧的一轮中 k-x*j 的价格是完全等价的
            // 还可以理解为，相对基准下降，那么我们的价格就整体上升了
            for (int k = m; k >= x * j; k--) 
                dp[j][k] = dp[j][k - x * j];
            for (int k = min(m, x * j - 1); k >= 0; k--)
                dp[j][k] = 0; // 不够了，赋值为 0            
        }
    }

    reverse(ans.begin(), ans.end());
    for (int x : ans) cout << x << "\n";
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
