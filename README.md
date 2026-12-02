# Google OA Questions: What the Test Looks Like, Which Questions Actually Repeat, and the 10 Patterns to Practice First

Google's online assessment runs roughly 70–90 minutes with 2–3 coding problems, and the platform changes depending on the batch and role — candidates in 2026 have reported HackerRank, CodeSignal, and Karat. The more useful discovery: people who logged OA reports across multiple hiring cycles found that Google recycles a fairly small set of question patterns, so drilling about 10 core patterns beats grinding a random queue of 2,000 problems. This guide covers the test format (including where the reports disagree), questions actually reported recently, the pattern list, the mistakes that cost people passes, and how to choose between free and paid prep.

> **Quick take:** if your goal is the OA specifically, prioritize pattern recognition over volume. AlgoMonster organizes its curriculum around ~48 reusable patterns with code templates, and the Pro Yearly plan currently lists at $99 (its own blog has shown $119, so treat any price as the day's price). There's a free plan you can test before paying anything: 👉 [check AlgoMonster's current plans and pricing](https://algo.monster?fpr=li69)

## What the Google OA Actually Looks Like

The format isn't officially published, so the best available picture comes from candidate reports — and they don't fully agree:

| Aspect | What candidates report |
| --- | --- |
| Duration | 90 minutes in one March 2026 firsthand account; 70–90 minutes in a compiled 2026 prep guide |
| Questions | 3 coding problems in the March 2026 account; 2–3 (occasionally with short-answer or logic questions) in compiled reports |
| Platform | HackerRank in the March 2026 account; CodeSignal (mostly new-grad roles) or Karat (more experienced hires) in compiled reports |
| Difficulty | Medium to slightly above medium, per the firsthand account; other reports mention 1 Medium + 1 Hard, sometimes 2 Hard |
| Language | Python, Java, C++ and others supported; use whichever you're fastest in |

Both sides are third-party experience reports, so the honest summary is: plan for 2–3 problems in 70–90 minutes, expect Medium-level work, and **treat whatever platform your invitation email names as the ground truth**. One practical note if you land on the CodeSignal version: those sessions typically record your screen and camera for identity verification, so no tab-switching to reference material.

The March 2026 candidate put the vibe well: the problems weren't extremely hard, but the coverage was broad and the time pressure was very real.

## Questions Reported in Google OAs Recently

Google has never published an official OA question bank. Everything below comes from candidates posting their experiences, compiled by trackers and forums. That's also why it's useful — the same reports show the pool is smaller than it looks.

### A full 2026 sitting (March 2026, HackerRank, 90 minutes)

1. **Word Pattern Matcher** — given a pattern like `"abba"` and a sentence like `"dog cat cat dog"`, decide if the sentence follows the pattern. It's a bidirectional hash map: each character maps to exactly one word and each word maps back to exactly one character.
2. **Top K Frequent Listings** — return the k most frequent IDs from an array, higher frequency first, and **smaller ID first on ties**. For `ids = [1,1,2,2,2,3], k = 2`, the answer is `[2, 1]`.
3. **Merge Booking Intervals** — standard overlapping-interval merging: `[[1,3],[2,6],[8,10],[15,18]]` becomes `[[1,6],[8,10],[15,18]]`.

None of these are exotic. A frequency map, a heap or sort with custom ordering, and an interval scan — the kind of thing you can solve fast if you've seen the template.

### Questions reported most often at the OA stage (aggregated reports, as of late 2026)

| Question | Type | Difficulty | Reports | Last seen |
| --- | --- | --- | --- | --- |
| Minimum Cars for Rental Requests | Intervals + Heap | Medium | 14 | Nov 2026 |
| Minimum Absolute Sum | Array + Greedy | Easy | 12 | Sep 2026 |
| Book Reading Evenings | Array + Greedy | Easy | 9 | Nov 2026 |
| Count Score Categories | Array + Simulation | Easy | 9 | Nov 2026 |
| Count Four-Digit Codes with Sum S | DP + Combinatorics | Easy | 7 | Oct 2025 |
| Biggest Number From Digits | Array + Greedy | Easy | 5 | Oct 2026 |
| Decreasing Subsequences | Greedy + Heap | Medium | 5 | Sep 2026 |
| Minimize Absolute Difference of Server Loads | DP | Medium | 4 | Sep 2026 |

The distribution is telling: OA-stage questions skew Easy–Medium and cluster around arrays, greedy, intervals, heaps, and prefix sums. The Hard-tagged questions in the same dataset show up mostly at the phone screen and onsite stages, not the OA.

### Older Google OA questions (historical, 2018–2020)

Community-maintained lists going back years include Min Amplitude, Ways to Split String, Compare Strings (which maps to LeetCode 1170), Largest Subarray Length K (related to Sliding Window Maximum), Maximum Time, and Min Number of Chairs (related to Meeting Rooms II). Those exact questions are dated, but they support the same conclusion: Google has drawn from a recognizable pool of classic patterns for a long time.

## The ~10 Patterns Google's OA Keeps Testing

One candidate who applied to Google twice and then systematically logged every OA report they could find (Discord servers, Glassdoor, Reddit, Blind) concluded that the OA draws on maybe ten core ideas. Their framing is the most useful prep advice in this whole space: **if you can look at a problem and say "this is a sliding window with a frequency map" within 30 seconds, you're prepped.** Here are the patterns, with the LeetCode problems that reportedly show up in Google assessments:

1. **BFS.** Google likes it for two reasons: shortest path on unweighted graphs, and multi-source propagation ("simulate this infection spreading"). Practice: Rotting Oranges, Shortest Path in Binary Matrix, Walls and Gates.
2. **Backtracking.** Tests whether you can prune the search space. The deduplication line in Combination Sum II (`if i > start and candidates[i] == candidates[i-1]: continue`) is specifically reported as a test point. Also: Subsets, Word Search (with in-place marking and unmarking).
3. **Sliding window.** Reported as the pattern Google's OA tests most aggressively — almost every reported OA includes at least one. The skill is knowing when to expand vs. shrink the window. Practice: Minimum Window Substring, Sliding Window Maximum, Find All Anagrams in a String, Fruit Into Baskets.
4. **Monotonic stack.** Deliberately tested because most candidates skip it. Largest Rectangle in Histogram is the flagship (you need the O(n) stack solution, not the O(n²) brute force), plus Trapping Rain Water and Online Stock Span.
5. **Binary search on the answer space.** Searching a sorted array is table stakes; what Google tests is "find the minimum/maximum value satisfying some condition over a range of answers." Median of Two Sorted Arrays also gets asked directly.
6. **Two pointers.** Usually on sorted arrays, moving inward from both ends. 3Sum is the representative, and the deduplication logic is the hard part.
7. **Heaps.** Two scenarios: K-th largest/smallest element problems, and task scheduling where you always process the highest-priority item. Practice: Task Scheduler, Reorganize String (max-heap greedy), Merge k Sorted Lists.
8. **Graphs and topological sort.** Many "graph" questions are dependency-resolution problems in disguise ("can you finish course A before course B?"). Alien Dictionary and Pacific Atlantic Water Flow (reverse BFS from both oceans) are the reported representatives.
9. **Strings and tries.** Design Add and Search Words (the `.` wildcard triggers a DFS) and Group Anagrams (sorted string or frequency tuple as the hash key).
10. **Dynamic programming.** Google doesn't test obscure state designs; it tests whether you can identify the subproblem. Expect linear DP on sequences, 2D DP on grids or strings, and knapsack-style problems.

How to actually use the list: for each pattern, work through two or three problems until the code skeleton is automatic, then solve the rest with that template in mind. Pattern recognition, not memorization.

If you'd rather have the patterns taught with templates and a selection flowchart instead of assembling the list yourself, AlgoMonster is the closest match to this approach: 👉 [see AlgoMonster's pattern-based curriculum](https://algo.monster?fpr=li69)

## The Mistakes That Actually Cost Points

The March 2026 candidate's takeaway was blunt: what loses points usually isn't the algorithm, it's the details. The recurring failure modes:

- **Empty input mishandled**, especially after `split()` — a classic Python edge case failure.
- **Forgetting tie-breaking rules** in Top-K problems (smaller ID first, in the reported question).
- **Merging intervals without sorting first.**
- **Failing when k exceeds the number of unique IDs.**

And the time rules that survived contact with the real test:

- If you're stuck for more than 3–5 minutes, move on and come back later.
- Reserve the last 5–10 minutes for testing edge cases. This candidate finished 10 minutes early specifically to do that and credited it with the difference.
- Use the language's standard library freely (`Counter`, sorting with custom keys, `heapq`). An OA rewards speed and correctness, not reinvented wheels.

The assessment is really testing two things: familiarity with common patterns, and stability under pressure. Both are trainable.

## Free vs. Paid Prep: What's Actually Worth It

Here's the honest version: you can prepare for the Google OA for free. LeetCode's free tier covers nearly every problem in the pattern list above, and the list itself is right there in the previous section. If you have the discipline to work through it template by template, you don't need to pay anyone.

What a structured course buys you is time and filtering. AlgoMonster's pitch — pattern-based learning built around 48 core strategies, 500+ lessons, and reusable code templates — directly targets the "recognize the pattern in 30 seconds" skill this OA rewards, and its Pro tier adds company-specific question banks, an AI assistant for explanations and debugging, in-browser IDEs, and low-level design and LLM courses. As of October 2026 the pricing page shows:

| Plan | What you get | Price | Billing | Link |
| --- | --- | --- | --- | --- |
| Free | Limited free content; enough to judge the teaching style | $0 | — | [try the free plan](https://algo.monster?fpr=li69) |
| Pro Yearly | Full Pro: 500+ lessons, 3,000+ editorials across 6 courses (Core Patterns, Company Question Banks, AI Coding Interviews, Low-Level Design, Foundation, LLM Fundamentals, Agentic Workflows) | $99 as listed on the pricing page (its own blog lists $119; prices move with sales) | Per year — **no monthly plan exists** | [view Pro Yearly](https://algo.monster?fpr=li69) |
| Pro Lifetime | Same Pro content plus free updates, one payment | $189 promotional (Oct 2026); a March 2026 third-party listing put it at $459 before discounts | One-time | [check the Lifetime price today](https://algo.monster?fpr=li69) |

Three things worth knowing before you buy:

- **There is no monthly option.** Full access means paying for at least a year, so the free plan is your real trial — use it.
- **Refunds are not clearly guaranteed.** When checked in October 2026, the Terms and Conditions page had no refund or cancellation section, and users on AlgoMonster's own forum report that cancelling stops only the next billing period. Some users have gotten refunds by emailing `support@algo.monster`; others report no reply. If you buy Yearly, set a calendar reminder before the renewal date.
- **Not everything is included.** Partner courses like Quant SWE Interview Prep are sold separately.

Who should skip it: if you already know the 10 patterns above and just need reps, grind free LeetCode. If you're earlier in your prep, or you've been failing online assessments because every problem looks ad-hoc to you, a template-first course is where the money goes further: 👉 [start with AlgoMonster's free plan](https://algo.monster?fpr=li69)

For tracking which specific questions are currently circulating, third-party trackers like fastprep.io publish candidate report counts per question — useful as a signal of what's hot, though you shouldn't treat any tracker as an official source.

## FAQ

**Does Google use HackerRank or CodeSignal?** Both appear in candidate reports, plus Karat for some experienced-hire pipelines. It varies by batch and role. Your invitation email will tell you which one you're getting — trust that over any guide, including this one.

**Will I see the exact same questions?** Exact repeats happen (the historical lists and recent reports show genuine overlap), but that's not something to bet on. The reliable bet is pattern-level reuse: a new story, the same sliding window underneath.

**Does the OA include Hard problems?** Mostly no at the OA stage — the aggregated reports from late 2026 show Easy–Medium dominating OA-tagged questions, with Hard questions concentrated in phone screens and onsites. Some candidates do report a Hard in their set, so don't skip Hard-level practice entirely if you have time.

**How long after applying does the OA arrive?** Candidate reports generally put it in the multi-week range; some guides cite 1–3 weeks. There's no official published timeline, so if weeks pass with no email, a polite follow-up is reasonable.

## The Short Version

If you have one focused month: work the 10-pattern list above until recognition is instant, drill the edge cases that show up in every report (empty input, tie-breaking, k > unique IDs), and practice under a 90-minute clock. Do that and you don't need to buy anything.

If you want the patterns taught with templates, worked examples, and a selection flowchart instead of self-assembling them, AlgoMonster's free plan is the no-cost way to see whether its style works for you, and Pro Yearly at the current $99 listing is the sensible paid tier — just remember there's no monthly option and set a renewal reminder. Before you click anything, confirm one thing in your own inbox: which platform your OA invitation names, because that determines whether you practice on HackerRank-style input parsing or CodeSignal's proctored format.
