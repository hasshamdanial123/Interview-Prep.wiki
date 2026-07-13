Binary Search — Complete Study Guide (Java)

Target: Senior Software Engineer / SDE 2 interviews.
Goal: Recognize when a problem is secretly a binary search, write it bug-free, and always discuss time/space complexity + follow-ups.

This guide takes you from the classic template all the way to Median of Two Sorted Arrays (LC 4, Hard). Every problem includes: theory, a 4-step breakdown, Java code, a trace, complexity, and an interviewer's-angle note.

The Core Mental Model

Binary search is not about sorted arrays. It is about finding the boundary of a monotonic yes/no condition — a condition whose answers form the shape:

F  F  F  T  T  T  T
         ^
   the boundary (first TRUE) is what we hunt for

A sorted array is just the most common place such a condition exists.

┌─────────────────────┬─────────────────────────────────────────────────────────────────────────┐
│ Concept             │ Meaning                                                                 │
├─────────────────────┼─────────────────────────────────────────────────────────────────────────┤
│ Monotonic predicate │ A yes/no test that flips false → true exactly once and never back.      │
├─────────────────────┼─────────────────────────────────────────────────────────────────────────┤
│ Search space        │ The range we halve each step — array indices or a numeric answer range. │
├─────────────────────┼─────────────────────────────────────────────────────────────────────────┤
│ Feasibility check   │ The predicate function; must be monotonic over the search space.        │
├─────────────────────┼─────────────────────────────────────────────────────────────────────────┤
│ Boundary            │ The first (or last) point where the predicate is true — the answer.     │
└─────────────────────┴─────────────────────────────────────────────────────────────────────────┘

Complexity of the core loop:  O(log n)  time,  O(1)  space (iterative).

The Two Templates (Reference Card)

A binary search is a matched set of 4 decisions. Pick your interval convention and the rest are forced. Never mix rows across the two columns.

┌────────────────────────┬─────────────────────────────────┬─────────────────────────────────┐
│ Decision               │ Template A — Inclusive [lo, hi] │ Template B — Half-open [lo, hi) │
├────────────────────────┼─────────────────────────────────┼─────────────────────────────────┤
│ Initial hi             │ length - 1                      │ length                          │
├────────────────────────┼─────────────────────────────────┼─────────────────────────────────┤
│ Meaning of hi          │ a real index to check           │ a fence, one past the range     │
├────────────────────────┼─────────────────────────────────┼─────────────────────────────────┤
│ Space empty when       │ lo > hi                         │ lo == hi                        │
├────────────────────────┼─────────────────────────────────┼─────────────────────────────────┤
│ Loop condition         │ while (lo <= hi)                │ while (lo < hi)                 │
├────────────────────────┼─────────────────────────────────┼─────────────────────────────────┤
│ Keep mid as candidate? │ no — hi = mid - 1               │ yes — hi = mid                  │
├────────────────────────┼─────────────────────────────────┼─────────────────────────────────┤
│ Best for               │ exact match                     │ boundaries                      │
└────────────────────────┴─────────────────────────────────┴─────────────────────────────────┘

Template A — exact match

int binarySearch(int[] nums, int target) {
    int lo = 0, hi = nums.length - 1;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;   // overflow-safe midpoint
        if (nums[mid] == target) return mid;
        else if (nums[mid] < target) lo = mid + 1;
        else hi = mid - 1;
    }
    return -1;
}

Template B — boundary (first TRUE)

int firstTrue(int[] nums) {
    int lo = 0, hi = nums.length;       // hi = length (half-open)
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (condition(nums[mid])) hi = mid;   // mid might be answer → keep
        else lo = mid + 1;                    // mid rejected → discard
    }
    return lo;                          // lo == hi == first true index
}

Why mixing breaks: Template A loop ( <= ) with  hi = mid  → infinite loop. Template B loop ( < ) with  hi = mid - 1  → skips the answer.

Overflow rule: always  mid = lo + (hi - lo) / 2 , never  (lo + hi) / 2 .

The Mapping Recipe

┌────────────────────┬────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│ Step               │ Question                                                                                                                               │
├────────────────────┼────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ Q1. Goal           │ Underline exactly what is requested.                                                                                                   │
├────────────────────┼────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ Q2. First or last? │ "smallest/first/minimum that satisfies" → first TRUE (lowerBound). "largest/last/maximum that satisfies" → last TRUE (upperBound - 1). │
├────────────────────┼────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ Q3. Condition      │ The property becomes the yes/no test — phrased so FALSE comes first (>= or >), never </<=.                                             │
├────────────────────┼────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ Q4. Sanity check   │ Verify the condition produces F...F T...T on a tiny example.                                                                           │
└────────────────────┴────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘

Golden rule: In Template B the condition is always on the  >=  /  >  side. For "≤ / largest" problems, find the  >  boundary and subtract 1.

────────────────────

Phase 1 — Foundations

1.1 Classic Search (LC 704)

Theory: Look at the middle; equal → done; too small → search right; too big → search left. Each step discards half.

4-Step: Search space  [0, n-1]  inclusive · Condition  nums[mid] == target  · Shrink  lo=mid+1  /  hi=mid-1  · Answer  mid  or  -1 .

int search(int[] nums, int target) {
    int lo = 0, hi = nums.length - 1;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;
        if (nums[mid] == target) return mid;
        else if (nums[mid] < target) lo = mid + 1;
        else hi = mid - 1;
    }
    return -1;
}

Trace  nums = [-1,0,3,5,9,12] ,  target = 9 : mid=2 (3<9 → lo=3); mid=4 (9==9) → return 4.

Complexity: O(log n) time, O(1) space.

Interviewer's angle: a warm-up. You lose points only by botching  <=  or  mid ± 1 . Say the overflow-safe midpoint out loud.

1.2 Search Insert Position (LC 35)

Theory: Same as classic, but if missing, return where it would go. When the loop ends,  lo  sits exactly on the insertion point.

Why  lo ? Invariant: everything left of  lo  is  < target ; everything right of  hi  is  > target . When they cross,  lo  is the first index not  < target .

int searchInsert(int[] nums, int target) {
    int lo = 0, hi = nums.length - 1;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;
        if (nums[mid] == target) return mid;
        else if (nums[mid] < target) lo = mid + 1;
        else hi = mid - 1;
    }
    return lo;   // only change vs classic
}

Trace  nums = [1,3,5,6] ,  target = 4 : mid=1 (3<4 → lo=2); mid=2 (5>4 → hi=1); loop ends  lo=2  → return 2.

Complexity: O(log n) time, O(1) space.

1.3 First & Last Occurrence (LC 34)

Theory: With duplicates, don't return on the first match — record it and keep shrinking toward the boundary.

First occurrence — on a match, keep going left:

int firstOccurrence(int[] nums, int target) {
    int lo = 0, hi = nums.length - 1, ans = -1;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;
        if (nums[mid] == target) { ans = mid; hi = mid - 1; }
        else if (nums[mid] < target) lo = mid + 1;
        else hi = mid - 1;
    }
    return ans;
}

Last occurrence — on a match, keep going right:

int lastOccurrence(int[] nums, int target) {
    int lo = 0, hi = nums.length - 1, ans = -1;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;
        if (nums[mid] == target) { ans = mid; lo = mid + 1; }
        else if (nums[mid] < target) lo = mid + 1;
        else hi = mid - 1;
    }
    return ans;
}

Pitfall: In this inclusive  <=  template you must use  hi = mid - 1  /  lo = mid + 1  even on a match. Writing  hi = mid  causes an infinite loop.

Complexity: O(log n) time, O(1) space.

1.4 Count Occurrences

Theory:  count = last - first + 1  (the  +1  is inclusive fence-post counting). Guard the not-found case.

int countOccurrences(int[] nums, int target) {
    int first = firstOccurrence(nums, target);
    if (first == -1) return 0;
    int last = lastOccurrence(nums, target);
    return last - first + 1;
}

Trace  nums = [1,2,2,2,3] ,  target = 2 : first=1, last=3 →  3 - 1 + 1 = 3 .

Interviewer's angle: they watch for the  +1  and the not-found guard.

────────────────────

Phase 2 — The Boundary Template

2.1 lowerBound & upperBound

// first index with nums[i] >= target
int lowerBound(int[] nums, int target) {
    int lo = 0, hi = nums.length;
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (nums[mid] >= target) hi = mid;
        else lo = mid + 1;
    }
    return lo;
}

// first index with nums[i] > target
int upperBound(int[] nums, int target) {
    int lo = 0, hi = nums.length;
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (nums[mid] > target) hi = mid;   // only change: >= became >
        else lo = mid + 1;
    }
    return lo;
}

┌──────────────────────────┬─────────────────────────────────────────┐
│ Want                     │ Formula                                 │
├──────────────────────────┼─────────────────────────────────────────┤
│ First occurrence         │ lowerBound(target)                      │
├──────────────────────────┼─────────────────────────────────────────┤
│ Last occurrence          │ upperBound(target) - 1                  │
├──────────────────────────┼─────────────────────────────────────────┤
│ Count                    │ upperBound(target) - lowerBound(target) │
├──────────────────────────┼─────────────────────────────────────────┤
│ Insert position          │ lowerBound(target)                      │
├──────────────────────────┼─────────────────────────────────────────┤
│ Ceil (smallest ≥ target) │ lowerBound(target)                      │
├──────────────────────────┼─────────────────────────────────────────┤
│ Floor (largest ≤ target) │ upperBound(target) - 1                  │
└──────────────────────────┴─────────────────────────────────────────┘

Trace  lowerBound([1,3,5,7,9,11], 5) : mid=3 (7≥5 → hi=3); mid=1 (3<5 → lo=2); mid=2 (5≥5 → hi=2); stop → 2.

Complexity: O(log n) time, O(1) space.

2.2 Ceiling (smallest element ≥ x)

int ceiling(int[] nums, int x) {
    int idx = lowerBound(nums, x);
    if (idx == nums.length) return -1;
    return nums[idx];
}

Trace  [2,4,6,8,10] , x=5 → 6. x=11 → -1.

2.3 Floor (largest element ≤ x)

Never test  <= x  (reversed T...T F...F breaks Template B). Find first element  > x , then step back one.

int floor(int[] nums, int x) {
    int idx = upperBound(nums, x);
    if (idx == 0) return -1;
    return nums[idx - 1];
}

Trace  [2,4,6,8,10] , x=7 →  upperBound=3  →  nums[2]  = 6.

2.4 Find Peak Element (LC 162) — binary search without sorting

Theory: Compare  mid  to its right neighbor. Uphill ( nums[mid] < nums[mid+1] ) → peak to the right. Downhill → peak at  mid  or left.

int findPeakElement(int[] nums) {
    int lo = 0, hi = nums.length - 1;
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (nums[mid] > nums[mid + 1]) hi = mid;
        else lo = mid + 1;
    }
    return lo;
}

Trace  [1,2,1,3,5,6,4] : mid=3 (3<5 → lo=4); mid=5 (6>4 → hi=5); mid=4 (5<6 → lo=5); stop → 5.

Complexity: O(log n) time, O(1) space.

Interviewer's angle: binary search needs a monotonic decision, not a sorted array.

────────────────────

Phase 3 — Rotated Sorted Arrays

3.1 Find Minimum (LC 153)

Theory: Compare  mid  to the right end.  nums[mid] > nums[hi]  → min to the right; else min at  mid  or left. Anchor to the right end for an unambiguous signal.

int findMin(int[] nums) {
    int lo = 0, hi = nums.length - 1;
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (nums[mid] > nums[hi]) lo = mid + 1;
        else hi = mid;
    }
    return nums[lo];
}

Trace  [4,5,6,7,0,1,2] : mid=3 (7>2 → lo=4); mid=5 (1<2 → hi=5); mid=4 (0<1 → hi=4); stop →  nums[4]  = 0.

Complexity: O(log n) time, O(1) space.

3.2 Search in Rotated Array (LC 33)

Theory: At any  mid , one half is always fully sorted. Detect which, check if target lies in that sorted half's range, search accordingly.

int search(int[] nums, int target) {
    int lo = 0, hi = nums.length - 1;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;
        if (nums[mid] == target) return mid;
        if (nums[lo] <= nums[mid]) {                        // left half sorted
            if (nums[lo] <= target && target < nums[mid]) hi = mid - 1;
            else lo = mid + 1;
        } else {                                             // right half sorted
            if (nums[mid] < target && target <= nums[hi]) lo = mid + 1;
            else hi = mid - 1;
        }
    }
    return -1;
}

Trace  [4,5,6,7,0,1,2] , target 0: mid=3 left sorted, 0∉[4,7) → lo=4; mid=5 left  [0,1]  sorted, 0∈[0,1) → hi=4; mid=4 == 0 → return 4.

Complexity: O(log n) time, O(1) space.

3.3 Search in Rotated Array II — with duplicates (LC 81)

Theory: When  nums[lo] == nums[mid] == nums[hi]  you cannot tell which half is sorted, so shrink both ends.

boolean search(int[] nums, int target) {
    int lo = 0, hi = nums.length - 1;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;
        if (nums[mid] == target) return true;
        if (nums[lo] == nums[mid] && nums[mid] == nums[hi]) { lo++; hi--; }
        else if (nums[lo] <= nums[mid]) {
            if (nums[lo] <= target && target < nums[mid]) hi = mid - 1;
            else lo = mid + 1;
        } else {
            if (nums[mid] < target && target <= nums[hi]) lo = mid + 1;
            else hi = mid - 1;
        }
    }
    return false;
}

Complexity: O(log n) average, O(n) worst case (all equal). O(1) space.

3.4 Single Element in a Sorted Array (LC 540)

Theory: Before the single, pairs start at even indices; after it, at odd. Binary-search on this parity.

int singleNonDuplicate(int[] nums) {
    int lo = 0, hi = nums.length - 1;
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (mid % 2 == 1) mid--;
        if (nums[mid] == nums[mid + 1]) lo = mid + 2;
        else hi = mid;
    }
    return nums[lo];
}

Trace  [1,1,2,3,3,4,4,8,8]  → 2.

Complexity: O(log n) time, O(1) space.

────────────────────

Phase 4 — Binary Search on the Answer

Recipe: (1) recognize "minimize/maximize a value subject to a constraint"; (2) bound the answer range; (3) write a monotonic  canDo(x) ; (4) search for the first (or last) TRUE.

┌──────────────────────┬──────────────────────┬─────────────┬────────────┬────────────────────────────────────────────────────────────┐
│ Type                 │ Bigger candidate is… │ Shape       │ Want       │ Template                                                   │
├──────────────────────┼──────────────────────┼─────────────┼────────────┼────────────────────────────────────────────────────────────┤
│ Minimize the maximum │ easier               │ F...F T...T │ first TRUE │ if feasible: hi=mid; else lo=mid+1 → return lo             │
├──────────────────────┼──────────────────────┼─────────────┼────────────┼────────────────────────────────────────────────────────────┤
│ Maximize the minimum │ harder               │ T...T F...F │ last TRUE  │ if feasible: ans=mid, lo=mid+1; else hi=mid-1 → return ans │
└──────────────────────┴──────────────────────┴─────────────┴────────────┴────────────────────────────────────────────────────────────┘

4.1 Koko Eating Bananas (LC 875)

Theory: Minimum speed  k  to finish within  h  hours. Faster  k  → fewer hours → easier. Search  k ∈ [1, max(piles)] .

int minEatingSpeed(int[] piles, int h) {
    int lo = 1, hi = 0;
    for (int p : piles) hi = Math.max(hi, p);
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (canFinish(piles, mid, h)) hi = mid;
        else lo = mid + 1;
    }
    return lo;
}
boolean canFinish(int[] piles, int k, int h) {
    long hours = 0;
    for (int p : piles) hours += (p + k - 1) / k;   // ceil(p/k)
    return hours <= h;
}

Trace  piles=[3,6,7,11] ,  h=8 : k=6 ✓ hi=6; k=3 ✗ lo=4; k=5 ✓ hi=5; k=4 ✓ hi=4 → 4.

Complexity: O(n · log(max pile)) time, O(1) space.

4.2 Capacity to Ship Packages in D Days (LC 1011)

Theory: Range  [max(weights), sum(weights)] . Bigger capacity → fewer days → easier.

int shipWithinDays(int[] weights, int D) {
    int lo = 0, hi = 0;
    for (int w : weights) { lo = Math.max(lo, w); hi += w; }
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (canShip(weights, mid, D)) hi = mid;
        else lo = mid + 1;
    }
    return lo;
}
boolean canShip(int[] weights, int cap, int D) {
    int days = 1, load = 0;
    for (int w : weights) {
        if (load + w > cap) { days++; load = 0; }
        load += w;
    }
    return days <= D;
}

Trace  [3,2,2,4,1,4] ,  D=3 : cap 10 ✓ hi=10; 7 ✓ hi=7; 5 ✗ lo=6; 6 ✓ hi=6 → 6.

Complexity: O(n · log(sum)) time, O(1) space.

4.3 Split Array Largest Sum (LC 410, Hard)

Theory: Identical twin of ship-packages ( k  =  D , largest-sum = capacity).

int splitArray(int[] nums, int k) {
    int lo = 0, hi = 0;
    for (int n : nums) { lo = Math.max(lo, n); hi += n; }
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (canSplit(nums, mid, k)) hi = mid;
        else lo = mid + 1;
    }
    return lo;
}
boolean canSplit(int[] nums, int maxSum, int k) {
    int pieces = 1, sum = 0;
    for (int n : nums) {
        if (sum + n > maxSum) { pieces++; sum = 0; }
        sum += n;
    }
    return pieces <= k;
}

Trace  [7,2,5,10,8] ,  k=2  → 18 (split  [7,2,5] | [10,8] ).

Complexity: O(n · log(sum)) time, O(1) space.

4.4 Aggressive Cows — Maximize the Minimum (last TRUE)

Theory: Place  C  cows so the minimum pairwise distance is as large as possible. Smaller distance is easier → T...T F...F → last TRUE.

int aggressiveCows(int[] stalls, int C) {
    java.util.Arrays.sort(stalls);
    int lo = 1, hi = stalls[stalls.length - 1] - stalls[0], ans = 0;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;
        if (canPlace(stalls, C, mid)) { ans = mid; lo = mid + 1; }
        else hi = mid - 1;
    }
    return ans;
}
boolean canPlace(int[] stalls, int C, int dist) {
    int count = 1, last = stalls[0];
    for (int i = 1; i < stalls.length; i++) {
        if (stalls[i] - last >= dist) { count++; last = stalls[i]; }
    }
    return count >= C;
}

Trace  [1,2,4,8,9] ,  C=3 : d=4 ✗ hi=3; d=2 ✓ ans=2 lo=3; d=3 ✓ ans=3 lo=4 → 3.

Complexity: O(n log n + n · log(range)) time, O(1) space.

4.5 Kth Smallest Element in a Sorted Matrix (LC 378)

Theory: Rows/columns sorted (not global). Binary-search on the value; feasibility is  count(≤ x) ≥ k . Count in O(n) with a staircase walk from the bottom-left.

int kthSmallest(int[][] matrix, int k) {
    int n = matrix.length;
    int lo = matrix[0][0], hi = matrix[n - 1][n - 1];
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (countLessEqual(matrix, mid) >= k) hi = mid;
        else lo = mid + 1;
    }
    return lo;
}
int countLessEqual(int[][] matrix, int x) {
    int n = matrix.length, count = 0, row = n - 1, col = 0;
    while (row >= 0 && col < n) {
        if (matrix[row][col] <= x) { count += row + 1; col++; }
        else row--;
    }
    return count;
}

Trace  [[1,5,9],[10,11,13],[12,13,15]] ,  k=8 : value search over  [1,15]  → 13.

Complexity: O(n · log(max − min)) time, O(1) space.

────────────────────

Phase 5 — Median of Two Sorted Arrays (LC 4, Hard)

Theory: The median is a partition of the combined array into equal-size left/right halves where every left ≤ every right — found without merging.

Key simplifications: fix  half = (m + n + 1) / 2  so  j = half - i  (one variable); only cross-checks matter; use  ±∞  sentinels; always search the smaller array.

double findMedianSortedArrays(int[] nums1, int[] nums2) {
    if (nums1.length > nums2.length) return findMedianSortedArrays(nums2, nums1);
    int m = nums1.length, n = nums2.length, half = (m + n + 1) / 2;
    int lo = 0, hi = m;
    while (lo <= hi) {
        int i = lo + (hi - lo) / 2;
        int j = half - i;
        int maxLeft1  = (i == 0) ? Integer.MIN_VALUE : nums1[i - 1];
        int minRight1 = (i == m) ? Integer.MAX_VALUE : nums1[i];
        int maxLeft2  = (j == 0) ? Integer.MIN_VALUE : nums2[j - 1];
        int minRight2 = (j == n) ? Integer.MAX_VALUE : nums2[j];
        if (maxLeft1 <= minRight2 && maxLeft2 <= minRight1) {
            if ((m + n) % 2 == 1) return Math.max(maxLeft1, maxLeft2);
            return (Math.max(maxLeft1, maxLeft2) + Math.min(minRight1, minRight2)) / 2.0;
        } else if (maxLeft1 > minRight2) hi = i - 1;
        else lo = i + 1;
    }
    return 0.0;
}

Trace  nums1=[1,3] ,  nums2=[2,7] ,  half=2 :  i=1, j=1  → maxL1=1, minR1=3, maxL2=2, minR2=7 →  1≤7 && 2≤3  ✓. Even →  (max(1,2)+min(3,7))/2  = 2.5.

Complexity: O(log(min(m, n))) time, O(1) space.

Interviewer's angle: expected to be guided. Reward points: partition insight,  j = half - i ,  ±∞  sentinels.

────────────────────

Learning Log (Q&A)

Q1.  <  vs  <= ? Forced by convention. Inclusive  [lo, hi]  →  while (lo <= hi) . Half-open  [lo, hi)  →  while (lo < hi) . Mnemonic: inclusive  hi  → inclusive  <= .

Q2. Return  nums[mid]  or  mid ? For index problems return  mid .

Q3. Why does  lo  hold the insertion position? Invariant: left of  lo  is  < target , right of  hi  is  > target ; when they cross,  lo  is the first slot not  < target .

Q4. First occurrence, which pointer on a match? Move  hi  ( hi = mid - 1 ), record  ans = mid .  hi = mid  here → infinite loop.

Q5. Last occurrence? Move  lo  ( lo = mid + 1 ), record  ans = mid .

Q6. Why  +1  in count?  last - first  counts gaps;  +1  counts elements. Guard  first == -1  → 0.

Q7. Why can't I mix templates?  <=  with  hi = mid  → infinite loop;  <  with  hi = mid - 1  → skips answer.

Q8. upperBound from lowerBound? One char:  >=  →  > . Never  <=  (reversed shape).

Q9. Floor (largest ≤ x)? Never test  <= x . Use  nums[upperBound(x) - 1]  (guard  == 0 ).

Q10. Binary search on unsorted peak array? Needs a monotonic decision, not global sortedness.

Q11. When is it "binary search on the answer"? Phrases: minimize the maximum, maximize the minimum, minimum X such that…, can we do it with X? Ask "is a bigger candidate easier or harder?"

────────────────────

Master Cheat Sheet

┌────────────────────────────┬──────────────────────────┬───────────────────────┬──────────────────────────┐
│ Problem                    │ Pattern                  │ Template              │ Complexity               │
├────────────────────────────┼──────────────────────────┼───────────────────────┼──────────────────────────┤
│ Classic search (704)       │ exact match              │ A (<=)                │ O(log n)                 │
├────────────────────────────┼──────────────────────────┼───────────────────────┼──────────────────────────┤
│ Search insert (35)         │ boundary                 │ A → return lo         │ O(log n)                 │
├────────────────────────────┼──────────────────────────┼───────────────────────┼──────────────────────────┤
│ First/Last/Count (34)      │ boundary w/ record       │ A or lower/upperBound │ O(log n)                 │
├────────────────────────────┼──────────────────────────┼───────────────────────┼──────────────────────────┤
│ lowerBound / upperBound    │ first TRUE               │ B (<, hi=mid)         │ O(log n)                 │
├────────────────────────────┼──────────────────────────┼───────────────────────┼──────────────────────────┤
│ Floor / Ceil               │ boundary                 │ B                     │ O(log n)                 │
├────────────────────────────┼──────────────────────────┼───────────────────────┼──────────────────────────┤
│ Peak element (162)         │ monotonic slope          │ B                     │ O(log n)                 │
├────────────────────────────┼──────────────────────────┼───────────────────────┼──────────────────────────┤
│ Find min rotated (153)     │ compare to right end     │ B                     │ O(log n)                 │
├────────────────────────────┼──────────────────────────┼───────────────────────┼──────────────────────────┤
│ Search rotated (33)        │ one half sorted          │ A                     │ O(log n)                 │
├────────────────────────────┼──────────────────────────┼───────────────────────┼──────────────────────────┤
│ Search rotated + dups (81) │ one half sorted + shrink │ A                     │ O(log n) avg, O(n) worst │
├────────────────────────────┼──────────────────────────┼───────────────────────┼──────────────────────────┤
│ Single element (540)       │ pair parity              │ B                     │ O(log n)                 │
├────────────────────────────┼──────────────────────────┼───────────────────────┼──────────────────────────┤
│ Koko (875)                 │ min-the-max              │ B on answer           │ O(n log max)             │
├────────────────────────────┼──────────────────────────┼───────────────────────┼──────────────────────────┤
│ Ship packages (1011)       │ min-the-max              │ B on answer           │ O(n log sum)             │
├────────────────────────────┼──────────────────────────┼───────────────────────┼──────────────────────────┤
│ Split array (410)          │ min-the-max              │ B on answer           │ O(n log sum)             │
├────────────────────────────┼──────────────────────────┼───────────────────────┼──────────────────────────┤
│ Aggressive cows            │ max-the-min              │ last-TRUE on answer   │ O(n log range)           │
├────────────────────────────┼──────────────────────────┼───────────────────────┼──────────────────────────┤
│ Kth smallest matrix (378)  │ BS on value + count      │ B on answer           │ O(n log range)           │
├────────────────────────────┼──────────────────────────┼───────────────────────┼──────────────────────────┤
│ Median two arrays (4)      │ partition                │ A on smaller array    │ O(log min(m,n))          │
└────────────────────────────┴──────────────────────────┴───────────────────────┴──────────────────────────┘

Universal rules

1.  mid = lo + (hi - lo) / 2  — always overflow-safe.
2. Pick an interval convention; let it force the loop condition and the  mid  update. Never mix.
3. In Template B the condition is always  >=  /  >  (F...F T...T). For "≤ / largest," find the  >  boundary and subtract 1.
4. For "on the answer": bound the range, write a monotonic feasibility check, then first-TRUE (min-the-max) or last-TRUE (max-the-min).
5. Always state time and space complexity, and call out caveats (e.g., duplicates → O(n) worst case).

────────────────────