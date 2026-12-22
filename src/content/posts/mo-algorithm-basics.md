---
title: 莫队基础
published: 2026-12-20
tags: [题单, 分块, 莫队]
category: 莫队
draft: false
---

这节主要讲解普通莫队，带修莫队这 2 种莫队的实现方式及例题。
# 一，普通莫队
以 P2709 【模板】莫队 / 小 B 的询问 为例。前置知识：[数列分块基础 - xuenqi 的博客](https://xuenqi0926.github.io/blog/posts/sequence-block-basics/)。

我们思考一个问题，假设我们已经知道 $[l,r]$，我们如何求 $[l-1,r]$？显然我们把 $a_{l-1}$ 加入了，它的出现次数从 $c$ 变成了 $c+1$。它的平方和的变化即 $(c+1)^2-c^2=2c+1$，可以 $O(1)$ 地更新。同理，如果我们求 $[l+1,r]$，我们把 $a_{l+1}$ 删除了，它的次数从 $c$ 变为了 $c-1$。平方和的变化即 $c-(c-1)^2=2c-1$。

由于莫队是离线的，所以我们只需要安排一个查询的顺序。这里可以用上分块：把所有询问按照左端点所在块分组，同一块询问，按右端点排序。注意这里右端点的排序是可增可降的，我们可以做一个常数级优化：**奇数块升序，偶数块降序**。注意不是必须的。

> 注意这里的分块：$b=\frac{n}{\sqrt{m}}$ 最优！！！相关复杂度就不证明了，但是~~一般应该也不会卡你这个。~~

然后，我们可以按照顺序处理询问了。先令 `L = 1, R = 0`，然后遵循”先扩展，再收缩“的原则，通过 4 个 `while` 循环不断调整这个块的大小。莫队的板子非常好写，注意“奇升偶降，先扩再缩”即可。这里贴出代码：
```cpp
#include<bits/stdc++.h>
#define ll long long
#define int long long
#define i128 __int128
#define INF 1e18
using namespace std;

const int N = 1e5 + 10;

int L = 1, R = 0, res = 0;
int n, m, k, b, a[N], ans[N], cnt[N];

struct Query {
	int id, l, r;
	bool operator<(const Query &other) {
		int b1 = (l - 1) / b, b2 = (other.l - 1) / b;
		if (b1 != b2) return b1 < b2;
		if (b1 & 1) return r < other.r;
		else return r > other.r; 
	}
} q[N];

void add(int x) {
	res += 2 * cnt[x] + 1;
	cnt[x]++;
}

void del(int x) {
	res -= 2 * cnt[x] - 1;
	cnt[x]--;
}

void solve() {
    cin >> n >> m >> k;
    for (int i = 1; i <= n; i++)
    	cin >> a[i];

    b = sqrt(n); // 乱写了，其实以 n / sqrt(m) 更好

	for (int i = 1; i <= m; i++) {
		cin >> q[i].l >> q[i].r;
		q[i].id = i;
	}

	sort(q + 1, q + m + 1);

	for (int i = 1; i <= m; i++) {
		while (L > q[i].l) add(a[--L]); // 往左扩展 L
		while (R < q[i].r) add(a[++R]); // 往右扩展 R
		while (L < q[i].l) del(a[L++]); // 往右收缩 L
		while (R > q[i].r) del(a[R--]); // 往左收缩 R
		// 口诀：L大R小L小R大，先扩再缩
		ans[q[i].id] = res;
	}

	for (int i = 1; i <= m; i++) {
		cout << ans[i] << "\n";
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
# 二，带修莫队
以 P1903 【模板】带修莫队 / 数颜色 / 维护队列 为例。

我们把修改看作“时间旅行”，给每个询问打上时间戳。对于修改操作，我们用 $1,2,3,\dots$ 标记；对于询问操作，我们用 $t$ 记录之前已经执行了几次修改。那么询问就变成了 $(l,r,t)$。于是，排序规则就显而易见了，先按照 $l$ 所在块排序，再按照 $r$ 所在块排序（注意是块！），都相同就按照 $t$ 排序。保证了单调性。

对于指针的移动，`L` 和 `R` 一样，我们主要考虑如何移动 `T`。记录每个修改 `{pos, old, nw}`（修改位置，原来颜色，新颜色），我们只需要撤销和应用修改即可：
- 应用：把 `a[pos]` 改掉，删掉 `del(old)`，加入 `add(nw)`；
- 撤销：把 `a[pos]` 改掉，删掉 `del(nw)`，加入 `add(old)`。

需要注意的点：1. 应用要用 `++T`；2. 应用和撤销要判断是否在 $[L,R]$ 里面，在里面才能进行操作；3. 块的大小是 $n^\frac{2}{3}$（也不知道怎么的来的，一个结论）。

由于带修的**线性莫队**的题目比较少，这里放 2 道（包括本题）。较多的是带修的**树上莫队**，放在下一节中讲解。

代码见下面。
# 三，例题
## 1. CF617E XOR and Favorite Number
首先不妨做一个前缀异或和，令 $s_i=a_1 \oplus a_2 \oplus \dots \oplus a_i$。由异或的运算性质，$[i,j]$ 的异或和即 $s_j \oplus s_{i-1}$。所以 $s_j \oplus s_{i-1}=k$，即 $s_{i-1}=s_j \oplus k$。

所以对于每个右端点 $j$，我们需要统计它左边有多少个 $s_j \oplus k$，这里用莫队简单维护即可。加入一个元素答案增加 `cnt[x ^ k]`；删除一个元素答案减少 `cnt[x ^ k]`。

注意两件事：1. 目标区间是 $[l-1,r]$，因为莫队要查的是有多少个 $i-1$ 和它相等。2. 顺序问题：这里删除的顺序其实是没有必要的，因为所谓的 $[i,i]$ 区间并不会加入答案，这里两种顺序皆可。
## 2. P3709 大爷的字符串题
非常水的一道题目。

其实就是，你要维护一个**严格递增**的一个集合 $S$，然后把 $[l,r]$ 分成若干个严格递增的集合。所以对于不同的数字都是可以在一个集合的，容易理解，答案即 $[l,r]$ 的区间的出现次数的相反数。

区间众数也很好维护，给出标准做法：维护 `cnt[i]`（$i$ 的出现次数），`cnt2[f]`（出现次数为 $f$ 的数的个数），`max_cnt`（出现次数最大的数的个数），然后莫队即可。

注意离散化。
## 3. P4137 Rmq Problem / mex
我们知道，莫队维护 `cnt[x]` 的次数很简单，这题的关键是快速知道最小的 `cnt[x] == 0` 的 $x$。显然不能暴力做。

我们考虑维护一个 `mex` 变量。对于加入操作，如果 `x == mex`，那么我们就不断后移 `mex` 直到合法；删除的时候，如果 $x$ 没了，说明出现了一个空缺，则 `mex = min(mex, x)`。

其实评青也是可以的，估计是因为主席树做法导致评蓝。注意本题其实普通莫队似乎无法通过（？），标准做法是~~滚莫~~回滚莫队。这里给出 88pts 做法。

其实这道题目把 $b$ 换成 $\frac{n}{\sqrt{m}}$ 也无济于事的。
## 4. P5268 一个简单的询问
首先，我们不妨进行前缀和，令 $s[i][x]$ 表示前 $i$ 个元素中 $x$ 的出现次数。那么，询问变成
$$
\begin{align}
\sum_{x=0}^{\infty} \text{get}(l_1,r_1,x) \times \text{get}(l_2,r_2,x) 
&= \sum_x(s[r_1][x]-s[l_1-1][x])(s[r_2][x]-s[l_2-1][x]) \\
&= \sum_x s[r_1][x] \times s[r_2][x] - s[l_1-1][x] \times s[r_2][x] \\
&- s[r_1][x] \times s[l_2-1][x] + s[l_1-1][x] \times s[l_2-1][x] \\
&= \sum_x F(r_1,r_2) - F(r_1,l_2-1) - F(l_1-1,r_2)+F(l_1-1,l_2-1)
\end{align}
$$
这样子一个询问就被拆成了 4 个子询问，我们分别进行求解。我们同时维护：`cntl[x]`（`s[l][x]`），`cntr[x]`（`s[r][x]`），`res`（$F(l,r)$）。对于指针移动的更新，我们分别考虑：
- $l$ 右移：`cntl[a[l+1]]++`，`res += cntr[a[l+1]]`；
- $l$ 左移，$r$ 右移，$r$ 左移类似，不再赘述。

然后用莫队求解最后合并即可。注意这里由于 $F(i,j)=F(j,i)$，可强制固定 $i \le j$。

这里有一个要点：初始的时候 `L=0,R=0`，因为本题中维护的是两个前缀而不是一段区间，空前缀的话才是 $0$。
## 5. P1903 【模板】带修莫队 / 数颜色 / 维护队列
如上。
## 6. CF940F Machine Learning
其实就是 P4137 和 P1903 进行一个结合。注意因为 $1 \le a_i \le 10^9$，所以要离散化，但是由于后面涉及修改操作，所以你得把修改的一起离散化了，最多也就 $n+q$ 个不同的数字。

这里说明一个复杂度，就是你的 mex 可以到最后再计算，也就是你先动态调整完毕后再计算 mex。复杂度证明：如果 $\text{mex}=k$，说明 $1,2,\dots,k-1$ 都至少被某个值取到过（注意这是出现次数！），所以这里总共有 $\frac{k(k-1)}{2} \le n$ 个元素，说明 $k=\sqrt{n}$ 的量级，暴力做是可以的。

然后你把两份代码缝合一下即可，具体看代码。
## 7. P12598 参数要吉祥
~~为啥会放进一道不用带修的？算了做了吧。~~

$c(x)$ 是种类数！！$c(x)$ 是种类数！！$c(x)$ 是种类数！！

水题。容易观察到，若 $c(x)>0$，则 $c(x)$ 的取值最多只有 $O(\sqrt{n})$ 个。于是我们维护 $c(x)$ 相同的数里面 $c(x)$ 最大的那个数，然后 $c(x)$ 暴力遍历即可。

主要是我们要记录一个 $c(x)>0$ 的 $c(x)$ 取值，这个可以用一些妙妙方法来实现，比如用一个中转的来清理一个列表，然后再用中转列表更新原来的列表，详见代码。
# 四，代码
## 1. CF617E XOR and Favorite Number
```cpp
#include<bits/stdc++.h>
#define ll long long
#define int long long
#define i128 __int128
#define INF 1e18
using namespace std;

const int N = 1e5 + 10;
const int M = (1 << 21);

int n, m, k, b, a[N], s[N], ans[N];
int L = 1, R = 0, res = 0, cnt[M];

struct Query {
	int id, l, r;
	bool operator<(const Query &other) const {
		int b1 = (l - 1) / b, b2 = (other.l - 1) / b;
		if (b1 != b2) return b1 < b2;
		else if (b1 & 1) return r < other.r;
		else return r > other.r;
	}
} q[N];

void add(int x) {
	res += cnt[x ^ k];
	cnt[x]++;
}

void del(int x) {
	cnt[x]--;
	res -= cnt[x ^ k];
}

void solve() {
    cin >> n >> m >> k;
    for (int i = 1; i <= n; i++)
    	cin >> a[i];

    for (int i = 1; i <= n; i++)
    	s[i] = s[i - 1] ^ a[i];

    b = sqrt(n);

    for (int i = 1; i <= m; i++) {
    	cin >> q[i].l >> q[i].r;
    	q[i].id = i;
    }

    sort(q + 1, q + m + 1);

    for (int i = 1; i <= m; i++) {
    	while (L > q[i].l - 1) add(s[--L]);
    	while (R < q[i].r) add(s[++R]);
    	while (L < q[i].l - 1) del(s[L++]);
    	while (R > q[i].r) del(s[R--]);
    	ans[q[i].id] = res; 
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
## 2. P3709
```cpp
#include<bits/stdc++.h>
#define ll long long
#define int long long
#define i128 __int128
#define INF 1e18
using namespace std;

const int N = 2e5 + 10;

int n, m, b, a[N], ans[N];

int L = 1, R = 0, max_cnt = 0;
int cnt[N], cnt2[N];

struct Query {
	int id, l, r;
	bool operator<(const Query &other) const {
		int b1 = (l - 1) / b, b2 = (other.l - 1) / b;
		if (b1 != b2) return b1 < b2;
		else if (b1 & 1) return r < other.r;
		else return r > other.r;
	}
} q[N];

void add(int x) {
	cnt2[cnt[x]]--;
	cnt[x]++;
	cnt2[cnt[x]]++;
	if (cnt[x] > max_cnt) {
		max_cnt = cnt[x];
	}
}

void del(int x) {
	cnt2[cnt[x]]--;
	cnt[x]--;
	cnt2[cnt[x]]++;
	if (cnt[x] + 1 == max_cnt && cnt2[max_cnt] == 0) {
		max_cnt--;
	}
}

void solve() {
    cin >> n >> m;

    vector<int> vals;
    for (int i = 1; i <= n; i++) {
    	cin >> a[i];
    	vals.push_back(a[i]);
    }

    sort(vals.begin(), vals.end());
    vals.erase(unique(vals.begin(), vals.end()), vals.end());
    int tot = vals.size();
    for (int i = 1; i <= n; i++)
    	a[i] = lower_bound(vals.begin(), vals.end(), a[i]) - vals.begin() + 1;

    b = sqrt(n);

    for (int i = 1; i <= m; i++) {
    	cin >> q[i].l >> q[i].r;
    	q[i].id = i;
    }

    sort(q + 1, q + m + 1);

    cnt2[0] = tot;

    for (int i = 1; i <= m; i++) {
    	while (L > q[i].l) add(a[--L]);
    	while (R < q[i].r) add(a[++R]);
    	while (L < q[i].l) del(a[L++]);
    	while (R > q[i].r) del(a[R--]);
    	ans[q[i].id] = -max_cnt;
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
## 3. P4137 Rmq Problem / mex
```cpp
#include<bits/stdc++.h>
#define i128 __int128
#define INF 1e18
using namespace std;

const int N = 2e5 + 10;

int n, m, b, a[N], ans[N];
int L = 1, R = 0, mex = 0, cnt[N];

struct Query {
	int id, l, r;
	bool operator<(const Query &other) const {
		int b1 = (l - 1) / b, b2 = (other.l - 1) / b;
		if (b1 != b2) return b1 < b2;
		else if (b1 & 1) return r < other.r;
		else return r > other.r;
	}
} q[N];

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

void solve() {
    cin >> n >> m;
    for (int i = 1; i <= n; i++)
    	cin >> a[i];

    b = n / sqrt(m);

    for (int i = 1; i <= m; i++) {
    	cin >> q[i].l >> q[i].r;
    	q[i].id = i;
    }

    sort(q + 1, q + m + 1);

    for (int i = 1; i <= m; i++) {
    	while (L > q[i].l) add(a[--L]);
    	while (R < q[i].r) add(a[++R]);
    	while (L < q[i].l) del(a[L++]);
    	while (R > q[i].r) del(a[R--]);
    	ans[q[i].id] = mex; 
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
## 4. P5268 一个简单的询问
```cpp
#include<bits/stdc++.h>
#define ll long long
#define int long long
#define i128 __int128
#define INF 1e18
using namespace std;

const int N = 2e5 + 10;

int n, m, b, a[N], ans[N << 2], aid[N][4];
int L = 0, R = 0, res = 0, cntl[N], cntr[N];

int tot = 0;

struct Query {
	int id, l, r;
	bool operator<(const Query &other) const {
		int b1 = (l - 1) / b, b2 = (other.l - 1) / b;
		if (b1 != b2) return b1 < b2;
		else if (b1 & 1) return r < other.r;
		else return r > other.r;
	}
} q[N << 2];

void solve() {
    cin >> n;
    for (int i = 1; i <= n; i++)
    	cin >> a[i];

    b = sqrt(n);

    cin >> m;

    for (int i = 1; i <= m; i++) {
        int l1, r1, l2, r2;
        cin >> l1 >> r1 >> l2 >> r2;
        q[++tot] = {tot, r1, r2}; aid[i][0] = tot;
        q[++tot] = {tot, r1, l2 - 1}; aid[i][1] = tot;
        q[++tot] = {tot, l1 - 1, r2}; aid[i][2] = tot;
        q[++tot] = {tot, l1 - 1, l2 - 1}; aid[i][3] = tot;
    }

    for (int i = 1; i <= tot; i++) {
        if (q[i].l > q[i].r) 
            swap(q[i].l, q[i].r);
    }

    sort(q + 1, q + tot + 1);

    for (int i = 1; i <= tot; i++) {
    	while (L > q[i].l) {
            cntl[a[L]]--;
            res -= cntr[a[L]];
            L--;
        }
    	while (R < q[i].r) {
            R++;
            cntr[a[R]]++;
            res += cntl[a[R]];
        }
    	while (L < q[i].l) {
            L++;
            cntl[a[L]]++;
            res += cntr[a[L]];
        }
    	while (R > q[i].r) {
            cntr[a[R]]--;
            res -= cntl[a[R]];
            R--;
        }
    	ans[q[i].id] = res; 
    }

    for (int i = 1; i <= m; i++) {
        cout << ans[aid[i][0]] - ans[aid[i][1]] - ans[aid[i][2]] + ans[aid[i][3]] << "\n";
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
## 5. P1903 【模板】带修莫队 / 数颜色 / 维护队列
```cpp
#include<bits/stdc++.h>
// #define ll long long
// #define int long long
#define i128 __int128
#define INF 1e18
using namespace std;

const int N = 133335;
const int M = 1e6 + 10;

int n, m, b, a[N], cp[N], ans[N], cnt[M];

int L = 1, R = 0, T = 0, res = 0;
int tot1 = 0, tot2 = 0, lst = 0;

struct Query {
	int id, l, r, t;
	bool operator<(const Query other) const {
		int b1l = (l - 1) / b, b1r = (r - 1) / b;
		int b2l = (other.l - 1) / b, b2r = (other.r - 1) / b;
		if (b1l != b2l) return b1l < b2l;
		else if (b1r != b2r) return b1r < b2r;
		else return t < other.t;
	}
} q[N];

struct Modify {
	int pos, old, nw;
} mo[N];

void add(int x) {
	if (cnt[x] == 0) res++;
	cnt[x]++;
}

void del(int x) {
	if (cnt[x] == 1) res--;
	cnt[x]--;
}

void app(int t) {
	a[mo[t].pos] = mo[t].nw;
	if (mo[t].pos >= L && mo[t].pos <= R) {
		del(mo[t].old);
		add(mo[t].nw);
	}
}

void rem(int t) {
	a[mo[t].pos] = mo[t].old;
	if (mo[t].pos >= L && mo[t].pos <= R) {
		del(mo[t].nw);
		add(mo[t].old);
	}
}

void solve() {
    cin >> n >> m;

    for (int i = 1; i <= n; i++) {
    	cin >> a[i];
    	cp[i] = a[i];
    }

    b = pow(n, 2.0 / 3) + 1;

    for (int i = 1; i <= m; i++) {
    	char op; int x, y;
    	cin >> op >> x >> y;
    	if (op == 'Q') {
    		q[++tot1] = {tot1, x, y, lst};
    	} else if (op == 'R') {
    		mo[++tot2] = {x, cp[x], y};
    		cp[x] = y;
    		lst = tot2;
    	}
    }

    sort(q + 1, q + tot1 + 1);

    for (int i = 1; i <= tot1; i++) {
    	while (L > q[i].l) add(a[--L]);
    	while (R < q[i].r) add(a[++R]);
    	while (L < q[i].l) del(a[L++]);
    	while (R > q[i].r) del(a[R--]);
    	while (T < q[i].t) app(++T);
    	while (T > q[i].t) rem(T--);
    	ans[q[i].id] = res;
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
## 6. CF940F Machine Learning
```cpp
#include<bits/stdc++.h>
#define ll long long
#define int long long
#define i128 __int128
#define INF 1e18
using namespace std;

const int N = 1e5 + 10;

int n, m, b, a[N], cp[N], ans[N];
int L = 1, R = 0, T = 0, mex = 0, cnt[N << 1], cnt2[N << 1];

unordered_map<int, int> mp1, mp2;
int tot1 = 0, tot2 = 0, tot, lst = 0;

struct Query {
	int id, l, r, t;
	bool operator<(const Query &other) {
		int b1l = (l - 1) / b, b1r = (r - 1) / b;
		int b2l = (other.l - 1) / b, b2r = (other.r - 1) / b;
		if (b1l != b2l) return b1l < b2l;
		else if (b1r != b2r) return b1r < b2r;
		else return t < other.t;
	}
} q[N];

struct Modify {
	int pos, old, nw;
} mo[N];

void add(int x) {
	int c = cnt[x];
	if (c > 0) cnt2[c]--;
	cnt[x]++;
	cnt2[c + 1]++;
}

void del(int x) {
	int c = cnt[x];
	cnt2[c]--;
	cnt[x]--;
	if (c - 1 > 0) cnt2[c - 1]++;
}

void app(int t) {
	int pos = mo[t].pos;
	int old = mo[t].old;
	int nw = mo[t].nw;
	if (L <= pos && pos <= R) {
		del(a[pos]);
		add(nw);
	}
	a[pos] = nw;
}

void rem(int t) {
	int pos = mo[t].pos;
	int old = mo[t].old;
	int nw = mo[t].nw;
	if (L <= pos && pos <= R) {
		del(a[pos]);
		add(old);
	}
	a[pos] = old;
}

void solve() {
    cin >> n >> m;
    for (int i = 1; i <= n; i++) {
    	cin >> a[i];
    	cp[i] = a[i];
    }

    b = pow(n, 2.0 / 3) + 1; // 卡常！！
    vector<int> vals;
    for (int i = 1; i <= n; i++) vals.push_back(a[i]);

    for (int i = 1; i <= m; i++) {
    	int op, x, y;
    	cin >> op >> x >> y;
    	if (op == 1) {
    		q[++tot1] = {tot1, x, y, lst};
    	} else {
    		vals.push_back(y);
    		mo[++tot2] = {x, cp[x], y};
    		cp[x] = y;
    		lst = tot2;
    	}
    }

    sort(vals.begin(), vals.end());
    vals.erase(unique(vals.begin(), vals.end()), vals.end());
    tot = vals.size();
    for (int i = 0; i < tot; i++) {
    	mp1[vals[i]] = i + 1;
    	mp2[i + 1] = vals[i];
    }

    for (int i = 1; i <= n; i++) a[i] = mp1[a[i]];
    for (int i = 1; i <= tot2; i++) {
    	mo[i].old = mp1[mo[i].old];
    	mo[i].nw = mp1[mo[i].nw];
    }

    sort(q + 1, q + tot1 + 1);

    cnt2[0] = n;

    for (int i = 1; i <= tot1; i++) {
    	while (L > q[i].l) add(a[--L]);
    	while (R < q[i].r) add(a[++R]);
    	while (L < q[i].l) del(a[L++]);
    	while (R > q[i].r) del(a[R--]);
    	while (T < q[i].t) app(++T);
    	while (T > q[i].t) rem(T--);
    	mex = 1;
    	while (cnt2[mex] > 0) mex++;
    	ans[q[i].id] = mex;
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
## 7. P12598 参数要吉祥
```cpp
#include<bits/stdc++.h>
#define ll long long
#define int long long
#define i128 __int128
#define INF 1e18
using namespace std;

const int N = 2e5 + 10;

int n, m, b, a[N], ans[N];

int L = 1, R = 0, res = 0;
int cnt[N], cnt2[N];
int q1[N], q2[N], vis[N], l1 = 0, l2 = 0;

struct Query {
	int id, l, r;
	bool operator<(const Query &other) const {
		int b1 = (l - 1) / b, b2 = (other.l - 1) / b;
		if (b1 != b2) return b1 < b2;
		else if (b1 & 1) return r < other.r;
		else return r > other.r;
	}
} q[N];

void add(int x) {
	cnt2[cnt[x]]--;
	cnt[x]++;
	cnt2[cnt[x]]++;
	if (!vis[cnt[x]]) {
		q1[++l1] = cnt[x];
		vis[cnt[x]] = 1;
	}
}

void del(int x) {
	cnt2[cnt[x]]--;
	cnt[x]--;
	cnt2[cnt[x]]++;
	if (!vis[cnt[x]] && cnt[x] > 0) {
		q1[++l1] = cnt[x];
		vis[cnt[x]] = 1;
	}
}

void solve() {
    cin >> n >> m;
    for (int i = 1; i <= n; i++)
    	cin >> a[i];

    b = n / sqrt(m);

    for (int i = 1; i <= m; i++) {
    	cin >> q[i].l >> q[i].r;
    	q[i].id = i;
    }

    sort(q + 1, q + m + 1);

    cnt2[0] = n;

    for (int i = 1; i <= m; i++) {
    	while (L > q[i].l) add(a[--L]);
    	while (R < q[i].r) add(a[++R]);
    	while (L < q[i].l) del(a[L++]);
    	while (R > q[i].r) del(a[R--]);
    	
    	// 先清理 q1 
    	l2 = res = 0;
    	for (int j = 1; j <= l1; j++) {
    		vis[q1[j]] = 0;
    		if (cnt2[q1[j]]) q2[++l2] = q1[j];
    	}

    	// 再更新 q1
    	l1 = l2;
    	for (int j = 1; j <= l2; j++) {
    		vis[q2[j]] = 1;
    		q1[j] = q2[j];
    		res = max(res, cnt2[q1[j]] * q1[j]);
    	}

    	ans[q[i].id] = res;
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
