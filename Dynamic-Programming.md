# 🧠 Dynamic Programming — Complete Study Guide

> A structured guide to mastering Dynamic Programming from foundations to expert level.
> Built from real problem-solving sessions with explanations, common doubts, and traced examples.

---

## 📚 Table of Contents

- [Full Learning Roadmap](#-full-learning-roadmap)
- [Theory & Core Concepts](#-theory--core-concepts)
- [The 4 Steps Framework](#-the-4-steps-framework)
- [Phase 1 Problems](#-phase-1-problems)
  - [Climbing Stairs](#1-climbing-stairs-)
  - [Min Cost Climbing Stairs](#2-min-cost-climbing-stairs-)
  - [House Robber](#3-house-robber-)
  - [House Robber II](#4-house-robber-ii-)
  - [Jump Game](#5-jump-game-)
  - [Jump Game II](#6-jump-game-ii-)
  - [Decode Ways](#7-decode-ways-)
- [Phase 1 Pattern Summary](#-phase-1-pattern-summary)
- [Completion Checklist](#-phase-1-completion-checklist)

---

## 🗺 Full Learning Roadmap

### Phase 1 — Foundations (1D DP)
> Master the core DP mindset with simple 1D problems.

**Problems:** Fibonacci · Climbing Stairs · House Robber · Min Cost Climbing Stairs · Decode Ways · Jump Game

---

### Phase 2 — Core Patterns

| Pattern | Key Problems |
|---|---|
| **1D DP** | House Robber, Jump Game, Decode Ways |
| **2D DP / Grid** | Unique Paths, Minimum Path Sum, Dungeon Game |
| **Knapsack (0/1)** | Partition Equal Subset Sum, Target Sum |
| **Unbounded Knapsack** | Coin Change, Integer Break |
| **Longest Common Subsequence** | LCS, Edit Distance, Longest Palindromic Subsequence |
| **Interval DP** | Burst Balloons, Palindrome Partitioning II |
| **State Machine DP** | Best Time to Buy/Sell Stock I–IV, Cooldown |

---

### Phase 3 — Harder Patterns

| Pattern | Key Problems |
|---|---|
| **Digit DP** | Count Numbers with Unique Digits |
| **Bitmask DP** | Travelling Salesman, Partition to K Equal Subsets |
| **Tree DP** | House Robber III, Binary Tree Cameras |
| **DP on Strings** | Wildcard Matching, Regular Expression Matching |
| **DP + BFS/DFS** | Word Break II, Concatenated Words |

---

### Phase 4 — Expert Problems

| Problem | Difficulty |
|---|---|
| Longest Increasing Subsequence (O(n log n)) | 🔴 Hard |
| Distinct Subsequences | 🔴 Hard |
| Scramble String | 🔴 Hard |
| Buy & Sell Stock with K transactions | 🔴 Hard |
| Burst Balloons | 🔴 Hard |
| Strange Printer | 🔴 Hard |

---

### 📅 Suggested Weekly Plan

| Week | Focus |
|---|---|
| 1 | Phase 1 — 1D DP Foundations |
| 2 | Grid DP + Knapsack variants |
| 3 | LCS family + Interval DP |
| 4 | State Machine + Bitmask DP |
| 5–6 | Tree DP + Hard mixed problems |

---

## 🧩 Theory & Core Concepts

### What is Dynamic Programming?

DP solves problems by **breaking them into smaller subproblems**, solving each once, storing the result, and reusing it.

Two conditions must hold:

| Condition | Description | Example |
|---|---|---|
| **Optimal Substructure** | Optimal solution contains optimal solutions to subproblems | Shortest path A→C through B means A→B is also shortest |
| **Overlapping Subproblems** | Same subproblems solved multiple times | fib(3) computed repeatedly in naive recursion |

**Without DP (Fibonacci):** O(2ⁿ)  
**With DP (Fibonacci):** O(n) — compute each value once, store it

#### Example: Wasted work without DP
```
fib(5)
├── fib(4)
│   ├── fib(3)
│   │   ├── fib(2)  ← computed again!
│   │   └── fib(1)
│   └── fib(2)      ← computed again!
└── fib(3)          ← computed again!
    ├── fib(2)      ← computed again!
    └── fib(1)
```

---

### Top-Down vs Bottom-Up

| | Top-Down (Memoization) | Bottom-Up (Tabulation) |
|---|---|---|
| **Direction** | Big problem → small subproblems | Small base cases → big answer |
| **Implementation** | Recursion + cache | Iterative loop |
| **Ease** | More natural to write | Requires knowing computation order |
| **Risk** | Stack overflow on large inputs | No risk |
| **Speed** | Slightly slower (recursion overhead) | Slightly faster |

#### Top-Down example
> *"I'll solve it when I need it, but remember the answer."*

```java
Map<Integer, Integer> memo = new HashMap<>();

int fib(int n) {
    if (n <= 1) return n;
    if (memo.containsKey(n)) return memo.get(n);
    int result = fib(n-1) + fib(n-2);
    memo.put(n, result);
    return result;
}
```

#### Bottom-Up example
> *"I'll solve all small problems first, then use them for bigger ones."*

```java
int fib(int n) {
    int[] dp = new int[n + 1];
    dp[0] = 0;
    dp[1] = 1;
    for (int i = 2; i <= n; i++) {
        dp[i] = dp[i-1] + dp[i-2];
    }
    return dp[n];
}
```

---

### DP vs Other Approaches

| Approach | When to use |
|---|---|
| **Brute Force** | No repeated subproblems |
| **DP** | Overlapping subproblems + optimal substructure |
| **Greedy** | Locally optimal choice = globally optimal |
| **Divide & Conquer** | Subproblems don't overlap (e.g. merge sort) |

> 🚩 **Red flag for DP:** If your brute force uses recursion and you see the same call repeated → add memoization → you have DP.

---

### Common Mistakes

| Mistake | Fix |
|---|---|
| Vague state definition | Write `dp[i]` as a precise sentence |
| Wrong base case | Trace tiny examples (n=0, n=1) by hand |
| Off-by-one errors | Check if array size should be `n` or `n+1` |
| Writing `+= 1` instead of `+= dp[i-1]` | You carry ALL previous ways forward, not just 1 |
| Wrong iteration order | Ask: which states does `dp[i]` depend on? |

---

## 🔧 The 4 Steps Framework

> Use this framework on **every** DP problem before writing any code.

```
┌──────────────────────────────────────────────────────────────┐
│  STEP 1 — STATE                                              │
│  What does dp[i] represent? Be precise.                      │
│  ✅ "dp[i] = max profit using first i items"                 │
│  ❌ "dp[i] = something about i"                              │
├──────────────────────────────────────────────────────────────┤
│  STEP 2 — RECURRENCE                                         │
│  How does dp[i] relate to previous states?                   │
│  Ask: "What was the LAST decision made to reach state i?"    │
│  List all possibilities → each becomes a term in recurrence  │
├──────────────────────────────────────────────────────────────┤
│  STEP 3 — BASE CASES                                         │
│  What are the smallest known values?                         │
│  These are your starting points.                             │
├──────────────────────────────────────────────────────────────┤
│  STEP 4 — ITERATION ORDER + ANSWER                           │
│  Which direction do you fill the table?                      │
│  Usually left → right. What do you return?                   │
└──────────────────────────────────────────────────────────────┘
```

---

## 📘 Phase 1 Problems

---

### 1. Climbing Stairs 🟢

> [LeetCode #70](https://leetcode.com/problems/climbing-stairs/) — Easy

You can climb 1 or 2 steps at a time. How many distinct ways to reach step `n`?

#### 4-Step Breakdown

| Step | Answer |
|---|---|
| **State** | `dp[i]` = number of ways to reach step `i` |
| **Recurrence** | `dp[i] = dp[i-1] + dp[i-2]` |
| **Base Cases** | `dp[1] = 1`, `dp[2] = 2` |
| **Answer** | `return dp[n]` |

**Why this recurrence?**
To reach step `i`, your last jump was either **1 step** from `i-1` or **2 steps** from `i-2`.
Every way to reach `i-1` + every way to reach `i-2` = total ways to reach `i`.

#### Solution

```java
class Solution {
    public int climbStairs(int n) {
        if (n <= 2) return n;

        int[] dp = new int[n + 1];
        dp[1] = 1;
        dp[2] = 2;

        for (int i = 3; i <= n; i++) {
            dp[i] = dp[i-1] + dp[i-2];
        }
        return dp[n];
    }
}
```

#### Trace — n = 5
```
dp[1]=1 → dp[2]=2 → dp[3]=3 → dp[4]=5 → dp[5]=8
```

---

### 2. Min Cost Climbing Stairs 🟢

> [LeetCode #746](https://leetcode.com/problems/min-cost-climbing-stairs/) — Easy

`cost[i]` = cost to leave stair `i`. Can start at index 0 or 1. Reach past the last index.

#### 4-Step Breakdown

| Step | Answer |
|---|---|
| **State** | `dp[i]` = minimum cost to reach stair `i` |
| **Recurrence** | `dp[i] = min(dp[i-1] + cost[i-1], dp[i-2] + cost[i-2])` |
| **Base Cases** | `dp[0] = 0`, `dp[1] = 0` (start for free) |
| **Answer** | `return dp[n]` |

#### Solution

```java
class Solution {
    public int minCostClimbingStairs(int[] cost) {
        int n = cost.length;
        int[] dp = new int[n + 1];

        // dp[0] = dp[1] = 0 by default
        for (int i = 2; i <= n; i++) {
            dp[i] = Math.min(
                dp[i-1] + cost[i-1],
                dp[i-2] + cost[i-2]
            );
        }
        return dp[n];
    }
}
```

#### Trace — cost = [10, 15, 20]
```
dp[0]=0   dp[1]=0
dp[2] = min(0+15, 0+10) = 10
dp[3] = min(10+20, 0+15) = 15 ✅
```

---

### 3. House Robber 🟡

> [LeetCode #198](https://leetcode.com/problems/house-robber/) — Medium

Rob houses in a row. Cannot rob two adjacent houses. Maximize total money.

#### 4-Step Breakdown

| Step | Answer |
|---|---|
| **State** | `dp[i]` = max money robbing houses `0` to `i` |
| **Recurrence** | `dp[i] = max(dp[i-1], nums[i] + dp[i-2])` |
| **Base Cases** | `dp[0] = nums[0]`, `dp[1] = max(nums[0], nums[1])` |
| **Answer** | `return dp[n-1]` |

**Why this recurrence?**

At house `i` you make one decision:

```
Rob it  → gain nums[i], skip i-1 → nums[i] + dp[i-2]
Skip it → take best without it   → dp[i-1]
```

#### Solution

```java
class Solution {
    public int rob(int[] nums) {
        int n = nums.length;
        if (n == 1) return nums[0];

        int[] dp = new int[n];
        dp[0] = nums[0];
        dp[1] = Math.max(nums[0], nums[1]);

        for (int i = 2; i < n; i++) {
            dp[i] = Math.max(dp[i-1], nums[i] + dp[i-2]);
        }
        return dp[n-1];
    }
}
```

#### Trace — nums = [2, 7, 9, 3, 1]
```
dp[0]=2
dp[1]=max(2,7)=7
dp[2]=max(7, 9+2)=11
dp[3]=max(11, 3+7)=11
dp[4]=max(11, 1+11)=12 ✅
```

---

### 4. House Robber II 🟡

> [LeetCode #213](https://leetcode.com/problems/house-robber-ii/) — Medium

Same as House Robber but houses are arranged in a **circle** (first and last are adjacent).

#### 4-Step Breakdown

| Step | Answer |
|---|---|
| **State** | `dp[i]` = max money in the given range up to `i` |
| **Recurrence** | `dp[i] = max(dp[i-1], nums[i] + dp[i-2])` (same as Robber I) |
| **Base Cases** | `dp[start] = nums[start]`, `dp[start+1] = max(nums[start], nums[start+1])` |
| **Answer** | `max(robRange(0, n-2), robRange(1, n-1))` |

#### ❓ Common Question — Why split into two ranges?

> **Q:** Why do we exclude the first and last house?

**A:**

In a circle, house `0` and house `n-1` are **neighbours**. The original recurrence doesn't know this — it could pick both ends and give a wrong answer.

The key insight is:

> 💡 **We can never rob BOTH the first AND last house in any valid solution.**

So we cover all cases by running two independent linear problems:
- **Run 1:** houses `[0 .. n-2]` → last house excluded → house `0` is safe
- **Run 2:** houses `[1 .. n-1]` → first house excluded → house `n-1` is safe

Answer = `max(Run 1, Run 2)`

#### Visual

```
nums = [2, 3, 2]
        0  1  2   ← house 0 and house 2 ARE neighbours in a circle!

Run 1: [2, 3]     → max = 3  (house 2 excluded)
Run 2: [3, 2]     → max = 3  (house 0 excluded)
Answer = max(3, 3) = 3 ✅

Why not rob house 0 AND house 2 → total 4?
❌ They are neighbours in the circle — not allowed!
```

#### Solution

```java
class Solution {
    public int rob(int[] nums) {
        int n = nums.length;
        if (n == 1) return nums[0];
        if (n == 2) return Math.max(nums[0], nums[1]);

        return Math.max(
            robRange(nums, 0, n - 2),  // exclude last house
            robRange(nums, 1, n - 1)   // exclude first house
        );
    }

    private int robRange(int[] nums, int start, int end) {
        int prev2 = 0, prev1 = 0;
        for (int i = start; i <= end; i++) {
            int curr = Math.max(prev1, nums[i] + prev2);
            prev2 = prev1;
            prev1 = curr;
        }
        return prev1;
    }
}
```

---

### 5. Jump Game 🟡

> [LeetCode #55](https://leetcode.com/problems/jump-game/) — Medium

`nums[i]` is the max jump length from index `i`. Return `true` if you can reach the last index.

#### 4-Step Breakdown

| Step | Answer |
|---|---|
| **State** | `maxReach` = farthest index reachable so far (single variable, no array needed) |
| **Recurrence** | `maxReach = max(maxReach, i + nums[i])` |
| **Base Case** | `maxReach = 0` |
| **Answer** | At every `i`: if `i > maxReach` → `return false`. After loop → `return true` |

#### Solution

```java
class Solution {
    public boolean canJump(int[] nums) {
        int maxReach = 0;

        for (int i = 0; i < nums.length; i++) {
            if (i > maxReach) return false;           // stuck — can't reach i
            maxReach = Math.max(maxReach, i + nums[i]); // recurrence
        }
        return true;
    }
}
```

#### Trace — nums = [3, 2, 1, 0, 4]
```
i=0: 0 <= 0 ✅  maxReach = max(0, 0+3) = 3
i=1: 1 <= 3 ✅  maxReach = max(3, 1+2) = 3
i=2: 2 <= 3 ✅  maxReach = max(3, 2+1) = 3
i=3: 3 <= 3 ✅  maxReach = max(3, 3+0) = 3
i=4: 4 > 3  ❌  → return false ✅
```

---

### 6. Jump Game II 🟡

> [LeetCode #45](https://leetcode.com/problems/jump-game-ii/) — Medium

Find the **minimum number of jumps** to reach the last index. Guaranteed you can always reach the end.

#### 4-Step Breakdown

| Step | Answer |
|---|---|
| **State** | `dp[i]` = minimum jumps to reach index `i` |
| **Recurrence** | For every `j` where `j + nums[j] >= i`: `dp[i] = min(dp[i], dp[j] + 1)` |
| **Base Case** | `dp[0] = 0` |
| **Answer** | `return dp[n-1]` |

#### ❓ Common Question — Why `dp[j] + 1`?

> **Q:** Why is the recurrence `dp[j] + 1` and not just `+1`?

**A:**

| Part | Meaning |
|---|---|
| `dp[j]` | Minimum jumps it took to **reach** position `j` |
| `+ 1` | One more jump **from** `j` to reach `i` |
| `min(...)` | Multiple positions can reach `i` — pick the cheapest |

> 🗺️ **GPS analogy:** To reach city `i`, check every city `j` that has a road to `i`.
> Cost = cost to reach city `j` + 1 road. Pick the minimum.

```
Came from j=1 → dp[1] + 1 = 1 + 1 = 2
Came from j=3 → dp[3] + 1 = 2 + 1 = 3
dp[4] = min(2, 3) = 2 ✅
```

#### Solution

```java
class Solution {
    public int jump(int[] nums) {
        int n = nums.length;
        int[] dp = new int[n];
        Arrays.fill(dp, Integer.MAX_VALUE);
        dp[0] = 0;

        for (int i = 1; i < n; i++) {
            for (int j = 0; j < i; j++) {
                if (j + nums[j] >= i) {
                    dp[i] = Math.min(dp[i], dp[j] + 1);
                }
            }
        }
        return dp[n-1];
    }
}
```

#### Trace — nums = [2, 3, 1, 1, 4]
```
dp[0] = 0
dp[1]: j=0 → 0+2>=1 ✅ → dp[1] = min(∞, 0+1) = 1
dp[2]: j=0 → 0+2>=2 ✅ → dp[2] = min(∞, 0+1) = 1
dp[3]: j=1 → 1+3>=3 ✅ → dp[3] = min(∞, 1+1) = 2
dp[4]: j=1 → 1+3>=4 ✅ → dp[4] = min(∞, 1+1) = 2 ✅
```

---

### 7. Decode Ways 🟡

> [LeetCode #91](https://leetcode.com/problems/decode-ways/) — Medium

`A=1, B=2, ..., Z=26`. Count the number of ways to decode a digit string.

**Examples:**
```
"12"  → 2   (A B  or  L)
"226" → 3   (B B F  or  V F  or  B Z)
"06"  → 0   (invalid — leading zero)
```

#### 4-Step Breakdown

| Step | Answer |
|---|---|
| **State** | `dp[i]` = number of ways to decode the first `i` characters |
| **Recurrence** | Rule 1: if `s[i-1] != '0'` → `dp[i] += dp[i-1]`  ·  Rule 2: if `s[i-2..i-1]` is `10–26` → `dp[i] += dp[i-2]` |
| **Base Cases** | `dp[0] = 1` (empty string = 1 way)  ·  `dp[1] = 0` if `s[0]=='0'` else `1` |
| **Answer** | `return dp[n]` |

#### ❓ Common Question — Why `+= dp[i-1]` and not `+= 1`?

> **Q:** Why do we add `dp[i-1]` and not just `1`?

**A — walkthrough of `"226"`:**

```
Position 1 — "2":
  "2" alone → valid ✅
  → 1 way

Position 2 — "22":
  "2" alone  → valid → carries ALL 1 way from position 1
  "22" pair  → valid → carries ALL 1 way from position 0
  → 2 ways total

Position 3 — "226":
  "6" alone  → valid → carries ALL 2 ways from position 2
  "26" pair  → valid → carries ALL 1 way from position 1
  → 3 ways total ✅
```

> 💡 **Key insight:** Every decoding that worked up to `i-1` still works at `i`
> — just append this digit at the end.
> So we carry **ALL** previous ways forward, not just 1 new way.

> 🚪 **Room analogy:**
> ```
> Room 0 → Room 1 (1 path) → Room 2 (2 paths) → Room 3 (??)
>
> To reach Room 3:
>   Via Room 2 → brings ALL 2 paths
>   Via Room 1 → brings ALL 1 path
>   Total = 3 paths
> ```

**✅ Student independently traced `"12"`:**
```
dp[0] = 1
dp[1] = 1   (s[0]='1', not zero)
dp[2]: oneDigit=2 ✅  twoDigits=12 ✅ → dp[2] = dp[1] + dp[0] = 2 ✅
```

#### Solution

```java
class Solution {
    public int numDecodings(String s) {
        int n = s.length();
        int[] dp = new int[n + 1];

        dp[0] = 1;
        dp[1] = s.charAt(0) == '0' ? 0 : 1;

        for (int i = 2; i <= n; i++) {
            int oneDigit  = s.charAt(i-1) - '0';
            int twoDigits = Integer.parseInt(s.substring(i-2, i));

            if (oneDigit >= 1) {
                dp[i] += dp[i-1];                   // Rule 1
            }
            if (twoDigits >= 10 && twoDigits <= 26) {
                dp[i] += dp[i-2];                   // Rule 2
            }
        }
        return dp[n];
    }
}
```

#### Trace — "226"
```
dp[0]=1   dp[1]=1
i=2: oneDigit=2 ✅  twoDigits=22 ✅  →  dp[2] = 1+1 = 2
i=3: oneDigit=6 ✅  twoDigits=26 ✅  →  dp[3] = 2+1 = 3 ✅
```

---

## 📊 Phase 1 Pattern Summary

> All Phase 1 problems follow this shape:
> ```
> dp[i] = f( dp[i-1], dp[i-2], input[i] )
> ```
> The only difference is **what decision you are making at step `i`**.

| Problem | Last Decision at `i` | Recurrence |
|---|---|---|
| Fibonacci | Sum of previous two | `dp[i-1] + dp[i-2]` |
| Climbing Stairs | Came from `i-1` or `i-2` | `dp[i-1] + dp[i-2]` |
| Min Cost Stairs | Cheapest entry from `i-1` or `i-2` | `min(dp[i-1]+cost[i-1], dp[i-2]+cost[i-2])` |
| House Robber | Rob or skip house `i` | `max(dp[i-1], nums[i]+dp[i-2])` |
| Jump Game | Track max reachable index | `max(maxReach, i+nums[i])` |
| Jump Game II | Cheapest jump from any `j` reaching `i` | `min(dp[i], dp[j]+1)` |
| Decode Ways | Decode 1 digit or 2 digits ending at `i` | `dp[i-1]` and/or `dp[i-2]` conditionally |

---

## ✅ Phase 1 Completion Checklist

- [x] Climbing Stairs
- [x] Min Cost Climbing Stairs
- [x] House Robber
- [x] House Robber II
- [x] Jump Game
- [x] Jump Game II
- [x] Decode Ways

---

> ## 🚀 Next Up: Phase 2 — 2D Grid DP
> Problems: Unique Paths · Minimum Path Sum · Dungeon Game

────────────────────

---

## 📗 Phase 2 — 2D Grid DP

---

### From 1D to 2D — What Actually Changes?

In Phase 1, state was a **single index** along a line:
```
Each cell looked LEFT for its answer.
dp[i] depends on dp[i-1], dp[i-2]
```

In Phase 2, state is a **row and column** in a grid:
```
Each cell looks LEFT and ABOVE for its answer.
dp[i][j] depends on dp[i-1][j] and dp[i][j-1]
```

> ✅ The 4 Steps are **identical** — only the state shape changes.

#### 1D vs 2D Comparison

| | 1D DP | 2D DP |
|---|---|---|
| **State** | `dp[i]` | `dp[i][j]` |
| **Depends on** | `dp[i-1]`, `dp[i-2]` | `dp[i-1][j]` (above), `dp[i][j-1]` (left) |
| **Fill order** | Left → right | Top → bottom, left → right |
| **Base cases** | `dp[0]`, `dp[1]` | Entire first row + entire first column |

---

### Bottom-Up in 2D

```
Step 1 — Fill base cases (row 0 and col 0):

     col0  col1  col2
row0 [ 1 ] [ 1 ] [ 1 ]   ← only 1 way to reach top row cells
row1 [ 1 ] [ ? ] [ ? ]
row2 [ 1 ] [ ? ] [ ? ]   ← only 1 way to reach left col cells

Step 2 — Fill rest left→right, top→bottom:

     col0  col1  col2
row0 [ 1 ] [ 1 ] [ 1 ]
row1 [ 1 ] [ 2 ] [ 3 ]
row2 [ 1 ] [ 3 ] [ 6 ]
```

**Why left→right, top→bottom?**
`dp[i][j]` needs `dp[i-1][j]` (above) and `dp[i][j-1]` (left) — both already computed. ✅

---

### Top-Down in 2D

Start at the **answer cell**, recurse backwards, cache results.

```
solve(2,2)
  → solve(1,2) and solve(2,1)
       solve(1,1) needed by both → computed ONCE, cached ✅
```

#### Templates

**Bottom-Up:**
```java
int[][] dp = new int[m][n];
for (int j = 0; j < n; j++) dp[0][j] = baseValue;  // first row
for (int i = 0; i < m; i++) dp[i][0] = baseValue;  // first col
for (int i = 1; i < m; i++)
    for (int j = 1; j < n; j++)
        dp[i][j] = f(dp[i-1][j], dp[i][j-1]);
return dp[m-1][n-1];
```

**Top-Down:**
```java
int[][] memo;

int solve(int i, int j) {
    if (i == 0 || j == 0) return baseValue;
    if (memo[i][j] != -1) return memo[i][j];
    memo[i][j] = solve(i-1, j) + solve(i, j-1);
    return memo[i][j];
}
```

---

### 1. Unique Paths 🟡

> [LeetCode #62](https://leetcode.com/problems/unique-paths/) — Medium

Robot starts at top-left. Can only move **right** or **down**. Count unique paths to bottom-right.

#### 4-Step Breakdown

| Step | Answer |
|---|---|
| **State** | `dp[i][j]` = number of unique paths to reach `(i,j)` |
| **Recurrence** | `dp[i][j] = dp[i-1][j] + dp[i][j-1]` |
| **Base Cases** | `dp[0][j] = 1` (entire first row) · `dp[i][0] = 1` (entire first col) |
| **Answer** | `return dp[m-1][n-1]` |

**Why first row and col = 1?**
```
Top row  → robot can only go RIGHT → exactly 1 way to reach each cell
Left col → robot can only go DOWN  → exactly 1 way to reach each cell
```

#### ❓ Common Mistakes

```
❌ dp[i][j] = dp[i-1][j] + dp[j-1][i]   ← i and j swapped in second term
✅ dp[i][j] = dp[i-1][j] + dp[i][j-1]

❌ base case: only dp[0][0] = 1           ← incomplete
✅ base case: entire first row AND col = 1

❌ return dp[m][n]                         ← out of bounds
✅ return dp[m-1][n-1]
```

#### Solution — Bottom-Up

```java
class Solution {
    public int uniquePaths(int m, int n) {
        int[][] dp = new int[m][n];
        for (int j = 0; j < n; j++) dp[0][j] = 1;
        for (int i = 0; i < m; i++) dp[i][0] = 1;
        for (int i = 1; i < m; i++)
            for (int j = 1; j < n; j++)
                dp[i][j] = dp[i-1][j] + dp[i][j-1];
        return dp[m-1][n-1];
    }
}
```

#### Solution — Top-Down

```java
class Solution {
    int[][] memo;

    public int uniquePaths(int m, int n) {
        memo = new int[m][n];
        for (int[] row : memo) Arrays.fill(row, -1);
        return solve(m-1, n-1);
    }

    private int solve(int i, int j) {
        if (i == 0 || j == 0) return 1;
        if (memo[i][j] != -1) return memo[i][j];
        memo[i][j] = solve(i-1, j) + solve(i, j-1);
        return memo[i][j];
    }
}
```

#### Trace — m=3, n=3
```
     col0  col1  col2
row0 [ 1 ] [ 1 ] [ 1 ]
row1 [ 1 ] [ 2 ] [ 3 ]
row2 [ 1 ] [ 3 ] [ 6 ] ✅
```

---

### 2. Minimum Path Sum 🟡

> [LeetCode #64](https://leetcode.com/problems/minimum-path-sum/) — Medium

Grid of non-negative numbers. Find path from top-left to bottom-right with **minimum sum**. Can only move right or down.

#### 4-Step Breakdown

| Step | Answer |
|---|---|
| **State** | `dp[i][j]` = minimum cost to reach cell `(i,j)` |
| **Recurrence** | `dp[i][j] = min(dp[i-1][j], dp[i][j-1]) + grid[i][j]` |
| **Base Cases** | `dp[i][0]` = accumulate down · `dp[0][j]` = accumulate right |
| **Answer** | `return dp[m-1][n-1]` |

#### Unique Paths vs Min Path Sum

| | Unique Paths | Min Path Sum |
|---|---|---|
| **Operator** | Add both (count all paths) | Min of both + current cost |
| **Recurrence** | `dp[i-1][j] + dp[i][j-1]` | `min(dp[i-1][j], dp[i][j-1]) + grid[i][j]` |

#### ❓ Key Detail — Base Cases Must Accumulate

```
❌ dp[i][0] = grid[i][0]              ← just copying, ignores cost to get here
✅ dp[i][0] = dp[i-1][0] + grid[i][0] ← accumulate going down
✅ dp[0][j] = dp[0][j-1] + grid[0][j] ← accumulate going right
```

#### Solution — Bottom-Up

```java
class Solution {
    public int minPathSum(int[][] grid) {
        int m = grid.length, n = grid[0].length;
        int[][] dp = new int[m][n];
        dp[0][0] = grid[0][0];
        for (int i = 1; i < m; i++) dp[i][0] = dp[i-1][0] + grid[i][0];
        for (int j = 1; j < n; j++) dp[0][j] = dp[0][j-1] + grid[0][j];
        for (int i = 1; i < m; i++)
            for (int j = 1; j < n; j++)
                dp[i][j] = Math.min(dp[i-1][j], dp[i][j-1]) + grid[i][j];
        return dp[m-1][n-1];
    }
}
```

#### Solution — Top-Down

```java
class Solution {
    int[][] memo;
    int[][] grid;

    public int minPathSum(int[][] grid) {
        this.grid = grid;
        int m = grid.length, n = grid[0].length;
        memo = new int[m][n];
        for (int[] row : memo) Arrays.fill(row, -1);
        return solve(m-1, n-1);
    }

    private int solve(int i, int j) {
        if (i == 0 && j == 0) return grid[0][0];
        if (memo[i][j] != -1) return memo[i][j];
        if (i == 0)      memo[i][j] = grid[i][j] + solve(i, j-1);
        else if (j == 0) memo[i][j] = grid[i][j] + solve(i-1, j);
        else             memo[i][j] = grid[i][j] + Math.min(solve(i-1, j), solve(i, j-1));
        return memo[i][j];
    }
}
```

#### Trace — grid = [[1,3,1],[1,5,1],[4,2,1]]
```
     col0  col1  col2
row0 [ 1 ] [ 4 ] [ 5 ]
row1 [ 2 ] [ 7 ] [ 6 ]
row2 [ 6 ] [ 8 ] [ 7 ] ✅
```

---

### 3. Unique Paths II 🟡

> [LeetCode #63](https://leetcode.com/problems/unique-paths-ii/) — Medium

Same as Unique Paths but some cells have **obstacles** (`1` = obstacle, `0` = free).

#### 4-Step Breakdown

| Step | Answer |
|---|---|
| **State** | `dp[i][j]` = number of unique paths to reach `(i,j)` |
| **Recurrence** | if `grid[i][j]==1` → `dp[i][j]=0` · else → `dp[i][j] = dp[i-1][j] + dp[i][j-1]` |
| **Base Cases** | 1s along first row/col **until first obstacle** — then 0s for the rest |
| **Answer** | `return dp[m-1][n-1]` |

#### ❓ Key Detail — Obstacles in Base Cases

```
grid row 0 = [0, 0, 1, 0]
dp   row 0 = [1, 1, 0, 0]  ← obstacle blocks ALL cells after it

Once blocked, every cell after = 0
because there is NO way around it.
```

#### Solution

```java
class Solution {
    public int uniquePathsWithObstacles(int[][] grid) {
        int m = grid.length, n = grid[0].length;
        int[][] dp = new int[m][n];
        for (int i = 0; i < m; i++) {
            if (grid[i][0] == 1) break;
            dp[i][0] = 1;
        }
        for (int j = 0; j < n; j++) {
            if (grid[0][j] == 1) break;
            dp[0][j] = 1;
        }
        for (int i = 1; i < m; i++)
            for (int j = 1; j < n; j++)
                if (grid[i][j] != 1)
                    dp[i][j] = dp[i-1][j] + dp[i][j-1];
        return dp[m-1][n-1];
    }
}
```

#### Trace — grid = [[0,0,0],[0,1,0],[0,0,0]]
```
     col0  col1  col2
row0 [ 1 ] [ 1 ] [ 1 ]
row1 [ 1 ] [ 0 ] [ 1 ]   ← obstacle at (1,1)
row2 [ 1 ] [ 1 ] [ 2 ] ✅
```

---

### 4. Dungeon Game 🔴

> [LeetCode #174](https://leetcode.com/problems/dungeon-game/) — Hard

Knight starts at top-left, rescues princess at bottom-right.
Negative cells = lose health · Positive cells = gain health.
Knight must have **at least 1 health at all times**.
Find **minimum initial health** needed.

#### ⚠️ Why Forward DP Fails

> **Q:** Can't we define `dp[i][j]` = min health to reach `(i,j)` going forward?

**A:** No — here's exactly why:

```
At cell (0,0) you cannot know which path is better
without knowing what health you'll NEED in the future.

A path with high total sum might drop to 0 midway → invalid ❌
A path with lower total sum might never drop below 1 → valid ✅

Forward DP knows the PAST.
This problem requires knowing the FUTURE.
```

#### 💡 Key Insight — Go Backwards

> `dp[i][j]` = minimum health needed **entering** cell `(i,j)` to survive the rest of the journey.

Starting from the last cell and working backwards, at each cell you already know what health you'll need next — so every decision is fully informed.

#### ❓ Common Question — Why `max(1, ...)`?

> **Q:** Why do we take `max(1, ...)` in the formula?

**A:** The knight **dies if health reaches 0 or below** — even if the next cell gives +1000 health:

```
Cell gives +1000, next cell needs 3 health:
  math says: 3 - 1000 = -7  ← "need -7 health" — impossible!
  max(1, -7) = 1             ← just need to be alive ✅

Cell takes -5, next cell needs 3 health:
  math says: 3 - (-5) = 8   ← need 8 health
  max(1, 8) = 8              ✅
```

> 💡 `max(1, ...)` = the game rule: **you can never need less than 1 health to enter any cell.**

#### Forward vs Backward DP

| | Forward DP | Backward DP |
|---|---|---|
| **State** | min health to reach `(i,j)` | min health needed at `(i,j)` |
| **Knows** | the past ✅ | the future ✅ |
| **Works?** | ❌ | ✅ |
| **Direction** | top-left → bottom-right | bottom-right → top-left |

#### 4-Step Breakdown

| Step | Answer |
|---|---|
| **State** | `dp[i][j]` = min health needed entering `(i,j)` to survive |
| **Recurrence** | `dp[i][j] = max(1, min(dp[i+1][j], dp[i][j+1]) - grid[i][j])` |
| **Base Case** | `dp[m-1][n-1] = max(1, 1 - grid[m-1][n-1])` |
| **Iteration** | Bottom-right → top-left |
| **Answer** | `return dp[0][0]` |

#### Solution

```java
class Solution {
    public int calculateMinimumHP(int[][] grid) {
        int m = grid.length, n = grid[0].length;
        int[][] dp = new int[m][n];

        dp[m-1][n-1] = Math.max(1, 1 - grid[m-1][n-1]);

        for (int i = m-2; i >= 0; i--)
            dp[i][n-1] = Math.max(1, dp[i+1][n-1] - grid[i][n-1]);

        for (int j = n-2; j >= 0; j--)
            dp[m-1][j] = Math.max(1, dp[m-1][j+1] - grid[m-1][j]);

        for (int i = m-2; i >= 0; i--)
            for (int j = n-2; j >= 0; j--) {
                int best = Math.min(dp[i+1][j], dp[i][j+1]);
                dp[i][j] = Math.max(1, best - grid[i][j]);
            }
        return dp[0][0];
    }
}
```

#### Trace — grid = [[-2,-3,3],[-5,-10,1],[10,30,-5]]
```
     col0   col1   col2
row2 [ 1 ]  [ 1 ]  [ 6 ]   ← base cases
row1 [ 6 ]  [ 11]  [ 5 ]
row0 [ 7 ]  [ 5 ]  [ 2 ]   ← answer = dp[0][0] = 7 ✅
```

---

## 📊 Phase 2 Pattern Summary

> All 2D Grid DP problems follow: `dp[i][j] = f( dp[i-1][j], dp[i][j-1], grid[i][j] )`
> **Exception:** Dungeon Game goes **backwards** using `dp[i+1][j]` and `dp[i][j+1]`.

| Problem | Recurrence | Direction |
|---|---|---|
| Unique Paths | `dp[i-1][j] + dp[i][j-1]` | Top-left → bottom-right |
| Min Path Sum | `min(dp[i-1][j], dp[i][j-1]) + grid[i][j]` | Top-left → bottom-right |
| Unique Paths II | same + obstacle check | Top-left → bottom-right |
| Dungeon Game | `max(1, min(dp[i+1][j], dp[i][j+1]) - grid[i][j])` | **Bottom-right → top-left** |

---

## ✅ Phase 2 Completion Checklist

- [x] Unique Paths
- [x] Minimum Path Sum
- [x] Unique Paths II
- [x] Dungeon Game

---

> ## 🚀 Next Up: Phase 2 — Knapsack DP
> The most important DP pattern in interviews.
> Core question: **"For each item — do I take it or skip it?"**

────────────────────

---

## 📘 Phase 2 — Knapsack DP

---

### What Is Knapsack DP?

In Grid DP, there were **no choices** — you could only go right or down.

In Knapsack DP, at every item you make a **decision**:

> **"Do I take this item or skip it?"**

Every knapsack problem has:
- A **set of items**, each with a cost/value
- A **budget or target**
- A **choice at each item**: include it or exclude it

---

### 0/1 vs Unbounded

| | 0/1 Knapsack | Unbounded Knapsack |
|---|---|---|
| **Each item used** | Once | Unlimited times |
| **Loop direction** | Backwards | Forwards |

> Backwards = can't reuse same item. Forwards = can reuse same item.

---

### The State Shape

```
dp[j] = best answer achievable with budget/target j

At each item, ask:
  Skip it → dp[j] stays the same
  Take it → dp[j] = f(dp[j - cost]) + gain
```

---

### 1. Partition Equal Subset Sum 🟡

> [LeetCode #416](https://leetcode.com/problems/partition-equal-subset-sum/) — Medium

Given array of positive integers, can you split it into two subsets with **equal sum**?

```
[1, 5, 11, 5]  →  true   ([1,5,5] and [11])
[1, 2, 3, 5]   →  false
```

**Key insight:** If total sum is odd → impossible immediately. Otherwise, find subset summing to `total/2`.

#### ❓ Why odd sum is impossible?

```
You want TWO subsets with EQUAL sum.
If total = 11 → each half = 5.5 → impossible (integers only) ❌
If total = 10 → each half = 5  → possible ✅
```

#### 4-Step Breakdown

| Step | Answer |
|---|---|
| **State** | `dp[j]` = can we make sum `j` using items seen so far? |
| **Recurrence** | `dp[j] = dp[j] \|\| dp[j - nums[i]]` |
| **Base Cases** | `dp[0] = true` · all others `false` |
| **Answer** | `return dp[target]` where `target = sum/2` |

#### ❓ Why `||` operator?

```
dp[j] is a true/false question: "can we reach sum j?"

Skip item → dp[j] already true? keep it ✅
Take item → dp[j - nums[i]] true? then j is reachable ✅

Either being true is enough → OR (||)
```

#### Solution

```java
class Solution {
    public boolean canPartition(int[] nums) {
        int sum = 0;
        for (int x : nums) sum += x;
        if (sum % 2 != 0) return false;
        int target = sum / 2;
        boolean[] dp = new boolean[target + 1];
        dp[0] = true;
        for (int num : nums)
            for (int j = target; j >= num; j--)
                dp[j] = dp[j] || dp[j - num];
        return dp[target];
    }
}
```

#### Trace — `[1, 5, 11, 5]`, target = 11

```
Start:    [T, F, F, F, F, F, F, F, F, F, F, F]
After  1: [T, T, F, F, F, F, F, F, F, F, F, F]
After  5: [T, T, F, F, F, T, T, F, F, F, F, F]
After 11: [T, T, F, F, F, T, T, F, F, F, F, T] ✅
After  5: [T, T, F, F, F, T, T, F, F, F, T, T] ✅
```

`dp[11] = true` ✅

---

### 2. Target Sum 🟡

> [LeetCode #494](https://leetcode.com/problems/target-sum/) — Medium

Assign `+` or `-` to each number. **How many ways** can you reach the target?

```
nums = [1,1,1,1,1], target = 3  →  Answer = 5
```

#### Key Differences From Partition

| | Partition | Target Sum |
|---|---|---|
| **Question** | Can you reach target? | How many ways? |
| **dp type** | `boolean` | `int` |
| **Operator** | `\|\|` | `+` |
| **Skip items?** | Yes | No — must use every number |
| **Negative sums?** | No | Yes → offset trick |

#### ❓ Why `+` instead of `||`?

```
dp[j] = COUNT of ways to reach sum j

Every valid way contributes 1 more way → ADD them up
```

#### ❓ The Offset Trick — Why?

Java arrays can't have negative indices:
```
dp[-3]  ← ❌ crashes
```

Sums can range from `-total` to `+total`. So shift everything right by `total`:
```
actual sum -5  →  stored at index  -5 + total
actual sum  0  →  stored at index   0 + total
actual sum  5  →  stored at index   5 + total
```

> Think of it as sliding a number line so everything is non-negative.

#### 4-Step Breakdown

| Step | Answer |
|---|---|
| **State** | `dp[j]` = number of ways to reach sum `j` (with offset) |
| **Recurrence** | `dp[j] += dp[j - num]` (assign +) `+ dp[j + num]` (assign -) |
| **Base Cases** | `dp[total] = 1` (sum=0, stored at index total) |
| **Answer** | `return dp[target + total]` |

#### Solution

```java
class Solution {
    public int findTargetSumWays(int[] nums, int target) {
        int total = 0;
        for (int x : nums) total += x;
        if (target > total || target < -total) return 0;
        int size = 2 * total + 1;
        int[] dp = new int[size];
        dp[total] = 1;  // sum=0 at index total
        for (int num : nums) {
            int[] next = new int[size];
            for (int j = 0; j < size; j++) {
                if (dp[j] == 0) continue;
                next[j + num] += dp[j];  // assign +
                next[j - num] += dp[j];  // assign -
            }
            dp = next;
        }
        return dp[target + total];
    }
}
```

---

### 3. Ones and Zeroes 🟡

> [LeetCode #474](https://leetcode.com/problems/ones-and-zeroes/) — Medium

You have `m` zeros and `n` ones. Find the **largest subset** of binary strings you can form within budget.

```
strs = ["10","0001","111001","1","0"],  m=5, n=3
Answer = 4
```

#### Key Twist — Two Budgets

Classic 0/1 Knapsack has **one budget** (target sum).
This problem has **two budgets**: zeros and ones.

```
dp[j][k] = max strings pickable with j zeros and k ones budget
```

#### ❓ Why +1 in the recurrence?

```
dp[j][k] = count of strings picked.
Taking a string gains exactly 1 more string → +1
dp[j - zeros][k - ones] + 1  =  best with leftover budget + this string
```

#### ❓ Why loop backwards?

Forwards would let you reuse the same string multiple times:
```
String "0" costs 1 zero.
Forwards:  dp[1] = 1, dp[2] = dp[1]+1 = 2  ← "0" counted twice ❌
Backwards: dp[2] reads OLD dp[1]=0, dp[1] reads OLD dp[0]=0 ✅
```

#### ❓ Why stop at `zeros`/`ones` not 0?

If `j < zeros`, you can't afford this string — no point going further.

#### 4-Step Breakdown

| Step | Answer |
|---|---|
| **State** | `dp[j][k]` = max strings using at most `j` zeros and `k` ones |
| **Recurrence** | `dp[j][k] = max(dp[j][k], dp[j-zeros][k-ones] + 1)` |
| **Base Cases** | all zeros (0 strings with any budget initially) |
| **Answer** | `return dp[m][n]` |

#### Solution

```java
class Solution {
    public int findMaxForm(String[] strs, int m, int n) {
        int[][] dp = new int[m + 1][n + 1];
        for (String s : strs) {
            int zeros = 0, ones = 0;
            for (char c : s.toCharArray()) {
                if (c == '0') zeros++;
                else ones++;
            }
            for (int j = m; j >= zeros; j--)
                for (int k = n; k >= ones; k--)
                    dp[j][k] = Math.max(dp[j][k], dp[j - zeros][k - ones] + 1);
        }
        return dp[m][n];
    }
}
```

#### Trace — `["0","1","10"]`, m=1, n=1

```
Start:         k=0  k=1
         j=0 [  0    0  ]
         j=1 [  0    0  ]

After "0":     k=0  k=1
         j=0 [  0    0  ]
         j=1 [  1    1  ]

After "1":     k=0  k=1
         j=0 [  0    1  ]
         j=1 [  1    2  ] ✅

After "10": dp[1][1] stays 2 (taking "10" alone = 1, worse than 2)

Answer = dp[1][1] = 2 ✅
```

---

## 📊 0/1 Knapsack Pattern Summary

> Core idea: for each item — **take it or skip it**. Loop **backwards** to prevent reuse.

| Problem | dp type | Operator | Key Twist |
|---|---|---|---|
| Partition Equal Subset Sum | `boolean` | `\|\|` | odd sum → false immediately |
| Target Sum | `int` | `+` | offset trick for negative sums |
| Ones and Zeroes | `int[][]` | `max` | two budgets → 2D dp |

---

## ✅ Knapsack Completion Checklist

- [x] Partition Equal Subset Sum
- [x] Target Sum
- [x] Ones and Zeroes
- [ ] Coin Change (Unbounded)
- [ ] Coin Change II (Unbounded)

---

> ## 🚀 Next Up: Unbounded Knapsack
> Same idea — but you can use each item **unlimited times**.
> Key change: loop **forwards** instead of backwards.

────────────────────

---

## 🪙 Phase 2 — Unbounded Knapsack

---

### What Is Unbounded Knapsack?

Same as 0/1 Knapsack — but each item can be used **unlimited times**.

| | 0/1 Knapsack | Unbounded Knapsack |
|---|---|---|
| **Each item used** | Once | Unlimited times |
| **Loop direction** | Backwards | Forwards |
| **Why?** | Backwards prevents reuse | Forwards allows reuse |

---

### Why Forwards Allows Reuse

```
Coin = 1, amount = 3

Forwards:
j=1: dp[1] = dp[0] + 1 = 1   ← used coin 1 once
j=2: dp[2] = dp[1] + 1 = 2   ← dp[1] already updated → reused coin 1 ✅
j=3: dp[3] = dp[2] + 1 = 3   ← reused again ✅

Backwards would read OLD dp[1]=∞ → can't reuse ❌
```

---

### 1. Coin Change 🟡

> [LeetCode #322](https://leetcode.com/problems/coin-change/) — Medium

Find **minimum number of coins** to make amount. Each coin usable unlimited times.

```
coins = [1, 5, 10],  amount = 11  →  Answer = 2  (10+1)
```

#### ❓ Why `amount+1` as infinity?

```
Worst case: all 1s → exactly 'amount' coins needed
So amount+1 is safely impossible — avoids Integer.MAX_VALUE overflow
```

#### ❓ Why `dp[0] = 0`?

```
0 coins needed to make amount 0 (do nothing)
dp[0] acts as the seed — everything builds from it
```

#### 4-Step Breakdown

| Step | Answer |
|---|---|
| **State** | `dp[j]` = minimum coins to make amount `j` |
| **Recurrence** | `dp[j] = min(dp[j], dp[j - coin] + 1)` |
| **Base Cases** | `dp[0] = 0` · all others = `amount+1` (infinity) |
| **Answer** | `dp[amount] > amount ? -1 : dp[amount]` |

#### Solution

```java
class Solution {
    public int coinChange(int[] coins, int amount) {
        int[] dp = new int[amount + 1];
        Arrays.fill(dp, amount + 1);
        dp[0] = 0;
        for (int coin : coins)
            for (int j = coin; j <= amount; j++)
                dp[j] = Math.min(dp[j], dp[j - coin] + 1);
        return dp[amount] > amount ? -1 : dp[amount];
    }
}
```

#### Trace — `coins=[1,5,10]`, `amount=11`

```
After coin 1:  [0,1,2,3,4,5,6,7,8,9,10,11]
After coin 5:  [0,1,2,3,4,1,2,3,4,5, 2, 3]
After coin 10: [0,1,2,3,4,1,2,3,4,5, 1, 2] ✅

dp[11] = 2  (10 + 1) ✅
```

---

### 2. Coin Change II 🟡

> [LeetCode #518](https://leetcode.com/problems/coin-change-ii/) — Medium

Count the **number of ways** to make amount. Each coin usable unlimited times.

```
coins = [1, 2, 5],  amount = 5  →  Answer = 4
Ways: 5 | 2+2+1 | 2+1+1+1 | 1+1+1+1+1
```

#### Key Difference From Coin Change

| | Coin Change | Coin Change II |
|---|---|---|
| **Question** | minimum coins | how many ways |
| **Operator** | `min` | `+=` |
| **Base case** | `dp[0]=0`, rest `∞` | `dp[0]=1` |

#### ❓ Why `+=` not `=`?

```
Multiple coins contribute ways to the same amount:
coin 1 → dp[2] += dp[1] = 1 way   (1+1)
coin 2 → dp[2] += dp[0] = 1 way   (2)
total     dp[2] = 2 ways ✅

= would overwrite, losing previously found ways ❌
```

#### ❓ Why `dp[0] = 1`?

```
There is exactly 1 way to make amount 0 — use nothing.
This seeds all other counts correctly.
```

#### 4-Step Breakdown

| Step | Answer |
|---|---|
| **State** | `dp[j]` = number of ways to make amount `j` |
| **Recurrence** | `dp[j] += dp[j - coin]` |
| **Base Cases** | `dp[0] = 1` · all others `0` |
| **Answer** | `return dp[amount]` |

#### Solution

```java
class Solution {
    public int change(int amount, int[] coins) {
        int[] dp = new int[amount + 1];
        dp[0] = 1;
        for (int coin : coins)
            for (int j = coin; j <= amount; j++)
                dp[j] += dp[j - coin];
        return dp[amount];
    }
}
```

#### Trace — `coins=[1,2,5]`, `amount=5`

```
Start:        [1, 0, 0, 0, 0, 0]
After coin 1: [1, 1, 1, 1, 1, 1]
After coin 2: [1, 1, 2, 2, 3, 3]
After coin 5: [1, 1, 2, 2, 3, 4] ✅

dp[5] = 4 ✅
```

---

## 📊 Unbounded Knapsack Pattern Summary

| Problem | Operator | Base Case | Key Idea |
|---|---|---|---|
| Coin Change | `min` | `dp[0]=0`, rest `∞` | fewest coins |
| Coin Change II | `+=` | `dp[0]=1` | count all ways |

---

## ✅ Unbounded Knapsack Completion Checklist

- [x] Coin Change
- [x] Coin Change II

---

---

## 🔤 Phase 2 — LCS / Edit Distance

---

### What Is This Pattern?

All previous patterns had **one string or array**.
Now we have **two strings** and compare them character by character.

> Core question: **"How similar are these two strings?"**

---

### Why 2D DP For Two Strings?

#### Why can't we use 1D?

In 1D problems (Coin Change, House Robber), one thing changed — position or amount.

Here **two things change simultaneously**:
```
"abc" vs "ac"

After reading 'a' from s1 and 'a' from s2 → one state
After reading 'ab' from s1 and 'a' from s2 → different state
After reading 'a' from s1 and 'ac' from s2 → yet another state
```

> Two independent variables = two dimensions ✅

#### The State Shape

```
dp[i][j] = answer considering first i characters of s1
                              and first j characters of s2
```

This creates a 2D table:
- Rows = characters of s1 (+ empty string at row 0)
- Cols = characters of s2 (+ empty string at col 0)

#### The Key Decision At Every Cell

At `dp[i][j]` you look at `s1[i-1]` and `s2[j-1]`:

```
Do the characters MATCH?

YES → dp[i][j] builds on dp[i-1][j-1]  (both chars consumed)
NO  → dp[i][j] builds on some combination of:
        dp[i-1][j]    (skip char in s1)
        dp[i][j-1]    (skip char in s2)
        dp[i-1][j-1]  (replace — Edit Distance only)
```

#### Why Top-Left → Bottom-Right Fill Order?

```
dp[i][j] needs:
  dp[i-1][j-1]  ← above-left  ✅ already done
  dp[i-1][j]    ← above       ✅ already done
  dp[i][j-1]    ← left        ✅ already done
```

All dependencies already filled when we reach `dp[i][j]`. ✅

#### Why Does Match/No-Match Work?

```
MATCH case:
  The matched characters WILL be in the answer.
  Problem reduces to: solve(i-1, j-1) + benefit

NO MATCH case:
  At least one character is NOT contributing.
  Try skipping each one, take the better result.
  We never throw away a valid answer → guaranteed optimal ✅
```

---

### 1. Longest Common Subsequence (LCS) 🟡

> [LeetCode #1143](https://leetcode.com/problems/longest-common-subsequence/) — Medium

Find the **length of the longest common subsequence** of two strings.

```
s1 = "abcde",  s2 = "ace"
LCS = "ace" → length 3
```

> **Subsequence** = characters in order but NOT necessarily adjacent.
> `ace` appears in `abcde`: a → b → **c** → d → **e** ✅

#### 4-Step Breakdown

| Step | Answer |
|---|---|
| **State** | `dp[i][j]` = LCS length of first `i` chars of s1 and first `j` chars of s2 |
| **Recurrence** | match → `dp[i-1][j-1] + 1` · no match → `max(dp[i-1][j], dp[i][j-1])` |
| **Base Cases** | `dp[0][j] = 0` · `dp[i][0] = 0` (empty string has LCS 0) |
| **Answer** | `return dp[m][n]` |

#### ❓ Why Two Separate Cases?

```
MATCH → both chars consumed together → look diagonally back + 1
NO MATCH → one char is useless → skip it, take the better option

Can't combine:
  If chars match, dp[i-1][j-1]+1 ≥ max(dp[i-1][j], dp[i][j-1]) always
  If chars don't match, dp[i-1][j-1]+1 would be WRONG (didn't match!)
```

#### Solution

```java
class Solution {
    public int longestCommonSubsequence(String s1, String s2) {
        int m = s1.length(), n = s2.length();
        int[][] dp = new int[m + 1][n + 1];

        for (int i = 1; i <= m; i++)
            for (int j = 1; j <= n; j++)
                if (s1.charAt(i-1) == s2.charAt(j-1))
                    dp[i][j] = dp[i-1][j-1] + 1;
                else
                    dp[i][j] = Math.max(dp[i-1][j], dp[i][j-1]);

        return dp[m][n];
    }
}
```

#### Trace — `s1="abcde"`, `s2="ace"`

```
     ""   a    c    e
""  [ 0   0    0    0 ]
a   [ 0   1    1    1 ]
b   [ 0   1    1    1 ]
c   [ 0   1    2    2 ]
d   [ 0   1    2    2 ]
e   [ 0   1    2    3 ] ✅

(a,a) match → dp[1][1] = dp[0][0] + 1 = 1
(c,c) match → dp[3][2] = dp[2][1] + 1 = 2
(e,e) match → dp[5][3] = dp[4][2] + 1 = 3 ✅
```

---

### 2. Edit Distance 🔴

> [LeetCode #72](https://leetcode.com/problems/edit-distance/) — Hard

Find the **minimum number of operations** to convert s1 into s2.

Allowed operations: **Insert · Delete · Replace** (each costs 1)

```
s1 = "horse",  s2 = "ros"

horse → rorse  (replace h→r)
rorse → rose   (delete r)
rose  → ros    (delete e)

Answer = 3
```

#### ❓ Why Match Costs 0?

```
If s1[i] == s2[j], the characters are already equal.
No operation needed → just inherit dp[i-1][j-1], no extra cost.
```

#### ❓ Why 3 Options On Mismatch?

At `dp[i][j]` when `s1[i] ≠ s2[j]`, you have exactly 3 fixes:

```
DELETE s1[i]:
  Remove this char from s1, solve dp[i-1][j] + 1

INSERT s2[j] into s1:
  We've matched s2[j], still need to convert s1[i] into s2[j-1]
  → dp[i][j-1] + 1

REPLACE s1[i] with s2[j]:
  Both last chars now match, reduces to dp[i-1][j-1] + 1

Take minimum of all three — pick cheapest operation.
```

#### ❓ Why Base Cases dp[i][0]=i and dp[0][j]=j?

```
dp[i][0] = convert first i chars of s1 into EMPTY string
         = DELETE all i characters = i operations

dp[0][j] = convert EMPTY string into first j chars of s2
         = INSERT all j characters = j operations

Example:
dp[3][0] = 3   "abc" → "" = delete a, b, c
dp[0][3] = 3   "" → "abc" = insert a, b, c
```

#### 4-Step Breakdown

| Step | Answer |
|---|---|
| **State** | `dp[i][j]` = min operations to convert first `i` chars of s1 to first `j` chars of s2 |
| **Recurrence** | match → `dp[i-1][j-1]` · no match → `1 + min(dp[i-1][j], dp[i][j-1], dp[i-1][j-1])` |
| **Base Cases** | `dp[i][0] = i` · `dp[0][j] = j` |
| **Answer** | `return dp[m][n]` |

#### Solution

```java
class Solution {
    public int minDistance(String s1, String s2) {
        int m = s1.length(), n = s2.length();
        int[][] dp = new int[m + 1][n + 1];

        for (int i = 0; i <= m; i++) dp[i][0] = i;
        for (int j = 0; j <= n; j++) dp[0][j] = j;

        for (int i = 1; i <= m; i++)
            for (int j = 1; j <= n; j++)
                if (s1.charAt(i-1) == s2.charAt(j-1))
                    dp[i][j] = dp[i-1][j-1];
                else
                    dp[i][j] = 1 + Math.min(dp[i-1][j-1],
                                   Math.min(dp[i-1][j],
                                            dp[i][j-1]));

        return dp[m][n];
    }
}
```

#### Trace — `s1="horse"`, `s2="ros"`

```
      ""   r    o    s
""  [  0   1    2    3 ]
h   [  1   1    2    3 ]
o   [  2   2    1    2 ]
r   [  3   2    2    2 ]
s   [  4   3    3    2 ]
e   [  5   4    4    3 ] ✅

Key cells:
(o,o) match  → dp[2][2] = dp[1][1] = 1   (free!)
(r,r) match  → dp[3][1] = dp[2][0] = 2   (free!)
(s,s) match  → dp[4][3] = dp[3][2] = 2   (free!)
(e,s) no match → 1 + min(2, 3, 2) = 3    ✅
```

---

### 3. Longest Common Substring 🟡

> Classic interview problem — foundation for many string problems.

#### ❓ Subsequence vs Substring

```
s1 = "abcde",  s2 = "abce"

Subsequence: characters in ORDER, gaps allowed
  LCS = "abce" → length 4  (skip 'd' from s1) ✅

Substring: characters must be ADJACENT and continuous
  Longest Common Substring = "abc" → length 3
  ("abce" fails — 'e' not adjacent to 'c' in s1) ❌
```

#### What Changes From LCS?

```
LCS (no match):        dp[i][j] = max(dp[i-1][j], dp[i][j-1])
                       ↑ carry forward best seen so far

Substring (no match):  dp[i][j] = 0
                       ↑ reset! substring must be continuous
```

#### ❓ Why Answer = Max In Table, Not dp[m][n]?

```
The longest substring can END anywhere — not necessarily at last chars.

s1 = "abcx",  s2 = "abcy"
dp[4][4] = 0  (x≠y → reset)
dp[3][3] = 3  ("abc") ← real answer is here ✅
```

#### 4-Step Breakdown

| Step | Answer |
|---|---|
| **State** | `dp[i][j]` = length of common substring **ending** at s1[i] and s2[j] |
| **Recurrence** | match → `dp[i-1][j-1] + 1` · no match → `0` |
| **Base Cases** | all zeros by default |
| **Answer** | `max value seen anywhere in table` |

#### Solution

```java
int longestCommonSubstring(String s1, String s2) {
    int m = s1.length(), n = s2.length();
    int[][] dp = new int[m + 1][n + 1];
    int max = 0;

    for (int i = 1; i <= m; i++)
        for (int j = 1; j <= n; j++) {
            if (s1.charAt(i-1) == s2.charAt(j-1))
                dp[i][j] = dp[i-1][j-1] + 1;
            else
                dp[i][j] = 0;
            max = Math.max(max, dp[i][j]);
        }

    return max;
}
```

#### Trace — `s1="abcx"`, `s2="abcy"`

```
     ""   a    b    c    y
""  [ 0   0    0    0    0 ]
a   [ 0   1    0    0    0 ]
b   [ 0   0    2    0    0 ]
c   [ 0   0    0    3    0 ]
x   [ 0   0    0    0    0 ] ← reset (x≠y)

max seen = 3 → "abc" ✅
```

---

### 4. Delete Operations for Two Strings 🟡

> [LeetCode #583](https://leetcode.com/problems/delete-operations-for-two-strings/) — Medium

Find the **minimum deletions** to make two strings equal.

```
s1 = "sea",  s2 = "eat"
Answer = 2   (delete 's' from s1, delete 't' from s2 → both = "ea")
```

#### ❓ Key Insight — Reduce to LCS

```
Characters you KEEP must be the same in both strings.
Characters you keep = the Longest Common Subsequence.
Everything else gets deleted.

s1 = "sea" (length 3)
s2 = "eat" (length 3)
LCS = "ea" (length 2)

Deletions from s1 = 3 - 2 = 1  (delete 's')
Deletions from s2 = 3 - 2 = 1  (delete 't')
Total = 2 ✅

Formula: (m - LCS) + (n - LCS)
```

#### Solution

```java
class Solution {
    public int minDistance(String s1, String s2) {
        int m = s1.length(), n = s2.length();
        int[][] dp = new int[m + 1][n + 1];

        for (int i = 1; i <= m; i++)
            for (int j = 1; j <= n; j++)
                if (s1.charAt(i-1) == s2.charAt(j-1))
                    dp[i][j] = dp[i-1][j-1] + 1;
                else
                    dp[i][j] = Math.max(dp[i-1][j], dp[i][j-1]);

        int lcs = dp[m][n];
        return (m - lcs) + (n - lcs);
    }
}
```

#### Trace — `s1="sea"`, `s2="eat"`

```
     ""   e    a    t
""  [ 0   0    0    0 ]
s   [ 0   0    0    0 ]
e   [ 0   1    1    1 ]
a   [ 0   1    2    2 ]

lcs = 2
deletions = (3-2) + (3-2) = 2 ✅
```

---

## 📊 LCS Pattern Summary

| Problem | Match | No Match | Answer |
|---|---|---|---|
| LCS | `dp[i-1][j-1] + 1` | `max(dp[i-1][j], dp[i][j-1])` | `dp[m][n]` |
| Edit Distance | `dp[i-1][j-1]` (free) | `1 + min(all three)` | `dp[m][n]` |
| Longest Common Substring | `dp[i-1][j-1] + 1` | `0` (reset) | `max in table` |
| Delete Operations | LCS recurrence | LCS recurrence | `(m-lcs)+(n-lcs)` |

---

## ✅ LCS / Edit Distance Completion Checklist

- [x] Longest Common Subsequence
- [x] Edit Distance
- [x] Longest Common Substring
- [x] Delete Operations for Two Strings


---

## 🎯 Phase 2 — Interval DP

---

### What Is Interval DP?

All previous patterns moved in **one direction** — left to right, top to bottom.

Interval DP solves problems on **ranges** `[i,j]` by splitting them into smaller ranges.

> Core question: **"Where do I split this interval?"**

---

### Why Do We Need A New Pattern?

In all previous patterns, subproblems were **prefixes**:
```
dp[i]    = answer for first i elements
dp[i][j] = answer for first i chars of s1 and first j chars of s2
```

Some problems don't care about prefixes — they care about **arbitrary ranges**:
```
"What's the best way to handle elements 3 to 7?"
"What's the best way to handle elements 2 to 9?"
```

These can't be solved with prefix DP because the answer for `[3,7]` comes from splitting `[3,7]` — not from `[0,6]`.

---

### The Core Idea

```
dp[i][j] = best answer for range [i,j]

Try every split point k between i and j:
  dp[i][j] = best of all splits
            = best( dp[i][k] + dp[k+1][j] + cost(i,k,j) )
```

---

### Why Fill By Length Not Row By Row?

`dp[i][j]` needs **smaller ranges** already solved.

**Row by row fails:**
```
i=0: dp[0][0], dp[0][1], dp[0][2], dp[0][3]

When computing dp[0][3], you need:
  dp[0][0] + dp[1][3]  ← dp[1][3] NOT computed yet! ❌
  dp[0][1] + dp[2][3]  ← dp[2][3] NOT computed yet! ❌
```

**Length by length works:**
```
Length 1: dp[0][0], dp[1][1], dp[2][2], dp[3][3]
Length 2: dp[0][1], dp[1][2], dp[2][3]
Length 3: dp[0][2], dp[1][3]
Length 4: dp[0][3]  ← all smaller ranges already done ✅
```

> Fill smaller ranges first → all dependencies guaranteed ready.

---

### Why Can't We Use 1D DP?

1D DP only represents **prefixes** — one dimension. It can't store both the start AND end of an arbitrary range:

```
dp[i] can't express "best answer for range [2,5]"
dp[i][j] can ✅
```

---

### The Template

```java
for (int len = 2; len <= n; len++) {          // increasing length
    for (int i = 1; i <= n - len + 1; i++) {  // start of range
        int j = i + len - 1;                   // end of range
        dp[i][j] = worst_value;
        for (int k = i; k < j; k++) {          // try every split
            dp[i][j] = best(dp[i][j], dp[i][k] + dp[k+1][j] + cost(i,k,j));
        }
    }
}
return dp[1][n];
```

**Understanding each loop:**
```
len    → current range length (2 to n)
i      → start of range (1 to n-len+1, stops early to prevent out of bounds)
j      → end of range = i + len - 1
k      → split point, tries every position in [i,j]
```

---

### 1. Burst Balloons 🔴

> [LeetCode #312](https://leetcode.com/problems/burst-balloons/) — Hard

Burst balloon `i` to get `nums[i-1] × nums[i] × nums[i+1]` coins.
Burst all balloons for **maximum coins**.

```
nums = [3,1,5,8]
Burst 1→15, Burst 5→120, Burst 3→24, Burst 8→8
Total = 167
```

#### ❓ Why Think "Last Burst" Not "First Burst"?

**First burst** — neighbours keep changing:
```
Burst k first:
  Left neighbour = nums[k-1]  → gets burst later → changes ❌
  Right neighbour = nums[k+1] → gets burst later → changes ❌
  Can't predict what neighbours will be ❌
```

**Last burst** — neighbours are fixed:
```
Burst k last in [i,j]:
  Everything inside [i,k-1] and [k+1,j] already gone
  Left neighbour = nums[i-1]  (range boundary, never changes) ✅
  Right neighbour = nums[j+1] (range boundary, never changes) ✅
```

> "Last burst" makes subproblems **independent and predictable**. ✅

#### ❓ Why Pad With 1s?

```
Edge balloons have no left/right neighbour.
Padding with 1 means: multiplying by 1 = no effect.
Simplifies code — no special edge case handling needed.
```

#### 4-Step Breakdown

| Step | Answer |
|---|---|
| **State** | `dp[i][j]` = max coins bursting all balloons in range `[i,j]` |
| **Recurrence** | `dp[i][j] = max(dp[i][k-1] + dp[k+1][j] + arr[i-1]*arr[k]*arr[j+1])` |
| **Base Cases** | all zeros (single balloon handled by recurrence) |
| **Answer** | `return dp[1][n]` |

#### Solution

```java
class Solution {
    public int maxCoins(int[] nums) {
        int n = nums.length;
        int[] arr = new int[n + 2];
        arr[0] = 1; arr[n+1] = 1;
        for (int i = 0; i < n; i++) arr[i+1] = nums[i];

        int[][] dp = new int[n + 2][n + 2];

        for (int len = 1; len <= n; len++) {
            for (int i = 1; i <= n - len + 1; i++) {
                int j = i + len - 1;
                for (int k = i; k <= j; k++) {
                    int coins = arr[i-1] * arr[k] * arr[j+1];
                    dp[i][j] = Math.max(dp[i][j],
                                dp[i][k-1] + dp[k+1][j] + coins);
                }
            }
        }
        return dp[1][n];
    }
}
```

#### Every Line Explained

```
arr[i-1]              → left boundary of current range
arr[k]                → balloon k (burst last)
arr[j+1]              → right boundary of current range
dp[i][k-1]            → best coins from left subrange [i, k-1]
dp[k+1][j]            → best coins from right subrange [k+1, j]
dp[i][k-1]+dp[k+1][j]+coins → total if k is burst last
Math.max(...)         → keep best split found so far
```

---

### 2. Matrix Chain Multiplication 🟡

> Classic interview problem.

Multiplying matrices in different orders gives different costs. Find **minimum cost**.

```
A(10×30), B(30×5), C(5×60)

(A×B)×C = 1500 + 3000 = 4500  ✅
A×(B×C) = 9000 + 18000 = 27000 ❌
```

#### Input Format

```
dims = [10, 30, 5, 60]
Matrix i has dimensions dims[i-1] × dims[i]
```

#### ❓ Why Is This Interval DP?

```
Multiplying matrices i to j = split at k:
  [i...k] × [k+1...j]
  Cost = cost of left + cost of right + cost of combining
       = dp[i][k] + dp[k+1][j] + dims[i-1]*dims[k]*dims[j]
```

#### 4-Step Breakdown

| Step | Answer |
|---|---|
| **State** | `dp[i][j]` = min cost to multiply matrices `i` to `j` |
| **Recurrence** | `dp[i][j] = min(dp[i][k] + dp[k+1][j] + dims[i-1]*dims[k]*dims[j])` |
| **Base Cases** | `dp[i][i] = 0` (single matrix costs nothing) |
| **Answer** | `return dp[1][n]` |

#### Solution

```java
int matrixChain(int[] dims) {
    int n = dims.length - 1;
    int[][] dp = new int[n + 1][n + 1];

    for (int len = 2; len <= n; len++) {
        for (int i = 1; i <= n - len + 1; i++) {
            int j = i + len - 1;
            dp[i][j] = Integer.MAX_VALUE;
            for (int k = i; k < j; k++) {
                int cost = dp[i][k] + dp[k+1][j]
                         + dims[i-1] * dims[k] * dims[j];
                dp[i][j] = Math.min(dp[i][j], cost);
            }
        }
    }
    return dp[1][n];
}
```

#### Trace — `dims=[2,3,4,5]`

```
Length 1: dp[1][1]=0, dp[2][2]=0, dp[3][3]=0

Length 2:
dp[1][2]: k=1 → 0+0+2×3×4=24
dp[2][3]: k=2 → 0+0+3×4×5=60

Length 3:
dp[1][3]: k=1 → 0+60+2×3×5=90
          k=2 → 24+0+2×4×5=64
          min = 64 ✅
```

---

### 3. Palindrome Partitioning II 🔴

> [LeetCode #132](https://leetcode.com/problems/palindrome-partitioning-ii/) — Hard

Find **minimum cuts** so every part is a palindrome.

```
s = "aab"  →  "aa|b"  →  1 cut ✅
```

#### Two-Part Solution

**Part 1** — precompute palindromes:
```
isPalin[i][j] = true if s[i..j] is a palindrome
```

**Part 2** — minimum cuts:
```
dp[i] = minimum cuts for s[0..i]
```

#### ❓ Why Precompute Palindromes?

We check "is s[j..i] a palindrome?" thousands of times during Part 2.
Precomputing once is far faster than rechecking every time.

#### ❓ How isPalin Works

```
s[i..j] is palindrome if:
  outer chars match: s[i] == s[j]
  AND inner part: isPalin[i+1][j-1]

Special: length 1 or 2 → no inner to check (j-i <= 2)
Fill i backwards because isPalin[i][j] needs isPalin[i+1][j-1]
```

#### ❓ How dp[i] Works

```
At position i, try every possible last piece s[j..i]:
  If isPalin[j][i]:
    If j==0: dp[i]=0 (whole s[0..i] is palindrome)
    Else:    dp[i] = min(dp[i], dp[j-1]+1)

dp[j-1] = cuts for everything before j
+1      = one cut before j
```

#### 4-Step Breakdown

| Step | Answer |
|---|---|
| **State** | `dp[i]` = min cuts for `s[0..i]` |
| **Recurrence** | if `isPalin[j][i]`: `dp[i] = min(dp[i], dp[j-1]+1)` |
| **Base Cases** | `dp[i]=0` if `isPalin[0][i]` (whole prefix is palindrome) |
| **Answer** | `return dp[n-1]` |

#### Solution

```java
class Solution {
    public int minCut(String s) {
        int n = s.length();

        // Part 1: precompute palindromes
        boolean[][] isPalin = new boolean[n][n];
        for (int i = n-1; i >= 0; i--)
            for (int j = i; j < n; j++)
                if (s.charAt(i) == s.charAt(j) && (j-i <= 2 || isPalin[i+1][j-1]))
                    isPalin[i][j] = true;

        // Part 2: minimum cuts
        int[] dp = new int[n];
        for (int i = 0; i < n; i++) {
            if (isPalin[0][i]) {
                dp[i] = 0;
            } else {
                dp[i] = Integer.MAX_VALUE;
                for (int j = 1; j <= i; j++)
                    if (isPalin[j][i])
                        dp[i] = Math.min(dp[i], dp[j-1] + 1);
            }
        }
        return dp[n-1];
    }
}
```

#### Trace — `s="aab"`

```
isPalin:
  [0][0]=T  [1][1]=T  [2][2]=T
  [0][1]=T  [1][2]=F
  [0][2]=F

dp:
  i=0: isPalin[0][0]=T → dp[0]=0
  i=1: isPalin[0][1]=T → dp[1]=0
  i=2: isPalin[0][2]=F → try splits
    j=2: isPalin[2][2]=T → dp[1]+1=1
  dp[2] = 1 ✅
```

---

## 📊 Interval DP Pattern Summary

> Fill by **increasing length**. At each range `[i,j]`, try every split point `k`.

| Problem | Split Cost | Goal | Answer |
|---|---|---|---|
| Burst Balloons | `arr[i-1]*arr[k]*arr[j+1]` | `max` | `dp[1][n]` |
| Matrix Chain | `dims[i-1]*dims[k]*dims[j]` | `min` | `dp[1][n]` |
| Palindrome Partition | palindrome check | `min cuts` | `dp[n-1]` |

---

## ✅ Interval DP Completion Checklist

- [x] Burst Balloons
- [x] Matrix Chain Multiplication
- [x] Palindrome Partitioning II

---

> ## 🚀 Next Up: State Machine DP
> Model problems as states with transitions between them.
> Core question: **"What state am I in, and how do I transition?"**

────────────────────
---

## 🤖 Phase 3 — State Machine DP

---

### What Is State Machine DP?

In all previous patterns, state was a **position** (index, range, budget).

In State Machine DP, state represents a **condition you're in**:

```
"Am I currently holding a stock or not?"
"Am I in a cooldown period?"
"How many transactions have I used?"
```

At each step you **transition** between states based on a decision.

---

### What Is A State Machine?

A state machine has:
- A set of **states** (conditions you can be in)
- **Transitions** between states (decisions you make)
- A **value** for each transition

```
Simple example — stock trading:

States:
  EMPTY   = don't own a stock
  HOLDING = currently own a stock

Transitions:
  EMPTY   → buy  → HOLDING   (pay stock price)
  HOLDING → sell → EMPTY     (gain stock price)
  EMPTY   → rest → EMPTY     (do nothing)
  HOLDING → rest → HOLDING   (do nothing)
```

---

### Why Can't We Use Previous Patterns?

Previous 1D DP: `dp[i]` = one answer per position.

Here, **multiple situations can exist at the same position**:

```
On day 5, you could be:
  - holding a stock  → different profit potential
  - not holding      → different profit potential

These are DIFFERENT states with DIFFERENT values.
dp[i] alone can't capture both → need dp[i][state] ✅
```

---

### The State Shape

```
dp[i][state] = best profit at day i, being in 'state'

At each day, for each state, ask:
"How did I get into this state? What's the best way?"
```

---

### 1. Best Time to Buy and Sell Stock II 🟡

> [LeetCode #122](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-ii/) — Medium

Prices given day by day. **Unlimited transactions**. Max profit?

```
prices = [7,1,5,3,6,4]
Buy day 2 (price 1), sell day 3 (price 5) → +4
Buy day 4 (price 3), sell day 5 (price 6) → +3
Total = 7 ✅
```

#### States

```
State 0: EMPTY   = not holding a stock
State 1: HOLDING = currently holding a stock
```

#### Transitions

```
EMPTY today ← sold yesterday:    dp[i][0] = dp[i-1][1] + prices[i]
EMPTY today ← rested yesterday:  dp[i][0] = dp[i-1][0]

HOLDING today ← bought today:    dp[i][1] = dp[i-1][0] - prices[i]
HOLDING today ← rested:          dp[i][1] = dp[i-1][1]

Combined:
dp[i][0] = max(dp[i-1][0], dp[i-1][1] + prices[i])
dp[i][1] = max(dp[i-1][1], dp[i-1][0] - prices[i])
```

#### ❓ Why `dp[0][1] = -prices[0]` not 0?

```
Holding on day 0 means you BOUGHT on day 0 → paid prices[0]
Profit = -prices[0]  (negative because you spent money)
```

#### ❓ Why return `dp[n-1][0]` not `dp[n-1][1]`?

```
Ending while HOLDING = unsold stock = no profit realised ❌
Always end in EMPTY state to have realised all profit ✅
```

#### 4-Step Breakdown

| Step | Answer |
|---|---|
| **State** | `dp[i][0]` = max profit at day `i` not holding · `dp[i][1]` = holding |
| **Recurrence** | `dp[i][0]=max(dp[i-1][0], dp[i-1][1]+prices[i])` · `dp[i][1]=max(dp[i-1][1], dp[i-1][0]-prices[i])` |
| **Base Cases** | `dp[0][0]=0` · `dp[0][1]=-prices[0]` |
| **Answer** | `return dp[n-1][0]` |

#### Solution

```java
class Solution {
    public int maxProfit(int[] prices) {
        int n = prices.length;
        int[][] dp = new int[n][2];
        dp[0][0] = 0;
        dp[0][1] = -prices[0];
        for (int i = 1; i < n; i++) {
            dp[i][0] = Math.max(dp[i-1][0], dp[i-1][1] + prices[i]);
            dp[i][1] = Math.max(dp[i-1][1], dp[i-1][0] - prices[i]);
        }
        return dp[n-1][0];
    }
}
```

#### Trace — `prices=[7,1,5,3,6,4]`

```
        EMPTY  HOLDING
i=0  [   0      -7   ]
i=1  [   0      -1   ]
i=2  [   4      -1   ]
i=3  [   4       1   ]
i=4  [   7       1   ]
i=5  [   7       3   ]

dp[5][0] = 7 ✅
```

---

### 2. Best Time to Buy and Sell Stock III 🔴

> [LeetCode #123](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-iii/) — Hard

At most **2 transactions**.

```
prices = [3,3,5,0,0,3,1,4]
Answer = 6
```

#### What Changes From Stock II?

Need to track **how many transactions used** — adds more states:

```
State 0: EMPTY,   0 transactions used
State 1: HOLDING, transaction 1 open
State 2: EMPTY,   transaction 1 completed
State 3: HOLDING, transaction 2 open
State 4: EMPTY,   transaction 2 completed
```

#### ❓ Why return `dp[n-1][4]` not `dp[n-1][0]`?

```
State 4 already captures best of 1 OR 2 transactions:
  If second transaction never used, dp[i][4] accumulates
  whatever dp[i][2] built → captures 1 transaction profit too ✅
```

#### Solution

```java
class Solution {
    public int maxProfit(int[] prices) {
        int n = prices.length;
        int[][] dp = new int[n][5];
        dp[0][0] = 0;
        dp[0][1] = -prices[0];
        dp[0][2] = 0;
        dp[0][3] = -prices[0];
        dp[0][4] = 0;
        for (int i = 1; i < n; i++) {
            dp[i][0] = dp[i-1][0];
            dp[i][1] = Math.max(dp[i-1][1], dp[i-1][0] - prices[i]);
            dp[i][2] = Math.max(dp[i-1][2], dp[i-1][1] + prices[i]);
            dp[i][3] = Math.max(dp[i-1][3], dp[i-1][2] - prices[i]);
            dp[i][4] = Math.max(dp[i-1][4], dp[i-1][3] + prices[i]);
        }
        return dp[n-1][4];
    }
}
```

#### Trace — `prices=[3,3,5,0,0,3,1,4]`

```
     s0   s1    s2   s3    s4
i=0 [ 0   -3    0   -3    0  ]
i=1 [ 0   -3    0   -3    0  ]
i=2 [ 0   -3    2   -3    2  ]
i=3 [ 0    0    2    2    2  ]
i=4 [ 0    0    2    2    2  ]
i=5 [ 0    0    3    2    5  ]
i=6 [ 0    0    3    2    5  ]
i=7 [ 0    0    3    2    6  ] ✅
```

---

### 3. Best Time to Buy and Sell Stock IV 🔴

> [LeetCode #188](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-iv/) — Hard

At most **k transactions** — generalises Stock III.

#### Stock III → Stock IV

```
Stock III: k=2 → 5 states (2×2+1)
Stock IV:  k=k → 2k+1 states

Even states (0,2,4...): EMPTY
  dp[i][s] = max(dp[i-1][s], dp[i-1][s-1] + prices[i])  ← rest or sell

Odd states (1,3,5...): HOLDING
  dp[i][s] = max(dp[i-1][s], dp[i-1][s-1] - prices[i])  ← rest or buy
```

#### Solution

```java
class Solution {
    public int maxProfit(int k, int[] prices) {
        int n = prices.length;
        if (n == 0) return 0;
        int states = 2 * k + 1;
        int[][] dp = new int[n][states];
        for (int s = 1; s < states; s += 2)
            dp[0][s] = -prices[0];
        for (int i = 1; i < n; i++)
            for (int s = 1; s < states; s++)
                if (s % 2 == 1)
                    dp[i][s] = Math.max(dp[i-1][s], dp[i-1][s-1] - prices[i]);
                else
                    dp[i][s] = Math.max(dp[i-1][s], dp[i-1][s-1] + prices[i]);
        return dp[n-1][2*k];
    }
}
```

---

### 4. Stock with Cooldown 🟡

> [LeetCode #309](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-with-cooldown/) — Medium

After selling, must **rest 1 day** before buying again.

```
prices = [1,2,3,0,2]
Answer = 3
```

#### New State: COOLDOWN

```
State 0: EMPTY    = not holding, can buy
State 1: HOLDING  = currently holding
State 2: COOLDOWN = just sold, must wait 1 day
```

#### Transitions

```
dp[i][0] = max(dp[i-1][0], dp[i-1][2])        ← rest or cooldown ended
dp[i][1] = max(dp[i-1][1], dp[i-1][0]-prices[i]) ← rest or buy
dp[i][2] = dp[i-1][1] + prices[i]              ← sold today
```

#### ❓ Why `dp[0][2] = Integer.MIN_VALUE/2`?

```
Cooldown on day 0 is impossible — can't sell before buying.
Setting to very negative ensures it's never chosen as optimal.
```

#### ❓ Why `return max(dp[n-1][0], dp[n-1][2])`?

```
Final day could be:
  EMPTY    → rested, profit already realised ✅
  COOLDOWN → just sold, profit realised ✅
  HOLDING  → unsold stock, no profit ❌

Take max of states 0 and 2.
```

#### Solution

```java
class Solution {
    public int maxProfit(int[] prices) {
        int n = prices.length;
        int[][] dp = new int[n][3];
        dp[0][0] = 0;
        dp[0][1] = -prices[0];
        dp[0][2] = Integer.MIN_VALUE / 2;
        for (int i = 1; i < n; i++) {
            dp[i][0] = Math.max(dp[i-1][0], dp[i-1][2]);
            dp[i][1] = Math.max(dp[i-1][1], dp[i-1][0] - prices[i]);
            dp[i][2] = dp[i-1][1] + prices[i];
        }
        return Math.max(dp[n-1][0], dp[n-1][2]);
    }
}
```

#### Trace — `prices=[1,2,3,0,2]`

```
        EMPTY  HOLDING  COOLDOWN
i=0  [   0      -1       -∞   ]
i=1  [   0      -1        1   ]
i=2  [   1       0        1   ]
i=3  [   1       1        0   ]
i=4  [   1       1        3   ]

max(1, 3) = 3 ✅
```

---

### 5. Stock with Transaction Fee 🟡

> [LeetCode #714](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-with-transaction-fee/) — Medium

Same as Stock II but each sell has a **fee**.

```
prices = [1,3,2,8,4,9], fee = 2
Answer = 8
```

#### What Changes?

Identical to Stock II — just subtract `fee` when selling:

```
Stock II:       dp[i][0] = max(dp[i-1][0], dp[i-1][1] + prices[i])
With fee:       dp[i][0] = max(dp[i-1][0], dp[i-1][1] + prices[i] - fee)
```

#### Solution

```java
class Solution {
    public int maxProfit(int[] prices, int fee) {
        int n = prices.length;
        int[][] dp = new int[n][2];
        dp[0][0] = 0;
        dp[0][1] = -prices[0];
        for (int i = 1; i < n; i++) {
            dp[i][0] = Math.max(dp[i-1][0], dp[i-1][1] + prices[i] - fee);
            dp[i][1] = Math.max(dp[i-1][1], dp[i-1][0] - prices[i]);
        }
        return dp[n-1][0];
    }
}
```

---

## 📊 State Machine DP Pattern Summary

| Problem | States | Key Change | Answer |
|---|---|---|---|
| Stock II | 2 | Unlimited transactions | `dp[n-1][0]` |
| Stock III | 5 | At most 2 transactions | `dp[n-1][4]` |
| Stock IV | 2k+1 | At most k transactions | `dp[n-1][2k]` |
| Cooldown | 3 | Rest day after sell | `max(dp[n-1][0], dp[n-1][2])` |
| Fee | 2 | Subtract fee on sell | `dp[n-1][0]` |

---

## ✅ State Machine DP Completion Checklist

- [x] Stock II (Unlimited)
- [x] Stock III (At most 2)
- [x] Stock IV (At most k)
- [x] Stock with Cooldown
- [x] Stock with Transaction Fee

---

> ## 🚀 Next Up: Phase 3 — Hard Problems
> Combining multiple DP patterns.
> Problems that require creative state design.

────────────────────

---

## 📈 Phase 3 — LIS Pattern

---

### What Is LIS?

Given an array, find the **longest subsequence where every element is strictly increasing**.

```
nums = [10, 9, 2, 5, 3, 7, 101, 18]

Some increasing subsequences:
  [10, 101]        length 2
  [2, 5, 7, 101]   length 4 ✅
  [2, 3, 7, 18]    length 4 ✅

Answer = 4
```

> **Subsequence** = elements in original order, not necessarily adjacent.

---

### Why Doesn't This Fit Previous Patterns?

```
❌ Not Knapsack     → no budget/capacity
❌ Not Grid         → 1D array, no grid
❌ Not Interval     → not splitting ranges
❌ Not LCS          → only one array
❌ Not State Machine → no states like holding/empty
```

At each element you need to look back at **ALL previous elements** — not just `i-1`.

---

### ❓ Why "LIS Ending At i" Not "LIS In First i Elements"?

```
dp[i] = LIS in first i elements

Problem: doesn't tell you what the LIS ENDS with.
Can't decide if nums[i+1] can extend it.

dp[i] = LIS ENDING at index i

Always tells you: last element = nums[i]
Can always check: nums[j] < nums[i] ✅
```

---

### ❓ Why Look Back At ALL j < i?

```
nums = [2, 5, 3, 7]

At index 3 (value 7):
  Can extend [2,5] → [2,5,7]   (7>5 ✅)
  Can extend [2,3] → [2,3,7]   (7>3 ✅)
  Can extend [2]   → [2,7]     (7>2 ✅)

Must check ALL previous elements to find best extension.
```

---

### ❓ Why Answer = Max Over All dp[i], Not dp[n-1]?

```
nums = [3, 1, 2, 0]

dp = [1, 1, 2, 1]
dp[n-1] = 1  ← WRONG ❌
max(dp)  = 2 ← correct ✅

LIS can end anywhere — not necessarily at last element.
```

---

### 1. Longest Increasing Subsequence 🟡

> [LeetCode #300](https://leetcode.com/problems/longest-increasing-subsequence/) — Medium

#### 4-Step Breakdown

| Step | Answer |
|---|---|
| **State** | `dp[i]` = length of LIS ending at index `i` |
| **Recurrence** | for all `j<i` where `nums[j]<nums[i]`: `dp[i]=max(dp[i], dp[j]+1)` |
| **Base Case** | `dp[i]=1` for all i |
| **Answer** | `max(dp[0]...dp[n-1])` |

#### Solution — O(n²)

```java
class Solution {
    public int lengthOfLIS(int[] nums) {
        int n = nums.length;
        int[] dp = new int[n];
        Arrays.fill(dp, 1);
        int max = 1;
        for (int i = 1; i < n; i++) {
            for (int j = 0; j < i; j++)
                if (nums[j] < nums[i])
                    dp[i] = Math.max(dp[i], dp[j] + 1);
            max = Math.max(max, dp[i]);
        }
        return max;
    }
}
```

#### Solution — O(n log n) Binary Search

```java
class Solution {
    public int lengthOfLIS(int[] nums) {
        List<Integer> tails = new ArrayList<>();
        for (int num : nums) {
            int lo = 0, hi = tails.size();
            while (lo < hi) {
                int mid = (lo + hi) / 2;
                if (tails.get(mid) < num) lo = mid + 1;
                else hi = mid;
            }
            if (lo == tails.size()) tails.add(num);
            else tails.set(lo, num);
        }
        return tails.size();
    }
}
```

#### ❓ How Does O(n log n) Work?

```
tails[i] = smallest tail of all LIS with length i+1

Why smallest tail?
  Smaller tail = easier to extend with future numbers

For each num, binary search finds first tails[index] >= num:
  Not found → append (new longer LIS)
  Found     → replace (better tail for that length)

tails is always sorted → binary search works ✅
tails.size() = LIS length ✅

Note: tails may NOT be an actual subsequence —
      it's just a counting tool. Size is always correct.
```

#### Trace — `nums=[10,9,2,5,3,7,101,18]`

```
dp = [1,1,1,2,2,3,4,4]
max = 4 ✅
```

---

### 2. Russian Doll Envelopes 🔴

> [LeetCode #354](https://leetcode.com/problems/russian-doll-envelopes/) — Hard

Fit envelope A inside B if BOTH width AND height strictly smaller. Find longest chain.

```
[[5,4],[6,4],[6,7],[2,3]]  →  [2,3]→[5,4]→[6,7]  →  3
```

#### Key Insight — LIS In 2D

```
Fitting envelopes = increasing sequence in both dimensions
→ sort by width, run LIS on heights
```

#### ❓ Why Sort Height DESC For Equal Widths?

```
[6,4] and [6,7]: same width → invalid to nest one inside the other

Sort ASC height: [6,4],[6,7] → LIS picks both (4<7) ❌
Sort DESC height: [6,7],[6,4] → LIS can't pick both (7>4) ✅

DESC height BLOCKS LIS from picking two same-width envelopes.
```

#### Solution

```java
class Solution {
    public int maxEnvelopes(int[][] envelopes) {
        Arrays.sort(envelopes, (a, b) ->
            a[0] == b[0] ? b[1] - a[1] : a[0] - b[0]
        );
        List<Integer> tails = new ArrayList<>();
        for (int[] env : envelopes) {
            int h = env[1];
            int lo = 0, hi = tails.size();
            while (lo < hi) {
                int mid = (lo + hi) / 2;
                if (tails.get(mid) < h) lo = mid + 1;
                else hi = mid;
            }
            if (lo == tails.size()) tails.add(h);
            else tails.set(lo, h);
        }
        return tails.size();
    }
}
```

---

### 3. Number of LIS 🟡

> [LeetCode #673](https://leetcode.com/problems/number-of-longest-increasing-subsequence/) — Medium

Count **how many** LIS exist.

```
nums = [1,3,5,4,7]
LIS length = 4
Answer = 2   ([1,3,5,7] and [1,3,4,7])
```

#### What Changes — Two Arrays

```
dp[i]    = length of LIS ending at i     (same as before)
count[i] = number of LIS ending at i     (NEW)
```

#### Two Cases When Extending j → i

```
Case 1: dp[j]+1 > dp[i]   ← longer LIS found
  dp[i] = dp[j]+1
  count[i] = count[j]     ← reset (old count was for shorter length)

Case 2: dp[j]+1 == dp[i]  ← another LIS of same length
  count[i] += count[j]    ← add j's ways (different valid path)
```

#### ❓ Why Reset In Case 1?

```
Old count was for a SHORTER LIS length → now obsolete.
Start fresh with count[j] from the new longer path. ✅
```

#### ❓ Why Add In Case 2?

```
Both j paths lead to different valid LIS of same length.
All paths are valid → accumulate. ✅
```

#### Solution

```java
class Solution {
    public int findNumberOfLIS(int[] nums) {
        int n = nums.length;
        int[] dp = new int[n];
        int[] count = new int[n];
        Arrays.fill(dp, 1);
        Arrays.fill(count, 1);
        int maxLen = 1;
        for (int i = 1; i < n; i++) {
            for (int j = 0; j < i; j++) {
                if (nums[j] < nums[i]) {
                    if (dp[j]+1 > dp[i]) {
                        dp[i] = dp[j]+1;
                        count[i] = count[j];
                    } else if (dp[j]+1 == dp[i]) {
                        count[i] += count[j];
                    }
                }
            }
            maxLen = Math.max(maxLen, dp[i]);
        }
        int result = 0;
        for (int i = 0; i < n; i++)
            if (dp[i] == maxLen) result += count[i];
        return result;
    }
}
```

#### Trace — `nums=[1,3,5,4,7]`

```
     dp    count
i=0 [ 1 ]  [ 1 ]
i=1 [ 2 ]  [ 1 ]
i=2 [ 3 ]  [ 1 ]
i=3 [ 3 ]  [ 1 ]
i=4 [ 4 ]  [ 2 ]  ← case1 from j=2, case2 from j=3

maxLen=4, count[4]=2 → answer=2 ✅
```

---

## 📊 LIS Pattern Summary

| Problem | Extra | Key Trick |
|---|---|---|
| LIS | none | look back at all j < i |
| Russian Doll | sort trick | width ASC, height DESC → LIS on heights |
| Number of LIS | `count[]` array | two cases: reset or add |

---

## ✅ LIS Completion Checklist

- [x] Longest Increasing Subsequence
- [x] Russian Doll Envelopes
- [x] Number of LIS

---

> ## 🚀 Next Up: Hard String DP
> Distinct Subsequences, Regex Matching, Wildcard Matching

────────────────────

---

## 🔡 Phase 3 — Hard String DP

---

### What Is Hard String DP?

LCS and Edit Distance were "medium" string DP — two plain strings, simple match/no-match.

Hard String DP is harder because:
```
1. Special characters (*, ?, .) add branching logic
2. Recurrence has more cases
3. State design requires careful thought
```

---

### 1. Distinct Subsequences 🔴

> [LeetCode #115](https://leetcode.com/problems/distinct-subsequences/) — Hard

Count **how many ways** `t` appears as a subsequence of `s`.

```
s = "rabbbit",  t = "rabbit"
Answer = 3

Way 1: rabb_bit  (skip 3rd b)
Way 2: rab_bbit  (skip 2nd b)
Way 3: ra_bbbit  (skip 1st b)
```

#### ❓ Why Match Has TWO Options?

```
When s[i-1] == t[j-1], you can:
  USE this char → dp[i-1][j-1]  (both chars consumed)
  SKIP this char → dp[i-1][j]   (ignore s[i], keep looking)

Why both?
  Multiple s chars might match the same t char.
  You want to COUNT ALL ways → try both and ADD. ✅
```

#### ❓ Why No-Match Has ONE Option?

```
When s[i-1] != t[j-1]:
  Can't use this s char → only option is SKIP
  dp[i][j] = dp[i-1][j]
```

#### ❓ Why dp[i][0]=1 and dp[0][j]=0?

```
dp[i][0] = 1: empty t is always a subsequence (1 way: take nothing)
dp[0][j] = 0: empty s can't contain non-empty t
```

#### 4-Step Breakdown

| Step | Answer |
|---|---|
| **State** | `dp[i][j]` = ways `s[0..i-1]` contains `t[0..j-1]` as subsequence |
| **Recurrence** | match → `dp[i-1][j-1] + dp[i-1][j]` · no match → `dp[i-1][j]` |
| **Base Cases** | `dp[i][0]=1` · `dp[0][j]=0` |
| **Answer** | `return dp[m][n]` |

#### Solution

```java
class Solution {
    public int numDistinct(String s, String t) {
        int m = s.length(), n = t.length();
        int[][] dp = new int[m + 1][n + 1];
        for (int i = 0; i <= m; i++) dp[i][0] = 1;
        for (int i = 1; i <= m; i++)
            for (int j = 1; j <= n; j++) {
                dp[i][j] = dp[i-1][j];
                if (s.charAt(i-1) == t.charAt(j-1))
                    dp[i][j] += dp[i-1][j-1];
            }
        return dp[m][n];
    }
}
```

#### Trace — `s="rabbbit"`, `t="rabbit"`

```
         ""  r  a  b  b  i  t
""      [ 1  0  0  0  0  0  0 ]
r       [ 1  1  0  0  0  0  0 ]
a       [ 1  1  1  0  0  0  0 ]
b       [ 1  1  1  1  0  0  0 ]
b       [ 1  1  1  2  1  0  0 ]
b       [ 1  1  1  3  3  0  0 ]
i       [ 1  1  1  3  3  3  0 ]
t       [ 1  1  1  3  3  3  3 ] ✅
```

#### LCS vs Distinct Subsequences

| | LCS | Distinct Subsequences |
|---|---|---|
| **Match** | `dp[i-1][j-1]+1` | `dp[i-1][j-1]+dp[i-1][j]` |
| **No match** | `max(dp[i-1][j], dp[i][j-1])` | `dp[i-1][j]` |
| **Goal** | longest | count all ways |

---

### 2. Wildcard Matching 🔴

> [LeetCode #44](https://leetcode.com/problems/wildcard-matching/) — Hard

```
'?' → matches exactly ONE character (any)
'*' → matches ZERO or more characters (any)

s="adceb", p="*a*b"  → true  ✅
s="aab",   p="c*a*b" → false ❌
```

#### ❓ How Does `*` Work In DP?

```
'*' can match zero or more of ANYTHING.

Option A — zero chars:
  Ignore '*', move past it in pattern
  dp[i][j] = dp[i][j-1]

Option B — one+ chars:
  '*' consumed s[i-1], might consume more
  dp[i][j] = dp[i-1][j]
  (j stays same because '*' can still consume more)
```

#### ❓ Why dp[i-1][j] For "More Chars"?

```
dp[i-1][j] = same pattern (j unchanged, '*' still there), one less s char.
'*' stays in pattern → can keep consuming.

Unrolls like a chain:
dp[4][1] → dp[3][1] → dp[2][1] → dp[1][1] → dp[0][1]
'*' effectively consumed all chars one by one. ✅
```

#### 4-Step Breakdown

| Step | Answer |
|---|---|
| **State** | `dp[i][j]` = does `s[0..i-1]` match `p[0..j-1]`? |
| **Recurrence** | `*` → `dp[i][j-1] \|\| dp[i-1][j]` · else → `dp[i-1][j-1] && match` |
| **Base Cases** | `dp[0][0]=true` · `dp[0][j]=dp[0][j-1] && p[j-1]=='*'` |
| **Answer** | `return dp[m][n]` |

#### Solution

```java
class Solution {
    public boolean isMatch(String s, String p) {
        int m = s.length(), n = p.length();
        boolean[][] dp = new boolean[m + 1][n + 1];
        dp[0][0] = true;
        for (int j = 1; j <= n; j++)
            dp[0][j] = dp[0][j-1] && p.charAt(j-1) == '*';
        for (int i = 1; i <= m; i++)
            for (int j = 1; j <= n; j++) {
                if (p.charAt(j-1) == '*')
                    dp[i][j] = dp[i][j-1] || dp[i-1][j];
                else
                    dp[i][j] = dp[i-1][j-1] &&
                               (p.charAt(j-1) == '?' || s.charAt(i-1) == p.charAt(j-1));
            }
        return dp[m][n];
    }
}
```

#### Trace — `s="adceb"`, `p="*a*b"`

```
        ""    *    a    *    b
""    [  T    T    F    F    F ]
a     [  F    T    T    T    F ]
d     [  F    T    F    T    F ]
c     [  F    T    F    T    F ]
e     [  F    T    F    T    F ]
b     [  F    T    F    T    T ] ✅
```

---

### 3. Regular Expression Matching 🔴

> [LeetCode #10](https://leetcode.com/problems/regular-expression-matching/) — Hard

```
'.'  → matches exactly ONE character (any)
'*'  → matches ZERO or more of the PRECEDING character

s="aab",  p="c*a*b"  → true  ('c*'=zero c's, 'a*'=two a's, 'b'='b') ✅
s="aa",   p="a*"     → true  ('a*' = two a's) ✅
```

#### ❓ Wildcard `*` vs Regex `*`

```
Wildcard: '*' alone = zero or more of ANYTHING
Regex:    'x*'      = zero or more of 'x' specifically
          '.*'      = zero or more of ANY char

Key: regex '*' is ALWAYS paired with the char before it.
```

#### ❓ Why Zero Chars Uses dp[i][j-2] Not dp[i][j-1]?

```
Pattern 'x*' is a PAIR (two chars).
Skipping zero occurrences = skip the entire pair.
j-1 = '*', j-2 = 'x' → skip both = dp[i][j-2] ✅
```

#### ❓ Why More Chars Requires Char Match?

```
Wildcard '*' matches anything → no char match needed.
Regex 'x*' only matches 'x' → must check s[i-1] == p[j-2] (or p[j-2]=='.')
```

#### 4-Step Breakdown

| Step | Answer |
|---|---|
| **State** | `dp[i][j]` = does `s[0..i-1]` match `p[0..j-1]`? |
| **Recurrence** | `*` → `dp[i][j-2] \|\| (charMatch && dp[i-1][j])` · else → `dp[i-1][j-1] && match` |
| **Base Cases** | `dp[0][0]=true` · `dp[0][j]=dp[0][j-2]` if `p[j-1]=='*'` |
| **Answer** | `return dp[m][n]` |

#### Solution

```java
class Solution {
    public boolean isMatch(String s, String p) {
        int m = s.length(), n = p.length();
        boolean[][] dp = new boolean[m + 1][n + 1];
        dp[0][0] = true;
        for (int j = 2; j <= n; j++)
            if (p.charAt(j-1) == '*')
                dp[0][j] = dp[0][j-2];
        for (int i = 1; i <= m; i++)
            for (int j = 1; j <= n; j++) {
                if (p.charAt(j-1) == '*') {
                    dp[i][j] = dp[i][j-2];
                    if (p.charAt(j-2) == '.' || s.charAt(i-1) == p.charAt(j-2))
                        dp[i][j] = dp[i][j] || dp[i-1][j];
                } else {
                    dp[i][j] = dp[i-1][j-1] &&
                               (p.charAt(j-1) == '.' || s.charAt(i-1) == p.charAt(j-1));
                }
            }
        return dp[m][n];
    }
}
```

#### Trace — `s="aab"`, `p="c*a*b"`

```
         ""   c   *   a   *   b
""      [ T   F   T   F   T   F ]
a       [ F   F   F   T   T   F ]
a       [ F   F   F   F   T   F ]
b       [ F   F   F   F   F   T ] ✅
```

---

## 📊 Hard String DP Pattern Summary

| Problem | Match | No Match / Special | dp type |
|---|---|---|---|
| Distinct Subsequences | `dp[i-1][j-1]+dp[i-1][j]` | `dp[i-1][j]` | `int` |
| Wildcard Matching | `dp[i-1][j-1]` | `*`: `dp[i][j-1]\|\|dp[i-1][j]` | `boolean` |
| Regex Matching | `dp[i-1][j-1]` | `x*`: `dp[i][j-2]\|\|(match&&dp[i-1][j])` | `boolean` |

---

## ✅ Hard String DP Completion Checklist

- [x] Distinct Subsequences
- [x] Wildcard Matching
- [x] Regular Expression Matching

---

> ## 🚀 Next Up: Combined Patterns
> Problems that mix multiple DP techniques together.

────────────────────
---

## 🔀 Phase 3 — Combined Patterns

---

### What Are Combined Patterns?

Previous sections each had ONE core technique.
Combined Pattern problems require **mixing two or more techniques**:

```
Max Profit in Job Scheduling → Binary Search + DP
Stone Game                   → Interval DP + Game Theory
House Robber III             → Tree Traversal + DP
Binary Tree Max Path Sum     → Tree Traversal + DP
```

The hardest part is **recognising which patterns to combine**.

---

### 1. Maximum Profit in Job Scheduling 🔴

> [LeetCode #1235](https://leetcode.com/problems/maximum-profit-in-job-scheduling/) — Hard

Pick **non-overlapping jobs** for **maximum profit**.

```
startTime = [1,2,3,3]
endTime   = [3,4,5,6]
profit    = [50,10,40,70]
Answer = 120  (job 0: profit 50 + job 3: profit 70)
```

#### Why Binary Search + DP?

```
dp[i] = max profit considering first i jobs (sorted by endTime)

At each job i:
  Skip job i → dp[i] = dp[i-1]
  Take job i → dp[i] = profit[i] + dp[j]
               where j = last job ending BEFORE job i starts

Finding j requires binary search → O(log n) per job
```

#### Why Sort By EndTime?

```
We want "last job that doesn't overlap with job i".
Non-overlap: job j's endTime <= job i's startTime.

Sorted by endTime → binary search finds rightmost valid j in O(log n) ✅
```

#### Why Binary Search Works Here?

```
Without binary search: scan all previous jobs → O(n²)
With binary search: endTimes are sorted → find last valid in O(log n) ✅
```

#### Solution

```java
class Solution {
    public int jobScheduling(int[] startTime, int[] endTime, int[] profit) {
        int n = startTime.length;
        int[][] jobs = new int[n][3];
        for (int i = 0; i < n; i++)
            jobs[i] = new int[]{endTime[i], startTime[i], profit[i]};
        Arrays.sort(jobs, (a, b) -> a[0] - b[0]);

        int[] dp = new int[n + 1];
        for (int i = 1; i <= n; i++) {
            int end = jobs[i-1][0], start = jobs[i-1][1], prof = jobs[i-1][2];
            int lo = 0, hi = i - 1;
            while (lo < hi) {
                int mid = (lo + hi + 1) / 2;
                if (jobs[mid-1][0] <= start) lo = mid;
                else hi = mid - 1;
            }
            dp[i] = Math.max(dp[i-1], dp[lo] + prof);
        }
        return dp[n];
    }
}
```

#### Trace

```
After sort: [[3,1,50],[4,2,10],[5,3,40],[6,3,70]]

dp[1] = max(0, 0+50)  = 50
dp[2] = max(50, 0+10) = 50
dp[3] = max(50, 50+40)= 90
dp[4] = max(90, 50+70)= 120 ✅
```

---

### 2. Stone Game 🟡

> [LeetCode #877](https://leetcode.com/problems/stone-game/) — Medium

Two players take turns picking from either **end** of piles. Most stones wins. Alex goes first. Does Alex always win?

#### Math Trick — Always True

```
Even number of piles → label odd/even positions.
One group always has more stones.
Alex goes first → can always force taking the better group.
Answer is always true ✅
```

#### DP Solution (General Version)

```
dp[i][j] = score difference (current player - other player)
           playing optimally on piles[i..j]

Pick left:  piles[i] - dp[i+1][j]  (I gain piles[i], opponent plays rest)
Pick right: piles[j] - dp[i][j-1]
dp[i][j] = max of both

Base case: dp[i][i] = piles[i]
Answer: dp[0][n-1] > 0
```

#### ❓ Why Subtract dp[i+1][j]?

```
"I gain piles[i], then my opponent plays optimally on [i+1,j]"
dp[i+1][j] = opponent's advantage from that point.
Subtracting flips the perspective to MY advantage. ✅
```

#### Solution

```java
class Solution {
    public boolean stoneGame(int[] piles) {
        int n = piles.length;
        int[][] dp = new int[n][n];
        for (int i = 0; i < n; i++) dp[i][i] = piles[i];
        for (int len = 2; len <= n; len++)
            for (int i = 0; i <= n - len; i++) {
                int j = i + len - 1;
                dp[i][j] = Math.max(
                    piles[i] - dp[i+1][j],
                    piles[j] - dp[i][j-1]
                );
            }
        return dp[0][n-1] > 0;
    }
}
```

#### Trace — `piles=[5,3,4,5]`

```
Length 1: dp[0][0]=5, dp[1][1]=3, dp[2][2]=4, dp[3][3]=5
Length 2: dp[0][1]=2, dp[1][2]=1, dp[2][3]=1
Length 3: dp[0][2]=4, dp[1][3]=4
Length 4: dp[0][3]=max(5-4, 5-4)=1 > 0 ✅
```

---

### 3. House Robber III 🟡

> [LeetCode #337](https://leetcode.com/problems/house-robber-iii/) — Medium

Houses arranged as binary tree. Can't rob parent and child. Max money?

```
    3
   / \
  2   3
   \   \
    3   1
Answer = 7  (rob 3 + 3 + 1)
```

#### Why Tree DP?

```
Array DP: dp[i] depends on dp[i-1] → fill left to right
Tree DP:  dp[node] depends on children → fill bottom to top (post-order)
```

#### Why Two Values Per Node?

```
ROB this node  → children MUST be skipped
SKIP this node → children can be robbed OR skipped

Parent needs BOTH values to make its own decision.
→ return [rob, skip] at every node ✅
```

#### Recurrence

```
rob  = node.val + left[1] + right[1]   (rob node, skip children)
skip = max(left[0],left[1]) + max(right[0],right[1])  (best of each child)
```

#### Solution

```java
class Solution {
    public int rob(TreeNode root) {
        int[] result = solve(root);
        return Math.max(result[0], result[1]);
    }

    private int[] solve(TreeNode node) {
        if (node == null) return new int[]{0, 0};
        int[] left  = solve(node.left);
        int[] right = solve(node.right);
        int rob  = node.val + left[1] + right[1];
        int skip = Math.max(left[0], left[1]) + Math.max(right[0], right[1]);
        return new int[]{rob, skip};
    }
}
```

#### Trace

```
solve(3 leaf): [3,0]
solve(1 leaf): [1,0]
solve(2): rob=2+0+0=2, skip=max(0,0)+max(3,0)=3 → [2,3]
solve(3 right): rob=3+0+0=3, skip=0+max(1,0)=1 → [3,1]
solve(3 root): rob=3+3+1=7, skip=max(2,3)+max(3,1)=3+3=6 → [7,6]
max(7,6) = 7 ✅
```

---

### 4. Binary Tree Maximum Path Sum 🔴

> [LeetCode #124](https://leetcode.com/problems/binary-tree-maximum-path-sum/) — Hard

Find path in binary tree with **maximum sum**. Path can start/end anywhere.

```
    -10
    /  \
   9    20
       /  \
      15    7
Answer = 42  (15→20→7)
```

#### ❓ Why Two Different Calculations Per Node?

```
1. Max gain UPWARD (return to parent):
   Can only use ONE side (can't bend AND go up)
   gain = node.val + max(leftGain, rightGain, 0)

2. Max path THROUGH this node (update global answer):
   Can use BOTH sides — this is the bend point
   path = node.val + max(leftGain,0) + max(rightGain,0)
```

#### ❓ Why max(..., 0)?

```
Negative subtree sum → worse than not including it.
max(gain, 0) = skip negative subtrees. ✅
```

#### ❓ Why Update Global At Every Node?

```
The best path could bend at ANY node — not just root.
Must check every possible bend point. ✅
```

#### Solution

```java
class Solution {
    int globalMax = Integer.MIN_VALUE;

    public int maxPathSum(TreeNode root) {
        solve(root);
        return globalMax;
    }

    private int solve(TreeNode node) {
        if (node == null) return 0;
        int leftGain  = Math.max(solve(node.left), 0);
        int rightGain = Math.max(solve(node.right), 0);
        globalMax = Math.max(globalMax, node.val + leftGain + rightGain);
        return node.val + Math.max(leftGain, rightGain);
    }
}
```

#### Trace

```
solve(9):  globalMax=9,  return 9
solve(15): globalMax=15, return 15
solve(7):  globalMax=15, return 7
solve(20): leftGain=15, rightGain=7
           globalMax=max(15, 20+15+7)=42 ✅
           return 20+15=35
solve(-10): leftGain=9, rightGain=35
            globalMax=max(42,-10+9+35)=42
            return -10+35=25
Answer=42 ✅
```

---

### House Robber III vs Max Path Sum

| | House Robber III | Max Path Sum |
|---|---|---|
| **Returns** | `[rob, skip]` | single gain upward |
| **Global answer** | `max` at root only | updated at every node |
| **Constraint** | can't rob parent+child | can only bend once |
| **Children** | must choose rob or skip | take positive gains only |

---

## 📊 Combined Patterns Summary

| Problem | Techniques Combined | Key Insight |
|---|---|---|
| Job Scheduling | DP + Binary Search | sort by endTime, binary search for last valid job |
| Stone Game | Interval DP + Game Theory | score diff = my gain - opponent's optimal |
| House Robber III | Tree + DP | return `[rob,skip]` bottom-up |
| Max Path Sum | Tree + DP | two calculations: upward gain vs bent path |

---

## ✅ Combined Patterns Completion Checklist

- [x] Maximum Profit in Job Scheduling
- [x] Stone Game
- [x] House Robber III
- [x] Binary Tree Maximum Path Sum

---

> ## 🚀 Next Up: Phase 4 — Expert Problems
> Digit DP, Bitmask DP, DP on Graphs

────────────────────

Paste after Hard String DP section. Ready for Phase 4? 🚀

---

## 🔡 Phase 3 — Hard String DP

---

### What Is Hard String DP?

LCS and Edit Distance were "medium" string DP — two plain strings, simple match/no-match.

Hard String DP is harder because:
```
1. Special characters (*, ?, .) add branching logic
2. Recurrence has more cases
3. State design requires careful thought
```

---

### 1. Distinct Subsequences 🔴

> [LeetCode #115](https://leetcode.com/problems/distinct-subsequences/) — Hard

Count **how many ways** `t` appears as a subsequence of `s`.

```
s = "rabbbit",  t = "rabbit"
Answer = 3

Way 1: rabb_bit  (skip 3rd b)
Way 2: rab_bbit  (skip 2nd b)
Way 3: ra_bbbit  (skip 1st b)
```

#### ❓ Why Match Has TWO Options?

```
When s[i-1] == t[j-1], you can:
  USE this char → dp[i-1][j-1]  (both chars consumed)
  SKIP this char → dp[i-1][j]   (ignore s[i], keep looking)

Why both?
  Multiple s chars might match the same t char.
  You want to COUNT ALL ways → try both and ADD. ✅
```

#### ❓ Why No-Match Has ONE Option?

```
When s[i-1] != t[j-1]:
  Can't use this s char → only option is SKIP
  dp[i][j] = dp[i-1][j]
```

#### ❓ Why dp[i][0]=1 and dp[0][j]=0?

```
dp[i][0] = 1: empty t is always a subsequence (1 way: take nothing)
dp[0][j] = 0: empty s can't contain non-empty t
```

#### 4-Step Breakdown

| Step | Answer |
|---|---|
| **State** | `dp[i][j]` = ways `s[0..i-1]` contains `t[0..j-1]` as subsequence |
| **Recurrence** | match → `dp[i-1][j-1] + dp[i-1][j]` · no match → `dp[i-1][j]` |
| **Base Cases** | `dp[i][0]=1` · `dp[0][j]=0` |
| **Answer** | `return dp[m][n]` |

#### Solution

```java
class Solution {
    public int numDistinct(String s, String t) {
        int m = s.length(), n = t.length();
        int[][] dp = new int[m + 1][n + 1];
        for (int i = 0; i <= m; i++) dp[i][0] = 1;
        for (int i = 1; i <= m; i++)
            for (int j = 1; j <= n; j++) {
                dp[i][j] = dp[i-1][j];
                if (s.charAt(i-1) == t.charAt(j-1))
                    dp[i][j] += dp[i-1][j-1];
            }
        return dp[m][n];
    }
}
```

#### Trace — `s="rabbbit"`, `t="rabbit"`

```
         ""  r  a  b  b  i  t
""      [ 1  0  0  0  0  0  0 ]
r       [ 1  1  0  0  0  0  0 ]
a       [ 1  1  1  0  0  0  0 ]
b       [ 1  1  1  1  0  0  0 ]
b       [ 1  1  1  2  1  0  0 ]
b       [ 1  1  1  3  3  0  0 ]
i       [ 1  1  1  3  3  3  0 ]
t       [ 1  1  1  3  3  3  3 ] ✅
```

#### LCS vs Distinct Subsequences

| | LCS | Distinct Subsequences |
|---|---|---|
| **Match** | `dp[i-1][j-1]+1` | `dp[i-1][j-1]+dp[i-1][j]` |
| **No match** | `max(dp[i-1][j], dp[i][j-1])` | `dp[i-1][j]` |
| **Goal** | longest | count all ways |

---

### 2. Wildcard Matching 🔴

> [LeetCode #44](https://leetcode.com/problems/wildcard-matching/) — Hard

```
'?' → matches exactly ONE character (any)
'*' → matches ZERO or more characters (any)

s="adceb", p="*a*b"  → true  ✅
s="aab",   p="c*a*b" → false ❌
```

#### ❓ How Does `*` Work In DP?

```
'*' can match zero or more of ANYTHING.

Option A — zero chars:
  Ignore '*', move past it in pattern
  dp[i][j] = dp[i][j-1]

Option B — one+ chars:
  '*' consumed s[i-1], might consume more
  dp[i][j] = dp[i-1][j]
  (j stays same because '*' can still consume more)
```

#### ❓ Why dp[i-1][j] For "More Chars"?

```
dp[i-1][j] = same pattern (j unchanged, '*' still there), one less s char.
'*' stays in pattern → can keep consuming.

Unrolls like a chain:
dp[4][1] → dp[3][1] → dp[2][1] → dp[1][1] → dp[0][1]
'*' effectively consumed all chars one by one. ✅
```

#### 4-Step Breakdown

| Step | Answer |
|---|---|
| **State** | `dp[i][j]` = does `s[0..i-1]` match `p[0..j-1]`? |
| **Recurrence** | `*` → `dp[i][j-1] \|\| dp[i-1][j]` · else → `dp[i-1][j-1] && match` |
| **Base Cases** | `dp[0][0]=true` · `dp[0][j]=dp[0][j-1] && p[j-1]=='*'` |
| **Answer** | `return dp[m][n]` |

#### Solution

```java
class Solution {
    public boolean isMatch(String s, String p) {
        int m = s.length(), n = p.length();
        boolean[][] dp = new boolean[m + 1][n + 1];
        dp[0][0] = true;
        for (int j = 1; j <= n; j++)
            dp[0][j] = dp[0][j-1] && p.charAt(j-1) == '*';
        for (int i = 1; i <= m; i++)
            for (int j = 1; j <= n; j++) {
                if (p.charAt(j-1) == '*')
                    dp[i][j] = dp[i][j-1] || dp[i-1][j];
                else
                    dp[i][j] = dp[i-1][j-1] &&
                               (p.charAt(j-1) == '?' || s.charAt(i-1) == p.charAt(j-1));
            }
        return dp[m][n];
    }
}
```

#### Trace — `s="adceb"`, `p="*a*b"`

```
        ""    *    a    *    b
""    [  T    T    F    F    F ]
a     [  F    T    T    T    F ]
d     [  F    T    F    T    F ]
c     [  F    T    F    T    F ]
e     [  F    T    F    T    F ]
b     [  F    T    F    T    T ] ✅
```

---

### 3. Regular Expression Matching 🔴

> [LeetCode #10](https://leetcode.com/problems/regular-expression-matching/) — Hard

```
'.'  → matches exactly ONE character (any)
'*'  → matches ZERO or more of the PRECEDING character

s="aab",  p="c*a*b"  → true  ('c*'=zero c's, 'a*'=two a's, 'b'='b') ✅
s="aa",   p="a*"     → true  ('a*' = two a's) ✅
```

#### ❓ Wildcard `*` vs Regex `*`

```
Wildcard: '*' alone = zero or more of ANYTHING
Regex:    'x*'      = zero or more of 'x' specifically
          '.*'      = zero or more of ANY char

Key: regex '*' is ALWAYS paired with the char before it.
```

#### ❓ Why Zero Chars Uses dp[i][j-2] Not dp[i][j-1]?

```
Pattern 'x*' is a PAIR (two chars).
Skipping zero occurrences = skip the entire pair.
j-1 = '*', j-2 = 'x' → skip both = dp[i][j-2] ✅
```

#### ❓ Why More Chars Requires Char Match?

```
Wildcard '*' matches anything → no char match needed.
Regex 'x*' only matches 'x' → must check s[i-1] == p[j-2] (or p[j-2]=='.')
```

#### 4-Step Breakdown

| Step | Answer |
|---|---|
| **State** | `dp[i][j]` = does `s[0..i-1]` match `p[0..j-1]`? |
| **Recurrence** | `*` → `dp[i][j-2] \|\| (charMatch && dp[i-1][j])` · else → `dp[i-1][j-1] && match` |
| **Base Cases** | `dp[0][0]=true` · `dp[0][j]=dp[0][j-2]` if `p[j-1]=='*'` |
| **Answer** | `return dp[m][n]` |

#### Solution

```java
class Solution {
    public boolean isMatch(String s, String p) {
        int m = s.length(), n = p.length();
        boolean[][] dp = new boolean[m + 1][n + 1];
        dp[0][0] = true;
        for (int j = 2; j <= n; j++)
            if (p.charAt(j-1) == '*')
                dp[0][j] = dp[0][j-2];
        for (int i = 1; i <= m; i++)
            for (int j = 1; j <= n; j++) {
                if (p.charAt(j-1) == '*') {
                    dp[i][j] = dp[i][j-2];
                    if (p.charAt(j-2) == '.' || s.charAt(i-1) == p.charAt(j-2))
                        dp[i][j] = dp[i][j] || dp[i-1][j];
                } else {
                    dp[i][j] = dp[i-1][j-1] &&
                               (p.charAt(j-1) == '.' || s.charAt(i-1) == p.charAt(j-1));
                }
            }
        return dp[m][n];
    }
}
```

#### Trace — `s="aab"`, `p="c*a*b"`

```
         ""   c   *   a   *   b
""      [ T   F   T   F   T   F ]
a       [ F   F   F   T   T   F ]
a       [ F   F   F   F   T   F ]
b       [ F   F   F   F   F   T ] ✅
```

---

## 📊 Hard String DP Pattern Summary

| Problem | Match | No Match / Special | dp type |
|---|---|---|---|
| Distinct Subsequences | `dp[i-1][j-1]+dp[i-1][j]` | `dp[i-1][j]` | `int` |
| Wildcard Matching | `dp[i-1][j-1]` | `*`: `dp[i][j-1]\|\|dp[i-1][j]` | `boolean` |
| Regex Matching | `dp[i-1][j-1]` | `x*`: `dp[i][j-2]\|\|(match&&dp[i-1][j])` | `boolean` |

---

## ✅ Hard String DP Completion Checklist

- [x] Distinct Subsequences
- [x] Wildcard Matching
- [x] Regular Expression Matching

---

> ## 🚀 Next Up: Combined Patterns
> Problems that mix multiple DP techniques together.


---

## 🔀 Phase 3 — Combined Patterns

---

### What Are Combined Patterns?

Previous sections each had ONE core technique.
Combined Pattern problems require **mixing two or more techniques**:

```
Max Profit in Job Scheduling → Binary Search + DP
Stone Game                   → Interval DP + Game Theory
House Robber III             → Tree Traversal + DP
Binary Tree Max Path Sum     → Tree Traversal + DP
```

The hardest part is **recognising which patterns to combine**.

---

### 1. Maximum Profit in Job Scheduling 🔴

> [LeetCode #1235](https://leetcode.com/problems/maximum-profit-in-job-scheduling/) — Hard

Pick **non-overlapping jobs** for **maximum profit**.

```
startTime = [1,2,3,3]
endTime   = [3,4,5,6]
profit    = [50,10,40,70]
Answer = 120  (job 0: profit 50 + job 3: profit 70)
```

#### Why Binary Search + DP?

```
dp[i] = max profit considering first i jobs (sorted by endTime)

At each job i:
  Skip job i → dp[i] = dp[i-1]
  Take job i → dp[i] = profit[i] + dp[j]
               where j = last job ending BEFORE job i starts

Finding j requires binary search → O(log n) per job
```

#### Why Sort By EndTime?

```
We want "last job that doesn't overlap with job i".
Non-overlap: job j's endTime <= job i's startTime.
Sorted by endTime → binary search finds rightmost valid j ✅
```

#### Why Binary Search Works?

```
Without: scan all previous jobs → O(n²)
With:    endTimes are sorted → find last valid in O(log n) ✅
```

#### Solution

```java
class Solution {
    public int jobScheduling(int[] startTime, int[] endTime, int[] profit) {
        int n = startTime.length;
        int[][] jobs = new int[n][3];
        for (int i = 0; i < n; i++)
            jobs[i] = new int[]{endTime[i], startTime[i], profit[i]};
        Arrays.sort(jobs, (a, b) -> a[0] - b[0]);
        int[] dp = new int[n + 1];
        for (int i = 1; i <= n; i++) {
            int end = jobs[i-1][0], start = jobs[i-1][1], prof = jobs[i-1][2];
            int lo = 0, hi = i - 1;
            while (lo < hi) {
                int mid = (lo + hi + 1) / 2;
                if (jobs[mid-1][0] <= start) lo = mid;
                else hi = mid - 1;
            }
            dp[i] = Math.max(dp[i-1], dp[lo] + prof);
        }
        return dp[n];
    }
}
```

#### Trace

```
After sort: [[3,1,50],[4,2,10],[5,3,40],[6,3,70]]

dp[1] = max(0,  0+50) = 50
dp[2] = max(50, 0+10) = 50
dp[3] = max(50,50+40) = 90
dp[4] = max(90,50+70) = 120 ✅
```

---

### 2. Stone Game 🟡

> [LeetCode #877](https://leetcode.com/problems/stone-game/) — Medium

Two players pick from either **end** of piles. Most stones wins. Alex goes first — does Alex always win?

#### Math Trick — Always True

```
Even piles, odd total → no tie possible.
Alex can always force taking the better group
of odd or even positions → always wins. ✅
```

#### DP Solution (General Version)

```
dp[i][j] = score difference (current player - other player)
           playing optimally on piles[i..j]

Pick left:  piles[i] - dp[i+1][j]
Pick right: piles[j] - dp[i][j-1]
dp[i][j]  = max of both

Base case: dp[i][i] = piles[i]
Answer: dp[0][n-1] > 0
```

#### ❓ Why Subtract dp[i+1][j]?

```
"I gain piles[i], opponent plays optimally on rest"
dp[i+1][j] = opponent's advantage → subtract to get MY advantage ✅
```

#### Solution

```java
class Solution {
    public boolean stoneGame(int[] piles) {
        int n = piles.length;
        int[][] dp = new int[n][n];
        for (int i = 0; i < n; i++) dp[i][i] = piles[i];
        for (int len = 2; len <= n; len++)
            for (int i = 0; i <= n - len; i++) {
                int j = i + len - 1;
                dp[i][j] = Math.max(
                    piles[i] - dp[i+1][j],
                    piles[j] - dp[i][j-1]
                );
            }
        return dp[0][n-1] > 0;
    }
}
```

#### Trace — `piles=[5,3,4,5]`

```
Length 1: dp[0][0]=5, dp[1][1]=3, dp[2][2]=4, dp[3][3]=5
Length 2: dp[0][1]=2, dp[1][2]=1, dp[2][3]=1
Length 3: dp[0][2]=4, dp[1][3]=4
Length 4: dp[0][3]=max(5-4,5-4)=1 > 0 ✅
```

---

### 3. House Robber III 🟡

> [LeetCode #337](https://leetcode.com/problems/house-robber-iii/) — Medium

Houses as binary tree. Can't rob parent and child. Max money?

```
    3
   / \
  2   3
   \   \
    3   1
Answer = 7
```

#### Why Tree DP?

```
Tree DP: dp[node] depends on children → fill bottom to top (post-order)
Children always processed before their parent ✅
```

#### Why Return [rob, skip]?

```
ROB this node  → children MUST be skipped
SKIP this node → children can be robbed OR skipped
Parent needs BOTH values → return [rob, skip] ✅
```

#### Recurrence

```
rob  = node.val + left[1] + right[1]
skip = max(left[0],left[1]) + max(right[0],right[1])
```

#### Solution

```java
class Solution {
    public int rob(TreeNode root) {
        int[] result = solve(root);
        return Math.max(result[0], result[1]);
    }

    private int[] solve(TreeNode node) {
        if (node == null) return new int[]{0, 0};
        int[] left  = solve(node.left);
        int[] right = solve(node.right);
        int rob  = node.val + left[1] + right[1];
        int skip = Math.max(left[0], left[1]) + Math.max(right[0], right[1]);
        return new int[]{rob, skip};
    }
}
```

#### Trace

```
solve(3 leaf)=[3,0]  solve(1 leaf)=[1,0]
solve(2): rob=2, skip=3 → [2,3]
solve(3r): rob=3, skip=1 → [3,1]
solve(root): rob=3+3+1=7, skip=3+3=6 → [7,6]
max(7,6)=7 ✅
```

---

### 4. Binary Tree Maximum Path Sum 🔴

> [LeetCode #124](https://leetcode.com/problems/binary-tree-maximum-path-sum/) — Hard

Find path with **maximum sum**. Path can start/end anywhere.

```
    -10
    /  \
   9    20
       /  \
      15    7
Answer = 42  (15→20→7)
```

#### Why Two Calculations Per Node?

```
1. Gain UPWARD (return to parent):
   Only ONE side allowed (can't bend AND go up)
   return node.val + max(leftGain, rightGain)

2. Path THROUGH this node (update globalMax):
   BOTH sides allowed — this is the bend point
   globalMax = node.val + leftGain + rightGain
```

#### Why max(..., 0)?

```
Negative subtree = worse than skipping it.
max(gain, 0) = take only positive subtrees ✅
```

#### Why Update GlobalMax At Every Node?

```
Best bend point could be ANYWHERE in tree — not just root.
Must check every node. ✅
```

#### Solution

```java
class Solution {
    int globalMax = Integer.MIN_VALUE;

    public int maxPathSum(TreeNode root) {
        solve(root);
        return globalMax;
    }

    private int solve(TreeNode node) {
        if (node == null) return 0;
        int leftGain  = Math.max(solve(node.left), 0);
        int rightGain = Math.max(solve(node.right), 0);
        globalMax = Math.max(globalMax, node.val + leftGain + rightGain);
        return node.val + Math.max(leftGain, rightGain);
    }
}
```

#### Trace

```
solve(9)=9,  globalMax=9
solve(15)=15, solve(7)=7
solve(20): globalMax=max(15,20+15+7)=42 ✅, return 35
solve(-10): globalMax=max(42,-10+9+35)=42, return 25
Answer=42 ✅
```

---

## 📊 Combined Patterns Summary

| Problem | Techniques | Key Insight |
|---|---|---|
| Job Scheduling | DP + Binary Search | sort endTime, binary search last valid job |
| Stone Game | Interval DP + Game Theory | score diff = my gain - opponent's optimal |
| House Robber III | Tree + DP | return `[rob,skip]` bottom-up |
| Max Path Sum | Tree + DP | two calculations: upward gain vs bent path |

---

## ✅ Combined Patterns Completion Checklist

- [x] Maximum Profit in Job Scheduling
- [x] Stone Game
- [x] House Robber III
- [x] Binary Tree Maximum Path Sum

---

> ## 🚀 Next Up: Phase 4 — Expert Problems
> Digit DP, Bitmask DP, DP on Graphs

────────────────────

────────────────────

---

## 🔢 Phase 4 — Digit DP

---

### What Is Digit DP?

Count integers in range [1, N] that satisfy some property about their digits — without looping through every number.


Key insight: Build numbers digit by digit (left to right).
At each step, track whether we're still "tight" (bounded by N).


---

### The Three Core Dimensions

| Dimension | Meaning |
|---|---|
| `pos` | Which position are we filling? |
| `tight` | Are we still bounded by N's digits? |
| `extra` | Problem-specific state (sum, flags, mask…) |

---

### The Tight Constraint


N = 357

At each position, two paths:

  Pick d < N[pos]  →  tight becomes FALSE (now FREE)
                       rest of digits can be anything 0-9

  Pick d = N[pos]  →  tight stays TRUE
                       still constrained by next digit of N

  Pick d > N[pos]  →  SKIP (would exceed N)


int limit = tight ? N[pos] : 9;
for (int d = 0; d <= limit; d++) {
    boolean newTight = tight && (d == limit);
    // recurse with newTight
}


---

### The Universal Template

```java
String s = String.valueOf(n);
Integer[][][] memo = new Integer[s.length()][2][EXTRA_SIZE];

int solve(int pos, int tight, int extra) {
    if (pos == s.length()) return isValid(extra) ? 1 : 0;

    if (memo[pos][tight][extra] != null)
        return memo[pos][tight][extra];

    int limit = tight == 1 ? (s.charAt(pos) - '0') : 9;
    int result = 0;

    for (int d = 0; d <= limit; d++) {
        int newTight = (tight == 1 && d == limit) ? 1 : 0;
        int newExtra = update(extra, d);  // problem-specific
        result += solve(pos + 1, newTight, newExtra);
    }

    return memo[pos][tight][extra] = result;
}
// Start: solve(0, 1, initialExtra)

────────────────────

1. Count Numbers with Unique Digits 🟡

LeetCode #357 — Medium

Count numbers with all unique digits in range [0, 10^n].
n=2 → 91  (0 to 99, all with unique digits)

Key Insight — Combinatorics Not Full DP

1-digit:  0-9                     → 10
2-digit:  first=9 (1-9), rest=9   → 9×9 = 81
3-digit:  9 × 9 × 8               → 648
...

Each new digit: availableDigits-- (one fewer choice)

❓ Why Second Digit = 9 Not 8?

First digit: 1-9 (no zero) → 9 choices
Second digit: 0-9 minus first digit → 9 choices (zero IS available)

Example: first=3 → second can be 0,1,2,4,5,6,7,8,9 → 9 ✅
(removed 3, but gained back 0)

4-Step Breakdown

┌────────────┬────────────────────────────────────────────────┐
│ Step       │ Answer                                         │
├────────────┼────────────────────────────────────────────────┤
│ State      │ uniqueDigits = count of i-digit unique numbers │
├────────────┼────────────────────────────────────────────────┤
│ Recurrence │ uniqueDigits *= availableDigits--              │
├────────────┼────────────────────────────────────────────────┤
│ Base       │ 1-digit = 10                                   │
├────────────┼────────────────────────────────────────────────┤
│ Answer     │ Sum across all digit lengths                   │
└────────────┴────────────────────────────────────────────────┘

Solution

class Solution {
    public int countNumbersWithUniqueDigits(int n) {
        if (n == 0) return 1;
        int result = 10;
        int uniqueDigits = 9;
        int availableDigits = 9;
        for (int i = 2; i <= n; i++) {
            uniqueDigits *= availableDigits;
            result += uniqueDigits;
            availableDigits--;
        }
        return result;
    }
}

────────────────────

2. Numbers At Most N Given Digit Set 🔴

LeetCode #902 — Hard

digits = ["1","3","5","7"],  N = 357  →  48
Build numbers using only the given digits, count how many ≤ N.

Key Insight — Split Into Two Cases

Case 1: Shorter than N All L-digit numbers (L < len(N)) are automatically ≤ N. Count = D^1 + D^2 + ... + D^(len-1)    where D = digits.length

Case 2: Same length as N (tight constraint) Go position by position:
    Count digits < N[pos]  →  each × D^remaining
    If N[pos] in set       →  stay tight, continue
    If N[pos] not in set   →  tight path dies, stop If all positions matched → add 1 for N itself

❓ Why "smaller × D^remaining"?

Picking d < N[pos] → we're now FREE.
The remaining positions each have D choices freely.
→ D × D × ... = D^remaining combinations ✅

4-Step Breakdown

┌────────────┬───────────────────────────────────────────────────┐
│ Step       │ Answer                                            │
├────────────┼───────────────────────────────────────────────────┤
│ State      │ Position + tight (implicit in loop)               │
├────────────┼───────────────────────────────────────────────────┤
│ Recurrence │ count += smallerDigits × D^remaining per position │
├────────────┼───────────────────────────────────────────────────┤
│ Base       │ Shorter numbers = D^1 + ... + D^(k-1)             │
├────────────┼───────────────────────────────────────────────────┤
│ Answer     │ Sum of all cases                                  │
└────────────┴───────────────────────────────────────────────────┘

Solution

class Solution {
    public int atMostNGivenDigitSet(String[] digits, int n) {
        String s = String.valueOf(n);
        int k = s.length(), D = digits.length;
        int result = 0;

        // Case 1: shorter numbers
        for (int L = 1; L < k; L++) {
            int power = 1;
            for (int i = 0; i < L; i++) power *= D;
            result += power;
        }

        // Case 2: same-length (tight)
        for (int i = 0; i < k; i++) {
            int smaller = 0;
            for (String d : digits)
                if (d.charAt(0) < s.charAt(i)) smaller++;

            int power = 1;
            for (int j = 0; j < k - 1 - i; j++) power *= D;
            result += smaller * power;

            boolean found = false;
            for (String d : digits)
                if (d.charAt(0) == s.charAt(i)) { found = true; break; }

            if (!found) return result;
            if (i == k - 1) result++;
        }

        return result;
    }
}

Trace —  digits=["1","3","5","7"] ,  N=357 

k=3, D=4

Case 1 (shorter): L=1: 4 → result=4 L=2: 16 → result=20

Case 2 (tight): i=0: N[0]='3', smaller={1}→1,  power=16 → result=36, '3' found ✅ i=1: N[1]='5', smaller={1,3}→2, power=4  → result=44, '5' found ✅ i=2: N[2]='7', smaller={1,3,5}→3, power=1 → result=47, '7' found ✅
                 last position → result++ → 48

return 48 ✅

────────────────────

3. Digit DP Template — General Pattern 🔴

❓ When To Use Template vs Iterative?

Simple structure (like #902): → Iterative is fine — manual counting per position

Complex extra state: → Use recursive + memoization template → Works for ANY digit DP problem without redesigning

Template Applied — Count Numbers Containing Digit '7'

class Solution {
    String s;
    Integer[][][] memo;

    public int countWith7(int n) {
        s = String.valueOf(n);
        memo = new Integer[s.length()][2][2];
        return solve(0, 1, 0);
    }

    int solve(int pos, int tight, int has7) {
        if (pos == s.length()) return has7;
        if (memo[pos][tight][has7] != null)
            return memo[pos][tight][has7];

        int limit = tight == 1 ? (s.charAt(pos) - '0') : 9;
        int result = 0;
        for (int d = 0; d <= limit; d++) {
            int newTight = (tight == 1 && d == limit) ? 1 : 0;
            int newHas7  = (has7 == 1 || d == 7) ? 1 : 0;
            result += solve(pos + 1, newTight, newHas7);
        }
        return memo[pos][tight][has7] = result;
    }
}

────────────────────

📊 Digit DP Pattern Summary

┌────────────────────────────┬────────────────────┬─────────────────┐
│ Problem                    │ Extra State        │ Approach        │
├────────────────────────────┼────────────────────┼─────────────────┤
│ Count Unique Digits (#357) │ none               │ combinatorics   │
├────────────────────────────┼────────────────────┼─────────────────┤
│ Numbers At Most N (#902)   │ none               │ iterative tight │
├────────────────────────────┼────────────────────┼─────────────────┤
│ Has digit '7'              │ has7 (boolean)     │ template + memo │
├────────────────────────────┼────────────────────┼─────────────────┤
│ Digit sum = K              │ remainingSum (int) │ template + memo │
├────────────────────────────┼────────────────────┼─────────────────┤
│ No adjacent same digits    │ lastDigit (int)    │ template + memo │
└────────────────────────────┴────────────────────┴─────────────────┘

────────────────────

✅ Digit DP Completion Checklist

✓ Count Numbers with Unique Digits (#357)
✓ Numbers At Most N Given Digit Set (#902)
✓ Universal Template (has7 example)

────────────────────

🚀 Next Up: Bitmask DP
When the state is "which subset of items have I used?"

────────────────────
---

## 🎭 Phase 4 — Bitmask DP

---

### What Is Bitmask DP?

Use when you need to track **which subset of items** have been used.


n items → represent "which are used" as bits in an integer

mask = 0110  →  items {1, 2} included  (bits 1 and 2 set)
mask = 1111  →  all 4 items included
mask = 0000  →  nothing included


---

### The 4 Essential Bit Operations

```java
// Check if item i is in mask
((mask >> i) & 1) == 1

// Add item i to mask
mask | (1 << i)

// Remove item i from mask
mask ^ (1 << i)      // only when i IS in mask
mask & ~(1 << i)     // safe always

// Is mask full? (all n items used)
mask == (1 << n) - 1

────────────────────

When To Use It?

✅ Must track which items from a set have been used
✅ n is small (n ≤ 20), because 2^n states
✅ Order of selection matters
✅ Need to count or optimize over all subsets/orderings

────────────────────

1. Travelling Salesman Problem (TSP) 🔴

Classic Bitmask DP — Hard

Visit all n cities exactly once, return to start, minimize total distance.

❓ Why Brute Force Fails?

n cities → n! routes
n=15: 1.3 trillion → too slow

Bitmask DP: O(n² × 2^n)
n=15: 15² × 2^15 ≈ 7 million → fine ✅

4-Step Breakdown

┌────────────┬──────────────────────────────────────────────────────────────────────────┐
│ Step       │ Answer                                                                   │
├────────────┼──────────────────────────────────────────────────────────────────────────┤
│ State      │ dp[mask][i] = min cost visiting cities in mask, ending at city i         │
├────────────┼──────────────────────────────────────────────────────────────────────────┤
│ Recurrence │ dp[mask][i] = min(dp[mask^(1<<i)][j] + dist[j][i]) for all j in prevMask │
├────────────┼──────────────────────────────────────────────────────────────────────────┤
│ Base       │ dp[1<<0][0] = 0 (start at city 0, cost 0)                                │
├────────────┼──────────────────────────────────────────────────────────────────────────┤
│ Answer     │ min(dp[full][i] + dist[i][0]) for all i                                  │
└────────────┴──────────────────────────────────────────────────────────────────────────┘

Solution

class TSP {
    public int tsp(int[][] dist) {
        int n = dist.length;
        int full = (1 << n) - 1;
        int[][] dp = new int[1 << n][n];
        for (int[] row : dp) Arrays.fill(row, Integer.MAX_VALUE / 2);
        dp[1][0] = 0;

        for (int mask = 1; mask <= full; mask++) {
            for (int i = 0; i < n; i++) {
                if ((mask & (1 << i)) == 0) continue;
                if (dp[mask][i] == Integer.MAX_VALUE / 2) continue;
                for (int j = 0; j < n; j++) {
                    if ((mask & (1 << j)) != 0) continue;
                    int newMask = mask | (1 << j);
                    dp[newMask][j] = Math.min(dp[newMask][j],
                                              dp[mask][i] + dist[i][j]);
                }
            }
        }

        int ans = Integer.MAX_VALUE;
        for (int i = 1; i < n; i++)
            ans = Math.min(ans, dp[full][i] + dist[i][0]);
        return ans;
    }
}

Trace — 3 Cities

dist: 0→1=10, 0→2=15, 1→2=12

dp[001][0] = 0  (start)

mask=001: 0→1: dp[011][1]=10 | 0→2: dp[101][2]=15
mask=011: 1→2: dp[111][2]=22
mask=101: 2→1: dp[111][1]=27

Answer: dp[111][2]+dist[2][0]=22+15=37
        dp[111][1]+dist[1][0]=27+10=37
→ 37 ✅   Route: 0→1→2→0

────────────────────

2. Beautiful Arrangement 🟡

LeetCode #526 — Medium

Place 1 to n in positions 1 to n. At each position i, either  num%i==0  or  i%num==0 . Count valid arrangements.

Key Insight — popcount = position

mask = 0110 → 2 bits set → 2 numbers placed → filling position 3

Position to fill next = Integer.bitCount(mask) + 1
You don't need a separate position variable — mask encodes it! ✅

4-Step Breakdown

┌────────────┬──────────────────────────────────────────────────────────────────────────────┐
│ Step       │ Answer                                                                       │
├────────────┼──────────────────────────────────────────────────────────────────────────────┤
│ State      │ dp[mask] = ways to arrange numbers in mask in first popcount(mask) positions │
├────────────┼──────────────────────────────────────────────────────────────────────────────┤
│ Recurrence │ For each i in mask: if valid at pos → dp[mask] += dp[mask^(1<<i)]            │
├────────────┼──────────────────────────────────────────────────────────────────────────────┤
│ Base       │ dp[0] = 1                                                                    │
├────────────┼──────────────────────────────────────────────────────────────────────────────┤
│ Answer     │ dp[(1<<n)-1]                                                                 │
└────────────┴──────────────────────────────────────────────────────────────────────────────┘

Solution

class Solution {
    public int countArrangement(int n) {
        int[] dp = new int[1 << n];
        dp[0] = 1;
        for (int mask = 1; mask < (1 << n); mask++) {
            int pos = Integer.bitCount(mask);
            for (int i = 0; i < n; i++) {
                if ((mask & (1 << i)) == 0) continue;
                int num = i + 1;
                if (num % pos == 0 || pos % num == 0)
                    dp[mask] += dp[mask ^ (1 << i)];
            }
        }
        return dp[(1 << n) - 1];
    }
}

Trace — n=3

dp[000]=1
dp[001]=1  (num=1, pos=1: 1%1=0✅)
dp[010]=1  (num=2, pos=1: 2%1=0✅)
dp[100]=1  (num=3, pos=1: 3%1=0✅)
dp[011]=2  (num=1@pos2: 2%1✅ + num=2@pos2: 2%2✅)
dp[101]=1  (num=1@pos2: 2%1✅ | num=3@pos2: ❌)
dp[110]=1  (num=2@pos2: 2%2✅ | num=3@pos2: ❌)
dp[111]=3  (num=1@pos3: 3%1✅ + num=3@pos3: 3%3✅×dp[011])
→ 3 ✅

────────────────────

📊 Bitmask DP Pattern Summary

┌───────────────────────┬──────────────────┬────────────────────┐
│ Problem               │ State            │ Goal               │
├───────────────────────┼──────────────────┼────────────────────┤
│ TSP                   │ dp[mask][i] (2D) │ minimize cost      │
├───────────────────────┼──────────────────┼────────────────────┤
│ Beautiful Arrangement │ dp[mask] (1D)    │ count arrangements │
└───────────────────────┴──────────────────┴────────────────────┘

┌─────────────────┬─────────────────────────────────────────────────┐
│ Pattern         │ When to use                                     │
├─────────────────┼─────────────────────────────────────────────────┤
│ 2D: dp[mask][i] │ when current item matters (TSP — "where am I?") │
├─────────────────┼─────────────────────────────────────────────────┤
│ 1D: dp[mask]    │ when position = popcount(mask) encodes enough   │
└─────────────────┴─────────────────────────────────────────────────┘

────────────────────

✅ Bitmask DP Completion Checklist

✓ Travelling Salesman Problem (TSP)
✓ Beautiful Arrangement (#526)

────────────────────

🚀 Next Up: DP on Graphs
Longest Path in DAG, Floyd-Warshall, Number of Ways to Reach Destination

────────────────────
---

## 📊 Phase 4 — DP on Graphs

---

### What Makes DP Work On Graphs?


Golden rule of DP: subproblems must NOT depend on each other circularly.

On graphs: to compute dp[node], we need dp[predecessors] first.
This is only safe if the graph has NO CYCLES.

Graph with no cycles = DAG (Directed Acyclic Graph) ✅


---

### What Is A DAG?


DAG = Directed Acyclic Graph Directed: edges have direction (A→B ≠ B→A) Acyclic:  no cycles — you can never go in circles

Example: 0 → 1 → 3 0 → 2 → 3
        ↓
        4

Valid topological order: 0, 1, 2, 3, 4
(every node comes AFTER all its predecessors)


---

### General Pattern


Step 1: Find topological order of nodes
Step 2: Process nodes in that order
Step 3: dp[node] = f(dp[predecessor1], dp[predecessor2], ...)

Each node only uses already-computed predecessor values. ✅


---

### 1. Longest Path in a DAG


Find the longest weighted path from any node to any node.

Graph: 0 →(3)→ 1 0 →(5)→ 2 1 →(2)→ 3 2 →(4)→ 3


#### 4-Step Breakdown

| Step | Answer |
|---|---|
| **State** | `dp[node]` = longest path ending at node |
| **Recurrence** | `dp[node] = max(dp[prev] + weight(prev→node))` for all predecessors |
| **Base** | `dp[node] = 0` for nodes with no incoming edges |
| **Answer** | `max over all dp[node]` |

#### Solution

```java
int[] dp = new int[n];
for (int node : topoOrder) {
    for (int[] edge : incomingEdges[node]) {
        int prev = edge[0], weight = edge[1];
        dp[node] = Math.max(dp[node], dp[prev] + weight);
    }
}
int answer = 0;
for (int d : dp) answer = Math.max(answer, d);

Trace

Topo order: 0, 1, 2, 3

dp[0] = 0
dp[1] = dp[0] + 3 = 3
dp[2] = dp[0] + 5 = 5
dp[3] = max(dp[1]+2, dp[2]+4) = max(5, 9) = 9 ✅

Longest path: 0 → 2 → 3  (weight 9)

────────────────────

2. Number of Ways to Reach Destination

Count distinct paths from source to destination in a DAG.

0 → 1 → 3
0 → 2 → 3

Answer = 2

4-Step Breakdown

┌────────────┬─────────────────────────────────────────────────────────┐
│ Step       │ Answer                                                  │
├────────────┼─────────────────────────────────────────────────────────┤
│ State      │ dp[node] = number of distinct paths from source to node │
├────────────┼─────────────────────────────────────────────────────────┤
│ Recurrence │ dp[node] = sum(dp[prev]) for all predecessors           │
├────────────┼─────────────────────────────────────────────────────────┤
│ Base       │ dp[source] = 1                                          │
├────────────┼─────────────────────────────────────────────────────────┤
│ Answer     │ dp[destination]                                         │
└────────────┴─────────────────────────────────────────────────────────┘

Solution

int[] dp = new int[n];
dp[source] = 1;
for (int node : topoOrder) {
    for (int[] edge : incomingEdges[node]) {
        dp[node] += dp[edge[0]];
    }
}
return dp[destination];

Trace

Source=0, Destination=3

dp[0] = 1  (source)
dp[1] = dp[0] = 1
dp[2] = dp[0] = 1
dp[3] = dp[1] + dp[2] = 2 ✅

────────────────────

3. Floyd-Warshall (All-Pairs Shortest Path) 🔴

Find shortest path between EVERY pair of nodes.
Works on graphs WITH cycles (no negative cycles).

The Key Idea

Instead of "which nodes visited", ask:
"which nodes are we ALLOWED to use as intermediates?"

dp[k][i][j] = shortest path i→j using only nodes 0..k as stops

k=-1:   only direct edges (no intermediates)
k=n-1:  any node can be intermediate ✅

❓ Why Does The Order Of k Matter?

When we try k as a new intermediate: i → k → j

dist[i][k] and dist[k][j] were computed in earlier k iterations.
They already include all optimal sub-paths using nodes 0..k-1.
So adding k builds on top of all previous work. ✅

4-Step Breakdown

┌────────────┬───────────────────────────────────────────────────────┐
│ Step       │ Answer                                                │
├────────────┼───────────────────────────────────────────────────────┤
│ State      │ dist[i][j] = shortest path from i to j                │
├────────────┼───────────────────────────────────────────────────────┤
│ Recurrence │ dist[i][j] = min(dist[i][j], dist[i][k] + dist[k][j]) │
├────────────┼───────────────────────────────────────────────────────┤
│ Base       │ Direct edges; dist[i][i] = 0; no edge = INF           │
├────────────┼───────────────────────────────────────────────────────┤
│ Answer     │ dist[i][j] for any pair (i, j)                        │
└────────────┴───────────────────────────────────────────────────────┘

Solution

class Solution {
    public int[][] floydWarshall(int n, int[][] edges) {
        int INF = Integer.MAX_VALUE / 2;
        int[][] dist = new int[n][n];

        // Initialize
        for (int[] row : dist) Arrays.fill(row, INF);
        for (int i = 0; i < n; i++) dist[i][i] = 0;
        for (int[] e : edges) dist[e[0]][e[1]] = e[2];

        // Relax through each intermediate k
        for (int k = 0; k < n; k++)
            for (int i = 0; i < n; i++)
                for (int j = 0; j < n; j++)
                    if (dist[i][k] + dist[k][j] < dist[i][j])
                        dist[i][j] = dist[i][k] + dist[k][j];

        return dist;
    }
}

Trace — 3 Nodes

Initial:
       0    1    2 0  [ 0    3   INF ] 1  [INF   0    2  ] 2  [ 7   INF   0  ]

k=0: dist[2][1] = min(INF, dist[2][0]+dist[0][1]) = 7+3 = 10

k=1: dist[0][2] = min(INF, dist[0][1]+dist[1][2]) = 3+2 = 5

k=2: dist[1][0] = min(INF, dist[1][2]+dist[2][0]) = 2+7 = 9

Final:
       0    1    2 0  [ 0    3    5 ] 1  [ 9    0    2 ] 2  [ 7   10    0 ] ✅

────────────────────

📊 DP on Graphs Pattern Summary

┌────────────────┬─────────────────────┬───────────────────────────────────┬────────────────────┐
│ Problem        │ Graph Type          │ State                             │ Recurrence         │
├────────────────┼─────────────────────┼───────────────────────────────────┼────────────────────┤
│ Longest Path   │ DAG                 │ dp[node] = max length ending here │ max(dp[prev] + w)  │
├────────────────┼─────────────────────┼───────────────────────────────────┼────────────────────┤
│ Count Paths    │ DAG                 │ dp[node] = paths from source      │ sum(dp[prev])      │
├────────────────┼─────────────────────┼───────────────────────────────────┼────────────────────┤
│ Floyd-Warshall │ Any (no neg cycles) │ dist[i][j]                        │ min(direct, via k) │
└────────────────┴─────────────────────┴───────────────────────────────────┴────────────────────┘

DAG vs Floyd-Warshall

DAG problems:     process in topological order
                  each node uses predecessor values

Floyd-Warshall:   no topological order needed
                  outer loop = "which intermediate to allow"
                  builds up by expanding allowed intermediates

────────────────────

✅ DP on Graphs Completion Checklist

✓ Longest Path in DAG
✓ Number of Ways to Reach Destination
✓ Floyd-Warshall (All-Pairs Shortest Path)

────────────────────

🎉 Phase 4 Complete — DP Study Guide Done!

────────────────────