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
也是来补 F 了。？！蓝蓝？！

每次转 $60$°，方向只有 $6$ 种，模 $6$ 循环。设初始朝东方向为 $0$，每右转一次 $+1$（模 $6$），于是 `L` 即方向 $-1(\bmod 6)$，`R` 即方向 $+1(\bmod 6)$。整条指令跑完，得到 $6$ 个方向各自的步数 $c_0,c_1,c_2,c_3,c_4,c_5$，那么设净位移 $A=c_0-c_3$，$B=c_2-c_5$，$C=c_4-c_1$（注意反的！），三个向量两两夹角相等，和为 $0$，可以用~~物理中学过的~~矢量三角形表示，即 $A=B=C$。

然后我们考虑删 `F` 对应什么操作。减正方向的 $c_0,c_2,c_4$，对应 $A,B,C$ 各 $-1$；减负方向的 $c_1,c_3,c_5$，对应 $C,A,B$ 各 $+1$。若我们希望三个值都等于 $x$，则总步数为 $|A-x|+|B-x|+|C-x|$。

然后来证明一下 $x$ 的范围。只看 $A$，删一个 $c_0$，$A$ 减一；删一个 $c_3$，$A$ 加一。$A$ 调到 $x$，需要删 $c_0$ 的次数显然是 $\max(0,A-x)$；需要删 $c_3$ 的次数是 $\max(0,x-A)$。但是显然有 $A-x \le c_0$，$x=A \le c_3$（你 $c_0,c_3$ 不能删成负数），解一下得到 $-c_3 \le x \le c_0$。对于 $B$ 和 $C$ 进行联立，$x$ 的范围为 $-\min(c_1,c_3,c_5) \le x \le \min(c_0,c_2,c_4)$。

那么对于 $x$ 的取值，直觉告诉我们取中位数最优。如果中位数不在合法区间内，取更新的那个端点。

现在的问题是，如何求出 $c_0,c_1,c_2,c_3,c_4,c_5$。这个其实很简单，直接递归处理即可。我们扫 $S$，对于 $T_k$ 的前 $L$ 个字符：
- 若 `L` / `R`：消耗字符，长度 $-1$；
- `F`：
	- $k=1$，那么就是真的一步，对应方向的数值方向 $+1$，$L-1$。
	- $k>1$，那么这个 `F` 是 $T_{k-1}$。取其前 $\min(L,|T_{k-1}|)$ 个字符计算即可。

这个递归注意记忆化。

对于 $|T_{k-1}|$，我们容易列出递推式，这里不再赘述。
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
## F
```cpp
#include<bits/stdc++.h>
#define ll long long
#define int long long
#define i128 __int128
#define INF 2e18
using namespace std;

const int N = 110;

int n, m, cnt[N], len[N];
int k, w;
string s;

struct Node { 
	int c[6];
	int dir;
	Node() { memset(c, 0, sizeof(c)); dir = 0; }
};

Node shift(Node a, int d) { // 走 a 串指令，初始方向为 d
	Node res;
	res.dir = (a.dir + d) % 6;
	for (int i = 0; i < 6; i++) {
		res.c[(i + d) % 6] += a.c[i];
	}
	return res;
}

Node merge(Node a, Node b) { // 先走 a 串指令再走 b 串指令
	Node res;
	res.dir = (a.dir + b.dir) % 6;
	for (int i = 0; i < 6; i++) res.c[i] = a.c[i];
	Node sb = shift(b, a.dir); // b 的初始方向为 a.dir
	for (int i = 0; i < 6; i++) res.c[i] += sb.c[i];
	return res;
}

Node mem[N];
bool vis[N];

Node calc(int k, int l) {
	if (l == 0) return Node(); // 返回空
	if (k == 0) {
		Node res;
		res.c[0] = 1, res.dir = 0;
		return res;
	}
	if (l == len[k] && vis[k]) return mem[k]; // 走整串

	Node res;
	int rem = l;

	for (char c : s) {
		if (rem == 0) break; // 没有剩余的字符了
		if (c == 'L') {
			Node tmp; tmp.dir = 5;
			res = merge(res, tmp);
			rem--;
		} else if (c == 'R') {
			Node tmp; tmp.dir = 1;
			res = merge(res, tmp);
			rem--;
		} else {
			int take = min(rem, len[k - 1]); // 替换，最多只能拿这么多
			if (k == 1) {
				Node tmp; tmp.c[0] = 1; tmp.dir = 0;
				res = merge(res, tmp);
			} else {
				res = merge(res, calc(k - 1, take));
			}
			rem -= take;
		}
	} 

	if (l == len[k]) {
		mem[k] = res;
		vis[k] = true;
	}

	return res;
}

void solve() {
    cin >> s >> k >> w;
    n = s.size();

    for (int i = 0; i < n; i++) {
    	if (s[i] == 'F') m++;
    }

    len[0] = cnt[0] = 1;
    for (int i = 1; i <= k; i++) {
    	if (len[i - 1] - cnt[i - 1] + (i128)cnt[i - 1] * n > INF) len[i] = INF; // 如果 > INF 就没有研究的必要，这里主要是避免乘法溢出
    	else len[i] = len[i - 1] - cnt[i - 1] + cnt[i - 1] * n;

    	if ((i128)cnt[i - 1] * m > INF) cnt[i] = INF;
    	else cnt[i] = cnt[i - 1] * m;
    }

    Node cur = calc(k, w);
    vector<int> tmp;

    int A = cur.c[0] - cur.c[3]; tmp.push_back(A);
    int B = cur.c[2] - cur.c[5]; tmp.push_back(B);
    int C = cur.c[4] - cur.c[1]; tmp.push_back(C);

    sort(tmp.begin(), tmp.end()); int mid = tmp[1];

    int ql = -min({cur.c[1], cur.c[3], cur.c[5]});
    int qr = min({cur.c[0], cur.c[2], cur.c[4]});

    if (ql <= mid && mid <= qr) {
    	int ans = std::llabs(A - mid) + std::llabs(B - mid) + std::llabs(C - mid);
    	cout << ans << "\n";
    } else {
    	int dl = std::llabs(ql - mid), dr = std::llabs(qr - mid);
    	if (dl < dr) {
	    	int ans = std::llabs(A - ql) + std::llabs(B - ql) + std::llabs(C - ql);
	    	cout << ans << "\n";    		
    	} else {
	    	int ans = std::llabs(A - qr) + std::llabs(B - qr) + std::llabs(C - qr);
	    	cout << ans << "\n";    		
    	}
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
