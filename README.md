# Dynamic Programming Cheat Sheet: Patterns, Complexity Budgets, Common Bugs and Ready-to-Use Templates (Plus What a Sheet Alone Won't Teach You)

A usable dynamic programming cheat sheet needs four things: a pattern table with real time and space costs, a way to map the problem in front of you to one of those patterns, a complexity budget so you know what is feasible before writing code, and the handful of bugs that sink otherwise-correct solutions. All four are below, plus three code templates you can reproduce from memory. At the end, a section on when a static sheet stops helping, including AlgoMonster's current plans (**$99/year** for Pro, **$189** lifetime, free tier available).

> **Quick pick:** if you have read pattern lists before but still fail to name the pattern under interview pressure, structured repetition is what closes the gap. AlgoMonster's Pro plan costs **$99/year** (billed annually, no monthly option) and lifetime access is **$189** one-time; a free tier exists for testing the style first. 👉 [See all AlgoMonster plans and current prices](https://algo.monster/subscribe?fpr=li69)

## The pattern table

Start with the first five rows if your interview is close. 1D sequence, Kadane, both knapsack variants, and the LCS family cover a disproportionate share of what actually shows up. The rest you should recognize, even if you have not memorized every recurrence.

| Pattern | Key idea | Time | Space (optimized) | Classic problems |
| --- | --- | --- | --- | --- |
| 1D sequence | `dp[i]` built from the previous one or two states | O(n) | O(1) | Climbing Stairs 70, House Robber 198, Decode Ways 91 |
| Contiguous subarray (Kadane) | Track best sum ending at each index | O(n) | O(1) | Maximum Subarray 53, Maximum Product Subarray 152 |
| 0/1 knapsack / subset sum | Per item: take it or skip it | O(n·W) | O(W) | Partition Equal Subset Sum 416, Target Sum 494 |
| Unbounded knapsack | Items reusable; loop capacity forward | O(n·W) | O(W) | Coin Change 322, Perfect Squares 279 |
| LCS family | Two prefixes; match or skip | O(m·n) | O(n) | Longest Common Subsequence 1143, Edit Distance 72 |
| LIS | Extend earlier entries, or binary-search tails | O(n²) → O(n log n) | O(n) | Longest Increasing Subsequence 300, Russian Doll Envelopes 354 |
| Palindromes | Interval `dp[i][j]` over substring [i, j] | O(n²) | O(n) | Longest Palindromic Subsequence 516, Palindromic Substrings 647 |
| Grid | `dp[i][j]` from top and left neighbors | O(m·n) | O(n) per row | Unique Paths 62, Minimum Path Sum 64 |
| Interval | Try every split point of [i, j] | O(n³) | O(n²) | Burst Balloons 312, Matrix Chain Multiplication |
| Tree | Post-order; each node carries a state | O(n) | O(h) | House Robber III 337 |
| State machine | A few states per index (held, sold, cooldown) | O(n × states) | O(states) | Best Time to Buy and Sell Stock series |
| Bitmask | State = set of items already handled | O(2ⁿ · n) | O(2ⁿ) | Traveling Salesman, assignment problems |

Two long-standing principles sit underneath all of these. A problem is a DP candidate when it has **overlapping subproblems** (the same state gets revisited, so cache it) and **optimal substructure** (the optimal answer is built from optimal answers to subproblems). A compact way to hold it: DP = recursion + memoization + optimal substructure. If a greedy pass already works, or subproblems never repeat, DP is the wrong tool.

## Matching the problem statement to a pattern

In an interview you rarely get told "this is unbounded knapsack." You get an input type and a phrase. Learn to translate:

| What you see | Likely pattern |
| --- | --- |
| Single array, "maximum sum of contiguous elements" | Kadane |
| Single array, "longest increasing..." | LIS |
| Items + capacity, "each item once" | 0/1 knapsack |
| Items + "unlimited supply" | Unbounded knapsack |
| Two strings, "common subsequence" | LCS |
| Two strings, "minimum edits to transform A into B" | Edit distance |
| Grid, "path from top-left to bottom-right" | Grid DP |
| Tree, "rob houses / place cameras" | Tree DP |
| Range [L, R], "count numbers with property" | Digit DP |
| Set of ≤ 20 items, "visit all" | Bitmask |
| Anywhere: "number of ways to..." | Counting DP (base case `dp[0] = 1`, accumulate transitions) |
| Anywhere: "can you achieve X?" | Feasibility DP (booleans instead of values) |

The phrasing also reveals the *kind* of answer: "minimum/maximum cost or length" means an optimization DP, "count the ways" means counting, and "is it possible" means boolean feasibility. Three states, three different table-filling habits.

## The complexity budget: what input size tells you

Before you write a line of code, the constraints tell you which pattern is even possible. This is the table most cheat sheets leave out, and it saves you from committing to an O(n³) interval DP when the input is a million elements.

| Input size | Feasible complexity | Typical patterns |
| --- | --- | --- |
| n ≤ 20 | O(2ⁿ), O(n·2ⁿ) | Bitmask DP |
| n ≤ 100 | O(n³) | Interval DP |
| n ≤ 1,000 | O(n²) | LCS, edit distance |
| n ≤ 10,000 | O(n log n) | LIS with binary search |
| n ≤ 1,000,000 | O(n) | 1D DP |

The n ≤ 20 row is the giveaway for bitmask problems: 2²⁰ is about one million states, cheap to tabulate. The same problem at n = 40 is a different conversation.

## Common DP bugs and their fixes

These seven mistakes account for most wrong answers in knapsack-family problems. The first two are the classic pair people swap.

| Bug | Fix |
| --- | --- |
| 0/1 knapsack inner loop runs forward | Reverse it: each item must be used at most once |
| Unbounded knapsack inner loop runs backward | Run it forward: items may repeat |
| LCS table is m × n | Use (m+1) × (n+1) with an index offset for empty prefixes |
| Coin change `dp[0]` never initialized | Base case: the empty set makes amount 0 with 0 coins |
| Returning `dp[n-1]` instead of `dp[n]` | Check whether your table is 0-indexed or 1-indexed |
| Recursive solution never checks the cache | Every call reads memo before recursing |
| Mutating the input array to use as the DP table | Copy it, or use a separate `dp` array |

The reverse-vs-forward loop rule deserves a second look, because it is exactly the kind of thing an interviewer asks you to explain out loud.

## Code templates for the three most-used patterns

**0/1 knapsack, space-optimized.** State: `dp[w]` = maximum value achievable with capacity `w`, processing items one at a time.

python
for i in range(len(weights)):
    for w in range(capacity, weights[i] - 1, -1):  # reverse order
        dp[w] = max(dp[w], dp[w - weights[i]] + values[i])


**Coin change (unbounded).** State: `dp[a]` = minimum coins to make amount `a`. Forward loop is correct here because coins repeat.

python
dp = [0] + [float('inf')] * amount
for a in range(1, amount + 1):
    for c in coins:
        if c <= a:
            dp[a] = min(dp[a], dp[a - c] + 1)


**Longest common subsequence.** State: `dp[i][j]` = LCS length of the first `i` characters of `s1` and first `j` of `s2`.

python
for i in range(1, len(s1) + 1):
    for j in range(1, len(s2) + 1):
        if s1[i-1] == s2[j-1]:
            dp[i][j] = dp[i-1][j-1] + 1
        else:
            dp[i][j] = max(dp[i-1][j], dp[i][j-1])


For two-string problems, the rolling-array trick compresses O(m·n) space to O(min(m, n)): keep `prev` and `curr` rows and swap. For Fibonacci-style 1D DP, two variables are enough and no array is needed at all.

## What a dynamic programming cheat sheet cannot do

A sheet tells you the pattern exists. An interview tests whether you can name the pattern within roughly ten minutes and write it without the bugs listed above, on a problem statement deliberately dressed up to hide it. That is recognition under pressure, and it comes from repetition, not from re-reading a table.

This is where pattern-organized training tools earn their keep. AlgoMonster structures prep around patterns rather than a raw problem list: roughly 48 reusable templates, a Flowchart that maps any new problem to its pattern, about 300 curated problems chosen to teach the patterns, Speedrun drills for fast recall, an AI teaching assistant, and a Discord community. Pro content also includes the Foundation course, Company Question Banks, AI Coding Interview practice, a Low-Level Design course, and courses on LLM Fundamentals and Agentic Workflows, with free updates to included content.

Here is the full current plan lineup from AlgoMonster's own pricing page:

| Plan | Price | Billing | What you get | Get it |
| --- | --- | --- | --- | --- |
| Free | $0 | — | Limited lessons and limited AI assistant usage | [Try the free tier](https://algo.monster/subscribe?fpr=li69) |
| Pro Annual | **$99/year** (shown as ~$8.25/mo equivalent) | Annual, one bill per year | All Pro content listed above + free updates | [Start Pro annual](https://algo.monster/subscribe?fpr=li69) |
| Pro Lifetime | **$189** one-time (list price $378) | Single payment, no renewals | Same Pro content + free updates | [Get lifetime access](https://algo.monster/subscribe?fpr=li69) |

Three caveats worth knowing before you click. First, there is no monthly plan, so full access means paying for at least a year up front. Second, no published refund policy appears on the site, which is a reason to work through the free tier before paying rather than after. Third, prices move: third-party reviews have quoted $119–$149/year and as high as $459 for lifetime at various points, while the official page currently shows $99 and $189. Treat the numbers on AlgoMonster's own checkout as the only ones that count. Also note that partner-built courses such as Quant SWE Interview Prep are sold separately, and OOD or SQL interview rounds are not covered by dedicated courses; if your loop includes broad system design or SQL, budget for a second resource. LeetCode's free tier remains a fine zero-cost alternative if you prefer grinding a large bank without templates.

## FAQ

**How is DP different from divide and conquer?** Both split a problem into subproblems. In divide and conquer, the subproblems are independent, like two halves of a merge sort. In DP, the subproblems overlap, and caching those overlaps is the entire point. No overlap means no benefit from memoization.

**Top-down or bottom-up?** Top-down (recursion plus memoization) is faster to write and maps directly onto the recursive definition, which makes it the better interview default. Bottom-up (tabulation) avoids recursion overhead and makes space optimization like rolling arrays easier. Same recurrence either way; pick the one you can finish correctly first.

**When do I use bitmask DP?** When the state has to encode which of a small set of items has been handled and n ≤ 20, since 2²⁰ is about a million states. Typical cases: traveling salesman, assignment problems, shortest Hamiltonian path. Bit operations you need: `1 << i` for a single element, `mask | (1 << i)` to add one, `mask & (1 << i)` to test membership.

## Which route fits your situation

- Interview within a few weeks and fundamentals are solid: work the tables above, then drill the listed LeetCode problems pattern by pattern.
- Keep freezing when the problem does not match a memorized template: structured recognition drills are the fix. Pro Annual at **$99/year** covers everything for one hiring cycle.
- Prepping across several cycles or switching jobs on an open timeline: lifetime at **$189** avoids renewal decisions entirely.
- Brand new to interview prep or rusty on data structures: start on the free tier and the Foundation material before paying for anything.

Before you buy: confirm the live price on the official page rather than any review, including this one, and spend an hour in the free tier to see whether text-plus-template teaching sticks for you. 👉 [Check AlgoMonster's current plans and pricing](https://algo.monster/subscribe?fpr=li69)
