---
title: 莫队进阶
published: 2026-12-22
tags: [题单, 分块, 莫队]
category: 莫队
draft: false
---

这节主要讲解回滚莫队，树上莫队这两种莫队，并且较为基础的莫队到此完结。同时，分块的系列也会告一段落。前置知识：[莫队基础](https://xuenqi0926.github.io/blog/posts/mo-algorithm-basics/)。
# 一，回滚莫队
回滚膜堆取 2，3 个字是什么？？当然是  。

以 P5906 【模板】回滚莫队&不删除莫队 为例。

普通莫队的核心，是通过移动 $l$ 和 $r$ 指针来维护区间信息，每次要么 `add`，要么 `del`，通常是 $O(1)$ 的。但是有些问题，`add` 非常好写，而 `del` 不能做到 $O(1)$。例如本题，`add` 只需要更新一下最远位置，用最远的减去最近的即可；而 `del` 我们需要知道上一个/下一个位置，需要用链表或者 `set`，不再是 $O(1)$。

那么，回滚莫队的思想，是不做真正的 `del`。如果非要做，我们撤销之前 `add` 操作（回滚操作）。

> 补充，核心思想其实是偷懒难的操作就不做。知识不删除更常用，不加不太常用而已。

回滚莫队的排序方式：以左端点 $l$ 所在的块为第一关键字，右端点 $r$ 为第二关键字，进行排序，**不需要奇偶优化**。

排好序后，我们先枚举所有的左端点块。对每个块，先情况所有状态，然后把右指针放在有边界，最后处理所有询问。设这个块的右边界是 `br`。我们分两种情况考虑：若在块内的询问，我们直接暴力；否则，处理流程如下：
- 首先，对每个询问，$R$ 一路加到 $r$。这里 $r$ 递增，永不后退，所以只调用 `add`，不用 `del`，现在 $[\text{br}+1,r]$ 已经加进莫队里了。
- 初始 $L=\text{br}+1$。我们要扩展到询问的 $l$，所以 $L$ 往左走，这里也只调用 `add`，这里我们要压栈记录旧值。
- 最后，我们回滚，把第二步加进去的东西原样撤掉，让 $L$ 回到 $\text{br}+1$。

这里补充一下回滚标记的设计方法。其实就是你动了哪个数组，记录它的旧值和位置即可。

对于本题，好像也没什么好说的，因为很好维护，代码见下面。

注意还有一种只删不加的回滚莫队，待会会讲解。
# 二，树上莫队（1）
依旧神奇的上树问题。树上莫队一般有树上普通莫队和树上带修莫队两种，回滚及其不常见。

以 U104310 【模板】树上莫队 为例。

树上莫队的核心思想是，用欧拉序把树变成链，然后直接跑普通莫队。

关于欧拉序，举个例子即可。树：
```
    1
   / \
  2   3
 / \   \
4   5   6
```
欧拉序：`1 2 4 4 5 5 2 3 6 6 3 1`。我们在做欧拉序的时候同时用 `in` 和 `out` 维护访问 $u$ 和离开 $u$ 的时间戳，并且准备倍增求 LCA。

然后考虑把路径拆成两个区间。设 $u,v$ 且 $\text{in}[u] < \text{in}[v]$。若 $u$ 是 $v$ 的祖先，则路径即 $[\text{out}[u]],\text{in}[v]$；否则路径是 $[\text{in}[u]],\text{in}[v]$ 再加上一个 $\text{lca}(u,v)$。

但是这样子我们有一个问题，欧拉序里面每个点会出现两次，但是只有路径上的点才会被算一次。我们可以用一个 `vis` 数组解决问题。对于莫队的操作，我们不再需要 `add` 和 `del`， 使用一个 `flip` 函数即可。
```cpp
void flip(int pos) {
    int x = eul[pos];  
    if (vis[x]) {
        // 之前算了 → 现在去掉（第二次遇到，离开）
        if (--cnt[c[x]] == 0) ans--;
    } else {
        // 之前没算 → 现在加上（第一次遇到，进入）
        if (++cnt[c[x]] == 1) ans++;
    }
    vis[x] ^= 1;
}
```
这个理解不了可以先不理解，因为是固定的。~~其实我也没理解，去问问 csc。~~

然后我们之前还要加一个 LCA。你可以先记录当前答案，如果有 LCA 加上即可。注意不属于区间，不能在原来的地方改！

代码如下。
# 四，树上莫队（2）*
注：这一部分挺难的（？！紫紫？！），好像也不难，并且卡常（？！卡卡？！）。

以 P4074 糖果公园 为例。

树上带修莫队，其实就是树上莫队+修改，我们把两份代码进行缝合即可。

块大小取 $(2n)^{\frac{2}{3}}$。

首先，肯定要加第三维度 $T$。

其次，我们只需压迫搞清楚如何回退即可。其实也非常简单，用 `vis[x]` 判是否在路径里，在的话改答案 `res`；否则数组原地改。

搞定。
# 三，例题
## 1. P5906 【模板】回滚莫队&不删除莫队
如上。
## 2. AT_joisc2014_c 歴史の研究
第一眼瞪成 P12598 参数要吉祥 了。注意区别，原题是种类数而本题是出现次数。

首先考虑 `add` 函数。非常简单，`cnt[x]++`，然后 `ans = max(ans, x * cnt[x])` 更新即可，~~小学二年级都会写~~。看 `del`。这里其实非常复杂，因为你需要知道次大值是多少等等。于是直接回滚，搞定。
## 3. CF1000F One Occurrence
本题是水题，不给出实现方法。注意到加易删难，搞定。
## 4. P4137 Rmq Problem / mex
不加莫队典题。发现本题在莫队基础的时候讲过，当时的代码：
```cpp
void add(int x) {
    cnt[x]++;
    if (x == mex && cnt[mex] > 0) {
        while (cnt[mex] > 0) 
            mex++;
    }
}

void del(int x) {
	cnt[x]--;
    if (cnt[x] == 0) 
        mex = min(mex, x);
}
```
我们发现，`add` 不是 $O(1)$ 的，而 `del` 是 $O(1)$ 的，于是我们考虑不实现 `add`。

首先看排序。既然要只删，那么显然先按 $l$ 的块排序，再按 $r$ **降序**排序。然后再看起始点，要做到只删，那么 `L` 即当前块的最左边，`R` 直接取 $n$ 即可。注意本题中初始区间不是空区间，`mex` 取这个区间的 `mex` 值。

然后开始只删除的操作。和不删除一样，收缩 `R` 不记录，收缩 `L` 要记录。然后很相像，代码如下。 
## 5. U104310 【模板】树上莫队
如上。
## 6. U41492 树上数颜色
$\text{H}_2\text{O}$。放在子树内了，直接 DFS 序，跑普通莫队即可。这里暂不实现。
## 7. CF375D Tree and Queries
这题有点意思。首先容易想到，DFS 序，关键在判断 $\ge k_j$ 的元素个数。显然 `freq[i]` 总共 $O(n)$ 种可能的数值，那么我们再分块，每次改一下哪个块的和。这样子查询的时候用之前数列分块的整块+散块的做法即可。特别注意的是越界情况，$k>n$ 要输出 $0$。
## 8. P4074 糖果公园
评紫理由是代码过于长了吗。（？）我出生那年的厕所（？）。如上。
# 四，代码
## 1. P5906
```cpp
#include<bits/stdc++.h>
#define ll long long
#define int long long
#define i128 __int128
#define INF 1e18
using namespace std;

const int N = 2e5 + 10;

int n, m, B, num, tot, a[N], ans[N];
int blk[N], Lb[N], Rb[N];
vector<int> vals;

struct Query {
	int id, l, r;
	bool operator<(const Query &other) const { // 回滚莫队的排序
		int b1 = blk[l], b2 = blk[other.l];
		if (b1 != b2) return b1 < b2;
		else return r < other.r;
	}
} q[N];

int fst[N], lst[N], res;

struct Rec { int v, ofst, olst; }; // 回滚标记，储存 {旧 res，旧 fst，旧 lst}
vector<Rec> stk;

void add(int pos, int fg) { // fg：是否记录这一次修改
	int v = a[pos];
	if (fg) stk.push_back({v, fst[v], lst[v]});
	if (pos < fst[v]) fst[v] = pos;
	if (pos > lst[v]) lst[v] = pos;
	if (fst[v] != INF && lst[v] != 0) 
		res = max(res, lst[v] - fst[v]);
}

void solve() {
    cin >> n;

    // 总结一下三种莫队：普通 n / sqrt(m)，带修 n^{2/3}，回滚 sqrt(n)
    B = sqrt(n);
    num = (n + B - 1) / B;
    
    for (int b = 1; b <= num; b++) {
        Lb[b] = (b - 1) * B + 1;
        Rb[b] = min(b * B, n);
        for (int i = Lb[b]; i <= Rb[b]; i++) 
        	blk[i] = b;
    }

    for (int i = 1; i <= n; i++) {
    	cin >> a[i];
    	vals.push_back(a[i]);
    }

    sort(vals.begin(), vals.end());
    vals.erase(unique(vals.begin(), vals.end()), vals.end());
    for (int i = 1; i <= n; i++) 
    	a[i] = lower_bound(vals.begin(), vals.end(), a[i]) - vals.begin() + 1;
    tot = vals.size();

    cin >> m;

    for (int i = 1; i <= m; i++) {
    	cin >> q[i].l >> q[i].r;
    	q[i].id = i;
    }

    sort(q + 1, q + m + 1);

	int i = 1;

	while (i <= m) {
		// 先清空
		for (int v = 1; v <= tot; v++)
			fst[v] = INF, lst[v] = 0;
		res = 0;

		int block = blk[q[i].l];
		int L = Rb[block] + 1, R = Rb[block];

		while (i <= m && block == blk[q[i].l]) {
			int l = q[i].l, r = q[i].r;

			if (r <= Rb[block]) {
				// 直接暴力
				int cur = 0;
				for (int j = l; j <= r; j++) {
					int v = a[j];
					fst[v] = min(fst[v], j);
					lst[v] = max(lst[v], j);
					if (fst[v] != INF && lst[v] != 0)
						cur = max(cur, lst[v] - fst[v]);
				}

				ans[q[i].id] = cur;

				for (int j = l; j <= r; j++) {
					fst[a[j]] = INF;
					lst[a[j]] = 0;
				}
			} else {
				// 先加，这里不用回滚
				while (R < r) add(++R, false);

				int ores = res;

				stk.clear(); // 准备回滚 L
				while (L > l) add(--L, true);	
			
				ans[q[i].id] = res;
				
				res = ores;
				while (!stk.empty()) {
				    int j = stk.size() - 1;
				    fst[stk[j].v] = stk[j].ofst;
				    lst[stk[j].v] = stk[j].olst;
				    stk.pop_back();
				}

				L = Rb[block] + 1;
			}

			i++;
		}
	}    

	for (int i = 1; i <= m; i++)
		cout << ans[i] << "\n";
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
## 2. AT_joisc2014_c
```cpp
#include<bits/stdc++.h>
#define ll long long
#define int long long
#define i128 __int128
#define INF 1e18
using namespace std;

const int N = 1e5 + 10;

int n, m, B, num, tot, res, a[N], cnt[N], ans[N], mp[N];
int Lb[N], Rb[N], blk[N];
vector<int> vals;

struct Query {
	int id, l, r;
	bool operator<(const Query &other) const {
		int b1 = blk[l], b2 = blk[other.l];
		if (b1 != b2) return b1 < b2;
		else return r < other.r;
	}
} q[N];

struct Rec { int x, oc; };
vector<Rec> stk;

void add(int x, bool fg) {
	if (fg) stk.push_back({x, cnt[x]});
	cnt[x]++;
	res = max(res, cnt[x] * mp[x]);
}

void solve() {
    cin >> n >> m;

    for (int i = 1; i <= n; i++) {
    	cin >> a[i];
    	vals.push_back(a[i]);
    }

    B = sqrt(n);
    num = (n + B - 1) / B;

    for (int b = 1; b <= num; b++) {
    	Lb[b] = (b - 1) * B + 1;
    	Rb[b] = min(b * B, n);
    	for (int i = Lb[b]; i <= Rb[b]; i++)
    		blk[i] = b;
    }

    sort(vals.begin(), vals.end());
    vals.erase(unique(vals.begin(), vals.end()), vals.end());
    for (int i = 1; i <= n; i++) {
    	int v = lower_bound(vals.begin(), vals.end(), a[i]) - vals.begin() + 1; 
    	mp[v] = a[i]; a[i] = v;
    
    }
    tot = vals.size();

    for (int i = 1; i <= m; i++) {
    	cin >> q[i].l >> q[i].r;
    	q[i].id = i;
    }

    sort(q + 1, q + m + 1);

    int i = 1;

    while (i <= m) {
    	for (int v = 1; v <= tot; v++)
    		cnt[v] = 0;
    	res = 0;

    	int block = blk[q[i].l];
    	int L = Rb[block] + 1, R = Rb[block];

    	while (i <= m && blk[q[i].l] == block) {
    		int l = q[i].l, r = q[i].r;

    		if (r <= Rb[block]) {

    			int cur = 0;
    			for (int j = l; j <= r; j++) {
    				cnt[a[j]]++;
    				cur = max(cur, mp[a[j]] * cnt[a[j]]);
    			}

    			ans[q[i].id] = cur;

    			for (int j = l; j <= r; j++) 
        			cnt[a[j]] = 0;
    		} else {
    			while (R < r) add(a[++R], false);

    			int ores = res;

    			stk.clear();
    			while (L > l) add(a[--L], true);

    			ans[q[i].id] = res;

    			res = ores;
    			while (!stk.empty()) {
    				int x = stk.back().x, v = stk.back().oc;
    				cnt[x] = v;
    				stk.pop_back();
    			}

    			L = Rb[block] + 1;
    		}
    		
    		i++;
    	} 
    }

    for (int i = 1; i <= m; i++)
    	cout << ans[i] << "\n";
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
## 4. P4137
```cpp
#include<bits/stdc++.h>
#define ll long long
#define int long long
#define i128 __int128
#define INF 1e18
using namespace std;

const int N = 2e5 + 10;

int n, m, B, num, a[N], ans[N], cnt[N], mex;
int blk[N], Lb[N], Rb[N];

struct Query {
	int id, l, r;
	bool operator<(const Query &other) const { // 只删莫队排序：同块内 r 降序
		int b1 = blk[l], b2 = blk[other.l];
		if (b1 != b2) return b1 < b2;
		else return r > other.r;
	}
} q[N];

struct Rec { int x, oc; }; // 回滚标记：存旧 cnt
vector<Rec> stk;

void del(int pos, int fg) { // fg：是否记录这一次修改
	int x = a[pos];
	if (x <= n + 1) {
		if (fg) stk.push_back({x, cnt[x]});
		cnt[x]--;
		if (cnt[x] == 0) mex = min(mex, x);
	}
}

void solve() {
    cin >> n >> m;

    // 只删莫队块大小同样 sqrt(n)
    B = sqrt(n);
    num = (n + B - 1) / B;
    
    for (int b = 1; b <= num; b++) {
        Lb[b] = (b - 1) * B + 1;
        Rb[b] = min(b * B, n);
        for (int i = Lb[b]; i <= Rb[b]; i++) 
        	blk[i] = b;
    }

    for (int i = 1; i <= n; i++) cin >> a[i];

    for (int i = 1; i <= m; i++) {
    	cin >> q[i].l >> q[i].r;
    	q[i].id = i;
    }

    sort(q + 1, q + m + 1);

	int i = 1;

	while (i <= m) {
		// 重建当前块的初始区间 [Lb[block], n] 的状态
		for (int v = 0; v <= n + 1; v++) cnt[v] = 0;
		int block = blk[q[i].l];
		for (int j = Lb[block]; j <= n; j++)
			if (a[j] <= n + 1) cnt[a[j]]++;
		mex = 0; while (cnt[mex]) mex++;

		int l = Lb[block], r = n;

		while (i <= m && block == blk[q[i].l]) {
			int lq = q[i].l, rq = q[i].r;

			if (rq <= Rb[block]) {
				// 块内暴力
				for (int v = 0; v <= n + 1; v++) cnt[v] = 0;
				for (int j = lq; j <= rq; j++)
					if (a[j] <= n + 1) cnt[a[j]]++;
				int cur = 0; while (cnt[cur]) cur++;
				ans[q[i].id] = cur;
				for (int v = 0; v <= n + 1; v++) cnt[v] = 0;
			} else {
				// 右指针向左缩（只删不记录）
				while (r > rq) del(r--, false);

				int omex = mex;

				stk.clear(); // 准备回滚左指针
				while (l < lq) del(l++, true);	
			
				ans[q[i].id] = mex;
				
				// 回滚：恢复左指针删掉的部分
				mex = omex;
				while (!stk.empty()) {
				    cnt[stk.back().x] = stk.back().oc;
				    stk.pop_back();
				}
				l = Lb[block]; // 左指针归位
			}

			i++;
		}
	}    

	for (int i = 1; i <= m; i++)
		cout << ans[i] << "\n";
}

signed main() {
    ios::sync_with_stdio(0);
    cin.tie(0), cout.tie(0);
    int T = 1;
    while (T--) solve();
    return 0;
}
```
## 5. U104310
```cpp
#include<bits/stdc++.h>
#define ll long long
#define int long long
#define i128 __int128
#define INF 1e18
using namespace std;

const int N = 1e5 + 10;

int n, m, b, tot, c[N];
int in[N], out[N], eul[N << 1], tt = 0;
int up[N][20], dep[N];
int cnt[N], ans[N], vis[N], res = 0;
vector<int> g[N], vals;

struct Query {
	int id, l, r, lca;
	bool operator<(const Query &other) {
		int b1 = (l - 1) / b, b2 = (other.l - 1) / b;
		if (b1 != b2) return b1 < b2;
		else if (b1 & 1) return r < other.r;
		else return r > other.r;
	}
} q[N];

void dfs(int u, int fa) {
	in[u] = ++tt;
	eul[tt] = u;
	up[u][0] = fa;
	for (int k = 1; k < 20; k++)
		up[u][k] = up[up[u][k - 1]][k - 1];
	for (int v : g[u]) {
		if (v == fa) continue;
		dep[v] = dep[u] + 1;
		dfs(v, u);
	}
	out[u] = ++tt;
	eul[tt] = u;
}

int lca(int u, int v) {
	if (dep[u] < dep[v]) swap(u, v);
	int df = dep[u] - dep[v];
	for (int k = 0; k < 20; k++) {
		if (df & (1 << k)) {
			u = up[u][k];
		}
	}
	if (u == v) return u;
	for (int k = 19; k >= 0; k--) {
		if (up[u][k] != up[v][k]) {
			u = up[u][k];
			v = up[v][k];
		}
	}
	return up[u][0];
}

void flip(int pos) {
	int x = eul[pos];
	if (vis[x]) {
		cnt[c[x]]--;
		if (!cnt[c[x]]) res--;
	} else {
		cnt[c[x]]++;
		if (cnt[c[x]] == 1) res++;
	}
	vis[x] ^= 1;
}

void solve() {
    cin >> n >> m;

    for (int i = 1; i <= n; i++) {
    	cin >> c[i];
    	vals.push_back(c[i]);
    }

    b = sqrt(2 * n);

    sort(vals.begin(), vals.end());
    vals.erase(unique(vals.begin(), vals.end()), vals.end());
    for (int i = 1; i <= n; i++)
    	c[i] = lower_bound(vals.begin(), vals.end(), c[i]) - vals.begin() + 1;
    tot = vals.size();

    for (int i = 1; i < n; i++) {
    	int u, v;
    	cin >> u >> v;
    	g[u].push_back(v);
    	g[v].push_back(u);
    }

    dep[1] = 1;
    dfs(1, 0);

    for (int i = 1; i <= m; i++) {
    	int u, v;
    	cin >> u >> v;
    	if (in[u] > in[v]) swap(u, v);
    	int w = lca(u, v);
    	if (u == w) q[i] = {i, in[u], in[v], 0};
    	else q[i] = {i, out[u], in[v], w};
    }
    
    sort(q + 1, q + m + 1);

    int L = 1, R = 0;
    for (int i = 1; i <= m; i++) {
    	while (L > q[i].l) flip(--L);
    	while (R < q[i].r) flip(++R);
    	while (L < q[i].l) flip(L++);
    	while (R > q[i].r) flip(R--);
    
    	int cur = res;
    	if (q[i].lca) {
    		int x = q[i].lca;
    		if (cnt[c[x]] == 0) cur++;
    	}

    	ans[q[i].id] = cur;
    }

    for (int i = 1; i <= m; i++)
    	cout << ans[i] << "\n";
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
## 7. CF375D
```cpp
#include<bits/stdc++.h>
#define ll long long
#define int long long
#define i128 __int128
#define INF 1e18
using namespace std;

const int N = 1e5 + 10;

int n, m, B, num, c[N], ans[N];
int in[N], dfn[N], sz[N], tt = 0;
int cnt[N], cnt2[N], bsm[N];
int Lb[N], Rb[N], blk[N];
vector<int> g[N];

struct Query {
	int id, l, r, k;
	bool operator<(const Query &other) {
		int b1 = (l - 1) / B, b2 = (other.l - 1) / B;
		if (b1 != b2) return b1 < b2;
		else if (b1 & 1) return r < other.r;
		else return r > other.r;
	}
} q[N];

void dfs(int u, int fa) {
	in[u] = ++tt;
	dfn[tt] = u;
	sz[u] = 1;
	for (int v : g[u]) {
		if (v == fa) continue;
		dfs(v, u);
		sz[u] += sz[v];
	}
}

void add(int pos) {
	int v = c[dfn[pos]];
	cnt2[cnt[v]]--;
	if (cnt[v] > 0) bsm[blk[cnt[v]]]--;
	cnt[v]++;
	cnt2[cnt[v]]++;
	if (cnt[v] > 0) bsm[blk[cnt[v]]]++;
}

void del(int pos) {
	int v = c[dfn[pos]];
	cnt2[cnt[v]]--;
	if (cnt[v] > 0) bsm[blk[cnt[v]]]--;
	cnt[v]--;
	cnt2[cnt[v]]++;
	if (cnt[v] > 0) bsm[blk[cnt[v]]]++;	
}

int query(int k) {
	if (k > n) return 0;
	int ql = k, qr = n;
	int bql = blk[ql], bqr = blk[qr];
	if (bql == bqr) {
		int res = 0;
		for (int i = ql; i <= qr; i++)
			res += cnt2[i];
		return res;
	} else {
		int res = 0;
		for (int i = ql; i <= Rb[bql]; i++)
			res += cnt2[i];
		for (int i = bql + 1; i <= bqr - 1; i++)
			res += bsm[i];
		for (int i = Lb[bqr]; i <= qr; i++)
			res += cnt2[i];
		return res;
	}
}

void solve() {
    cin >> n >> m;
    for (int i = 1; i <= n; i++)
    	cin >> c[i];

    B = sqrt(n);
    num = (n + B - 1) / B;
    
    for (int b = 1; b <= num; b++) {
        Lb[b] = (b - 1) * B + 1;
        Rb[b] = min(b * B, n);
        for (int i = Lb[b]; i <= Rb[b]; i++) 
        	blk[i] = b;
    }

    for (int i = 1; i < n; i++) {
    	int u, v;
    	cin >> u >> v;
    	g[u].push_back(v);
    	g[v].push_back(u);
    }

    dfs(1, -1);

    for (int i = 1; i <= m; i++) {
    	int x, y;
    	cin >> x >> y;
    	q[i] = {i, in[x], in[x] + sz[x] - 1, y};
    }

	sort(q + 1, q + m + 1);    

	int L = 1, R = 0;
	for (int i = 1; i <= m; i++) {
		while (L > q[i].l) add(--L); 
		while (R < q[i].r) add(++R);
		while (L < q[i].l) del(L++);
		while (R > q[i].r) del(R--);
		ans[q[i].id] = query(q[i].k);
	}

	for (int i = 1; i <= m; i++)
		cout << ans[i] << "\n";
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
## 8. P4074
```cpp
#include<bits/stdc++.h>
#define ll long long
#define int long long
#define i128 __int128
#define INF 1e18
using namespace std;

const int N = 1e5 + 10;

int n, m, q, b, v[N], w[N], c[N], cp[N], cnt[N], ans[N], vis[N];
int in[N], out[N], eul[N << 1], tt = 0;
int dep[N], up[N][20];
int L = 1, R = 0, T = 0, res = 0;
int tot1 = 0, tot2 = 0, lst = 0;
vector<int> g[N];

struct Query {
	int id, l, r, lca, t;
	bool operator<(const Query &other) const {
		int b1l = (l - 1) / b, b1r = (r - 1) / b;
		int b2l = (other.l - 1) / b, b2r = (other.r - 1) / b;
		if (b1l != b2l) return b1l < b2l;
		else if (b1r != b2r) return b1r < b2r;
		else return t < other.t;
	}
} qy[N];

struct Modify {
	int pos, old, nw;
} mo[N];

void dfs(int u, int fa) {
	in[u] = ++tt;
	eul[tt] = u;
	up[u][0] = fa;
	for (int k = 1; k < 20; k++)
		up[u][k] = up[up[u][k - 1]][k - 1];
	for (int v : g[u]) {
		if (v == fa) continue;
		dep[v] = dep[u] + 1;
		dfs(v, u);
	}  
	out[u] = ++tt;
	eul[tt] = u;
}

int lca(int u, int v) {
	if (dep[u] < dep[v]) swap(u, v);
	int df = dep[u] - dep[v];
	for (int i = 0; i < 20; i++) {
		if (df & (1 << i))
			u = up[u][i];
	}
	if (u == v) return u;
	for (int i = 19; i >= 0; i--) {
		if (up[u][i] != up[v][i]) {
			u = up[u][i];
			v = up[v][i];
		}
	}
	return up[u][0];
}

void flip(int u) {
	int x = c[u];
	if (vis[u]) {
		res -= w[cnt[x]] * v[x];
		cnt[x]--;
	} else {
		cnt[x]++;
		res += w[cnt[x]] * v[x];
	}
	vis[u] ^= 1;
}

void app(int t) {
    int pos = mo[t].pos;
    bool act = vis[pos];
    if (act) flip(pos);
    c[pos] = mo[t].nw;
    if (act) flip(pos);
}

void rem(int t) {
    int pos = mo[t].pos;
    bool act = vis[pos];
    if (act) flip(pos);
    c[pos] = mo[t].old;
    if (act) flip(pos);
}

void solve() {
    cin >> n >> m >> q;

    b = pow(2 * n, 2.0 / 3);

    for (int i = 1; i <= m; i++)
    	cin >> v[i];
    for (int i = 1; i <= n; i++)
    	cin >> w[i];

    for (int i = 1; i < n; i++) {
    	int u, v;
    	cin >> u >> v;
    	g[u].push_back(v);
    	g[v].push_back(u);
    }

    dep[1] = 1;
    dfs(1, 0);

    for (int i = 1; i <= n; i++) {
    	cin >> c[i];
    	cp[i] = c[i];
    }

	for (int i = 1; i <= q; i++) {
		int tp, x, y;
		cin >> tp >> x >> y;
		if (tp == 0) {
			mo[++tot2] = {x, cp[x], y};
			cp[x] = y;
			lst = tot2;
		} else {
			if (in[x] > in[y]) swap(x, y);
			int w = lca(x, y);
			if (x == w) qy[++tot1] = {tot1, in[x], in[y], 0, lst};
			else qy[++tot1] = {tot1, out[x], in[y], w, lst};
		}
	}    

	sort(qy + 1, qy + tot1 + 1);

	for (int i = 1; i <= tot1; i++) {
		while (L > qy[i].l) flip(eul[--L]);
		while (R < qy[i].r) flip(eul[++R]);
		while (L < qy[i].l) flip(eul[L++]);
		while (R > qy[i].r) flip(eul[R--]);
		while (T < qy[i].t) app(++T);
		while (T > qy[i].t) rem(T--);

		int cur = res;
		if (qy[i].lca) cur += w[cnt[c[qy[i].lca]] + 1] * v[c[qy[i].lca]];
		ans[qy[i].id] = cur;
	} 

	for (int i = 1; i <= tot1; i++)
		cout << ans[i] << "\n";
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
