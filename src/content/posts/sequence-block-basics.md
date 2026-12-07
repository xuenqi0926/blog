---
title: 数列分块基础
published: 2026-12-07
tags: [题单, 分块]
category: 分块
draft: false
---

分块，本质上是一种优雅的暴力算法。
# 一，核心思想
分块的本质：把长度为 $n$ 的数组分为若干段，每段的长度约为 $B=\sqrt{n}$。

对于一次区间的操作 $[l,r]$：
- 若 $l$ 和 $r$ 在同一个块内，直接暴力处理即可；
- 若 $l$ 和 $r$ 不在同一个块内，则我们分成三个部分处理：左边散块（暴力）+中间整块（懒标记）+右边散块（暴力）。

这样子，每次操作最多只会动 $\sqrt{n}$ 个元素。
# 三，一般的实现方法
以 P3372 【模板】线段树 1 为例。

我们一般维护这几个信息：
- `a[i]`：第 $i$ 个位置的原始值；
- `blk[i]`：第 $i$ 个位置属于哪一个块；
- `l[b], r[b]`：第 $b$ 个块的起点和终点；
- `lz[b]`：第 $b$ 个块的懒标记；
- `sum[b]`：第 $b$ 个块的元素总和。

首先是简单的预处理：
```cpp
int B = sqrt(n);
int num = (n + B - 1) / B;

for (int b = 1; b <= num; b++) {
	l[b] = (b - 1) * B + 1;
	r[b] = min(b * B, n);
	for (int i = l[b]; i <= r[b]; i++) {
		blk[i] = b;
		sum[b] += a[i];
	}
}
```

然后是区间加函数，实现思路如上：
```cpp
void add(int l, int r, int v) {
	int bl = blk[l], br = blk[r];

	if (bl == br) {
		for (int i = l; i <= r; i++) {
			a[i] += v;
			sum[bl] += v;
		}
		return;
	}

	for (int i = l; i <= R[bl]; i++) {
		a[i] += v;
		sum[bl] += v;
	}

	for (int i = L[br]; i <= r; i++) {
		a[i] += v;
		sum[br] += v;
	}

	for (int b = bl + 1; b <= br - 1; b++) {
		lz[b] += v;
		sum[b] += (R[b] - L[b] + 1) * v;
	}
}
```

最后是区间求和函数，这里注意一下之前的 `sum` 已经加过懒标记了，这里直接取 `sum`：
```cpp
int query(int l, int r) {
	int bl = blk[l], br = blk[r];
	int res = 0;

	if (bl == br) {
		for (int i = l; i <= r; i++) 
			res += a[i] + lz[bl];
		return res;
	}	

	for (int i = l; i <= R[bl]; i++) 
		res += a[i] + lz[bl];

	for (int i = L[br]; i <= r; i++) 
		res += a[i] + lz[br];

	for (int b = bl + 1; b <= br - 1; b++) 
		res += sum[b];

	return res;
}
```

这就是最基础的数列分块。

# 四，例题
> 标 * 的为过于简单不实现的题。
## 1. P13976 数列分块入门 1*
非常基础，略。
## 2. P13977 数列分块入门 2
这题对于每一个块维护一个有序数组，对于区间加，散块我们直接暴力加并且排序；对于整块由于相对差值不变，加懒标记即可。对于查询，同理散块暴力找，整块二分统计即可。
## 3. P13978 数列分块入门 3
非常类似，散块暴力找，整块的话我们从所有 $<c$ 的元素中取最大值即可。
## 4. P13979 数列分块入门 4*
同上。
## 5. P13980 数列分块入门 5
我们发现，一个数反复开方会变成一个 $\le 1$ 的数字，所以我们可以维护一个 `fg[b]` 表示这个块的数字是否全部 $\le 1$。具体原因为：如果全部数字 $\le 1$，再开放永远不会变，所以这样子每个数字执行操作的次数是有限的。
## 6. P13982 数列分块入门 7*
很简单，懒标记和线段树完全一样。
## 7. P13983 数列分块入门 8*
和数列分块入门 3 很像。一个块赋值后是统一的，所以赋值次数是有限的，可以暴力赋值+暴力查询。
## 8. P13984 数列分块入门 9
容易想到一个暴力的做法。

这个做法的瓶颈在于：完整的块会挨个遍历，所以我们想要 $O(1)$ 拿到出现的次数。可以用前缀和解决，`pre[i][v]` 表示前 $i$ 个块中 $v$ 的出现次数，于是每个值在中间出现的次数就 $O(1)$ 计算出来了。

然后，`f[i][j]` 是从 $i$ 到 $j$ 块的众数。查询的时候，左右零散部分暴力统计；中间完整块的众数作为候选。那么对于左右零散块中出现的次数，我们只需要查询中间出现的次数并且加上去，最后可以得到最小众数。时间复杂度 $O(n\sqrt{n})$。

由于本题卡常，可以参考下面的代码。
## 9. P3203 弹飞绵羊
典型的跳针分块。

对数列分块。对于 $i$，预处理：`nxt[i]` 为从 $i$ 出发，跳出它的块之后的位置（弹飞记为 $n$），`cnt[i]` 为从 $i$ 出发，跳出当前块需要几次。这样子就不用一步一步跳了。

对于块的预处理，我们从右往左进行倒推：若 $i+k_i$ 还在块中，则 `cnt[i] = cnt[i + k[i]] + 1`，`nxt[i] = nxt[i + k[i]]`。所以，对于查询，我们按照块进行查询即可，每次至少跨一个块，循环 $O(\sqrt{n})$ 次。

对于修改的操作，显然一次修改只会影响一个块，对这个块进行重构即可。
# 五，代码
## 2. P13977
```cpp
#include<bits/stdc++.h>
#define ll long long
#define int long long
#define i128 __int128
#define INF 1e18
using namespace std;

const int N = 200010;
const int M = 450;

int n, a[N], blk[N];
int L[M], R[M], lz[M];
vector<int> val[M];

void rebuild(int x) {
	val[x].clear();
	for (int i = L[x]; i <= R[x]; i++) 
		val[x].push_back(a[i]);
	sort(val[x].begin(), val[x].end());
}

void add(int l, int r, int v) {
	int bl = blk[l], br = blk[r];

	if (bl == br) {
		for (int i = l; i <= r; i++)
			a[i] += v;
		rebuild(bl);
		return;
	}

	for (int i = l; i <= R[bl]; i++)
		a[i] += v;
	rebuild(bl);

	for (int i = L[br]; i <= r; i++) 
		a[i] += v;
	rebuild(br);

	for (int b = bl + 1; b <= br - 1; b++)
		lz[b] += v;
}

int query(int l, int r, int c) {
	int bl = blk[l], br = blk[r];
	int res = 0;

	if (bl == br) {
		for (int i = l; i <= r; i++)
			if (a[i] + lz[blk[i]] < c * c) res++;
		return res;
	}	

	for (int i = l; i <= R[bl]; i++) 
		if (a[i] + lz[blk[i]] < c * c) res++;

	for (int i = L[br]; i <= r; i++) 
		if (a[i] + lz[blk[i]] < c * c) res++;

	for (int b = bl + 1; b <= br - 1; b++) {
		// val < c * c - lz[b]
		auto it = lower_bound(val[b].begin(), val[b].end(), c * c - lz[b]);
		res += it - val[b].begin();
	}

	return res;
}

void solve() {
    cin >> n;
    for (int i = 1; i <= n; i++)
    	cin >> a[i];

    int B = sqrt(n);
    int num = (n + B - 1) / B;
    
    for (int b = 1; b <= num; b++) {
    	L[b] = (b - 1) * B + 1;
    	R[b] = min(b * B, n);
    	for (int i = L[b]; i <= R[b]; i++) {
    		blk[i] = b;
    		val[b].push_back(a[i]);	
    	}
    }

    for (int b = 1; b <= num; b++)
    	sort(val[b].begin(), val[b].end());

    for (int i = 1; i <= n; i++) {
    	int opt, l, r, c;
    	cin >> opt >> l >> r >> c;
    	if (opt == 0) add(l, r, c);
    	else cout << query(l, r, c) << "\n";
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
## 3. P13978
```cpp
#include<bits/stdc++.h>
#define ll long long
#define int long long
#define i128 __int128
#define INF 1e18
using namespace std;

const int N = 200010;
const int M = 450;

int n, a[N], blk[N];
int L[M], R[M], lz[M];
vector<int> val[M];

void rebuild(int x) {
	val[x].clear();
	for (int i = L[x]; i <= R[x]; i++) 
		val[x].push_back(a[i]);
	sort(val[x].begin(), val[x].end());
}

void add(int l, int r, int v) {
	int bl = blk[l], br = blk[r];

	if (bl == br) {
		for (int i = l; i <= r; i++)
			a[i] += v;
		rebuild(bl);
		return;
	}

	for (int i = l; i <= R[bl]; i++)
		a[i] += v;
	rebuild(bl);

	for (int i = L[br]; i <= r; i++) 
		a[i] += v;
	rebuild(br);

	for (int b = bl + 1; b <= br - 1; b++)
		lz[b] += v;
}

int query(int l, int r, int c) {
	int bl = blk[l], br = blk[r];

	if (bl == br) {
		vector<int> tmp;
		for (int i = l; i <= r; i++)
			if (a[i] + lz[blk[i]] < c) tmp.push_back(a[i] + lz[blk[i]]);
		sort(tmp.begin(), tmp.end());
		if (tmp.empty()) return -1;
		return tmp.back();
	}	

	vector<int> tmp;

	for (int i = l; i <= R[bl]; i++) 
		if (a[i] + lz[blk[i]] < c) tmp.push_back(a[i] + lz[blk[i]]);

	for (int i = L[br]; i <= r; i++) 
		if (a[i] + lz[blk[i]] < c) tmp.push_back(a[i] + lz[blk[i]]);

	for (int b = bl + 1; b <= br - 1; b++) {
		// val < c * c - lz[b]
		auto it = lower_bound(val[b].begin(), val[b].end(), c - lz[b]);
		if (it != val[b].begin()) tmp.push_back(*(it - 1) + lz[b]);
	}

	sort(tmp.begin(), tmp.end());
	if (tmp.empty()) return -1;
	return tmp.back();
}

void solve() {
    cin >> n;
    for (int i = 1; i <= n; i++)
    	cin >> a[i];

    int B = sqrt(n);
    int num = (n + B - 1) / B;
    
    for (int b = 1; b <= num; b++) {
    	L[b] = (b - 1) * B + 1;
    	R[b] = min(b * B, n);
    	for (int i = L[b]; i <= R[b]; i++) {
    		blk[i] = b;
    		val[b].push_back(a[i]);	
    	}
    }

    for (int b = 1; b <= num; b++)
    	sort(val[b].begin(), val[b].end());

    for (int i = 1; i <= n; i++) {
    	int opt, l, r, c;
    	cin >> opt >> l >> r >> c;
    	if (opt == 0) add(l, r, c);
    	else cout << query(l, r, c) << "\n";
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
## 5. P13980
```cpp
#include<bits/stdc++.h>
#define ll long long
#define int long long
#define i128 __int128
#define INF 1e18
using namespace std;

const int N = 300010;
const int M = 550;

int n, a[N], blk[N];
int L[M], R[M], fg[M], sum[M];

void update(int l, int r) {
	int bl = blk[l], br = blk[r];

	if (bl == br) {
		for (int i = l; i <= r; i++) {
			sum[bl] -= a[i];
			a[i] = sqrt(a[i]);
			sum[bl] += a[i];
		}
		return;
	}

	for (int i = l; i <= R[bl]; i++) {
		sum[bl] -= a[i];
		a[i] = sqrt(a[i]);
		sum[bl] += a[i];		
	}

	for (int i = L[br]; i <= r; i++) {
		sum[br] -= a[i];
		a[i] = sqrt(a[i]);
		sum[br] += a[i];	
	}

	for (int b = bl + 1; b <= br - 1; b++) {
		if (fg[b]) continue;
		sum[b] = 0;
		for (int i = L[b]; i <= R[b]; i++) {
			a[i] = sqrt(a[i]);
			sum[b] += a[i];	
		}

		bool flag = true;
		for (int i = L[b]; i <= R[b]; i++) 
			if (a[i] > 1) flag = false;
		fg[b] = flag;
	}
}

int query(int l, int r) {
	int bl = blk[l], br = blk[r];
	int res = 0;

	if (bl == br) {
		for (int i = l; i <= r; i++)
			res += a[i];
		return res;
	}	

	for (int i = l; i <= R[bl]; i++) 
		res += a[i];

	for (int i = L[br]; i <= r; i++) 
		res += a[i];

	for (int b = bl + 1; b <= br - 1; b++) 
		res += sum[b];

	return res;
}

void solve() {
    cin >> n;
    for (int i = 1; i <= n; i++)
    	cin >> a[i];

    int B = sqrt(n);
    int num = (n + B - 1) / B;
    
    for (int b = 1; b <= num; b++) {
    	L[b] = (b - 1) * B + 1;
    	R[b] = min(b * B, n);
    	for (int i = L[b]; i <= R[b]; i++)
    		blk[i] = b;
    }

    for (int b = 1; b <= num; b++) {
    	bool flag = true;
    	for (int i = L[b]; i <= R[b]; i++) {
    		if (a[i] > 1) flag = false;
    		sum[b] += a[i];
    	}
    	fg[b] = flag;
    }

    for (int i = 1; i <= n; i++) {
    	int opt, l, r;
    	cin >> opt >> l >> r;
    	if (opt == 0) update(l, r);
    	else cout << query(l, r) << "\n";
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
## 8. P13984
```cpp
#include<bits/stdc++.h>
#define i128 __int128
#define INF 1e18
using namespace std;

const int N = 300010;
const int M = 550;

int n, a[N], blk[N];
int ida[N];
int L[M], R[M];
int f[M][M];

vector<vector<int>> cnt, pre;
vector<int> bck, vis;
int qid = 0;
unordered_map<int, int> val_to_id, id_to_val;
int tot = 0;

int query(int l, int r) {
    ++qid;
    int bl = blk[l], br = blk[r];

    if (bl == br) {
        int max_cnt = 0, res = INT_MAX;
        for (int i = l; i <= r; i++) {
            int id = ida[i];
            if (vis[id] != qid) { vis[id] = qid; bck[id] = 0; }
            bck[id]++;
            if (bck[id] > max_cnt) {
                max_cnt = bck[id];
                res = a[i];
            } else if (bck[id] == max_cnt && res > a[i]) {
                res = a[i];
            }
        }
        return res;
    }

    for (int i = l; i <= R[bl]; i++) {
        int id = ida[i];
        if (vis[id] != qid) { vis[id] = qid; bck[id] = 0; }
        bck[id]++;
    }
    for (int i = L[br]; i <= r; i++) {
        int id = ida[i];
        if (vis[id] != qid) { vis[id] = qid; bck[id] = 0; }
        bck[id]++;
    }

    int max_cnt = 0, res = INT_MAX;
    for (int i = l; i <= R[bl]; i++) {
        int id = ida[i];
        if (bck[id] > max_cnt) { max_cnt = bck[id]; res = a[i]; }
        else if (bck[id] == max_cnt && a[i] < res) res = a[i];
    }
    for (int i = L[br]; i <= r; i++) {
        int id = ida[i];
        if (bck[id] > max_cnt) { max_cnt = bck[id]; res = a[i]; }
        else if (bck[id] == max_cnt && a[i] < res) res = a[i];
    }

    if (bl + 1 <= br - 1) {
        int mode_id = f[bl + 1][br - 1];
        int mid = val_to_id[mode_id];
        if (vis[mid] != qid) { vis[mid] = qid; bck[mid] = 0; }
        int tot_cnt = bck[mid] + pre[br - 1][mid] - pre[bl][mid];
        if (tot_cnt > max_cnt) { max_cnt = tot_cnt; res = mode_id; }
        else if (tot_cnt == max_cnt && mode_id < res) res = mode_id;

        for (int i = l; i <= R[bl]; i++) {
            int id = ida[i];
            int total = bck[id] + pre[br - 1][id] - pre[bl][id];
            if (total > max_cnt) { max_cnt = total; res = a[i]; }
            else if (total == max_cnt && a[i] < res) res = a[i];
        }
        for (int i = L[br]; i <= r; i++) {
            int id = ida[i];
            int total = bck[id] + pre[br - 1][id] - pre[bl][id];
            if (total > max_cnt) { max_cnt = total; res = a[i]; }
            else if (total == max_cnt && a[i] < res) res = a[i];
        }
    }

    return res;
}

void solve() {
    cin >> n;
    for (int i = 1; i <= n; i++) cin >> a[i];

    int B = sqrt(n);
    int num = (n + B - 1) / B;
    
    for (int b = 1; b <= num; b++) {
        L[b] = (b - 1) * B + 1;
        R[b] = min(b * B, n);
        for (int i = L[b]; i <= R[b]; i++) blk[i] = b;
    }

    tot = 0;
    val_to_id.clear(); id_to_val.clear();
    for (int i = 1; i <= n; i++) {
        if (val_to_id.count(a[i])) continue;
        tot++;
        val_to_id[a[i]] = tot;
        id_to_val[tot] = a[i]; 
    }
    for (int i = 1; i <= n; i++) ida[i] = val_to_id[a[i]];

    bck.assign(tot + 1, 0);
    vis.assign(tot + 1, 0);
    qid = 0;

    pre.assign(num + 1, vector<int>(tot + 1, 0));

    for (int b = 1; b <= num; b++) {
        pre[b] = pre[b - 1];
        for (int i = L[b]; i <= R[b]; i++)
            pre[b][ida[i]]++;
    }

    for (int i = 1; i <= num; i++) {
        vector<int> bck(tot + 1, 0);
        int max_cnt = 0, val = INT_MAX;
        for (int j = i; j <= num; j++) {
            for (int k = L[j]; k <= R[j]; k++) {
                int id = ida[k];
                bck[id]++;
                if (bck[id] > max_cnt) { max_cnt = bck[id]; val = a[k]; }
                else if (bck[id] == max_cnt && a[k] < val) val = a[k];
            } 
            f[i][j] = val;
        }
    }

    for (int i = 1; i <= n; i++) {
        int l, r; cin >> l >> r;
        cout << query(l, r) << "\n";
    }
}

signed main() {
    ios::sync_with_stdio(0);
    cin.tie(0), cout.tie(0);
    int T = 1;
    while (T--) solve();
    return 0;
}
```
## 9. P3203
```cpp
#include<bits/stdc++.h>
#define ll long long
#define int long long
#define i128 __int128
#define INF 1e18
using namespace std;

const int N = 2e5 + 10;

int n, m, k[N], nxt[N], cnt[N];
int blk[N], L[N], R[N];

int query(int x) {
	int res = 0, cur = x;
	while (cur <= n) {
		res += cnt[cur];
		cur = nxt[cur];
	}
	return res;
}

void update(int x, int v) {
	int b = blk[x];
	k[x] = v;
    for (int i = R[b]; i >= L[b]; i--) {
    	if (i + k[i] <= R[b]) {
    		cnt[i] = cnt[i + k[i]] + 1;
    		nxt[i] = nxt[i + k[i]];
    	} else {
   			cnt[i] = 1;
   			nxt[i] = min(i + k[i], n + 1);
   		}
   	}	
}

void solve() {
	cin >> n;
	for (int i = 1; i <= n; i++)
		cin >> k[i];

    int B = sqrt(n);
    int num = (n + B - 1) / B;
    
    for (int b = 1; b <= num; b++) {
        L[b] = (b - 1) * B + 1;
        R[b] = min(b * B, n);
        for (int i = L[b]; i <= R[b]; i++) 
        	blk[i] = b;
    }

    for (int b = 1; b <= num; b++) {
    	for (int i = R[b]; i >= L[b]; i--) {
    		if (i + k[i] <= R[b]) {
    			cnt[i] = cnt[i + k[i]] + 1;
    			nxt[i] = nxt[i + k[i]];
    		} else {
    			cnt[i] = 1;
    			nxt[i] = min(i + k[i], n + 1);
    		}
    	}
    }

    cin >> m;
    while (m--) {
    	int opt;
    	cin >> opt;
    	if (opt == 1) {
    		int j; cin >> j; j++;
    		cout << query(j) << "\n";
    	} else {
    		int j, k;
    		cin >> j >> k; j++;
    		update(j, k);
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
