# LeetCode Algorithm Analysis and Optimization Using C and AI

**Course:** CE101 – Algorithms and Computer Programming I
**Student:** Şuranur Yüce – 230501187
**Problem:** [LeetCode 121 – Best Time to Buy and Sell Stock](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/)

## Report

📄 [Read the full report (PDF)](report_with_title.pdf)

## Files

| File | Description |
|------|-------------|
| `original.c` | Original brute-force solution (two nested loops) |
| `optimized_time.c` | Optimized solution: one pass over the array |
| `optimized_space.c` | Minimum-memory version (same program as `optimized_time.c`) |
| `screenshots/` | Screenshots of the program outputs used in the report |
| `report_with_title.pdf` | Final report |

## Results

| Version | Time complexity | Auxiliary space |
|---------|-----------------|-----------------|
| `original.c` | O(n²) | O(n) |
| `optimized_time.c` | O(n) | O(1) |
| `optimized_space.c` | O(n) | O(1) |

All versions were tested with four inputs and gave the same results:

| Test | Input | Output |
|------|-------|--------|
| 1 | `{7, 1, 5, 3, 6, 4}` | 5 |
| 2 | `{7, 6, 4, 3, 1}` | 0 |
| 3 | `{5}` | 0 |
| 4 | `{2, 4, 1}` | 2 |

## How to compile and run

```bash
gcc -std=c99 -Wall -Wextra original.c -o original
./original
```

## AI use

I used Claude (Anthropic) for explanations and text templates. I compiled, tested and checked all code and wrote the final report myself. Details are in the report (Question 5d).
