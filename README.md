# Report
CE101 LeetCode 121 Stock Profit Analysis
This repository contains a C99 analysis of LeetCode 121, Best Time to Buy and Sell Stock.
Files
- original.c - starter implementation with the two supplied tests and two additional tests.
- optimized_time.c - one-pass O(n) solution with a runnable main().
- optimized_space.c - same implementation, also using O(1) auxiliary space.
- report.docx and report.pdf - assignment report.
- screenshots/ - add genuine terminal screenshots named test_original.png and extra_tests.png.
Compile and run
In Windows PowerShell with GCC:
gcc -std=c99 -Wall -Wextra original.c -o original
.\original.exe
gcc -std=c99 -Wall -Wextra optimized_time.c -o optimized_time
.\optimized_time.exe
On Linux or macOS, run the generated executables with ./original and ./optimized_time.
Test cases
Input	Expected result	Reason
{7, 1, 5, 3, 6, 4}	5	Buy at 1 and sell later at 6.
{7, 6, 4, 3, 1}	0	No later price is higher.
{8}	0	One day is insufficient for a later sale.
{3, 8}	5	Buy at 3 and sell the next day at 8.


Complexity
Version	Time	Auxiliary space
Starter	O(n^2)	O(n)
One-pass	O(n)	O(1)


Submission details
Student name: [Melih Güler]
Student ID: [220503929]
Public GitHub URL: [https://github.com/melihhgulerr/Report]

The report includes the answers, trace, AI disclosure, and test outputs. Before submission, enter the student details and public repository URL, add the required genuine screenshots, and confirm the repository is accessible to the instructor.
