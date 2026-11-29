# CE101 - LeetCode 121: Best Time to Buy and Sell Stock

Name-Surname: Şuranur Yüce
Student ID: 230501187

## Problem
Given an array of daily stock prices, find the largest profit from buying
on one day and selling on a later day. Return 0 if no profit is possible.
LeetCode: https://leetcode.com/problems/best-time-to-buy-and-sell-stock/

## Files
- original.c - starter program (O(n^2) time, O(n) auxiliary space)
- optimized_time.c - one-pass solution (O(n) time, O(1) auxiliary space)
- optimized_space.c - identical to optimized_time.c (already O(1) space)
- report.pdf - written report
- screenshots/ - test screenshots

## Compile and run
```
gcc -std=c99 -Wall -Wextra original.c -o original
gcc -std=c99 -Wall -Wextra optimized_time.c -o optimized_time
gcc -std=c99 -Wall -Wextra optimized_space.c -o optimized_space
```

## Tests
```
Test 1 {7,1,5,3,6,4} -> 5
Test 2 {7,6,4,3,1}   -> 0
Test 3 {5}           -> 0
Test 4 {2,4,1}       -> 2
```

## Note
Windows App Control blocked my locally compiled .exe files, so the
optimized program was run in OnlineGDB (GCC). It compiles without errors
or warnings with the commands above.
