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