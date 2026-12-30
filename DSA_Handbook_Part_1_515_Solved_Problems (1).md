# DSA & Competitive Programming — Problem-First Handbook
## Installment 1: Main Problems 1–250, their 250 variations, and all 15 bonus challenges

**Coverage: 515 of 2,015 entries (25.6%).** This is a verified first installment, not the complete solution bank. Main problems P0251–P1000 and variations V0251–V1000 remain to be written and tested (1,500 entries).

Source: the attached DSA_2015_Problem_Bank.xlsx. Original IDs and continuous serial numbers are preserved. For each included exercise, the task is followed by an explicit input format, practical author-selected constraints, sample input/output, exactly three logic-building steps, and a complete GNU C++17 program. Numerical constraints, tie-breaks, sentinel values, and some input conventions have been defined here when the original bank did not specify them. They are for these standalone exercises, not official platform constraints. Values separated by spaces may generally be entered on separate lines unless the input format specifies full text lines.

## How to train with this handbook

1. Read the statement, constraints and sample. Write a second example by hand.
2. Before looking at the logic, try to name the state: what must be remembered after processing one more element?
3. Write and run your own brute-force solution, then read the three logic steps and implement the improved solution without copying it.
4. Try a variation without referring to its parent solution. For contest practice, time yourself and revisit mistakes.

### C++ template and local files

Each program can be compiled independently with GNU C++17. The optional LOCAL flag enables your preferred input.txt/output.txt workflow; normal submissions read standard input and write standard output. For local testing:

```bash
g++ -std=c++17 -O2 -DLOCAL main.cpp -o main
./main
```

For LeetCode, move the algorithm into the requested method and use the provided arguments instead of reading input in main. For Codeforces or ICPC, use the judge's actual input format, including a test-case count only if the problem specifies one.

### Verification

All 515 program bodies were compiled together in a test harness and passed 712 curated sample/edge checks. A further 936 randomized small-input comparisons against independent brute-force references passed for selected core problems. This is substantial verification, not a guarantee against every official judge's hidden tests.

## Contents

- Problems 1–25: Digit logic
- Problems 26–50: Arithmetic, divisibility, primes, roots and recurrences; bonuses B01–B05
- Problems 51–75: Loops, patterns, arrays, pairs and triplets; bonuses B06–B15
- Problems 76–100: Array traversal, subarrays, subsequences, frequency and matrices
- Problems 101–130: Strings, parsing and string algorithms
- Problems 131–160: Hashing, sorting, and selection
- Problems 161–200: Two pointers, intervals, prefix sums and array patterns
- Problems 201–225: Sliding window
- Problems 226–250: Binary search and binary search on answer


---

## Digit logic

### 1. P0001 — Last Digit

**Topic:** Digit logic  |  **Difficulty:** Beginner  |  **Type:** Main

Given: nonnegative integer n.

**Your task:** Print the final digit of a nonnegative integer.

**Constraints:** 0 <= n <= 10^17

**Input format:** One integer n.

**Sample input**

```text
8437
```

**Sample output**

```text
7
```

**Logic — three steps**

1. The last digit is the remainder after division by 10.
2. Extract it with n % 10.
3. No loop is required.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n;
    cin >> n;
    cout << n % 10;

    return 0;
}
```

---

### 2. V0001 — Last Digit — variation

**Topic:** Digit logic  |  **Difficulty:** Easy  |  **Type:** Variation

Given: n and positive index k.

**Parent task (context):** Print the final digit of a nonnegative integer.

**Your modified task:** Print the kth digit from the right, or -1 if absent.

**Constraints:** 0 <= n <= 10^17; 1 <= k <= 100

**Input format:** n k; positions start at 1 from the right.

**Sample input**

```text
8437 3
```

**Sample output**

```text
4
```

**Logic — three steps**

1. Removing the last digit shifts the next digit into the units place.
2. Repeat k-1 times if a digit remains.
3. Return -1 if the requested position does not exist.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n;
    int k;
    cin >> n >> k;
    for (int i = 1;i<k;i++) {
        if (n<10) {
            cout << -1;
            return 0;
        }
        n /= 10;
    }
    cout << n%10;

    return 0;
}
```

---

### 3. P0002 — Remove Last Digit

**Topic:** Digit logic  |  **Difficulty:** Beginner  |  **Type:** Main

Given: nonnegative integer n.

**Your task:** Remove the final decimal digit.

**Constraints:** 0 <= n <= 10^17

**Input format:** One integer n.

**Sample input**

```text
8437
```

**Sample output**

```text
843
```

**Logic — three steps**

1. Integer division drops the fractional part.
2. Divide n by 10 to discard its units digit.
3. Zero and one-digit numbers become zero.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n;
    cin >> n;
    cout << n/10;

    return 0;
}
```

---

### 4. V0002 — Remove Last Digit — variation

**Topic:** Digit logic  |  **Difficulty:** Beginner  |  **Type:** Variation

Given: n and nonnegative integer k.

**Parent task (context):** Remove the final decimal digit.

**Your modified task:** Remove the last k digits.

**Constraints:** 0 <= n <= 10^17; 0 <= k <= 100

**Input format:** n k.

**Sample input**

```text
8437 2
```

**Sample output**

```text
84
```

**Logic — three steps**

1. Each integer division removes one decimal digit.
2. Repeat at most k times, stopping when the value is zero.
3. The remaining value is the answer.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n;
    int k;
    cin >> n >> k;
    while (k-- && n) n /= 10;
    cout << n;

    return 0;
}
```

---

### 5. P0003 — First Digit

**Topic:** Digit logic  |  **Difficulty:** Beginner  |  **Type:** Main

Given: nonnegative integer n.

**Your task:** Find the leading digit without strings.

**Constraints:** 0 <= n <= 10^17

**Input format:** One integer n.

**Sample input**

```text
8437
```

**Sample output**

```text
8
```

**Logic — three steps**

1. The first digit becomes the last remaining digit when all later digits are removed.
2. Divide by 10 while n has two or more digits.
3. Print the residual number.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n;
    cin >> n;
    while (n >= 10) n /= 10;
    cout << n;

    return 0;
}
```

---

### 6. V0003 — First Digit — variation

**Topic:** Digit logic  |  **Difficulty:** Easy  |  **Type:** Variation

Given: n and positive index k.

**Parent task (context):** Find the leading digit without strings.

**Your modified task:** Find the kth digit from the left without strings.

**Constraints:** 0 <= n <= 10^17; 1 <= k <= 100

**Input format:** n k; positions are 1-based from the left.

**Sample input**

```text
8437 2
```

**Sample output**

```text
4
```

**Logic — three steps**

1. Count decimal digits using repeated division.
2. Convert the kth position from the left into a number of trailing digits to discard.
3. Reject k greater than the length.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n;
    int k;
    cin >> n >> k;
    int len = 1;
    for (ll x = n;x >= 10;x /= 10) len++;
    if (k>len) {
        cout << -1;
        return 0;
    }
    for (int i = 0;i<len-k;i++) n /= 10;
    cout << n%10;

    return 0;
}
```

---

### 7. P0004 — Count Digits

**Topic:** Digit logic  |  **Difficulty:** Beginner  |  **Type:** Main

Given: nonnegative integer n.

**Your task:** Count decimal digits, including zero.

**Constraints:** 0 <= n <= 10^17

**Input format:** One integer n.

**Sample input**

```text
10020
```

**Sample output**

```text
5
```

**Logic — three steps**

1. Every division by 10 consumes one digit.
2. Count how many divisions reduce the number to zero.
3. Use do-while so zero itself has one digit.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n;
    cin >> n;
    int count = 0;
    do {
        count++;
        n /= 10;
    } while (n);
    cout << count;

    return 0;
}
```

---

### 8. V0004 — Count Digits — variation

**Topic:** Digit logic  |  **Difficulty:** Easy  |  **Type:** Variation

Given: n and integer base b >= 2.

**Parent task (context):** Count decimal digits, including zero.

**Your modified task:** Count digits in an arbitrary base b.

**Constraints:** 0 <= n <= 10^17; 2 <= b <= 10^9

**Input format:** n b.

**Sample input**

```text
13 2
```

**Sample output**

```text
4
```

**Logic — three steps**

1. In base b, division by b removes one digit.
2. Count divisions until no digits remain.
3. Treat zero as one digit in every base.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n,b;
    cin >> n >> b;
    int count = 0;
    do {
        count++;
        n /= b;
    } while (n);
    cout << count;

    return 0;
}
```

---

### 9. P0005 — Sum of Digits

**Topic:** Digit logic  |  **Difficulty:** Beginner  |  **Type:** Main

Given: nonnegative integer n.

**Your task:** Sum the decimal digits.

**Constraints:** 0 <= n <= 10^17

**Input format:** One integer n.

**Sample input**

```text
1234
```

**Sample output**

```text
10
```

**Logic — three steps**

1. Extract the rightmost digit with modulo 10.
2. Add it to an accumulator and remove it.
3. Repeat until all digits are consumed.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n,ans = 0;
    cin >> n;
    while (n) {
        ans += n%10;
        n /= 10;
    }
    cout << ans;

    return 0;
}
```

---

### 10. V0005 — Sum of Digits — variation

**Topic:** Digit logic  |  **Difficulty:** Beginner  |  **Type:** Variation

Given: n and base b >= 2.

**Parent task (context):** Sum the decimal digits.

**Your modified task:** Sum digits in base b.

**Constraints:** 0 <= n <= 10^17; 2 <= b <= 10^9

**Input format:** n b.

**Sample input**

```text
13 2
```

**Sample output**

```text
3
```

**Logic — three steps**

1. Use n % b to extract the current base-b digit.
2. Add the numeric digit value to the sum.
3. Advance with integer division by b.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n,b,ans = 0;
    cin >> n >> b;
    while (n) {
        ans += n%b;
        n /= b;
    }
    cout << ans;

    return 0;
}
```

---

### 11. P0006 — Product of Digits

**Topic:** Digit logic  |  **Difficulty:** Beginner  |  **Type:** Main

Given: nonnegative integer n.

**Your task:** Multiply all decimal digits.

**Constraints:** 0 <= n <= 10^17

**Input format:** One integer n.

**Sample input**

```text
234
```

**Sample output**

```text
24
```

**Logic — three steps**

1. Start a product at 1, its multiplicative identity.
2. Multiply each extracted digit, including zero.
3. Use do-while to handle input zero.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n,ans = 1;
    cin >> n;
    do {
        ans *= n%10;
        n /= 10;
    } while (n);
    cout << ans;

    return 0;
}
```

---

### 12. V0006 — Product of Digits — variation

**Topic:** Digit logic  |  **Difficulty:** Beginner  |  **Type:** Variation

Given: nonnegative integer n.

**Parent task (context):** Multiply all decimal digits.

**Your modified task:** Multiply only nonzero digits; define empty product as 1.

**Constraints:** 0 <= n <= 10^17

**Input format:** One integer n.

**Sample input**

```text
2034
```

**Sample output**

```text
24
```

**Logic — three steps**

1. Zero digits are excluded from multiplication.
2. Initialize the product to 1 and skip factor zero.
3. If no nonzero digit exists, the product stays 1.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n,ans = 1;
    cin >> n;
    while (n) {
        int d = n%10;
        if (d) ans *= d;
        n /= 10;
    }
    cout << ans;

    return 0;
}
```

---

### 13. P0007 — Reverse Number

**Topic:** Digit logic  |  **Difficulty:** Beginner  |  **Type:** Main

Given: nonnegative integer n.

**Your task:** Reverse decimal digits.

**Constraints:** 0 <= n <= 10^17

**Input format:** One integer n.

**Sample input**

```text
12030
```

**Sample output**

```text
3021
```

**Logic — three steps**

1. Extract digits in reverse order.
2. Multiplying the accumulator by 10 opens a new units place.
3. Append the extracted digit; leading zeros disappear naturally.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n,ans = 0;
    cin >> n;
    while (n) {
        ans = ans*10+n%10;
        n /= 10;
    }
    cout << ans;

    return 0;
}
```

---

### 14. V0007 — Reverse Number — variation

**Topic:** Digit logic  |  **Difficulty:** Easy  |  **Type:** Variation

Given: n and two valid decimal-digit positions.

**Parent task (context):** Reverse decimal digits.

**Your modified task:** Reverse only the digits between two given positions.

**Constraints:** 0 <= n <= 10^17; 1 <= l <= r <= number of digits

**Input format:** n l r; 1-based positions from the left.

**Sample input**

```text
123456 2 5
```

**Sample output**

```text
154326
```

**Logic — three steps**

1. Represent the decimal digits as a string so positions remain stable.
2. Reverse only the inclusive interval, keeping outside digits unchanged.
3. Output the resulting integer after dropping leading zeros.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s;
    int l,r;
    cin >> s >> l >> r;
    reverse(s.begin()+l-1,s.begin()+r);
    cout << stoll(s);

    return 0;
}
```

---

### 15. P0008 — Palindrome Number

**Topic:** Digit logic  |  **Difficulty:** Beginner  |  **Type:** Main

Given: nonnegative integer n.

**Your task:** Check whether decimal digits read the same backward.

**Constraints:** 0 <= n <= 10^17

**Input format:** One integer n.

**Sample input**

```text
1221
```

**Sample output**

```text
YES
```

**Logic — three steps**

1. A palindrome is unchanged by reversal.
2. Compare matching outer digits, moving toward the center.
3. One mismatch proves the answer is NO.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s;
    cin >> s;
    string t = s;
    reverse(t.begin(),t.end());
    cout << (s == t?"YES":"NO");

    return 0;
}
```

---

### 16. V0008 — Palindrome Number — variation

**Topic:** Digit logic  |  **Difficulty:** Beginner  |  **Type:** Variation

Given: nonnegative integers l and r.

**Parent task (context):** Check whether decimal digits read the same backward.

**Your modified task:** Count palindromic integers in a small inclusive range.

**Constraints:** 0 <= l <= r <= 10^9; r-l <= 100000

**Input format:** l r.

**Sample input**

```text
10 35
```

**Sample output**

```text
3
```

**Logic — three steps**

1. Check each integer in the inclusive interval.
2. Compare its digit string with its reversal.
3. Increment the count only for palindromes.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll l,r,ans = 0;
    cin >> l >> r;
    for (ll x = l;x <= r;x++) {
        string s = to_string(x), t = s;
        reverse(t.begin(),t.end());
        ans += (s == t);
    }
    cout << ans;

    return 0;
}
```

---

### 17. P0009 — Largest Digit

**Topic:** Digit logic  |  **Difficulty:** Beginner  |  **Type:** Main

Given: nonnegative integer n.

**Your task:** Find the maximum digit.

**Constraints:** 0 <= n <= 10^17

**Input format:** One integer n.

**Sample input**

```text
92739
```

**Sample output**

```text
9
```

**Logic — three steps**

1. Keep the best digit seen so far.
2. Compare every extracted digit with the current maximum.
3. The result is unchanged by digit order.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n;
    cin >> n;
    int best = 0;
    do {
        best = max(best,int(n%10));
        n /= 10;
    } while (n);
    cout << best;

    return 0;
}
```

---

### 18. V0009 — Largest Digit — variation

**Topic:** Digit logic  |  **Difficulty:** Beginner  |  **Type:** Variation

Given: nonnegative integer n.

**Parent task (context):** Find the maximum digit.

**Your modified task:** Report its number of occurrences.

**Constraints:** 0 <= n <= 10^17

**Input format:** One integer n.

**Sample input**

```text
92739
```

**Sample output**

```text
2
```

**Logic — three steps**

1. Track both the largest digit and its frequency.
2. A larger digit resets the frequency to one.
3. An equal digit increments it.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n;
    cin >> n;
    int best = -1,count = 0;
    do {
        int d = n%10;
        if (d>best) {
            best = d;
            count = 1;
        } else if (d == best) count++;
        n /= 10;
    } while (n);
    cout << count;

    return 0;
}
```

---

### 19. P0010 — Smallest Digit

**Topic:** Digit logic  |  **Difficulty:** Beginner  |  **Type:** Main

Given: nonnegative integer n.

**Your task:** Find the minimum digit.

**Constraints:** 0 <= n <= 10^17

**Input format:** One integer n.

**Sample input**

```text
92730
```

**Sample output**

```text
0
```

**Logic — three steps**

1. A decimal digit is always between 0 and 9.
2. Initialize the minimum to 9 and compare each digit.
3. Process zero once instead of skipping it.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n;
    cin >> n;
    int best = 9;
    do {
        best = min(best,int(n%10));
        n /= 10;
    } while (n);
    cout << best;

    return 0;
}
```

---

### 20. V0010 — Smallest Digit — variation

**Topic:** Digit logic  |  **Difficulty:** Beginner  |  **Type:** Variation

Given: nonnegative integer n.

**Parent task (context):** Find the minimum digit.

**Your modified task:** Find the smallest nonzero digit or -1.

**Constraints:** 0 <= n <= 10^17

**Input format:** One integer n.

**Sample input**

```text
90720
```

**Sample output**

```text
2
```

**Logic — three steps**

1. Ignore digits equal to zero.
2. Keep the smallest positive digit using a sentinel of 10.
3. If the sentinel survives, return -1.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n;
    cin >> n;
    int best = 10;
    while (n) {
        int d = n%10;
        if (d) best = min(best,d);
        n /= 10;
    }
    cout << (best == 10?-1:best);

    return 0;
}
```

---

### 21. P0011 — Count Even Digits

**Topic:** Digit logic  |  **Difficulty:** Beginner  |  **Type:** Main

Given: nonnegative integer n.

**Your task:** Count even decimal digits.

**Constraints:** 0 <= n <= 10^17

**Input format:** One integer n.

**Sample input**

```text
12048
```

**Sample output**

```text
4
```

**Logic — three steps**

1. A digit is even if its remainder modulo 2 is zero.
2. Check every digit rather than the whole number.
3. Remember zero counts as even.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n;
    cin >> n;
    int ans = 0;
    do {
        ans += (n%10)%2 == 0;
        n /= 10;
    } while (n);
    cout << ans;

    return 0;
}
```

---

### 22. V0011 — Count Even Digits — variation

**Topic:** Digit logic  |  **Difficulty:** Beginner  |  **Type:** Variation

Given: n and positive integer k.

**Parent task (context):** Count even decimal digits.

**Your modified task:** Count digits divisible by k.

**Constraints:** 0 <= n <= 10^17; 1 <= k <= 100

**Input format:** n k.

**Sample input**

```text
3069 3
```

**Sample output**

```text
4
```

**Logic — three steps**

1. A digit is divisible by k when d % k == 0.
2. Apply that test to each decimal digit.
3. Zero is divisible by every positive k.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n;
    int k,ans = 0;
    cin >> n >> k;
    do {
        ans += (n%10)%k == 0;
        n /= 10;
    } while (n);
    cout << ans;

    return 0;
}
```

---

### 23. P0012 — Count Odd Digits

**Topic:** Digit logic  |  **Difficulty:** Beginner  |  **Type:** Main

Given: nonnegative integer n.

**Your task:** Count odd decimal digits.

**Constraints:** 0 <= n <= 10^17

**Input format:** One integer n.

**Sample input**

```text
12345
```

**Sample output**

```text
3
```

**Logic — three steps**

1. Check whether each digit has remainder 1 modulo 2.
2. Increment the answer for odd digits only.
3. Continue until every digit is examined.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n;
    cin >> n;
    int ans = 0;
    while (n) {
        ans += (n%10)%2;
        n /= 10;
    }
    cout << ans;

    return 0;
}
```

---

### 24. V0012 — Count Odd Digits — variation

**Topic:** Digit logic  |  **Difficulty:** Beginner  |  **Type:** Variation

Given: nonnegative integer n.

**Parent task (context):** Count odd decimal digits.

**Your modified task:** Find the longest consecutive run of odd digits.

**Constraints:** 0 <= n <= 10^17

**Input format:** One integer n.

**Sample input**

```text
731246975
```

**Sample output**

```text
3
```

**Logic — three steps**

1. A run continues while the next digit is odd.
2. Reset the run length to zero on an even digit.
3. Keep the maximum run length seen; direction does not change it.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n;
    cin >> n;
    int run = 0,best = 0;
    do {
        run = (n%10)%2?run+1:0;
        best = max(best,run);
        n /= 10;
    } while (n);
    cout << best;

    return 0;
}
```

---

### 25. P0013 — Digit Frequency

**Topic:** Digit logic  |  **Difficulty:** Beginner  |  **Type:** Main

Given: nonnegative integer n and digit d.

**Your task:** Count occurrences of a supplied digit.

**Constraints:** 0 <= n <= 10^17; 0 <= d <= 9

**Input format:** n d.

**Sample input**

```text
102020 0
```

**Sample output**

```text
3
```

**Logic — three steps**

1. Read the target digit d.
2. Compare it with each extracted digit.
3. Count a match each time; zero is a digit.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n;
    int d,ans = 0;
    cin >> n >> d;
    do {
        ans += n%10 == d;
        n /= 10;
    } while (n);
    cout << ans;

    return 0;
}
```

---

### 26. V0013 — Digit Frequency — variation

**Topic:** Digit logic  |  **Difficulty:** Beginner  |  **Type:** Variation

Given: nonnegative integer n.

**Parent task (context):** Count occurrences of a supplied digit.

**Your modified task:** Print frequencies of all ten digits.

**Constraints:** 0 <= n <= 10^17

**Input format:** One integer n.

**Sample input**

```text
10123
```

**Sample output**

```text
1 2 1 1 0 0 0 0 0 0
```

**Logic — three steps**

1. Use an array of ten counters, indexed by digit.
2. Increment the counter of each extracted digit.
3. Print counters from 0 to 9.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n;
    cin >> n;
    int f[10] = {};
    do {
        f[n%10]++;
        n /= 10;
    } while (n);
    for (int x:f) cout << x << " ";

    return 0;
}
```

---

### 27. P0014 — Sum of Even Digits

**Topic:** Digit logic  |  **Difficulty:** Beginner  |  **Type:** Main

Given: nonnegative integer n.

**Your task:** Sum even digits.

**Constraints:** 0 <= n <= 10^17

**Input format:** One integer n.

**Sample input**

```text
246135
```

**Sample output**

```text
12
```

**Logic — three steps**

1. Test parity of each digit.
2. Add even digits to the sum, including zero if present.
3. Skip all odd digits.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n,ans = 0;
    cin >> n;
    while (n) {
        int d = n%10;
        if (d%2 == 0) ans += d;
        n /= 10;
    }
    cout << ans;

    return 0;
}
```

---

### 28. V0014 — Sum of Even Digits — variation

**Topic:** Digit logic  |  **Difficulty:** Beginner  |  **Type:** Variation

Given: nonnegative integer n.

**Parent task (context):** Sum even digits.

**Your modified task:** Sum digits at even positions counted from the right.

**Constraints:** 0 <= n <= 10^17

**Input format:** n; count positions from the right starting at 1.

**Sample input**

```text
123456
```

**Sample output**

```text
9
```

**Logic — three steps**

1. Number the units digit as position 1.
2. Increment the position each time a digit is removed.
3. Sum digits only at even positions.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n,ans = 0;
    cin >> n;
    int pos = 1;
    do {
        if (pos%2 == 0) ans += n%10;
        pos++;
        n /= 10;
    } while (n);
    cout << ans;

    return 0;
}
```

---

### 29. P0015 — Sum of Odd Digits

**Topic:** Digit logic  |  **Difficulty:** Beginner  |  **Type:** Main

Given: nonnegative integer n.

**Your task:** Sum odd digits.

**Constraints:** 0 <= n <= 10^17

**Input format:** One integer n.

**Sample input**

```text
246135
```

**Sample output**

```text
9
```

**Logic — three steps**

1. Test each digit for odd parity.
2. Add the matching digit to the total.
3. Continue until the number has no digits left.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n,ans = 0;
    cin >> n;
    while (n) {
        int d = n%10;
        if (d%2) ans += d;
        n /= 10;
    }
    cout << ans;

    return 0;
}
```

---

### 30. V0015 — Sum of Odd Digits — variation

**Topic:** Digit logic  |  **Difficulty:** Beginner  |  **Type:** Variation

Given: nonnegative integer n.

**Parent task (context):** Sum odd digits.

**Your modified task:** Sum digits at odd positions counted from the left.

**Constraints:** 0 <= n <= 10^17

**Input format:** n; count positions from the left starting at 1.

**Sample input**

```text
123456
```

**Sample output**

```text
9
```

**Logic — three steps**

1. A digit string preserves left-to-right positions.
2. The odd 1-based positions have even 0-based indices.
3. Visit indices 0,2,4,... and sum the digits.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s;
    cin >> s;
    int ans = 0;
    for (int i = 0;i<(int)s.size();i += 2) ans += s[i]-'0';
    cout << ans;

    return 0;
}
```

---

### 31. P0016 — Difference of Digit Sums

**Topic:** Digit logic  |  **Difficulty:** Beginner  |  **Type:** Main

Given: nonnegative integer n.

**Your task:** Subtract odd-digit sum from even-digit sum.

**Constraints:** 0 <= n <= 10^17

**Input format:** One integer n.

**Sample input**

```text
1234
```

**Sample output**

```text
2
```

**Logic — three steps**

1. Separate digits into even and odd groups.
2. Add even digits and subtract odd digits from one accumulator.
3. The signed difference is the required answer.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n,ans = 0;
    cin >> n;
    while (n) {
        int d = n%10;
        ans += (d%2?-d:d);
        n /= 10;
    }
    cout << ans;

    return 0;
}
```

---

### 32. V0016 — Difference of Digit Sums — variation

**Topic:** Digit logic  |  **Difficulty:** Beginner  |  **Type:** Variation

Given: nonnegative integer n.

**Parent task (context):** Subtract odd-digit sum from even-digit sum.

**Your modified task:** Find the absolute difference between sums at alternate positions.

**Constraints:** 0 <= n <= 10^17

**Input format:** One integer n.

**Sample input**

```text
12345
```

**Sample output**

```text
3
```

**Logic — three steps**

1. Alternate signs by digit position, not digit value.
2. Sum alternating positions with opposite signs.
3. Take the absolute value because either group can be larger.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n,ans = 0;
    cin >> n;
    int sign = 1;
    while (n) {
        ans += sign*(n%10);
        sign = -sign;
        n /= 10;
    }
    cout << abs(ans);

    return 0;
}
```

---

### 33. P0017 — Replace Zeros With Ones

**Topic:** Digit logic  |  **Difficulty:** Beginner  |  **Type:** Main

Given: nonnegative integer n.

**Your task:** Replace all zero digits with one.

**Constraints:** 0 <= n <= 10^17

**Input format:** One integer n.

**Sample input**

```text
10200
```

**Sample output**

```text
11211
```

**Logic — three steps**

1. Digit replacement is easiest when positions are preserved.
2. Scan the decimal string and turn every 0 into 1.
3. Print the modified number.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s;
    cin >> s;
    for (char &c:s) if (c == '0') c = '1';
    cout << s;

    return 0;
}
```

---

### 34. V0017 — Replace Zeros With Ones — variation

**Topic:** Digit logic  |  **Difficulty:** Beginner  |  **Type:** Variation

Given: n and decimal digits d and e.

**Parent task (context):** Replace all zero digits with one.

**Your modified task:** Replace every occurrence of a supplied digit d with e.

**Constraints:** 0 <= n <= 10^17; 0 <= d,e <= 9

**Input format:** n d e.

**Sample input**

```text
1223 2 0
```

**Sample output**

```text
1003
```

**Logic — three steps**

1. Scan the decimal representation for the supplied digit.
2. Replace only matching characters with the new digit.
3. Convert back to an integer so leading zeros disappear.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s;
    char d,e;
    cin >> s >> d >> e;
    for (char &c:s) if (c == d) c = e;
    cout << stoll(s);

    return 0;
}
```

---

### 35. P0018 — Remove All Zeros

**Topic:** Digit logic  |  **Difficulty:** Beginner  |  **Type:** Main

Given: nonnegative integer n.

**Your task:** Delete zero digits and print the resulting integer.

**Constraints:** 0 <= n <= 10^17

**Input format:** One integer n.

**Sample input**

```text
10200
```

**Sample output**

```text
12
```

**Logic — three steps**

1. Keep only digits that are not zero.
2. Appending retained digits preserves their original order.
3. Return zero if every digit was removed.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s,t;
    cin >> s;
    for (char c:s) if (c != '0') t += c;
    cout << (t.empty()?"0":t);

    return 0;
}
```

---

### 36. V0018 — Remove All Zeros — variation

**Topic:** Digit logic  |  **Difficulty:** Beginner  |  **Type:** Variation

Given: n and digit d.

**Parent task (context):** Delete zero digits and print the resulting integer.

**Your modified task:** Delete every occurrence of digit d; output 0 if nothing remains.

**Constraints:** 0 <= n <= 10^17; 0 <= d <= 9

**Input format:** n d.

**Sample input**

```text
10021 1
```

**Sample output**

```text
2
```

**Logic — three steps**

1. Filter out every occurrence of d.
2. Preserve the order of all retained digits.
3. Convert the retained string to an integer, or output zero if empty.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s,t;
    char d;
    cin >> s >> d;
    for (char c:s) if (c != d) t += c;
    cout << (t.empty()?0:stoll(t));

    return 0;
}
```

---

### 37. P0019 — Second Largest Distinct Digit

**Topic:** Digit logic  |  **Difficulty:** Beginner  |  **Type:** Main

Given: nonnegative integer n.

**Your task:** Find the second largest distinct digit.

**Constraints:** 0 <= n <= 10^17

**Input format:** One integer n.

**Sample input**

```text
99382
```

**Sample output**

```text
8
```

**Logic — three steps**

1. Only distinct digit values matter.
2. Mark the digits that occur in a boolean array.
3. Visit present digits from 9 to 0; return the second or -1.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n;
    cin >> n;
    bool seen[10] = {};
    do {
        seen[n%10] = true;
        n /= 10;
    } while (n);
    int count = 0;
    for (int d = 9;d >= 0;d--) if (seen[d] && ++count == 2) {
        cout << d;
        return 0;
    }
    cout << -1;

    return 0;
}
```

---

### 38. V0019 — Second Largest Distinct Digit — variation

**Topic:** Digit logic  |  **Difficulty:** Easy  |  **Type:** Variation

Given: nonnegative integer n.

**Parent task (context):** Find the second largest distinct digit.

**Your modified task:** Find the third smallest distinct digit or -1.

**Constraints:** 0 <= n <= 10^17

**Input format:** One integer n.

**Sample input**

```text
995820
```

**Sample output**

```text
5
```

**Logic — three steps**

1. Mark distinct digits by their values.
2. Inspect them in ascending order.
3. The third present value is the answer, or -1 if absent.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n;
    cin >> n;
    bool seen[10] = {};
    do {
        seen[n%10] = true;
        n /= 10;
    } while (n);
    int count = 0;
    for (int d = 0;d<10;d++) if (seen[d] && ++count == 3) {
        cout << d;
        return 0;
    }
    cout << -1;

    return 0;
}
```

---

### 39. P0020 — Swap First and Last Digits

**Topic:** Digit logic  |  **Difficulty:** Beginner  |  **Type:** Main

Given: nonnegative integer n.

**Your task:** Swap the outer decimal digits.

**Constraints:** 0 <= n <= 10^17

**Input format:** One integer n.

**Sample input**

```text
12345
```

**Sample output**

```text
52341
```

**Logic — three steps**

1. The first and last characters represent the outer digits.
2. Swap those two characters, leaving the middle alone.
3. Convert to integer to remove any leading zeros.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s;
    cin >> s;
    swap(s.front(),s.back());
    cout << stoll(s);

    return 0;
}
```

---

### 40. V0020 — Swap First and Last Digits — variation

**Topic:** Digit logic  |  **Difficulty:** Easy  |  **Type:** Variation

Given: n and two valid decimal-digit positions.

**Parent task (context):** Swap the outer decimal digits.

**Your modified task:** Swap digits at arbitrary specified positions.

**Constraints:** 0 <= n <= 10^17; 1 <= p,q <= number of digits

**Input format:** n p q; positions from the left.

**Sample input**

```text
12345 2 4
```

**Sample output**

```text
14325
```

**Logic — three steps**

1. Translate the 1-based positions to string indices.
2. Swap only the requested digits.
3. Print the integer value after the swap.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s;
    int p,q;
    cin >> s >> p >> q;
    swap(s[p-1],s[q-1]);
    cout << stoll(s);

    return 0;
}
```

---

### 41. P0021 — Armstrong Number

**Topic:** Digit logic  |  **Difficulty:** Beginner  |  **Type:** Main

Given: nonnegative integer n.

**Your task:** Check whether the sum of digits raised to digit count equals the number.

**Constraints:** 0 <= n <= 10^9

**Input format:** One integer n.

**Sample input**

```text
153
```

**Sample output**

```text
YES
```

**Logic — three steps**

1. Count digits to determine the common exponent.
2. Raise every digit to that exponent using integer multiplication.
3. Compare the sum with the original number.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n;
    cin >> n;
    string s = to_string(n);
    ll ans = 0;
    for (char c:s) {
        ll p = 1;
        for (int j = 0;j<(int)s.size();j++) p *= c-'0';
        ans += p;
    }
    cout << (ans == n?"YES":"NO");

    return 0;
}
```

---

### 42. V0021 — Armstrong Number — variation

**Topic:** Digit logic  |  **Difficulty:** Easy  |  **Type:** Variation

Given: nonnegative range [l,r].

**Parent task (context):** Check whether the sum of digits raised to digit count equals the number.

**Your modified task:** List Armstrong numbers in a given small range.

**Constraints:** 0 <= l <= r <= 10^6; r-l <= 100000

**Input format:** l r.

**Sample input**

```text
100 500
```

**Sample output**

```text
153 370 371 407
```

**Logic — three steps**

1. For each candidate, compute the digit count.
2. Sum exact integer powers of the digits.
3. Print the candidate only when its sum equals itself.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll l,r;
    cin >> l >> r;
    for (ll n = l;n <= r;n++) {
        string s = to_string(n);
        ll ans = 0;
        for (char c:s) {
            ll p = 1;
            for (int j = 0;j<(int)s.size();j++) p *= c-'0';
            ans += p;
        }
        if (ans == n) cout << n << " ";
    }

    return 0;
}
```

---

### 43. P0022 — Strong Number

**Topic:** Digit logic  |  **Difficulty:** Beginner  |  **Type:** Main

Given: nonnegative integer n.

**Your task:** Check whether the sum of digit factorials equals the number.

**Constraints:** 0 <= n <= 10^17

**Input format:** One integer n.

**Sample input**

```text
145
```

**Sample output**

```text
YES
```

**Logic — three steps**

1. Precompute factorials of digits 0 through 9, with 0! = 1.
2. Replace each digit by its factorial and sum.
3. Test equality with the original number.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n;
    cin >> n;
    int f[10];
    f[0] = 1;
    for (int d = 1;d<10;d++) f[d] = f[d-1]*d;
    ll ans = 0,x = n;
    do {
        ans += f[x%10];
        x /= 10;
    } while (x);
    cout << (ans == n?"YES":"NO");

    return 0;
}
```

---

### 44. V0022 — Strong Number — variation

**Topic:** Digit logic  |  **Difficulty:** Easy  |  **Type:** Variation

Given: nonnegative range [l,r].

**Parent task (context):** Check whether the sum of digit factorials equals the number.

**Your modified task:** Find all strong numbers in a supplied range.

**Constraints:** 0 <= l <= r <= 10^6; r-l <= 100000

**Input format:** l r.

**Sample input**

```text
1 150
```

**Sample output**

```text
1 2 145
```

**Logic — three steps**

1. Precompute the factorial of each possible digit once.
2. Evaluate the digit-factorial sum for every candidate.
3. Print only candidates equal to that sum.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll l,r;
    cin >> l >> r;
    int f[10];
    f[0] = 1;
    for (int d = 1;d<10;d++) f[d] = f[d-1]*d;
    for (ll n = l;n <= r;n++) {
        ll x = n,ans = 0;
        do {
            ans += f[x%10];
            x /= 10;
        } while (x);
        if (ans == n) cout << n << " ";
    }

    return 0;
}
```

---

### 45. P0023 — Digital Root

**Topic:** Digit logic  |  **Difficulty:** Beginner  |  **Type:** Main

Given: nonnegative integer n.

**Your task:** Repeatedly sum digits until one remains.

**Constraints:** 0 <= n <= 10^17

**Input format:** One integer n.

**Sample input**

```text
9875
```

**Sample output**

```text
2
```

**Logic — three steps**

1. Calculate the sum of all digits.
2. Replace n with that sum whenever n has multiple digits.
3. Stop once n lies between 0 and 9.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n;
    cin >> n;
    while (n >= 10) {
        ll sum = 0;
        while (n) {
            sum += n%10;
            n /= 10;
        }
        n = sum;
    }
    cout << n;

    return 0;
}
```

---

### 46. V0023 — Digital Root — variation

**Topic:** Digit logic  |  **Difficulty:** Easy  |  **Type:** Variation

Given: nonnegative integer n.

**Parent task (context):** Repeatedly sum digits until one remains.

**Your modified task:** Count how many digit-sum rounds are needed.

**Constraints:** 0 <= n <= 10^17

**Input format:** One integer n.

**Sample input**

```text
9875
```

**Sample output**

```text
3
```

**Logic — three steps**

1. One round replaces a multi-digit number by its digit sum.
2. Increment a round counter after every replacement.
3. A number with one digit requires zero rounds.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n;
    cin >> n;
    int rounds = 0;
    while (n >= 10) {
        ll sum = 0;
        while (n) {
            sum += n%10;
            n /= 10;
        }
        n = sum;
        rounds++;
    }
    cout << rounds;

    return 0;
}
```

---

### 47. P0024 — Increasing Digits

**Topic:** Digit logic  |  **Difficulty:** Beginner  |  **Type:** Main

Given: nonnegative integer n.

**Your task:** Check whether digits strictly increase from left to right.

**Constraints:** 0 <= n <= 10^17

**Input format:** One integer n.

**Sample input**

```text
12349
```

**Sample output**

```text
YES
```

**Logic — three steps**

1. Each adjacent digit must be strictly larger than the previous one.
2. Scan left to right and reject an equal or descending pair.
3. A one-digit number is increasing vacuously.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s;
    cin >> s;
    bool ok = true;
    for (int i = 1;i<(int)s.size();i++) if (s[i] <= s[i-1]) ok = false;
    cout << (ok?"YES":"NO");

    return 0;
}
```

---

### 48. V0024 — Increasing Digits — variation

**Topic:** Digit logic  |  **Difficulty:** Easy  |  **Type:** Variation

Given: nonnegative integer n.

**Parent task (context):** Check whether digits strictly increase from left to right.

**Your modified task:** Check whether digits first strictly increase and then strictly decrease.

**Constraints:** 0 <= n <= 10^17

**Input format:** One integer n.

**Sample input**

```text
135742
```

**Sample output**

```text
YES
```

**Logic — three steps**

1. A mountain needs at least one increasing and one decreasing step.
2. Walk up while differences are positive, then down while negative.
3. Accept only if the second walk reaches the end and both parts are nonempty.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s;
    cin >> s;
    int n = s.size(),i = 1;
    while (i<n && s[i]>s[i-1]) i++;
    int peak = i-1;
    while (i<n && s[i]<s[i-1]) i++;
    cout << (peak>0 && peak<n-1 && i == n?"YES":"NO");

    return 0;
}
```

---

### 49. P0025 — Count Distinct Digits

**Topic:** Digit logic  |  **Difficulty:** Beginner  |  **Type:** Main

Given: nonnegative integer n.

**Your task:** Count different decimal digits.

**Constraints:** 0 <= n <= 10^17

**Input format:** One integer n.

**Sample input**

```text
101223
```

**Sample output**

```text
4
```

**Logic — three steps**

1. A distinct digit contributes one regardless of frequency.
2. Mark the digits that appear in a ten-element array.
3. Count the marked positions.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n;
    cin >> n;
    bool seen[10] = {};
    do {
        seen[n%10] = true;
        n /= 10;
    } while (n);
    cout << count(seen,seen+10,true);

    return 0;
}
```

---

### 50. V0025 — Count Distinct Digits — variation

**Topic:** Digit logic  |  **Difficulty:** Easy  |  **Type:** Variation

Given: nonnegative integer n.

**Parent task (context):** Count different decimal digits.

**Your modified task:** Find every digit absent from the number.

**Constraints:** 0 <= n <= 10^17

**Input format:** One integer n.

**Sample input**

```text
101223
```

**Sample output**

```text
4 5 6 7 8 9
```

**Logic — three steps**

1. Mark every digit present in the number.
2. Visit possible digits 0 through 9.
3. Print only unmarked digits in increasing order.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n;
    cin >> n;
    bool seen[10] = {};
    do {
        seen[n%10] = true;
        n /= 10;
    } while (n);
    for (int d = 0;d<10;d++) if (!seen[d]) cout << d << " ";

    return 0;
}
```

---


---

## Arithmetic, divisibility, primes, roots and recurrences

### 51. P0026 — Sum of Natural Numbers

**Topic:** Arithmetic & divisibility  |  **Difficulty:** Easy  |  **Type:** Main

Given: positive integer n.

**Your task:** Sum integers from 1 through n.

**Constraints:** 1 <= n <= 10^9

**Input format:** One integer n.

**Sample input**

```text
5
```

**Sample output**

```text
15
```

**Logic — three steps**

1. Pair the first term with the last term.
2. The arithmetic progression has n terms and average (n+1)/2.
3. Use a 64-bit integer for the product.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n;
    cin >> n;
    cout << n*(n+1)/2;

    return 0;
}
```

---

### 52. V0026 — Sum of Natural Numbers — variation

**Topic:** Arithmetic & divisibility  |  **Difficulty:** Easy  |  **Type:** Variation

Given: positive endpoints l and r.

**Parent task (context):** Sum integers from 1 through n.

**Your modified task:** Sum integers in an inclusive range [l,r].

**Constraints:** 1 <= l <= r <= 10^9

**Input format:** l r.

**Sample input**

```text
3 7
```

**Sample output**

```text
25
```

**Logic — three steps**

1. The prefix sum through x is x*(x+1)/2.
2. Subtract the prefix before l from the prefix through r.
3. This counts both endpoints once.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll l,r;
    cin >> l >> r;
    cout << r*(r+1)/2-(l-1)*l/2;

    return 0;
}
```

---

### 53. P0027 — Sum of Squares

**Topic:** Arithmetic & divisibility  |  **Difficulty:** Easy  |  **Type:** Main

Given: positive integer n.

**Your task:** Sum squares from 1 through n.

**Constraints:** 1 <= n <= 10^6

**Input format:** One integer n.

**Sample input**

```text
4
```

**Sample output**

```text
30
```

**Logic — three steps**

1. Recognize the sum of consecutive squares.
2. Use the identity n(n+1)(2n+1)/6.
3. The stated bound keeps the intermediate product in 64 bits.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n;
    cin >> n;
    cout << n*(n+1)*(2*n+1)/6;

    return 0;
}
```

---

### 54. V0027 — Sum of Squares — variation

**Topic:** Arithmetic & divisibility  |  **Difficulty:** Easy  |  **Type:** Variation

Given: positive integer n.

**Parent task (context):** Sum squares from 1 through n.

**Your modified task:** Sum cubes from 1 through n.

**Constraints:** 1 <= n <= 50000

**Input format:** One integer n.

**Sample input**

```text
4
```

**Sample output**

```text
100
```

**Logic — three steps**

1. The sum of the first n cubes equals the square of the triangular number.
2. Compute the triangular number first.
3. Square it using 64-bit arithmetic.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n;
    cin >> n;
    ll s = n*(n+1)/2;
    cout << s*s;

    return 0;
}
```

---

### 55. P0028 — Count Multiples

**Topic:** Arithmetic & divisibility  |  **Difficulty:** Easy  |  **Type:** Main

Given: positive integers n and k.

**Your task:** Count positive multiples of k not exceeding n.

**Constraints:** 1 <= n,k <= 10^18

**Input format:** n k.

**Sample input**

```text
19 5
```

**Sample output**

```text
3
```

**Logic — three steps**

1. Multiples of k have the form k,2k,3k,...
2. The largest multiplier is floor(n/k).
3. Integer division gives the count directly.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n,k;
    cin >> n >> k;
    cout << n/k;

    return 0;
}
```

---

### 56. V0028 — Count Multiples — variation

**Topic:** Arithmetic & divisibility  |  **Difficulty:** Easy  |  **Type:** Variation

Given: positive endpoints l and r and positive divisor k.

**Parent task (context):** Count positive multiples of k not exceeding n.

**Your modified task:** Count multiples of k in [l,r].

**Constraints:** 1 <= l <= r <= 10^18; 1 <= k <= 10^18

**Input format:** l r k.

**Sample input**

```text
7 23 5
```

**Sample output**

```text
3
```

**Logic — three steps**

1. Count multiples up to r and up to l-1.
2. The second count belongs outside the interval.
3. Subtract it from the first.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll l,r,k;
    cin >> l >> r >> k;
    cout << r/k-(l-1)/k;

    return 0;
}
```

---

### 57. P0029 — Sum of Multiples

**Topic:** Arithmetic & divisibility  |  **Difficulty:** Easy  |  **Type:** Main

Given: positive integers n and k.

**Your task:** Sum positive multiples of k not exceeding n.

**Constraints:** 1 <= n,k <= 10^9

**Input format:** n k.

**Sample input**

```text
19 5
```

**Sample output**

```text
30
```

**Logic — three steps**

1. There are m=floor(n/k) multiples.
2. Their sum is k times the sum of 1 through m.
3. Evaluate the triangular formula in 64 bits.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n,k;
    cin >> n >> k;
    ll m = n/k;
    cout << k*m*(m+1)/2;

    return 0;
}
```

---

### 58. V0029 — Sum of Multiples — variation

**Topic:** Arithmetic & divisibility  |  **Difficulty:** Easy  |  **Type:** Variation

Given: positive endpoints l and r and positive divisor k.

**Parent task (context):** Sum positive multiples of k not exceeding n.

**Your modified task:** Sum multiples of k in [l,r].

**Constraints:** 1 <= l <= r <= 10^9; 1 <= k <= 10^9

**Input format:** l r k.

**Sample input**

```text
7 23 5
```

**Sample output**

```text
45
```

**Logic — three steps**

1. Use a prefix sum of multiples, not ordinary integers.
2. For bound x, let t=x/k and compute k*t*(t+1)/2.
3. Subtract the prefix up to l-1.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll l,r,k;
    cin >> l >> r >> k;
    auto pref = [&](ll x) {
        ll t = x/k;
        return k*t*(t+1)/2;
    };
    cout << pref(r)-pref(l-1);

    return 0;
}
```

---

### 59. P0030 — Print All Divisors

**Topic:** Arithmetic & divisibility  |  **Difficulty:** Easy  |  **Type:** Main

Given: positive integer n.

**Your task:** Print positive divisors in increasing order.

**Constraints:** 1 <= n <= 10^12

**Input format:** One integer n.

**Sample input**

```text
36
```

**Sample output**

```text
1 2 3 4 6 9 12 18 36
```

**Logic — three steps**

1. If d divides n, n/d also divides n.
2. Enumerate d only while d*d <= n.
3. Collect distinct paired divisors and sort before printing.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n;
    cin >> n;
    vector<ll> ds;
    for (ll d = 1;d <= n/d;d++) if (n%d == 0) {
        ds.push_back(d);
        if (d != n/d) ds.push_back(n/d);
    }
    sort(ds.begin(),ds.end());
    for (ll d:ds) cout << d << " ";

    return 0;
}
```

---

### 60. V0030 — Print All Divisors — variation

**Topic:** Arithmetic & divisibility  |  **Difficulty:** Easy  |  **Type:** Variation

Given: positive integer n.

**Parent task (context):** Print positive divisors in increasing order.

**Your modified task:** Print only odd positive divisors in decreasing order.

**Constraints:** 1 <= n <= 10^12

**Input format:** One integer n.

**Sample input**

```text
36
```

**Sample output**

```text
9 3 1
```

**Logic — three steps**

1. Collect both divisors from each factor pair.
2. Keep a divisor only when it is odd; do not duplicate a square root.
3. Sort the remaining values in descending order.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n;
    cin >> n;
    vector<ll> ds;
    for (ll d = 1;d <= n/d;d++) if (n%d == 0) {
        if (d%2) ds.push_back(d);
        if (d != n/d && (n/d)%2) ds.push_back(n/d);
    }
    sort(ds.rbegin(),ds.rend());
    for (ll d:ds) cout << d << " ";

    return 0;
}
```

---

### 61. P0031 — Count Divisors

**Topic:** Arithmetic & divisibility  |  **Difficulty:** Easy  |  **Type:** Main

Given: positive integer n.

**Your task:** Count positive divisors.

**Constraints:** 1 <= n <= 10^12

**Input format:** One integer n.

**Sample input**

```text
36
```

**Sample output**

```text
9
```

**Logic — three steps**

1. Every divisor below the square root has a paired divisor above it.
2. Add two for a distinct pair.
3. Add one when n is a perfect square and d equals n/d.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n,ans = 0;
    cin >> n;
    for (ll d = 1;d <= n/d;d++) if (n%d == 0) ans += (d == n/d?1:2);
    cout << ans;

    return 0;
}
```

---

### 62. V0031 — Count Divisors — variation

**Topic:** Arithmetic & divisibility  |  **Difficulty:** Easy  |  **Type:** Variation

Given: positive integer n.

**Parent task (context):** Count positive divisors.

**Your modified task:** Count proper divisors of n other than 1 and n.

**Constraints:** 1 <= n <= 10^12

**Input format:** One integer n.

**Sample input**

```text
36
```

**Sample output**

```text
7
```

**Logic — three steps**

1. Count all positive divisors by paired enumeration.
2. For n>1, remove 1 and n from the count.
3. For n=1 these are the same value, so the answer is zero.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n,ans = 0;
    cin >> n;
    for (ll d = 1;d <= n/d;d++) if (n%d == 0) ans += (d == n/d?1:2);
    cout << (n == 1?0:ans-2);

    return 0;
}
```

---

### 63. P0032 — Sum of Divisors

**Topic:** Arithmetic & divisibility  |  **Difficulty:** Easy  |  **Type:** Main

Given: positive integer n.

**Your task:** Sum all positive divisors.

**Constraints:** 1 <= n <= 10^12

**Input format:** One integer n.

**Sample input**

```text
12
```

**Sample output**

```text
28
```

**Logic — three steps**

1. Use divisor pairs to avoid scanning all n numbers.
2. Add each divisor and its distinct partner.
3. Do not add a square root twice.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n,ans = 0;
    cin >> n;
    for (ll d = 1;d <= n/d;d++) if (n%d == 0) {
        ans += d;
        if (d != n/d) ans += n/d;
    }
    cout << ans;

    return 0;
}
```

---

### 64. V0032 — Sum of Divisors — variation

**Topic:** Arithmetic & divisibility  |  **Difficulty:** Easy  |  **Type:** Variation

Given: positive integer n.

**Parent task (context):** Sum all positive divisors.

**Your modified task:** Sum only proper odd divisors.

**Constraints:** 1 <= n <= 10^12

**Input format:** One integer n.

**Sample input**

```text
18
```

**Sample output**

```text
13
```

**Logic — three steps**

1. A proper divisor is less than n, and the task keeps only odd ones.
2. Enumerate the factor pairs and filter both members.
3. Add each valid divisor exactly once.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n,ans = 0;
    cin >> n;
    for (ll d = 1;d <= n/d;d++) if (n%d == 0) {
        ll e = n/d;
        if (d<n && d%2) ans += d;
        if (e != d && e<n && e%2) ans += e;
    }
    cout << ans;

    return 0;
}
```

---

### 65. P0033 — Prime Number

**Topic:** Primes & factorization  |  **Difficulty:** Easy  |  **Type:** Main

Given: nonnegative integer n.

**Your task:** Decide whether n is prime.

**Constraints:** 0 <= n <= 10^12

**Input format:** One integer n.

**Sample input**

```text
29
```

**Sample output**

```text
YES
```

**Logic — three steps**

1. Numbers below 2 are not prime.
2. A composite number has a nontrivial divisor at or below its square root.
3. Reject the number as soon as such a divisor is found.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n;
    cin >> n;
    bool ok = n >= 2;
    for (ll d = 2;ok && d <= n/d;d++) if (n%d == 0) ok = false;
    cout << (ok?"YES":"NO");

    return 0;
}
```

---

### 66. V0033 — Prime Number — variation

**Topic:** Primes & factorization  |  **Difficulty:** Easy  |  **Type:** Variation

Given: nonnegative integer n.

**Parent task (context):** Decide whether n is prime.

**Your modified task:** Find the next prime strictly greater than n.

**Constraints:** 0 <= n <= 10^8

**Input format:** One integer n.

**Sample input**

```text
29
```

**Sample output**

```text
31
```

**Logic — three steps**

1. The answer must be strictly larger than n.
2. Test candidates in increasing order for primality.
3. Stop at the first prime, using the square-root divisor bound.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n;
    cin >> n;
    auto prime = [](ll x) {
        if (x<2) return false;
        for (ll d = 2;d <= x/d;d++) if (x%d == 0) return false;
        return true;
    };
    while (!prime(++n)) {
    }
    cout << n;

    return 0;
}
```

---

### 67. P0034 — Prime Numbers in Range

**Topic:** Primes & factorization  |  **Difficulty:** Easy  |  **Type:** Main

Given: positive endpoints l and r.

**Your task:** List primes in [l,r].

**Constraints:** 1 <= l <= r <= 10^6

**Input format:** l r.

**Sample input**

```text
10 30
```

**Sample output**

```text
11 13 17 19 23 29
```

**Logic — three steps**

1. Assume all numbers at least 2 are prime initially.
2. Cross out multiples of every prime starting at its square.
3. Print the unmarked numbers in the requested interval.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int l,r;
    cin >> l >> r;
    vector<bool> p(r+1,true);
    p[0] = false;
    if (r >= 1) p[1] = false;
    for (int i = 2;i <= r/i;i++) if (p[i]) for (int j = i*i;j <= r;j += i) p[j] = false;
    for (int i = l;i <= r;i++) if (p[i]) cout << i << " ";

    return 0;
}
```

---

### 68. V0034 — Prime Numbers in Range — variation

**Topic:** Primes & factorization  |  **Difficulty:** Easy  |  **Type:** Variation

Given: positive endpoints l and r.

**Parent task (context):** List primes in [l,r].

**Your modified task:** Count twin-prime pairs fully inside [l,r].

**Constraints:** 1 <= l <= r <= 10^6

**Input format:** l r.

**Sample input**

```text
3 15
```

**Sample output**

```text
3
```

**Logic — three steps**

1. Twin primes have difference exactly 2.
2. Build a sieve through r to test primality quickly.
3. Count p only when both p and p+2 lie in the interval and are prime.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int l,r;
    cin >> l >> r;
    vector<bool> p(r+1,true);
    p[0] = p[1] = false;
    for (int i = 2;i <= r/i;i++) if (p[i]) for (int j = i*i;j <= r;j += i) p[j] = false;
    int ans = 0;
    for (int i = l;i+2 <= r;i++) ans += p[i] && p[i+2];
    cout << ans;

    return 0;
}
```

---

### 69. P0035 — Prime Factorization

**Topic:** Primes & factorization  |  **Difficulty:** Easy  |  **Type:** Main

Given: integer n >= 2.

**Your task:** Print prime factors with multiplicity in sorted order.

**Constraints:** 2 <= n <= 10^12

**Input format:** One integer n.

**Sample input**

```text
84
```

**Sample output**

```text
2 2 3 7
```

**Logic — three steps**

1. Try possible prime factors in increasing order.
2. Repeatedly divide out a factor while it divides n.
3. Any remaining number greater than 1 is prime.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n;
    cin >> n;
    for (ll d = 2;d <= n/d;d++) while (n%d == 0) {
        cout << d << " ";
        n /= d;
    }
    if (n>1) cout << n;

    return 0;
}
```

---

### 70. V0035 — Prime Factorization — variation

**Topic:** Primes & factorization  |  **Difficulty:** Easy  |  **Type:** Variation

Given: integer n >= 2.

**Parent task (context):** Print prime factors with multiplicity in sorted order.

**Your modified task:** Print each distinct prime factor with its exponent.

**Constraints:** 2 <= n <= 10^12

**Input format:** One integer n.

**Sample input**

```text
84
```

**Sample output**

```text
2 2
3 1
7 1
```

**Logic — three steps**

1. Group identical prime factors by counting divisions.
2. Print each factor followed by its exponent on one line.
3. If an undiscovered factor remains, its exponent is one.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n;
    cin >> n;
    for (ll d = 2;d <= n/d;d++) {
        int e = 0;
        while (n%d == 0) {
            n /= d;
            e++;
        }
        if (e) cout << d << " " << e << "\n";
    }
    if (n>1) cout << n << " 1";

    return 0;
}
```

---

### 71. P0036 — Greatest Common Divisor

**Topic:** GCD, LCM & divisibility  |  **Difficulty:** Easy  |  **Type:** Main

Given: two positive integers a and b.

**Your task:** Find GCD of two positive integers without a built-in GCD.

**Constraints:** 1 <= a,b <= 10^18

**Input format:** a b.

**Sample input**

```text
48 18
```

**Sample output**

```text
6
```

**Logic — three steps**

1. The common divisors of a and b are unchanged by replacing a with a%b.
2. Repeat with the pair (b,a%b).
3. When the second number becomes zero, the first is the GCD.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll a,b;
    cin >> a >> b;
    while (b) {
        ll r = a%b;
        a = b;
        b = r;
    }
    cout << a;

    return 0;
}
```

---

### 72. V0036 — Greatest Common Divisor — variation

**Topic:** GCD, LCM & divisibility  |  **Difficulty:** Easy  |  **Type:** Variation

Given: list of positive integers.

**Parent task (context):** Find GCD of two positive integers without a built-in GCD.

**Your modified task:** Find GCD of an entire list of integers.

**Constraints:** 1 <= n <= 200000; 1 <= each value <= 10^18

**Input format:** n, then n positive integers.

**Sample input**

```text
4
12 18 30 42
```

**Sample output**

```text
6
```

**Logic — three steps**

1. GCD is associative, so a running GCD represents the prefix.
2. Start with zero since gcd(0,x)=x.
3. Fold every input number into it using Euclid.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    ll g = 0;
    while (n--) {
        ll x;
        cin >> x;
        while (x) {
            ll r = g%x;
            g = x;
            x = r;
        }
    }
    cout << g;

    return 0;
}
```

---

### 73. P0037 — Least Common Multiple

**Topic:** GCD, LCM & divisibility  |  **Difficulty:** Easy  |  **Type:** Main

Given: two positive integers a and b.

**Your task:** Find LCM of two positive integers.

**Constraints:** 1 <= a,b <= 10^9

**Input format:** a b.

**Sample input**

```text
12 18
```

**Sample output**

```text
36
```

**Logic — three steps**

1. The product of GCD and LCM equals a*b.
2. Divide one operand by the GCD before multiplying.
3. This avoids unnecessarily large intermediate products.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll a,b;
    cin >> a >> b;
    cout << (a/gcd(a,b))*b;

    return 0;
}
```

---

### 74. V0037 — Least Common Multiple — variation

**Topic:** GCD, LCM & divisibility  |  **Difficulty:** Easy  |  **Type:** Variation

Given: three positive integers.

**Parent task (context):** Find LCM of two positive integers.

**Your modified task:** Find LCM of three integers whose result fits 64 bits.

**Constraints:** 1 <= a,b,c <= 10^12; final LCM <= 2^63-1

**Input format:** a b c.

**Sample input**

```text
6 10 15
```

**Sample output**

```text
30
```

**Logic — three steps**

1. LCM is associative over positive integers.
2. Compute the LCM of the first two numbers, then combine with the third.
3. Divide by the GCD before multiplying each time.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll a,b,c;
    cin >> a >> b >> c;
    ll ab = a/gcd(a,b)*b;
    cout << ab/gcd(ab,c)*c;

    return 0;
}
```

---

### 75. P0038 — Coprime Numbers

**Topic:** GCD, LCM & divisibility  |  **Difficulty:** Easy  |  **Type:** Main

Given: two positive integers a and b.

**Your task:** Determine whether two positive integers are coprime.

**Constraints:** 1 <= a,b <= 10^18

**Input format:** a b.

**Sample input**

```text
14 25
```

**Sample output**

```text
YES
```

**Logic — three steps**

1. Two numbers are coprime when their greatest common divisor is exactly 1.
2. Find their GCD.
3. Print YES precisely in that case.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll a,b;
    cin >> a >> b;
    cout << (gcd(a,b) == 1?"YES":"NO");

    return 0;
}
```

---

### 76. V0038 — Coprime Numbers — variation

**Topic:** GCD, LCM & divisibility  |  **Difficulty:** Easy  |  **Type:** Variation

Given: positive integer n.

**Parent task (context):** Determine whether two positive integers are coprime.

**Your modified task:** Count integers from 1 to n coprime to n.

**Constraints:** 1 <= n <= 10^12

**Input format:** One integer n.

**Sample input**

```text
12
```

**Sample output**

```text
4
```

**Logic — three steps**

1. The number of positive integers coprime to n is Euler's totient.
2. Each distinct prime factor p removes a fraction 1/p of the remaining count.
3. Factor n, applying the update once per prime.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n;
    cin >> n;
    ll ans = n;
    for (ll p = 2;p <= n/p;p++) if (n%p == 0) {
        ans -= ans/p;
        while (n%p == 0) n /= p;
    }
    if (n>1) ans -= ans/n;
    cout << ans;

    return 0;
}
```

---

### 77. P0039 — Perfect Number

**Topic:** GCD, LCM & divisibility  |  **Difficulty:** Easy  |  **Type:** Main

Given: positive integer n.

**Your task:** Check whether proper divisor sum equals n.

**Constraints:** 1 <= n <= 10^12

**Input format:** One integer n.

**Sample input**

```text
28
```

**Sample output**

```text
YES
```

**Logic — three steps**

1. Proper divisors are positive divisors smaller than n.
2. Compute their sum by considering both members of every divisor pair.
3. A perfect number equals this sum.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n,sum = 0;
    cin >> n;
    for (ll d = 1;d <= n/d;d++) if (n%d == 0) {
        ll e = n/d;
        if (d<n) sum += d;
        if (e != d && e<n) sum += e;
    }
    cout << (sum == n?"YES":"NO");

    return 0;
}
```

---

### 78. V0039 — Perfect Number — variation

**Topic:** GCD, LCM & divisibility  |  **Difficulty:** Easy  |  **Type:** Variation

Given: positive integer n.

**Parent task (context):** Check whether proper divisor sum equals n.

**Your modified task:** Classify a number as deficient, perfect or abundant.

**Constraints:** 1 <= n <= 10^12

**Input format:** One integer n.

**Sample input**

```text
12
```

**Sample output**

```text
ABUNDANT
```

**Logic — three steps**

1. Add the proper divisors to get s.
2. If s is less than n, the number is deficient; if equal, perfect.
3. If greater, it is abundant.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n,sum = 0;
    cin >> n;
    for (ll d = 1;d <= n/d;d++) if (n%d == 0) {
        ll e = n/d;
        if (d<n) sum += d;
        if (e != d && e<n) sum += e;
    }
    cout << (sum<n?"DEFICIENT":sum == n?"PERFECT":"ABUNDANT");

    return 0;
}
```

---

### 79. P0040 — Perfect Square

**Topic:** Roots & powers  |  **Difficulty:** Easy  |  **Type:** Main

Given: nonnegative integer n.

**Your task:** Decide whether a nonnegative integer has an integer square root.

**Constraints:** 0 <= n <= 10^18

**Input format:** One integer n.

**Sample input**

```text
144
```

**Sample output**

```text
YES
```

**Logic — three steps**

1. The values x*x increase as nonnegative x increases.
2. Binary-search for the largest x with x*x <= n.
3. The number is a square only if equality holds.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n;
    cin >> n;
    ll l = 0,r = 1000000000,ans = 0;
    while (l <= r) {
        ll m = l+(r-l)/2;
        if (m*m <= n) {
            ans = m;
            l = m+1;
        } else r = m-1;
    }
    cout << (ans*ans == n?"YES":"NO");

    return 0;
}
```

---

### 80. V0040 — Perfect Square — variation

**Topic:** Roots & powers  |  **Difficulty:** Easy  |  **Type:** Variation

Given: nonnegative integer n.

**Parent task (context):** Decide whether a nonnegative integer has an integer square root.

**Your modified task:** Determine whether a nonnegative integer is a perfect cube.

**Constraints:** 0 <= n <= 10^18

**Input format:** One integer n.

**Sample input**

```text
343
```

**Sample output**

```text
YES
```

**Logic — three steps**

1. Nonnegative cubes are monotonically increasing.
2. Binary-search for the greatest candidate cube no larger than n.
3. Compare the cube of that candidate with n.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n;
    cin >> n;
    ll l = 0,r = 1000000,ans = 0;
    while (l <= r) {
        ll m = l+(r-l)/2;
        if (m*m*m <= n) {
            ans = m;
            l = m+1;
        } else r = m-1;
    }
    cout << (ans*ans*ans == n?"YES":"NO");

    return 0;
}
```

---

### 81. P0041 — Integer Square Root

**Topic:** Roots & powers  |  **Difficulty:** Medium  |  **Type:** Main

Given: nonnegative integer n.

**Your task:** Find floor square root without sqrt.

**Constraints:** 0 <= n <= 10^18

**Input format:** One integer n.

**Sample input**

```text
27
```

**Sample output**

```text
5
```

**Logic — three steps**

1. Search for the largest nonnegative integer whose square does not exceed n.
2. If the midpoint is feasible, save it and move right.
3. Otherwise move left; no floating point is necessary.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n;
    cin >> n;
    ll l = 0,r = 1000000000,ans = 0;
    while (l <= r) {
        ll m = l+(r-l)/2;
        if (m*m <= n) {
            ans = m;
            l = m+1;
        } else r = m-1;
    }
    cout << ans;

    return 0;
}
```

---

### 82. V0041 — Integer Square Root — variation

**Topic:** Roots & powers  |  **Difficulty:** Medium  |  **Type:** Variation

Given: nonnegative integer n.

**Parent task (context):** Find floor square root without sqrt.

**Your modified task:** Find floor cube root without floating point.

**Constraints:** 0 <= n <= 10^18

**Input format:** One integer n.

**Sample input**

```text
80
```

**Sample output**

```text
4
```

**Logic — three steps**

1. The predicate x^3 <= n changes from true to false once.
2. Binary-search for the last true candidate.
3. The resulting integer is floor of the cube root.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n;
    cin >> n;
    ll l = 0,r = 1000000,ans = 0;
    while (l <= r) {
        ll m = l+(r-l)/2;
        if (m*m*m <= n) {
            ans = m;
            l = m+1;
        } else r = m-1;
    }
    cout << ans;

    return 0;
}
```

---

### 83. P0042 — Power of Two

**Topic:** Roots & powers  |  **Difficulty:** Easy  |  **Type:** Main

Given: nonnegative integer n.

**Your task:** Check whether n is a nonnegative integer power of two.

**Constraints:** 0 <= n <= 10^18

**Input format:** One integer n.

**Sample input**

```text
64
```

**Sample output**

```text
YES
```

**Logic — three steps**

1. A positive power of two has exactly one set bit.
2. Subtracting one clears that bit and fills all lower bits.
3. Check n>0 and whether n&(n-1) equals zero.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n;
    cin >> n;
    cout << (n>0 && (n&(n-1)) == 0?"YES":"NO");

    return 0;
}
```

---

### 84. V0042 — Power of Two — variation

**Topic:** Roots & powers  |  **Difficulty:** Easy  |  **Type:** Variation

Given: nonnegative integer n and integer b > 1.

**Parent task (context):** Check whether n is a nonnegative integer power of two.

**Your modified task:** Determine whether n is a power of a supplied base b greater than 1.

**Constraints:** 0 <= n <= 10^18; 2 <= b <= 10^18

**Input format:** n b.

**Sample input**

```text
81 3
```

**Sample output**

```text
YES
```

**Logic — three steps**

1. A power of b can be divided by b repeatedly with no remainder.
2. Keep dividing while n is greater than one and divisible by b.
3. Accept exactly when the final value is one.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n,b;
    cin >> n >> b;
    while (n>1 && n%b == 0) n /= b;
    cout << (n == 1?"YES":"NO");

    return 0;
}
```

---

### 85. P0043 — Fast Exponentiation

**Topic:** Roots & powers  |  **Difficulty:** Medium  |  **Type:** Main

Given: positive base a and nonnegative exponent b.

**Your task:** Compute a^b modulo 1000000007.

**Constraints:** 1 <= a <= 10^18; 0 <= b <= 10^18

**Input format:** a b.

**Sample input**

```text
2 10
```

**Sample output**

```text
1024
```

**Logic — three steps**

1. Represent the exponent through its binary bits.
2. Multiply the result by the current base if the low bit is set.
3. Square the base, halve the exponent, and reduce every product modulo M.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll a,b;
    cin >> a >> b;
    const ll M = 1000000007;
    ll ans = 1;
    a %= M;
    while (b) {
        if (b&1) ans = ans*a%M;
        a = a*a%M;
        b /= 2;
    }
    cout << ans;

    return 0;
}
```

---

### 86. V0043 — Fast Exponentiation — variation

**Topic:** Roots & powers  |  **Difficulty:** Medium  |  **Type:** Variation

Given: a, b and positive modulus m.

**Parent task (context):** Compute a^b modulo 1000000007.

**Your modified task:** Compute a^b modulo a supplied modulus safely.

**Constraints:** 1 <= a,m <= 10^18; 0 <= b <= 10^18

**Input format:** a b m.

**Sample input**

```text
12 5 17
```

**Sample output**

```text
3
```

**Logic — three steps**

1. Binary exponentiation still works with a supplied modulus.
2. Products can overflow long long before reduction when m is large.
3. Use __int128 for both modular products.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll a,b,m;
    cin >> a >> b >> m;
    ll ans = 1%m;
    a %= m;
    while (b) {
        if (b&1) ans = (__int128)ans*a%m;
        a = (__int128)a*a%m;
        b /= 2;
    }
    cout << ans;

    return 0;
}
```

---

### 87. P0044 — Factorial

**Topic:** Factorials & recurrences  |  **Difficulty:** Easy  |  **Type:** Main

Given: integer n, 0 <= n <= 20.

**Your task:** Compute n! for 0 through 20.

**Constraints:** 0 <= n <= 20

**Input format:** One integer n.

**Sample input**

```text
5
```

**Sample output**

```text
120
```

**Logic — three steps**

1. The factorial product starts at 1, including 0!.
2. Multiply each integer from 2 through n.
3. 20! fits a signed 64-bit integer but 21! does not.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    ll ans = 1;
    for (int i = 2;i <= n;i++) ans *= i;
    cout << ans;

    return 0;
}
```

---

### 88. V0044 — Factorial — variation

**Topic:** Factorials & recurrences  |  **Difficulty:** Easy  |  **Type:** Variation

Given: nonnegative integer n.

**Parent task (context):** Compute n! for 0 through 20.

**Your modified task:** Compute the last nonzero digit of n! for small n.

**Constraints:** 0 <= n <= 100000

**Input format:** One integer n.

**Sample input**

```text
10
```

**Sample output**

```text
8
```

**Logic — three steps**

1. Every trailing zero comes from a pair of factors 2 and 5.
2. Strip these factors from each multiplier and track their counts; multiply the rest modulo 10.
3. Cancel matched pairs, then restore the surplus powers of 2 modulo 10.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    int c2 = 0,c5 = 0,ans = 1;
    for (int i = 2;i <= n;i++) {
        int x = i;
        while (x%2 == 0) {
            x /= 2;
            c2++;
        } while (x%5 == 0) {
            x /= 5;
            c5++;
        }
        ans = ans*(x%10)%10;
    }
    for (int i = 0;i<c2-c5;i++) ans = ans*2%10;
    cout << ans;

    return 0;
}
```

---

### 89. P0045 — Trailing Zeros

**Topic:** Factorials & recurrences  |  **Difficulty:** Easy  |  **Type:** Main

Given: nonnegative integer n.

**Your task:** Count trailing zeros of n!.

**Constraints:** 0 <= n <= 10^18

**Input format:** One integer n.

**Sample input**

```text
100
```

**Sample output**

```text
24
```

**Logic — three steps**

1. Trailing zeros of n! come from factors 10=2*5.
2. Factors 5 are the bottleneck, and multiples of 25 contribute extra.
3. Add floor(n/5), floor(n/25), and so on.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n,ans = 0;
    cin >> n;
    while (n) {
        n /= 5;
        ans += n;
    }
    cout << ans;

    return 0;
}
```

---

### 90. V0045 — Trailing Zeros — variation

**Topic:** Factorials & recurrences  |  **Difficulty:** Easy  |  **Type:** Variation

Given: n and integer base b >= 2.

**Parent task (context):** Count trailing zeros of n!.

**Your modified task:** Count trailing zeros of n! in base b.

**Constraints:** 0 <= n <= 10^18; 2 <= b <= 10^9

**Input format:** n b.

**Sample input**

```text
10 12
```

**Sample output**

```text
4
```

**Logic — three steps**

1. Factor the base b into prime powers p^e.
2. Count each prime factor in n! by repeatedly dividing n by p.
3. The number of base-b zeros is the minimum of count/e over the factors.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n,b;
    cin >> n >> b;
    ll ans = LLONG_MAX;
    auto check = [&](ll p,int e) {
        ll x = n,c = 0;
        while (x) {
            x /= p;
            c += x;
        }
        ans = min(ans,c/e);
    };
    for (ll p = 2;p <= b/p;p++) if (b%p == 0) {
        int e = 0;
        while (b%p == 0) {
            b /= p;
            e++;
        }
        check(p,e);
    }
    if (b>1) check(b,1);
    cout << ans;

    return 0;
}
```

---

### 91. P0046 — Fibonacci Number

**Topic:** Factorials & recurrences  |  **Difficulty:** Easy  |  **Type:** Main

Given: integer n, 0 <= n <= 92.

**Your task:** Compute F(n) with F(0)=0 and F(1)=1.

**Constraints:** 0 <= n <= 92

**Input format:** One integer n.

**Sample input**

```text
10
```

**Sample output**

```text
55
```

**Logic — three steps**

1. Fibonacci values are defined by the preceding two terms.
2. Maintain only F(i-2) and F(i-1).
3. Stop at F(n), avoiding computation of F(93) in a signed 64-bit integer.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    if (n == 0) {
        cout << 0;
        return 0;
    }
    ll a = 0,b = 1;
    for (int i = 2;i <= n;i++) {
        ll c = a+b;
        a = b;
        b = c;
    }
    cout << b;

    return 0;
}
```

---

### 92. V0046 — Fibonacci Number — variation

**Topic:** Factorials & recurrences  |  **Difficulty:** Easy  |  **Type:** Variation

Given: nonnegative integer n and positive modulus m.

**Parent task (context):** Compute F(n) with F(0)=0 and F(1)=1.

**Your modified task:** Compute the sum of Fibonacci numbers F(0) through F(n) modulo m.

**Constraints:** 0 <= n <= 10^6; 1 <= m <= 10^9

**Input format:** n m.

**Sample input**

```text
5 100
```

**Sample output**

```text
12
```

**Logic — three steps**

1. Generate Fibonacci values one at a time, reduced modulo m.
2. Add each value from F(0) through F(n) to the running sum.
3. Keep both the recurrence and the sum within the modulus.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll m;
    cin >> n >> m;
    ll a = 0,b = 1%m,s = 0;
    for (int i = 0;i <= n;i++) {
        s = (s+a)%m;
        ll c = (a+b)%m;
        a = b;
        b = c;
    }
    cout << s;

    return 0;
}
```

---

### 93. P0047 — Missing Number

**Topic:** Number theory & queries  |  **Difficulty:** Easy  |  **Type:** Main

Given: positive n and n-1 distinct integers from 1..n.

**Your task:** Find the sole missing member of 1..n.

**Constraints:** 1 <= n <= 200000; n-1 distinct values in [1,n]

**Input format:** n followed by n-1 values.

**Sample input**

```text
5
1 2 5 3
```

**Sample output**

```text
4
```

**Logic — three steps**

1. The full set 1..n has a known sum.
2. Subtract every supplied value from that sum.
3. The remaining difference equals the one missing number.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n;
    cin >> n;
    ll ans = n*(n+1)/2;
    for (ll i = 0;i<n-1;i++) {
        ll x;
        cin >> x;
        ans -= x;
    }
    cout << ans;

    return 0;
}
```

---

### 94. V0047 — Missing Number — variation

**Topic:** Number theory & queries  |  **Difficulty:** Easy  |  **Type:** Variation

Given: n and n-2 distinct integers from 1..n.

**Parent task (context):** Find the sole missing member of 1..n.

**Your modified task:** Find the two missing members when n-2 distinct values are given.

**Constraints:** 2 <= n <= 200000; n-2 distinct values in [1,n]

**Input format:** n followed by n-2 values.

**Sample input**

```text
6
1 4 6 2
```

**Sample output**

```text
3 5
```

**Logic — three steps**

1. Mark each supplied member of 1..n in a boolean array.
2. Exactly two positions remain unmarked.
3. Scan the range in increasing order to print them.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<bool> seen(n+1,false);
    for (int i = 0;i<n-2;i++) {
        int x;
        cin >> x;
        seen[x] = true;
    }
    for (int x = 1;x <= n;x++) if (!seen[x]) cout << x << " ";

    return 0;
}
```

---

### 95. P0048 — Josephus Survivor

**Topic:** Number theory & queries  |  **Difficulty:** Medium  |  **Type:** Main

Given: positive integers n and k.

**Your task:** Find the survivor when every kth remaining person is removed.

**Constraints:** 1 <= n <= 10^6; 1 <= k <= 10^12

**Input format:** n k; people labeled 1..n.

**Sample input**

```text
7 3
```

**Sample output**

```text
4
```

**Logic — three steps**

1. For one person, the zero-based survivor position is 0.
2. Adding a person to the circle shifts the survivor by k modulo the new size.
3. Iterate the recurrence and convert its result to a 1-based label.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n,k;
    cin >> n >> k;
    ll pos = 0;
    for (ll i = 2;i <= n;i++) pos = (pos+k)%i;
    cout << pos+1;

    return 0;
}
```

---

### 96. V0048 — Josephus Survivor — variation

**Topic:** Number theory & queries  |  **Difficulty:** Medium  |  **Type:** Variation

Given: positive integers n and k.

**Parent task (context):** Find the survivor when every kth remaining person is removed.

**Your modified task:** Print the full removal order for small n.

**Constraints:** 1 <= n <= 3000; 1 <= k <= 10^12

**Input format:** n k; people labeled 1..n.

**Sample input**

```text
5 2
```

**Sample output**

```text
2 4 1 5 3
```

**Logic — three steps**

1. Maintain the list of people still in the circle.
2. Move k-1 positions from the current index modulo the current size.
3. Print and erase that person; the next index is where counting resumes.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<int> a(n);
    iota(a.begin(),a.end(),1);
    ll pos = 0;
    while (!a.empty()) {
        pos = (pos+k-1)%a.size();
        cout << a[pos] << " ";
        a.erase(a.begin()+pos);
    }

    return 0;
}
```

---

### 97. P0049 — Minimum Operations

**Topic:** Number theory & queries  |  **Difficulty:** Easy  |  **Type:** Main

Given: positive integer n.

**Your task:** Reduce n to 1 by halving even n and decrementing odd n; count steps.

**Constraints:** 1 <= n <= 10^18

**Input format:** One integer n.

**Sample input**

```text
13
```

**Sample output**

```text
5
```

**Logic — three steps**

1. The allowed operation is uniquely determined by parity.
2. Halve even n and subtract one from odd n.
3. Count operations until n reaches one.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n;
    cin >> n;
    int ans = 0;
    while (n>1) {
        if (n%2 == 0) n /= 2;
        else n--;
        ans++;
    }
    cout << ans;

    return 0;
}
```

---

### 98. V0049 — Minimum Operations — variation

**Topic:** Number theory & queries  |  **Difficulty:** Medium  |  **Type:** Variation

Given: positive integer n.

**Parent task (context):** Reduce n to 1 by halving even n and decrementing odd n; count steps.

**Your modified task:** Allow either decrement or halving when even; find the minimum number of steps.

**Constraints:** 1 <= n <= 10^6

**Input format:** One integer n.

**Sample input**

```text
13
```

**Sample output**

```text
5
```

**Logic — three steps**

1. Define dp[x] as the minimum operations from x to 1.
2. Decrement is always a legal first move; halving is another option only for even x.
3. Fill increasing x so both smaller answers are already available.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<int> dp(n+1);
    for (int x = 2;x <= n;x++) {
        dp[x] = dp[x-1]+1;
        if (x%2 == 0) dp[x] = min(dp[x],dp[x/2]+1);
    }
    cout << dp[n];

    return 0;
}
```

---

### 99. P0050 — Prime Queries

**Topic:** Number theory & queries  |  **Difficulty:** Medium  |  **Type:** Main

Given: q integers x, each between 0 and 10^6.

**Your task:** Answer many primality queries up to 10^6.

**Constraints:** 1 <= q <= 200000; 0 <= x <= 10^6

**Input format:** q, then q integers; one YES/NO per query.

**Sample input**

```text
5
0 2 17 21 999983
```

**Sample output**

```text
NO
YES
YES
NO
YES
```

**Logic — three steps**

1. Build a sieve once for all possible query values.
2. Mark every composite by crossing out multiples.
3. Each primality query then becomes a constant-time lookup.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    const int M = 1000000;
    vector<bool> p(M+1,true);
    p[0] = p[1] = false;
    for (int i = 2;i <= M/i;i++) if (p[i]) for (int j = i*i;j <= M;j += i) p[j] = false;
    int q;
    cin >> q;
    while (q--) {
        int x;
        cin >> x;
        cout << (p[x]?"YES":"NO") << "\n";
    }

    return 0;
}
```

---

### 100. V0050 — Prime Queries — variation

**Topic:** Number theory & queries  |  **Difficulty:** Medium  |  **Type:** Variation

Given: q inclusive intervals [l,r] within 0..10^6.

**Parent task (context):** Answer many primality queries up to 10^6.

**Your modified task:** Answer queries asking how many primes lie in [l,r].

**Constraints:** 1 <= q <= 200000; 0 <= l <= r <= 10^6

**Input format:** q, then q pairs l r.

**Sample input**

```text
3
1 10
11 20
0 1
```

**Sample output**

```text
4
4
0
```

**Logic — three steps**

1. Build a prime indicator with a sieve.
2. Create a prefix count whose ith entry counts primes from 0 through i.
3. For each [l,r], subtract the prefix before l from that at r.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    const int M = 1000000;
    vector<bool> p(M+1,true);
    p[0] = p[1] = false;
    for (int i = 2;i <= M/i;i++) if (p[i]) for (int j = i*i;j <= M;j += i) p[j] = false;
    vector<int> pref(M+2);
    for (int i = 0;i <= M;i++) pref[i+1] = pref[i]+p[i];
    int q;
    cin >> q;
    while (q--) {
        int l,r;
        cin >> l >> r;
        cout << pref[r+1]-pref[l] << "\n";
    }

    return 0;
}
```

---


---

## Bonus challenges B01–B05

### 101. B01 — Multiples of 3 or 5

**Topic:** Arithmetic & divisibility  |  **Difficulty:** Easy  |  **Type:** Bonus

Given: positive integer n.

**Your task:** Count numbers divisible by 3 or 5 from 1 through n.

**Constraints:** 1 <= n <= 10^18

**Input format:** One integer n.

**Sample input**

```text
20
```

**Sample output**

```text
9
```

**Logic — three steps**

1. Count multiples of 3 and multiples of 5 separately.
2. Multiples of 15 occur in both counts.
3. Subtract the overlap once using inclusion-exclusion.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n;
    cin >> n;
    cout << n/3+n/5-n/15;

    return 0;
}
```

---

### 102. B02 — Next Multiple

**Topic:** Arithmetic & divisibility  |  **Difficulty:** Easy  |  **Type:** Bonus

Given: positive integers n and k.

**Your task:** Find the smallest positive multiple of k greater than or equal to n.

**Constraints:** 1 <= n,k <= 10^18; result fits 64 bits

**Input format:** n k.

**Sample input**

```text
17 5
```

**Sample output**

```text
20
```

**Logic — three steps**

1. Round n/k upward to find the first acceptable multiplier.
2. Multiply that integer by k.
3. If n is already a multiple, the result equals n.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n,k;
    cin >> n >> k;
    cout << (n/k+(n%k != 0))*k;

    return 0;
}
```

---

### 103. B03 — Square Divisors

**Topic:** Arithmetic & divisibility  |  **Difficulty:** Easy  |  **Type:** Bonus

Given: positive integer n.

**Your task:** Count divisors of n that are perfect squares.

**Constraints:** 1 <= n <= 10^12

**Input format:** One integer n.

**Sample input**

```text
72
```

**Sample output**

```text
4
```

**Logic — three steps**

1. Every square divisor equals d*d for some positive d.
2. Loop while d*d is no larger than n.
3. Count d when n%(d*d) is zero.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n,ans = 0;
    cin >> n;
    for (ll d = 1;d <= n/d;d++) ans += n%(d*d) == 0;
    cout << ans;

    return 0;
}
```

---

### 104. B04 — Largest Prime Factor

**Topic:** Primes & factorization  |  **Difficulty:** Easy  |  **Type:** Bonus

Given: integer n greater than 1.

**Your task:** Find the largest prime factor of n.

**Constraints:** 2 <= n <= 10^12

**Input format:** One integer n.

**Sample input**

```text
84
```

**Sample output**

```text
7
```

**Logic — three steps**

1. Divide out prime factors in increasing order.
2. Remember the most recently removed factor.
3. If a residual prime greater than one remains, it is the largest.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n,best = 1;
    cin >> n;
    for (ll p = 2;p <= n/p;p++) while (n%p == 0) {
        best = p;
        n /= p;
    }
    if (n>1) best = n;
    cout << best;

    return 0;
}
```

---

### 105. B05 — Factor Pairs

**Topic:** Divisibility & pairs  |  **Difficulty:** Easy  |  **Type:** Bonus

Given: positive integer n.

**Your task:** Count unordered positive integer pairs whose product equals n, allowing equal values.

**Constraints:** 1 <= n <= 10^12

**Input format:** One integer n.

**Sample input**

```text
36
```

**Sample output**

```text
5
```

**Logic — three steps**

1. Each unordered factor pair can be written with smaller member d.
2. Enumerate only d<=sqrt(n).
3. Every d that divides n corresponds to exactly one pair, including equal factors.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n,ans = 0;
    cin >> n;
    for (ll d = 1;d <= n/d;d++) ans += n%d == 0;
    cout << ans;

    return 0;
}
```

---


---

## Loops, patterns, pairs and triplets

### 106. P0051 — Print Numbers

**Topic:** Loops & patterns  |  **Difficulty:** Beginner  |  **Type:** Main

Given: positive integer n.

**Your task:** Print integers 1 through n.

**Constraints:** 1 <= n <= 100000

**Input format:** One integer n.

**Sample input**

```text
5
```

**Sample output**

```text
1 2 3 4 5
```

**Logic — three steps**

1. The first value is 1 and the last is n.
2. Increment the loop variable after every print.
3. A single loop visits every required integer once.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    for (int i = 1;i <= n;i++) cout << i << " ";

    return 0;
}
```

---

### 107. V0051 — Print Numbers — variation

**Topic:** Loops & patterns  |  **Difficulty:** Beginner  |  **Type:** Variation

Given: positive integers n and k.

**Parent task (context):** Print integers 1 through n.

**Your modified task:** Print only numbers not divisible by a supplied k.

**Constraints:** 1 <= n,k <= 100000

**Input format:** n k.

**Sample input**

```text
8 3
```

**Sample output**

```text
1 2 4 5 7 8
```

**Logic — three steps**

1. Loop through the same inclusive range.
2. Test i % k at each step.
3. Print the number only when it has a nonzero remainder.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n,k;
    cin >> n >> k;
    for (int i = 1;i <= n;i++) if (i%k != 0) cout << i << " ";

    return 0;
}
```

---

### 108. P0052 — Reverse Counting

**Topic:** Loops & patterns  |  **Difficulty:** Beginner  |  **Type:** Main

Given: positive integer n.

**Your task:** Print integers n down to 1.

**Constraints:** 1 <= n <= 100000

**Input format:** One integer n.

**Sample input**

```text
5
```

**Sample output**

```text
5 4 3 2 1
```

**Logic — three steps**

1. Begin at n rather than 1.
2. Decrease the loop variable by one each iteration.
3. Stop after printing 1 to exclude zero.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    for (int i = n;i >= 1;i--) cout << i << " ";

    return 0;
}
```

---

### 109. V0052 — Reverse Counting — variation

**Topic:** Loops & patterns  |  **Difficulty:** Beginner  |  **Type:** Variation

Given: positive integers n and step.

**Parent task (context):** Print integers n down to 1.

**Your modified task:** Print n down to 1 using a supplied positive step, stopping before zero.

**Constraints:** 1 <= n,step <= 100000

**Input format:** n step.

**Sample input**

```text
10 3
```

**Sample output**

```text
10 7 4 1
```

**Logic — three steps**

1. The step is an input instead of a fixed decrement.
2. After printing i, subtract the positive step from it.
3. Continue only while i remains positive.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n,step;
    cin >> n >> step;
    for (int i = n;i>0;i -= step) cout << i << " ";

    return 0;
}
```

---

### 110. P0053 — Alternating Sum

**Topic:** Loops & patterns  |  **Difficulty:** Beginner  |  **Type:** Main

Given: positive integer n.

**Your task:** Evaluate 1-2+3-4+... through n.

**Constraints:** 1 <= n <= 10^9

**Input format:** One integer n.

**Sample input**

```text
5
```

**Sample output**

```text
3
```

**Logic — three steps**

1. Group neighboring terms: (1-2), (3-4), and so on.
2. Each complete pair contributes -1.
3. For odd n, add the final unpaired positive term.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n;
    cin >> n;
    cout << -n/2+(n%2?n:0);

    return 0;
}
```

---

### 111. V0053 — Alternating Sum — variation

**Topic:** Loops & patterns  |  **Difficulty:** Beginner  |  **Type:** Variation

Given: positive integer n.

**Parent task (context):** Evaluate 1-2+3-4+... through n.

**Your modified task:** Evaluate sums with repeating signs +,+,-,-.

**Constraints:** 1 <= n <= 10^6

**Input format:** One integer n.

**Sample input**

```text
6
```

**Sample output**

```text
7
```

**Logic — three steps**

1. The signs repeat after every four positions.
2. Use the zero-based position modulo four to identify plus or minus.
3. Accumulate the signed values of all terms.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    ll ans = 0;
    for (int i = 1;i <= n;i++) ans += ((i-1)%4<2?i:-i);
    cout << ans;

    return 0;
}
```

---

### 112. P0054 — Multiplication Table

**Topic:** Loops & patterns  |  **Difficulty:** Beginner  |  **Type:** Main

Given: positive integers n and k.

**Your task:** Print the first k positive multiples of n.

**Constraints:** 1 <= n <= 10^9; 1 <= k <= 100000

**Input format:** n k.

**Sample input**

```text
7 4
```

**Sample output**

```text
7 14 21 28
```

**Logic — three steps**

1. Every table entry is n multiplied by its positive index.
2. Loop over indices from 1 through k.
3. Output the product at each iteration.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n;
    int k;
    cin >> n >> k;
    for (int i = 1;i <= k;i++) cout << n*i << " ";

    return 0;
}
```

---

### 113. V0054 — Multiplication Table — variation

**Topic:** Loops & patterns  |  **Difficulty:** Beginner  |  **Type:** Variation

Given: positive row and column counts r and c.

**Parent task (context):** Print the first k positive multiples of n.

**Your modified task:** Print a full r-by-c multiplication grid.

**Constraints:** 1 <= r,c <= 500; r*c <= 100000

**Input format:** r c.

**Sample input**

```text
3 4
```

**Sample output**

```text
1 2 3 4
2 4 6 8
3 6 9 12
```

**Logic — three steps**

1. The outer loop chooses a row multiplier.
2. The inner loop chooses the column multiplier.
3. Print i*j and start a new line after each row.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int r,c;
    cin >> r >> c;
    for (int i = 1;i <= r;i++) {
        for (int j = 1;j <= c;j++) cout << i*j << " ";
        cout << "\n";
    }

    return 0;
}
```

---

### 114. P0055 — Number Grid

**Topic:** Loops & patterns  |  **Difficulty:** Beginner  |  **Type:** Main

Given: positive row and column counts r and c.

**Your task:** Print r rows each containing 1 through c.

**Constraints:** 1 <= r,c <= 500; r*c <= 100000

**Input format:** r c.

**Sample input**

```text
2 4
```

**Sample output**

```text
1 2 3 4
1 2 3 4
```

**Logic — three steps**

1. Every row is the same sequence 1..c.
2. Use the outer loop to repeat the row r times.
3. Use the inner loop for column numbers.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int r,c;
    cin >> r >> c;
    for (int i = 0;i<r;i++) {
        for (int j = 1;j <= c;j++) cout << j << " ";
        cout << "\n";
    }

    return 0;
}
```

---

### 115. V0055 — Number Grid — variation

**Topic:** Loops & patterns  |  **Difficulty:** Beginner  |  **Type:** Variation

Given: positive row and column counts r and c.

**Parent task (context):** Print r rows each containing 1 through c.

**Your modified task:** Print a serpentine grid of consecutive integers.

**Constraints:** 1 <= r,c <= 500; r*c <= 100000

**Input format:** r c.

**Sample input**

```text
3 4
```

**Sample output**

```text
1 2 3 4
8 7 6 5
9 10 11 12
```

**Logic — three steps**

1. Assign each row its consecutive block of c numbers.
2. Even zero-based rows print the block from left to right.
3. Odd rows print the same block in the opposite order.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int r,c;
    cin >> r >> c;
    for (int i = 0;i<r;i++) {
        for (int j = 0;j<c;j++) cout << i*c+(i%2?c-j:j+1) << " ";
        cout << "\n";
    }

    return 0;
}
```

---

### 116. P0056 — Right Triangle

**Topic:** Loops & patterns  |  **Difficulty:** Beginner  |  **Type:** Main

Given: positive integer n.

**Your task:** Print i stars on row i.

**Constraints:** 1 <= n <= 100

**Input format:** One integer n.

**Sample input**

```text
4
```

**Sample output**

```text
*
**
***
****
```

**Logic — three steps**

1. The row number is also the number of stars.
2. Loop through rows 1..n.
3. Print exactly i stars and a newline on row i.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    for (int i = 1;i <= n;i++) cout << string(i,'*') << "\n";

    return 0;
}
```

---

### 117. V0056 — Right Triangle — variation

**Topic:** Loops & patterns  |  **Difficulty:** Beginner  |  **Type:** Variation

Given: positive integer n.

**Parent task (context):** Print i stars on row i.

**Your modified task:** Print a triangle aligned to the right.

**Constraints:** 1 <= n <= 100

**Input format:** One integer n.

**Sample input**

```text
4
```

**Sample output**

```text
   *
  **
 ***
****
```

**Logic — three steps**

1. A right-aligned row has total width n.
2. For row i, its first n-i columns are spaces.
3. The remaining i characters are stars.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    for (int i = 1;i <= n;i++) cout << string(n-i,' ') << string(i,'*') << "\n";

    return 0;
}
```

---

### 118. P0057 — Inverted Triangle

**Topic:** Loops & patterns  |  **Difficulty:** Beginner  |  **Type:** Main

Given: positive integer n.

**Your task:** Print decreasing rows of stars.

**Constraints:** 1 <= n <= 100

**Input format:** One integer n.

**Sample input**

```text
3
```

**Sample output**

```text
***
**
*
```

**Logic — three steps**

1. An inverted triangle starts with n stars.
2. Decrease the row length by one after each row.
3. Finish with exactly one star.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    for (int i = n;i >= 1;i--) cout << string(i,'*') << "\n";

    return 0;
}
```

---

### 119. V0057 — Inverted Triangle — variation

**Topic:** Loops & patterns  |  **Difficulty:** Beginner  |  **Type:** Variation

Given: positive integer n.

**Parent task (context):** Print decreasing rows of stars.

**Your modified task:** Print an inverted right-aligned triangle.

**Constraints:** 1 <= n <= 100

**Input format:** One integer n.

**Sample input**

```text
3
```

**Sample output**

```text
***
 **
  *
```

**Logic — three steps**

1. The star count decreases from n to 1.
2. To align the right edge, add n-i leading spaces.
3. Print both runs before a newline.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    for (int i = n;i >= 1;i--) cout << string(n-i,' ') << string(i,'*') << "\n";

    return 0;
}
```

---

### 120. P0058 — Number Pyramid

**Topic:** Loops & patterns  |  **Difficulty:** Beginner  |  **Type:** Main

Given: positive integer n <= 9.

**Your task:** Print centered ascending-then-descending digits per row.

**Constraints:** 1 <= n <= 9

**Input format:** One integer n.

**Sample input**

```text
3
```

**Sample output**

```text
  1
 121
12321
```

**Logic — three steps**

1. The width of row i is 2*i-1 digits.
2. Print n-i spaces to center it.
3. Print 1..i followed by i-1..1 to avoid repeating the peak.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    for (int i = 1;i <= n;i++) {
        cout << string(n-i,' ');
        for (int j = 1;j <= i;j++) cout << j;
        for (int j = i-1;j >= 1;j--) cout << j;
        cout << "\n";
    }

    return 0;
}
```

---

### 121. V0058 — Number Pyramid — variation

**Topic:** Loops & patterns  |  **Difficulty:** Beginner  |  **Type:** Variation

Given: positive integer n.

**Parent task (context):** Print centered ascending-then-descending digits per row.

**Your modified task:** Print a centered diamond using stars.

**Constraints:** 1 <= n <= 100; n is the upper-half height.

**Input format:** One integer n.

**Sample input**

```text
3
```

**Sample output**

```text
  *
 ***
*****
 ***
  *
```

**Logic — three steps**

1. The upper half has n rows with odd star counts 1,3,5,...
2. The lower half mirrors them, excluding the middle row.
3. Each row of level i has n-i spaces and 2*i-1 stars.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    auto row = [&](int i) {
        cout << string(n-i,' ') << string(2*i-1,'*') << "\n";
    };
    for (int i = 1;i <= n;i++) row(i);
    for (int i = n-1;i >= 1;i--) row(i);

    return 0;
}
```

---

### 122. P0059 — Floyd's Triangle

**Topic:** Loops & patterns  |  **Difficulty:** Beginner  |  **Type:** Main

Given: positive integer n.

**Your task:** Print consecutive integers in triangular rows.

**Constraints:** 1 <= n <= 200

**Input format:** One integer n.

**Sample input**

```text
3
```

**Sample output**

```text
1
2 3
4 5 6
```

**Logic — three steps**

1. Keep one counter shared across all rows.
2. Print i consecutive values on row i.
3. Increment the counter after each printed value.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    int x = 1;
    for (int i = 1;i <= n;i++) {
        for (int j = 1;j <= i;j++) cout << x++ << " ";
        cout << "\n";
    }

    return 0;
}
```

---

### 123. V0059 — Floyd's Triangle — variation

**Topic:** Loops & patterns  |  **Difficulty:** Beginner  |  **Type:** Variation

Given: positive integer n.

**Parent task (context):** Print consecutive integers in triangular rows.

**Your modified task:** Print triangular rows of consecutive prime numbers.

**Constraints:** 1 <= n <= 100

**Input format:** One integer n.

**Sample input**

```text
3
```

**Sample output**

```text
2
3 5
7 11 13
```

**Logic — three steps**

1. Instead of the next integer, each cell requires the next prime.
2. Maintain an increasing candidate and test its primality.
3. Print i primes on row i without restarting the candidate.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    int x = 2;
    auto prime = [](int v) {
        if (v<2) return false;
        for (int d = 2;d <= v/d;d++) if (v%d == 0) return false;
        return true;
    };
    for (int i = 1;i <= n;i++) {
        for (int j = 1;j <= i;j++) {
            while (!prime(x)) x++;
            cout << x++ << " ";
        }
        cout << "\n";
    }

    return 0;
}
```

---

### 124. P0060 — Hollow Square

**Topic:** Loops & patterns  |  **Difficulty:** Beginner  |  **Type:** Main

Given: positive integer n.

**Your task:** Print stars on the square boundary.

**Constraints:** 1 <= n <= 100

**Input format:** One integer n.

**Sample input**

```text
4
```

**Sample output**

```text
****
*  *
*  *
****
```

**Logic — three steps**

1. Each position is identified by its row and column.
2. A boundary cell lies in the first/last row or first/last column.
3. Print a star for boundary cells and a space otherwise.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    for (int i = 0;i<n;i++) {
        for (int j = 0;j<n;j++) cout << (i == 0 || j == 0 || i == n-1 || j == n-1?'*':' ');
        cout << "\n";
    }

    return 0;
}
```

---

### 125. V0060 — Hollow Square — variation

**Topic:** Loops & patterns  |  **Difficulty:** Beginner  |  **Type:** Variation

Given: positive integer n.

**Parent task (context):** Print stars on the square boundary.

**Your modified task:** Print the boundary and both diagonals of a square.

**Constraints:** 1 <= n <= 100

**Input format:** One integer n.

**Sample input**

```text
5
```

**Sample output**

```text
*****
** **
* * *
** **
*****
```

**Logic — three steps**

1. Keep the boundary test from the hollow square.
2. The principal diagonal has i==j; the other has i+j==n-1.
3. Print a star whenever any of these conditions holds.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    for (int i = 0;i<n;i++) {
        for (int j = 0;j<n;j++) cout << (i == 0 || j == 0 || i == n-1 || j == n-1 || i == j || i+j == n-1?'*':' ');
        cout << "\n";
    }

    return 0;
}
```

---

### 126. P0061 — Array Sum

**Topic:** Array fundamentals  |  **Difficulty:** Easy  |  **Type:** Main

Given: integer array a of length n.

**Your task:** Sum all n integers.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
5
1 -2 3 4 5
```

**Sample output**

```text
11
```

**Logic — three steps**

1. Initialize the sum to zero.
2. Visit each element exactly once and add it.
3. Store the sum in long long because n values may overflow int.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    ll ans = 0;
    for (ll x:a) ans += x;
    cout << ans;

    return 0;
}
```

---

### 127. V0061 — Array Sum — variation

**Topic:** Array fundamentals  |  **Difficulty:** Easy  |  **Type:** Variation

Given: integer array a and positive integer k.

**Parent task (context):** Sum all n integers.

**Your modified task:** Sum elements at indices divisible by k.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; 1 <= k <= 200000

**Input format:** n k, then n integers.

**Sample input**

```text
6 2
10 20 30 40 50 60
```

**Sample output**

```text
90
```

**Logic — three steps**

1. Use zero-based positions i=0..n-1.
2. Only indices with i%k==0 qualify, including index zero.
3. Add their array values, not the indices.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    ll ans = 0;
    for (int i = 0;i<n;i++) if (i%k == 0) ans += a[i];
    cout << ans;

    return 0;
}
```

---

### 128. P0062 — Array Maximum

**Topic:** Array fundamentals  |  **Difficulty:** Easy  |  **Type:** Main

Given: nonempty integer array a.

**Your task:** Find the largest array element.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
5
-7 -3 -10 -2 -4
```

**Sample output**

```text
-2
```

**Logic — three steps**

1. Initialize the maximum to the first element, not zero.
2. Compare every value against the current best.
3. This works even when every element is negative.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    ll best = a[0];
    for (ll x:a) best = max(best,x);
    cout << best;

    return 0;
}
```

---

### 129. V0062 — Array Maximum — variation

**Topic:** Array fundamentals  |  **Difficulty:** Easy  |  **Type:** Variation

Given: nonempty integer array a.

**Parent task (context):** Find the largest array element.

**Your modified task:** Return the index of the last occurrence of the maximum.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
5
4 9 2 9 5
```

**Sample output**

```text
3
```

**Logic — three steps**

1. Keep the index of the largest value seen.
2. Use >= rather than > so a later tie replaces an earlier index.
3. Return the final zero-based index.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    int best = 0;
    for (int i = 1;i<n;i++) if (a[i] >= a[best]) best = i;
    cout << best;

    return 0;
}
```

---

### 130. P0063 — Second Largest

**Topic:** Array fundamentals  |  **Difficulty:** Easy  |  **Type:** Main

Given: nonempty integer array a.

**Your task:** Find the second largest distinct value without sorting.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
6
7 7 1 4 9 9
```

**Sample output**

```text
7
```

**Logic — three steps**

1. Maintain the two largest distinct values seen so far.
2. A new maximum shifts the previous maximum to second place.
3. Ignore duplicates and print -1 if there is no second distinct value.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    ll first = LLONG_MIN,second = LLONG_MIN;
    for (ll x:a) {
        if (x>first) {
            second = first;
            first = x;
        } else if (x<first && x>second) second = x;
    }
    cout << (second == LLONG_MIN?-1:second);

    return 0;
}
```

---

### 131. V0063 — Second Largest — variation

**Topic:** Array fundamentals  |  **Difficulty:** Easy  |  **Type:** Variation

Given: nonempty integer array a.

**Parent task (context):** Find the second largest distinct value without sorting.

**Your modified task:** Find the third largest distinct value without sorting.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
7
7 7 1 4 9 9 2
```

**Sample output**

```text
4
```

**Logic — three steps**

1. Keep the top three distinct values, not the whole sorted array.
2. Insert a new value in its valid position and shift lower values down.
3. Skip duplicates; return -1 if fewer than three distinct values appear.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    ll first = LLONG_MIN,second = LLONG_MIN,third = LLONG_MIN;
    for (ll x:a) {
        if (x == first || x == second || x == third) continue;
        if (x>first) {
            third = second;
            second = first;
            first = x;
        } else if (x>second) {
            third = second;
            second = x;
        } else if (x>third) third = x;
    }
    cout << (third == LLONG_MIN?-1:third);

    return 0;
}
```

---

### 132. P0064 — Linear Search

**Topic:** Array fundamentals  |  **Difficulty:** Easy  |  **Type:** Main

Given: integer array a and target x.

**Your task:** Find the first index of a target, or -1.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; -10^9 <= k <= 10^9

**Input format:** n k, then n integers; k is target.

**Sample input**

```text
5 7
3 7 1 7 8
```

**Sample output**

```text
1
```

**Logic — three steps**

1. Scan indices from left to right.
2. Stop immediately at the first value equal to the target.
3. If no match exists, return -1.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    for (int i = 0;i<n;i++) if (a[i] == k) {
        cout << i;
        return 0;
    }
    cout << -1;

    return 0;
}
```

---

### 133. V0064 — Linear Search — variation

**Topic:** Array fundamentals  |  **Difficulty:** Easy  |  **Type:** Variation

Given: integer array a and target x.

**Parent task (context):** Find the first index of a target, or -1.

**Your modified task:** Find every occurrence index of a target.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; -10^9 <= k <= 10^9

**Input format:** n k, then n integers; output an empty line if absent.

**Sample input**

```text
5 7
3 7 1 7 8
```

**Sample output**

```text
1 3
```

**Logic — three steps**

1. A target can appear at several indices.
2. Scan every element without returning after the first match.
3. Print matching zero-based indices in ascending order.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    for (int i = 0;i<n;i++) if (a[i] == k) cout << i << " ";

    return 0;
}
```

---

### 134. P0065 — Adjacent Pairs

**Topic:** Array fundamentals  |  **Difficulty:** Easy  |  **Type:** Main

Given: integer array a with at least two elements.

**Your task:** Print each neighboring pair.

**Constraints:** 2 <= n <= 200000; -10^9 <= a[i] <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
4
1 5 2 7
```

**Sample output**

```text
1 5
5 2
2 7
```

**Logic — three steps**

1. Each adjacent pair is identified by its left index i.
2. The right index is always i+1.
3. Stop at i=n-2 so neither index is outside the array.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    for (int i = 0;i+1<n;i++) cout << a[i] << " " << a[i+1] << "\n";

    return 0;
}
```

---

### 135. V0065 — Adjacent Pairs — variation

**Topic:** Array fundamentals  |  **Difficulty:** Medium  |  **Type:** Variation

Given: integer array a and positive distance k.

**Parent task (context):** Print each neighboring pair.

**Your modified task:** Print all pairs of elements exactly k indices apart.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; 1 <= k <= 200000

**Input format:** n k, then n integers.

**Sample input**

```text
5 2
1 5 2 7 3
```

**Sample output**

```text
1 2
5 7
2 3
```

**Logic — three steps**

1. The second index is exactly i+k.
2. Iterate only while that index is valid.
3. Print the two values for every such starting index.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    for (int i = 0;i+k<n;i++) cout << a[i] << " " << a[i+k] << "\n";

    return 0;
}
```

---

### 136. P0066 — All Pairs

**Topic:** Pairs & triplets  |  **Difficulty:** Easy  |  **Type:** Main

Given: integer array a.

**Your task:** Print every pair at indices i<j in index order.

**Constraints:** 1 <= n <= 500; -10^9 <= a[i] <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
3
10 20 30
```

**Sample output**

```text
10 20
10 30
20 30
```

**Logic — three steps**

1. Choose the first index i with the outer loop.
2. Choose j>i with the inner loop, ensuring distinct indices and no duplicates.
3. Print values in lexicographic index order.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    for (int i = 0;i<n;i++) for (int j = i+1;j<n;j++) cout << a[i] << " " << a[j] << "\n";

    return 0;
}
```

---

### 137. V0066 — All Pairs — variation

**Topic:** Pairs & triplets  |  **Difficulty:** Easy  |  **Type:** Variation

Given: two integer arrays.

**Parent task (context):** Print every pair at indices i<j in index order.

**Your modified task:** Print pairs across two separate arrays.

**Constraints:** 1 <= n,m <= 500; |values| <= 10^9

**Input format:** n m, then n values of A and m values of B.

**Sample input**

```text
2 3
10 20
4 5 6
```

**Sample output**

```text
10 4
10 5
10 6
20 4
20 5
20 6
```

**Logic — three steps**

1. Each first-array value can pair with every second-array value.
2. Choose an element of A in the outer loop and of B in the inner loop.
3. Unlike one-array pairs, no i<j restriction is needed.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n,m;
    cin >> n >> m;
    vector<ll> a(n),b(m);
    for (ll &x:a) cin >> x;
    for (ll &x:b) cin >> x;
    for (ll x:a) for (ll y:b) cout << x << " " << y << "\n";

    return 0;
}
```

---

### 138. P0067 — Count Equal Pairs

**Topic:** Pairs & triplets  |  **Difficulty:** Easy  |  **Type:** Main

Given: integer array a.

**Your task:** Count pairs at distinct indices containing equal values.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
6
1 2 1 1 2 4
```

**Sample output**

```text
4
```

**Logic — three steps**

1. When a value x arrives, every earlier x forms one new equal pair.
2. Keep the number of earlier occurrences in a hash map.
3. Add that count before incrementing the frequency.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    unordered_map<ll,ll> f;
    ll ans = 0;
    for (ll x:a) {
        ans += f[x];
        f[x]++;
    }
    cout << ans;

    return 0;
}
```

---

### 139. V0067 — Count Equal Pairs — variation

**Topic:** Pairs & triplets  |  **Difficulty:** Easy  |  **Type:** Variation

Given: two integer arrays.

**Parent task (context):** Count pairs at distinct indices containing equal values.

**Your modified task:** Count equal pairs between two separate arrays.

**Constraints:** 1 <= n,m <= 200000; |values| <= 10^9

**Input format:** n m, then n values of A and m values of B.

**Sample input**

```text
3 4
1 1 2
1 2 2 3
```

**Sample output**

```text
4
```

**Logic — three steps**

1. Count values in the first array.
2. For each second-array value, every matching first-array index forms a pair.
3. Sum these frequencies, preserving multiplicity.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n,m;
    cin >> n >> m;
    unordered_map<ll,ll> f;
    for (int i = 0;i<n;i++) {
        ll x;
        cin >> x;
        f[x]++;
    }
    ll ans = 0;
    for (int i = 0;i<m;i++) {
        ll x;
        cin >> x;
        ans += f[x];
    }
    cout << ans;

    return 0;
}
```

---

### 140. P0068 — Maximum Pair Sum

**Topic:** Pairs & triplets  |  **Difficulty:** Easy  |  **Type:** Main

Given: integer array a with at least two elements.

**Your task:** Find the maximum sum of two distinct elements by index.

**Constraints:** 2 <= n <= 200000; |a[i]| <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
5
2 -1 8 8 4
```

**Sample output**

```text
16
```

**Logic — three steps**

1. The maximum sum uses the two largest elements, even if equal.
2. Sort values and take the last two positions.
3. These positions represent two distinct original indices.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    sort(a.begin(),a.end());
    cout << a[n-1]+a[n-2];

    return 0;
}
```

---

### 141. V0068 — Maximum Pair Sum — variation

**Topic:** Pairs & triplets  |  **Difficulty:** Easy  |  **Type:** Variation

Given: integer array a with at least two elements.

**Parent task (context):** Find the maximum sum of two distinct elements by index.

**Your modified task:** Find the minimum product of two distinct elements by index.

**Constraints:** 2 <= n <= 200000; |a[i]| <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
5
-7 -3 2 5 9
```

**Sample output**

```text
-63
```

**Logic — three steps**

1. After sorting, a minimum product must use extreme values.
2. Compare the two smallest, the smallest and largest, and the two largest.
3. Take the smallest of the three products.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    sort(a.begin(),a.end());
    cout << min({a[0]*a[1],a[0]*a[n-1],a[n-2]*a[n-1]});

    return 0;
}
```

---

### 142. P0069 — Pair Difference

**Topic:** Pairs & triplets  |  **Difficulty:** Easy  |  **Type:** Main

Given: integer array a and nonnegative k.

**Your task:** Count pairs with absolute difference k.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; 0 <= k <= 2*10^9

**Input format:** n k, then n integers.

**Sample input**

```text
5 2
1 3 1 5 3
```

**Sample output**

```text
6
```

**Logic — three steps**

1. A new x pairs with previous values x-k and x+k.
2. When k=0, those two targets are identical, so count only once.
3. Update the frequency only after counting earlier partners.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    unordered_map<ll,ll> f;
    ll ans = 0;
    for (ll x:a) {
        ans += f[x-k];
        if (k) ans += f[x+k];
        f[x]++;
    }
    cout << ans;

    return 0;
}
```

---

### 143. V0069 — Pair Difference — variation

**Topic:** Pairs & triplets  |  **Difficulty:** Easy  |  **Type:** Variation

Given: integer array a and nonnegative k.

**Parent task (context):** Count pairs with absolute difference k.

**Your modified task:** Count ordered index pairs i<j with a[j]-a[i]=k.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; 0 <= k <= 2*10^9

**Input format:** n k, then n integers.

**Sample input**

```text
5 2
1 3 1 5 3
```

**Sample output**

```text
4
```

**Logic — three steps**

1. When processing index j, a valid earlier i must have a[i]=a[j]-k.
2. Count only earlier values using a frequency map.
3. Do not also count a[j]+k because the difference is directed.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    unordered_map<ll,ll> f;
    ll ans = 0;
    for (ll x:a) {
        ans += f[x-k];
        f[x]++;
    }
    cout << ans;

    return 0;
}
```

---

### 144. P0070 — Pair Sum Exists

**Topic:** Pairs & triplets  |  **Difficulty:** Easy  |  **Type:** Main

Given: integer array a and target.

**Your task:** Check whether any distinct-index pair sums to target.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; |k| <= 2*10^9

**Input format:** n k, then n integers.

**Sample input**

```text
5 10
2 7 11 3 8
```

**Sample output**

```text
YES
```

**Logic — three steps**

1. Rearrange x+y=k into y=k-x.
2. For each x, look for its complement among earlier elements.
3. Insert x only after checking, so the same element is never reused.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    unordered_set<ll> seen;
    for (ll x:a) {
        if (seen.count(k-x)) {
            cout << "YES";
            return 0;
        }
        seen.insert(x);
    }
    cout << "NO";

    return 0;
}
```

---

### 145. V0070 — Pair Sum Exists — variation

**Topic:** Pairs & triplets  |  **Difficulty:** Easy  |  **Type:** Variation

Given: integer array a and target.

**Parent task (context):** Check whether any distinct-index pair sums to target.

**Your modified task:** Check whether any distinct-index pair has sum strictly greater than target.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; -2*10^9 <= k <= 2*10^9

**Input format:** n k, then n integers.

**Sample input**

```text
4 15
2 9 7 1
```

**Sample output**

```text
YES
```

**Logic — three steps**

1. If any pair exceeds k, the pair of the two largest elements also exceeds k.
2. Find those two elements by sorting.
3. Only compare when at least two indices exist.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    if (n<2) {
        cout << "NO";
        return 0;
    }
    sort(a.begin(),a.end());
    cout << (a[n-1]+a[n-2]>k?"YES":"NO");

    return 0;
}
```

---

### 146. P0071 — Two Sum Indices

**Topic:** Pairs & triplets  |  **Difficulty:** Medium  |  **Type:** Main

Given: integer array a and target.

**Your task:** Return indices of a pair summing to target or -1 -1.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; |k| <= 2*10^9

**Input format:** n k, then n integers; any valid zero-based i<j is accepted.

**Sample input**

```text
4 9
2 7 11 15
```

**Sample output**

```text
0 1
```

**Logic — three steps**

1. Think complement: the earlier value must equal k-a[j].
2. Store a value-to-index map and find that complement before insertion.
3. Return the matching earlier index with j; otherwise -1 -1.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    unordered_map<ll,int> pos;
    for (int j = 0;j<n;j++) {
        auto it = pos.find(k-a[j]);
        if (it != pos.end()) {
            cout << it->second << " " << j;
            return 0;
        }
        pos.emplace(a[j],j);
    }
    cout << "-1 -1";

    return 0;
}
```

---

### 147. V0071 — Two Sum Indices — variation

**Topic:** Pairs & triplets  |  **Difficulty:** Medium  |  **Type:** Variation

Given: integer array a and target.

**Parent task (context):** Return indices of a pair summing to target or -1 -1.

**Your modified task:** Return the lexicographically earliest valid index pair.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; -2*10^9 <= k <= 2*10^9

**Input format:** n k, then n integers.

**Sample input**

```text
6 10
6 1 9 2 4 8
```

**Sample output**

```text
0 4
```

**Logic — three steps**

1. The earliest pair minimizes i first and then j.
2. Scan from right to left so the map holds the smallest index to the right for each value.
3. A newly found pair has a smaller i than all prior candidates, so replace the answer.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    unordered_map<ll,int> right;
    pair<int,int> ans = {-1,-1};
    for (int i = n-1;i >= 0;i--) {
        auto it = right.find(k-a[i]);
        if (it != right.end()) ans = {i,it->second};
        right[a[i]] = i;
    }
    cout << ans.first << " " << ans.second;

    return 0;
}
```

---

### 148. P0072 — Count Target Pairs

**Topic:** Pairs & triplets  |  **Difficulty:** Medium  |  **Type:** Main

Given: integer array a and target.

**Your task:** Count index pairs summing to target.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; |k| <= 2*10^9

**Input format:** n k, then n integers.

**Sample input**

```text
6 5
1 4 1 4 2 3
```

**Sample output**

```text
5
```

**Logic — three steps**

1. For each new value x, the required partner is k-x.
2. Every earlier occurrence is a separate index pair.
3. Add the complement frequency, then increase x frequency.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    unordered_map<ll,ll> f;
    ll ans = 0;
    for (ll x:a) {
        ans += f[k-x];
        f[x]++;
    }
    cout << ans;

    return 0;
}
```

---

### 149. V0072 — Count Target Pairs — variation

**Topic:** Pairs & triplets  |  **Difficulty:** Medium  |  **Type:** Variation

Given: two integer arrays and target.

**Parent task (context):** Count index pairs summing to target.

**Your modified task:** Count pairs across two arrays whose sum equals target.

**Constraints:** 1 <= n,m <= 200000; |values| <= 10^9; |k| <= 2*10^9

**Input format:** n m k, then n values of A and m values of B.

**Sample input**

```text
3 4 6
1 2 2
4 5 4 0
```

**Sample output**

```text
5
```

**Logic — three steps**

1. Count the frequencies of A first.
2. For each y in B, the complement needed in A is k-y.
3. Add all matching positions because duplicates are distinct indices.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n,m;
    ll k;
    cin >> n >> m >> k;
    unordered_map<ll,ll> f;
    for (int i = 0;i<n;i++) {
        ll x;
        cin >> x;
        f[x]++;
    }
    ll ans = 0;
    for (int i = 0;i<m;i++) {
        ll y;
        cin >> y;
        ans += f[k-y];
    }
    cout << ans;

    return 0;
}
```

---

### 150. P0073 — All Triplets

**Topic:** Pairs & triplets  |  **Difficulty:** Easy  |  **Type:** Main

Given: integer array a.

**Your task:** Print every triplet with i<j<k in index order.

**Constraints:** 1 <= n <= 80; |a[i]| <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
4
1 2 3 4
```

**Sample output**

```text
1 2 3
1 2 4
1 3 4
2 3 4
```

**Logic — three steps**

1. Choose three nested indices with i<j<k.
2. This ordering prevents choosing an index twice or reordering the same triple.
3. Print each triple as its three values.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    for (int i = 0;i<n;i++) for (int j = i+1;j<n;j++) for (int k = j+1;k<n;k++) cout << a[i] << " " << a[j] << " " << a[k] << "\n";

    return 0;
}
```

---

### 151. V0073 — All Triplets — variation

**Topic:** Pairs & triplets  |  **Difficulty:** Easy  |  **Type:** Variation

Given: integer array a.

**Parent task (context):** Print every triplet with i<j<k in index order.

**Your modified task:** Count triplets whose three values are strictly increasing in index order.

**Constraints:** 1 <= n <= 3000; |a[i]| <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
5
1 3 2 4 5
```

**Sample output**

```text
7
```

**Logic — three steps**

1. Fix the middle index j.
2. Count earlier values strictly smaller than a[j] and later values strictly greater.
3. Every choice of one from each side gives a distinct valid triplet.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    ll ans = 0;
    for (int j = 0;j<n;j++) {
        ll left = 0,right = 0;
        for (int i = 0;i<j;i++) left += a[i]<a[j];
        for (int k = j+1;k<n;k++) right += a[k]>a[j];
        ans += left*right;
    }
    cout << ans;

    return 0;
}
```

---

### 152. P0074 — Three Sum Exists

**Topic:** Pairs & triplets  |  **Difficulty:** Medium  |  **Type:** Main

Given: integer array a and target.

**Your task:** Check whether three different indices sum to target.

**Constraints:** 1 <= n <= 3000; |a[i]| <= 10^9; |k| <= 3*10^9

**Input format:** n k, then n integers.

**Sample input**

```text
6 10
1 4 2 9 3 5
```

**Sample output**

```text
YES
```

**Logic — three steps**

1. Sort values so comparisons can safely eliminate candidates.
2. Fix one index i; the remaining task is Two Sum on the suffix.
3. Move left pointer up for a small sum and right pointer down for a large sum.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    sort(a.begin(),a.end());
    for (int i = 0;i+2<n;i++) {
        int l = i+1,r = n-1;
        while (l<r) {
            ll s = a[i]+a[l]+a[r];
            if (s == k) {
                cout << "YES";
                return 0;
            }
            if (s<k) l++;
            else r--;
        }
    }
    cout << "NO";

    return 0;
}
```

---

### 153. V0074 — Three Sum Exists — variation

**Topic:** Pairs & triplets  |  **Difficulty:** Medium  |  **Type:** Variation

Given: integer array a.

**Parent task (context):** Check whether three different indices sum to target.

**Your modified task:** Print unique value triplets with sum zero.

**Constraints:** 1 <= n <= 3000; |a[i]| <= 10^9

**Input format:** n, then n integers; output unique sorted triples, one per line; empty if none.

**Sample input**

```text
6
-1 0 1 2 -1 -4
```

**Sample output**

```text
-1 -1 2
-1 0 1
```

**Logic — three steps**

1. Sort and fix the smallest member of a potential triplet.
2. Run two pointers on the remaining suffix, looking for a sum of zero.
3. After a match, skip repeated values on both pointers and skip duplicate fixed values.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    sort(a.begin(),a.end());
    for (int i = 0;i+2<n;i++) {
        if (i && a[i] == a[i-1]) continue;
        int l = i+1,r = n-1;
        while (l<r) {
            ll s = a[i]+a[l]+a[r];
            if (s<0) l++;
            else if (s>0) r--;
            else {
                cout << a[i] << " " << a[l] << " " << a[r] << "\n";
                ll x = a[l],y = a[r];
                while (l<r && a[l] == x) l++;
                while (l<r && a[r] == y) r--;
            }
        }
    }

    return 0;
}
```

---

### 154. P0075 — Four Sum Exists

**Topic:** Pairs & triplets  |  **Difficulty:** Hard  |  **Type:** Main

Given: integer array a and target.

**Your task:** Check whether four different indices sum to target.

**Constraints:** 1 <= n <= 1500; |a[i]| <= 10^9; |k| <= 4*10^9

**Input format:** n k, then n integers.

**Sample input**

```text
5 18
1 3 5 7 9
```

**Sample output**

```text
YES
```

**Logic — three steps**

1. Maintain sums of earlier pairs with both indices strictly before k-th index j.
2. For each later pair (j,r), look up target minus its sum.
3. Insert pairs ending at j only after querying later pairs, guaranteeing four distinct indices.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    unordered_set<ll> earlier;
    for (int j = 1;j<n;j++) {
        for (int r = j+1;r<n;r++) if (earlier.count(k-a[j]-a[r])) {
            cout << "YES";
            return 0;
        }
        for (int i = 0;i<j;i++) earlier.insert(a[i]+a[j]);
    }
    cout << "NO";

    return 0;
}
```

---

### 155. V0075 — Four Sum Exists — variation

**Topic:** Pairs & triplets  |  **Difficulty:** Hard  |  **Type:** Variation

Given: integer array a and target.

**Parent task (context):** Check whether four different indices sum to target.

**Your modified task:** Print unique value quadruplets summing to target.

**Constraints:** 1 <= n <= 300; |a[i]| <= 10^9; |k| <= 4*10^9

**Input format:** n k, then n integers; output unique sorted quadruplets, one per line.

**Sample input**

```text
6 0
1 0 -1 0 -2 2
```

**Sample output**

```text
-2 -1 1 2
-2 0 0 2
-1 0 0 1
```

**Logic — three steps**

1. Sort the array; choose the first two indices without repeating equal values at a given depth.
2. Use two pointers on the remaining suffix to find the necessary sum.
3. Skip repeated pointer values after a match to output each value quadruplet once.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    sort(a.begin(),a.end());
    for (int i = 0;i+3<n;i++) {
        if (i && a[i] == a[i-1]) continue;
        for (int j = i+1;j+2<n;j++) {
            if (j>i+1 && a[j] == a[j-1]) continue;
            int l = j+1,r = n-1;
            while (l<r) {
                ll s = a[i]+a[j]+a[l]+a[r];
                if (s<k) l++;
                else if (s>k) r--;
                else {
                    cout << a[i] << " " << a[j] << " " << a[l] << " " << a[r] << "\n";
                    ll x = a[l],y = a[r];
                    while (l<r && a[l] == x) l++;
                    while (l<r && a[r] == y) r--;
                }
            }
        }
    }

    return 0;
}
```

---


---

## Bonus challenges B06–B15

### 156. B06 — Increasing Adjacent Pairs

**Topic:** Pairs & triplets  |  **Difficulty:** Easy  |  **Type:** Bonus

Given: integer array a.

**Your task:** Count increasing adjacent pairs in an array.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
5
1 3 2 2 5
```

**Sample output**

```text
2
```

**Logic — three steps**

1. Compare each adjacent pair exactly once.
2. The pair is increasing only if a[i] < a[i+1].
3. Count the successful comparisons.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    ll ans = 0;
    for (int i = 0;i+1<n;i++) ans += a[i]<a[i+1];
    cout << ans;

    return 0;
}
```

---

### 157. B07 — Odd-Sum Pairs

**Topic:** Pairs & triplets  |  **Difficulty:** Easy  |  **Type:** Bonus

Given: integer array a.

**Your task:** Count distinct-index pairs with odd sum.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
5
1 2 3 4 5
```

**Sample output**

```text
6
```

**Logic — three steps**

1. An odd sum needs one odd and one even value.
2. Count how many elements have each parity.
3. Multiply the two counts; no pair is counted twice.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    ll odd = 0;
    for (ll x:a) odd += x%2 != 0;
    cout << odd*(n-odd);

    return 0;
}
```

---

### 158. B08 — Even-Sum Pairs

**Topic:** Pairs & triplets  |  **Difficulty:** Easy  |  **Type:** Bonus

Given: integer array a.

**Your task:** Count distinct-index pairs with even sum.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
5
1 2 3 4 5
```

**Sample output**

```text
4
```

**Logic — three steps**

1. An even sum needs two odds or two evens.
2. A group of c indices has c*(c-1)/2 unordered pairs.
3. Add the pair counts from both parity groups.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    ll odd = 0;
    for (ll x:a) odd += x%2 != 0;
    ll even = n-odd;
    cout << odd*(odd-1)/2+even*(even-1)/2;

    return 0;
}
```

---

### 159. B09 — Minimum Pair Difference

**Topic:** Pairs & triplets  |  **Difficulty:** Easy  |  **Type:** Bonus

Given: integer array a with at least two elements.

**Your task:** Find the minimum absolute pair difference.

**Constraints:** 2 <= n <= 200000; |a[i]| <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
5
10 2 7 4 8
```

**Sample output**

```text
1
```

**Logic — three steps**

1. In a sorted array the minimum absolute difference occurs between neighbors.
2. Sort first, then compute every adjacent difference.
3. Keep the minimum; duplicate values produce zero.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    sort(a.begin(),a.end());
    ll ans = LLONG_MAX;
    for (int i = 1;i<n;i++) ans = min(ans,a[i]-a[i-1]);
    cout << ans;

    return 0;
}
```

---

### 160. B10 — Inversion Count

**Topic:** Pairs & triplets  |  **Difficulty:** Medium  |  **Type:** Bonus

Given: integer array a.

**Your task:** Count index pairs i<j where a[i]>a[j].

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
5
2 4 1 3 5
```

**Sample output**

```text
3
```

**Logic — three steps**

1. An inversion has an earlier larger value and a later smaller one.
2. Merge sort counts cross-half inversions when the right element precedes remaining left elements.
3. Add the number of unmerged left elements at every such step.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    vector<ll> tmp(n);
    function<ll(int,int)> go = [&](int l,int r)->ll {
        if (r-l <= 1) return 0;
        int m = (l+r)/2;
        ll ans = go(l,m)+go(m,r);
        int i = l,j = m,k = l;
        while (i<m && j<r) {
            if (a[i] <= a[j]) tmp[k++] = a[i++];
            else {
                ans += m-i;
                tmp[k++] = a[j++];
            }
        }
        while (i<m) tmp[k++] = a[i++];
        while (j<r) tmp[k++] = a[j++];
        copy(tmp.begin()+l,tmp.begin()+r,a.begin()+l);
        return ans;
    };
    cout << go(0,n);

    return 0;
}
```

---

### 161. B11 — Equal Value Triplets

**Topic:** Pairs & triplets  |  **Difficulty:** Medium  |  **Type:** Bonus

Given: integer array a.

**Your task:** Count index triplets with all three values equal.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
6
4 4 2 4 4 2
```

**Sample output**

```text
4
```

**Logic — three steps**

1. Group indices by equal value.
2. A group of size c contributes choose(c,3) distinct index triples.
3. Sum c(c-1)(c-2)/6 over all frequencies.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    unordered_map<ll,ll> f;
    for (ll x:a) f[x]++;
    ll ans = 0;
    for (auto [x,c]:f) if (c >= 3) ans += c*(c-1)*(c-2)/6;
    cout << ans;

    return 0;
}
```

---

### 162. B12 — Maximum Triplet Sum

**Topic:** Pairs & triplets  |  **Difficulty:** Medium  |  **Type:** Bonus

Given: integer array a with at least three elements.

**Your task:** Find maximum sum of three elements at distinct indices.

**Constraints:** 3 <= n <= 200000; |a[i]| <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
5
-1 8 5 9 2
```

**Sample output**

```text
22
```

**Logic — three steps**

1. The largest possible sum of three elements uses the three largest values.
2. Sort and select the final three positions.
3. Do not require the values to be distinct, only their positions.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    sort(a.begin(),a.end());
    cout << a[n-1]+a[n-2]+a[n-3];

    return 0;
}
```

---

### 163. B13 — Target Product Pairs

**Topic:** Pairs & triplets  |  **Difficulty:** Medium  |  **Type:** Bonus

Given: integer array a and integer k.

**Your task:** Count pairs at distinct indices whose product equals k.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; |k| <= 10^18

**Input format:** n k, then n integers.

**Sample input**

```text
5 6
1 2 3 6 -3
```

**Sample output**

```text
2
```

**Logic — three steps**

1. For nonzero x, the earlier partner must equal k/x and this must be integral.
2. When x is zero, every earlier value qualifies only if k=0.
3. Maintain frequencies of earlier values; add matches before insertion.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    unordered_map<ll,ll> f;
    ll ans = 0;
    for (int i = 0;i<n;i++) {
        ll x = a[i];
        if (x == 0) {
            if (k == 0) ans += i;
        } else if (k%x == 0) ans += f[k/x];
        f[x]++;
    }
    cout << ans;

    return 0;
}
```

---

### 164. B14 — Pairs Divisible by 3

**Topic:** Pairs & triplets  |  **Difficulty:** Medium  |  **Type:** Bonus

Given: integer array a.

**Your task:** Count index pairs whose sum is divisible by 3.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
5
1 2 3 4 5
```

**Sample output**

```text
4
```

**Logic — three steps**

1. Only residues modulo 3 affect divisibility of a sum.
2. A current residue r needs the earlier residue (3-r)%3.
3. Count earlier partners using three counters, normalizing negative residues.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    ll f[3] = {},ans = 0;
    for (ll x:a) {
        int r = (x%3+3)%3;
        ans += f[(3-r)%3];
        f[r]++;
    }
    cout << ans;

    return 0;
}
```

---

### 165. B15 — Product 24 Triplet

**Topic:** Pairs & triplets  |  **Difficulty:** Medium  |  **Type:** Bonus

Given: integer array a.

**Your task:** Find any three distinct indices whose values multiply to 24.

**Constraints:** 1 <= n <= 300; |a[i]| <= 10^9

**Input format:** n, then n values; any valid zero-based i<j<k, or -1 -1 -1.

**Sample input**

```text
5
2 1 3 4 9
```

**Sample output**

```text
0 2 3
```

**Logic — three steps**

1. Fix the first two positions, multiplying their values.
2. If that product is nonzero and divides 24, the third value is uniquely determined.
3. Check later positions in order so all three indices differ.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    for (int i = 0;i<n;i++) for (int j = i+1;j<n;j++) {
        ll p = a[i]*a[j];
        if (p && 24%p == 0) {
            ll need = 24/p;
            for (int k = j+1;k<n;k++) if (a[k] == need) {
                cout << i << " " << j << " " << k;
                return 0;
            }
        }
    }
    cout << "-1 -1 -1";

    return 0;
}
```

---


---

## Array traversal, subarrays, subsequences and matrices

### 166. P0076 — Array Minimum

**Topic:** Array traversal  |  **Difficulty:** Medium  |  **Type:** Main

Given: nonempty integer array a.

**Your task:** Find the smallest element without sorting.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
4
-2 7 -5 9
```

**Sample output**

```text
-5
```

**Logic — three steps**

1. Start with the first element as the minimum.
2. Compare all remaining values against it.
3. Replace the minimum only when a smaller value is found.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    ll best = a[0];
    for (ll x:a) best = min(best,x);
    cout << best;

    return 0;
}
```

---

### 167. V0076 — Array Minimum — variation

**Topic:** Array traversal  |  **Difficulty:** Medium  |  **Type:** Variation

Given: nonempty integer array a.

**Parent task (context):** Find the smallest element without sorting.

**Your modified task:** Find the second smallest distinct value.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
6
3 1 1 5 2 2
```

**Sample output**

```text
2
```

**Logic — three steps**

1. Maintain the smallest and second smallest distinct values.
2. If a smaller value appears, shift the previous smallest into second place.
3. Ignore duplicates and print -1 if a second value does not exist.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    ll first = LLONG_MAX,second = LLONG_MAX;
    for (ll x:a) {
        if (x<first) {
            second = first;
            first = x;
        } else if (x>first && x<second) second = x;
    }
    cout << (second == LLONG_MAX?-1:second);

    return 0;
}
```

---

### 168. P0077 — Reverse Array

**Topic:** Array traversal  |  **Difficulty:** Medium  |  **Type:** Main

Given: integer array a.

**Your task:** Reverse an array in place.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
5
1 2 3 4 5
```

**Sample output**

```text
5 4 3 2 1
```

**Logic — three steps**

1. Swap the first and last values, then move inward.
2. Each swap places two elements in their final positions.
3. Stop when the two pointers meet or cross; no extra array is needed.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    int l = 0,r = n-1;
    while (l<r) {
        swap(a[l],a[r]);
        l++;
        r--;
    }
    for (ll x:a) cout << x << " ";

    return 0;
}
```

---

### 169. V0077 — Reverse Array — variation

**Topic:** Array traversal  |  **Difficulty:** Medium  |  **Type:** Variation

Given: integer array a and positive block size k.

**Parent task (context):** Reverse an array in place.

**Your modified task:** Reverse each consecutive block of k elements, including the final short block.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; 1 <= k <= 200000

**Input format:** n k, then n integers.

**Sample input**

```text
7 3
1 2 3 4 5 6 7
```

**Sample output**

```text
3 2 1 6 5 4 7
```

**Logic — three steps**

1. Divide the array into chunks beginning at 0,k,2k,...
2. The ending index is min(n,start+k)-1, allowing a shorter final chunk.
3. Reverse each chunk independently in place.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    for (int l = 0;l<n;l += k) reverse(a.begin()+l,a.begin()+min<ll>(n,l+k));
    for (ll x:a) cout << x << " ";

    return 0;
}
```

---

### 170. P0078 — Array Palindrome

**Topic:** Array traversal  |  **Difficulty:** Medium  |  **Type:** Main

Given: integer array a.

**Your task:** Determine whether an array reads identically backward.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
5
1 2 3 2 1
```

**Sample output**

```text
YES
```

**Logic — three steps**

1. Matching symmetric positions characterize a palindrome.
2. Compare a[l] with a[r], then move both inward.
3. One mismatch is enough to reject the array.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    bool ok = true;
    for (int l = 0,r = n-1;l<r;l++,r--) if (a[l] != a[r]) ok = false;
    cout << (ok?"YES":"NO");

    return 0;
}
```

---

### 171. V0078 — Array Palindrome — variation

**Topic:** Array traversal  |  **Difficulty:** Medium  |  **Type:** Variation

Given: integer array a.

**Parent task (context):** Determine whether an array reads identically backward.

**Your modified task:** Determine whether deleting at most one element makes it palindromic.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
4
1 2 3 1
```

**Sample output**

```text
YES
```

**Logic — three steps**

1. Skip matching outer pairs until the first mismatch.
2. At that mismatch, one deletion must remove either the left or the right element.
3. Check whether either remaining interval is a palindrome.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    auto pal = [&](int l,int r) {
        while (l<r) {
            if (a[l++] != a[r--]) return false;
        }
        return true;
    };
    int l = 0,r = n-1;
    while (l<r && a[l] == a[r]) {
        l++;
        r--;
    }
    cout << (l >= r || pal(l+1,r) || pal(l,r-1)?"YES":"NO");

    return 0;
}
```

---

### 172. P0079 — Sorted Array Check

**Topic:** Array traversal  |  **Difficulty:** Medium  |  **Type:** Main

Given: integer array a.

**Your task:** Test whether an array is nondecreasing.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
5
1 2 2 5 9
```

**Sample output**

```text
YES
```

**Logic — three steps**

1. A nondecreasing array allows equal neighboring values.
2. Check each adjacent pair for a decrease.
3. If none exists, transitivity guarantees the full array is sorted.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    bool ok = true;
    for (int i = 1;i<n;i++) if (a[i]<a[i-1]) ok = false;
    cout << (ok?"YES":"NO");

    return 0;
}
```

---

### 173. V0079 — Sorted Array Check — variation

**Topic:** Array traversal  |  **Difficulty:** Medium  |  **Type:** Variation

Given: integer array a.

**Parent task (context):** Test whether an array is nondecreasing.

**Your modified task:** Count adjacent violations of nondecreasing order.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
5
5 3 3 1 2
```

**Sample output**

```text
2
```

**Logic — three steps**

1. The task counts local adjacent violations, not all inversions.
2. A violation is a[i]<a[i-1].
3. Scan exactly n-1 neighboring pairs and count violations.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    int ans = 0;
    for (int i = 1;i<n;i++) ans += a[i]<a[i-1];
    cout << ans;

    return 0;
}
```

---

### 174. P0080 — Count Positive Negative Zero

**Topic:** Array traversal  |  **Difficulty:** Medium  |  **Type:** Main

Given: integer array a.

**Your task:** Report counts of all three categories.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
6
-1 0 3 0 -4 5
```

**Sample output**

```text
2 2 2
```

**Logic — three steps**

1. Every integer belongs to one of three disjoint sign categories.
2. Increment the correct counter during one traversal.
3. Print counts in positive, negative, zero order.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    int pos = 0,neg = 0,zero = 0;
    for (ll x:a) {
        if (x>0) pos++;
        else if (x<0) neg++;
        else zero++;
    }
    cout << pos << " " << neg << " " << zero;

    return 0;
}
```

---

### 175. V0080 — Count Positive Negative Zero — variation

**Topic:** Array traversal  |  **Difficulty:** Medium  |  **Type:** Variation

Given: integer array a.

**Parent task (context):** Report counts of all three categories.

**Your modified task:** Find the longest segment containing only positive integers.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
7
1 2 -1 5 6 7 0
```

**Sample output**

```text
3
```

**Logic — three steps**

1. A positive segment ends as soon as a nonpositive number appears.
2. Keep the length of the current positive run.
3. Update a maximum after each value, starting at zero.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    int run = 0,best = 0;
    for (ll x:a) {
        run = (x>0?run+1:0);
        best = max(best,run);
    }
    cout << best;

    return 0;
}
```

---

### 176. P0081 — Alternating Parity

**Topic:** Array traversal  |  **Difficulty:** Medium  |  **Type:** Main

Given: integer array a.

**Your task:** Check whether consecutive values have opposite parity.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
5
-1 2 3 4 7
```

**Sample output**

```text
YES
```

**Logic — three steps**

1. Two values have opposite parity when exactly one is odd.
2. Use x%2!=0 to recognize negative odd numbers too.
3. Reject the array if adjacent parity flags are equal.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    bool ok = true;
    for (int i = 1;i<n;i++) if ((a[i]%2 != 0) == (a[i-1]%2 != 0)) ok = false;
    cout << (ok?"YES":"NO");

    return 0;
}
```

---

### 177. V0081 — Alternating Parity — variation

**Topic:** Array traversal  |  **Difficulty:** Medium  |  **Type:** Variation

Given: integer array a.

**Parent task (context):** Check whether consecutive values have opposite parity.

**Your modified task:** Find the longest contiguous alternating-parity segment.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
6
1 2 4 3 8 5
```

**Sample output**

```text
4
```

**Logic — three steps**

1. An alternating run extends if the next value has opposite parity.
2. Otherwise start a new run of length one.
3. Track the largest contiguous run.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    int run = 1,best = 1;
    for (int i = 1;i<n;i++) {
        run = ((a[i]%2 != 0) != (a[i-1]%2 != 0)?run+1:1);
        best = max(best,run);
    }
    cout << best;

    return 0;
}
```

---

### 178. P0082 — All Subarrays

**Topic:** Subarrays & subsequences  |  **Difficulty:** Medium  |  **Type:** Main

Given: integer array a.

**Your task:** Print every nonempty contiguous subarray in index-boundary order.

**Constraints:** 1 <= n <= 100; |a[i]| <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
3
1 2 3
```

**Sample output**

```text
1
1 2
1 2 3
2
2 3
3
```

**Logic — three steps**

1. Every contiguous subarray has a unique left and right boundary.
2. Enumerate l then r>=l in increasing order.
3. Print values a[l] through a[r] for each interval.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    for (int l = 0;l<n;l++) for (int r = l;r<n;r++) {
        for (int i = l;i <= r;i++) cout << a[i] << " ";
        cout << "\n";
    }

    return 0;
}
```

---

### 179. V0082 — All Subarrays — variation

**Topic:** Subarrays & subsequences  |  **Difficulty:** Medium  |  **Type:** Variation

Given: integer array a.

**Parent task (context):** Print every nonempty contiguous subarray in index-boundary order.

**Your modified task:** Print only subarrays of even length.

**Constraints:** 1 <= n <= 100; |a[i]| <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
4
1 2 3 4
```

**Sample output**

```text
1 2
1 2 3 4
2 3
3 4
```

**Logic — three steps**

1. Even-length intervals have r-l+1 divisible by 2.
2. For each l start at r=l+1 and increase r by 2.
3. Print those intervals in increasing boundary order.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    for (int l = 0;l<n;l++) for (int r = l+1;r<n;r += 2) {
        for (int i = l;i <= r;i++) cout << a[i] << " ";
        cout << "\n";
    }

    return 0;
}
```

---

### 180. P0083 — Count Subarrays

**Topic:** Subarrays & subsequences  |  **Difficulty:** Medium  |  **Type:** Main

Given: nonnegative length n.

**Your task:** Count nonempty contiguous subarrays of length n.

**Constraints:** 0 <= n <= 10^9

**Input format:** n, the array length; no elements are supplied.

**Sample input**

```text
4
```

**Sample output**

```text
10
```

**Logic — three steps**

1. An array of length n has n subarrays of length 1, n-1 of length 2, and so on.
2. Sum these counts using the triangular number formula.
3. No array values are needed.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n;
    cin >> n;
    cout << n*(n+1)/2;

    return 0;
}
```

---

### 181. V0083 — Count Subarrays — variation

**Topic:** Subarrays & subsequences  |  **Difficulty:** Medium  |  **Type:** Variation

Given: nonnegative length n and positive minimum length k.

**Parent task (context):** Count nonempty contiguous subarrays of length n.

**Your modified task:** Count subarrays of length at least k.

**Constraints:** 0 <= n <= 10^9; 1 <= k <= 10^9

**Input format:** n k.

**Sample input**

```text
5 3
```

**Sample output**

```text
6
```

**Logic — three steps**

1. Only lengths k through n qualify.
2. For a fixed length L there are n-L+1 possible starts.
3. Sum the triangular sequence 1..n-k+1, or zero when k>n.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n,k;
    cin >> n >> k;
    ll m = max(0LL,n-k+1);
    cout << m*(m+1)/2;

    return 0;
}
```

---

### 182. P0084 — Sum Each Subarray

**Topic:** Subarrays & subsequences  |  **Difficulty:** Medium  |  **Type:** Main

Given: integer array a.

**Your task:** Print each contiguous subarray sum.

**Constraints:** 1 <= n <= 500; |a[i]| <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
3
2 -1 3
```

**Sample output**

```text
2 1 4
-1 2
3
```

**Logic — three steps**

1. Fix a left boundary and initialize a running sum.
2. Each time the right boundary moves, add its new value.
3. Print the sums in boundary order, using one line for each left boundary.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    for (int l = 0;l<n;l++) {
        ll sum = 0;
        for (int r = l;r<n;r++) {
            sum += a[r];
            cout << sum << " ";
        }
        cout << "\n";
    }

    return 0;
}
```

---

### 183. V0084 — Sum Each Subarray — variation

**Topic:** Subarrays & subsequences  |  **Difficulty:** Medium  |  **Type:** Variation

Given: integer array a.

**Parent task (context):** Print each contiguous subarray sum.

**Your modified task:** Count subarrays having negative sum for small n.

**Constraints:** 1 <= n <= 3000; |a[i]| <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
3
2 -3 1
```

**Sample output**

```text
3
```

**Logic — three steps**

1. Fix each possible start and extend a running interval sum.
2. Each right endpoint creates exactly one nonempty subarray.
3. Increment the answer whenever its sum is strictly negative.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    ll ans = 0;
    for (int l = 0;l<n;l++) {
        ll sum = 0;
        for (int r = l;r<n;r++) {
            sum += a[r];
            ans += sum<0;
        }
    }
    cout << ans;

    return 0;
}
```

---

### 184. P0085 — Maximum Subarray by Enumeration

**Topic:** Subarrays & subsequences  |  **Difficulty:** Medium  |  **Type:** Main

Given: nonempty integer array a.

**Your task:** Find largest nonempty contiguous sum by checking ranges.

**Constraints:** 1 <= n <= 3000; |a[i]| <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
6
-2 1 -3 4 -1 2
```

**Sample output**

```text
5
```

**Logic — three steps**

1. Enumerate every left boundary and extend a running sum to each right boundary.
2. Initialize the best to negative infinity because subarrays must be nonempty.
3. Replace the best when a larger sum is encountered.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    ll best = LLONG_MIN;
    for (int l = 0;l<n;l++) {
        ll sum = 0;
        for (int r = l;r<n;r++) {
            sum += a[r];
            best = max(best,sum);
        }
    }
    cout << best;

    return 0;
}
```

---

### 185. V0085 — Maximum Subarray by Enumeration — variation

**Topic:** Subarrays & subsequences  |  **Difficulty:** Medium  |  **Type:** Variation

Given: nonempty integer array a.

**Parent task (context):** Find largest nonempty contiguous sum by checking ranges.

**Your modified task:** Return the lexicographically earliest pair of boundaries achieving that sum.

**Constraints:** 1 <= n <= 3000; |a[i]| <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
5
1 -1 1 -1 1
```

**Sample output**

```text
0 0
```

**Logic — three steps**

1. Enumerate left and right boundaries in lexicographically increasing order.
2. Track the best sum and the associated endpoints.
3. Update only on a strictly larger sum so an earlier tied pair remains.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    ll best = LLONG_MIN;
    int L = 0,R = 0;
    for (int l = 0;l<n;l++) {
        ll sum = 0;
        for (int r = l;r<n;r++) {
            sum += a[r];
            if (sum>best) {
                best = sum;
                L = l;
                R = r;
            }
        }
    }
    cout << L << " " << R;

    return 0;
}
```

---

### 186. P0086 — Minimum Subarray by Enumeration

**Topic:** Subarrays & subsequences  |  **Difficulty:** Medium  |  **Type:** Main

Given: nonempty integer array a.

**Your task:** Find smallest nonempty contiguous sum.

**Constraints:** 1 <= n <= 3000; |a[i]| <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
5
3 -4 1 -2 5
```

**Sample output**

```text
-5
```

**Logic — three steps**

1. Enumerate each possible nonempty interval using a running sum.
2. Initialize the smallest sum to positive infinity.
3. Update it on every smaller interval sum.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    ll best = LLONG_MAX;
    for (int l = 0;l<n;l++) {
        ll sum = 0;
        for (int r = l;r<n;r++) {
            sum += a[r];
            best = min(best,sum);
        }
    }
    cout << best;

    return 0;
}
```

---

### 187. V0086 — Minimum Subarray by Enumeration — variation

**Topic:** Subarrays & subsequences  |  **Difficulty:** Medium  |  **Type:** Variation

Given: nonempty integer array a.

**Parent task (context):** Find smallest nonempty contiguous sum.

**Your modified task:** Find the highest sum among nonempty subarrays of even length.

**Constraints:** 2 <= n <= 3000; |a[i]| <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
5
3 -2 4 -1 5
```

**Sample output**

```text
6
```

**Logic — three steps**

1. Enumerate intervals by a fixed start and extending end.
2. An interval qualifies only when its length is positive and even.
3. Update the maximum only for qualifying sums.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    ll best = LLONG_MIN;
    for (int l = 0;l<n;l++) {
        ll sum = 0;
        for (int r = l;r<n;r++) {
            sum += a[r];
            if ((r-l+1)%2 == 0) best = max(best,sum);
        }
    }
    cout << best;

    return 0;
}
```

---

### 188. P0087 — Count Subarrays Containing Index

**Topic:** Subarrays & subsequences  |  **Difficulty:** Medium  |  **Type:** Main

Given: array length n and valid index i.

**Your task:** Count intervals that include specified index i.

**Constraints:** 1 <= n <= 10^9; 0 <= i < n

**Input format:** n i; i is zero-based.

**Sample input**

```text
5 2
```

**Sample output**

```text
9
```

**Logic — three steps**

1. The start can be any index 0..i, giving i+1 choices.
2. The end can be any index i..n-1, giving n-i choices.
3. Each independent pair of choices forms a distinct containing interval.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n,i;
    cin >> n >> i;
    cout << (i+1)*(n-i);

    return 0;
}
```

---

### 189. V0087 — Count Subarrays Containing Index — variation

**Topic:** Subarrays & subsequences  |  **Difficulty:** Medium  |  **Type:** Variation

Given: array length n and valid indices p and q.

**Parent task (context):** Count intervals that include specified index i.

**Your modified task:** Count intervals containing both indices p and q.

**Constraints:** 1 <= n <= 10^9; 0 <= p,q < n

**Input format:** n p q; positions are zero-based.

**Sample input**

```text
6 1 4
```

**Sample output**

```text
4
```

**Logic — three steps**

1. An interval containing both positions must start at or before the smaller index.
2. It must end at or after the larger index.
3. Multiply the number of left choices by the number of right choices.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n,p,q;
    cin >> n >> p >> q;
    cout << (min(p,q)+1)*(n-max(p,q));

    return 0;
}
```

---

### 190. P0088 — Total of All Subarray Sums

**Topic:** Subarrays & subsequences  |  **Difficulty:** Medium  |  **Type:** Main

Given: integer array a.

**Your task:** Compute the sum over every interval sum.

**Constraints:** 1 <= n <= 10000; |a[i]| <= 10^6

**Input format:** n, then n integers a[i].

**Sample input**

```text
3
1 2 3
```

**Sample output**

```text
20
```

**Logic — three steps**

1. Count how many intervals contain each index i instead of enumerating intervals.
2. There are (i+1)*(n-i) such intervals, and each includes a[i] once.
3. Multiply each contribution by its count and sum.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    ll ans = 0;
    for (ll i = 0;i<n;i++) ans += a[i]*(i+1)*(n-i);
    cout << ans;

    return 0;
}
```

---

### 191. V0088 — Total of All Subarray Sums — variation

**Topic:** Subarrays & subsequences  |  **Difficulty:** Medium  |  **Type:** Variation

Given: nonnegative length n.

**Parent task (context):** Compute the sum over every interval sum.

**Your modified task:** Compute the total of all subarray lengths.

**Constraints:** 0 <= n <= 10^6

**Input format:** n, the array length; no elements are supplied.

**Sample input**

```text
3
```

**Sample output**

```text
10
```

**Logic — three steps**

1. All length-1 subarrays contribute 1 each, all length-2 contribute 2 each, etc.
2. There are n-L+1 subarrays of length L.
3. Use the identity total = n(n+1)(n+2)/6.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n;
    cin >> n;
    cout << n*(n+1)*(n+2)/6;

    return 0;
}
```

---

### 192. P0089 — All Subsequences

**Topic:** Subarrays & subsequences  |  **Difficulty:** Hard  |  **Type:** Main

Given: sequence of n <= 15 values.

**Your task:** Enumerate all index subsequences including empty for n<=15.

**Constraints:** 0 <= n <= 15; |a[i]| <= 10^9

**Input format:** n, then n integers; print EMPTY for the empty subsequence, masks in increasing order.

**Sample input**

```text
2
5 7
```

**Sample output**

```text
EMPTY
5
7
5 7
```

**Logic — three steps**

1. Each index has two choices: excluded or included.
2. A bitmask represents one entire choice pattern.
3. Enumerate masks from 0 upward and print included values in original order.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    for (int mask = 0;mask<(1 << n);mask++) {
        if (mask == 0) cout << "EMPTY";
        for (int i = 0;i<n;i++) if (mask&(1 << i)) cout << a[i] << " ";
        cout << "\n";
    }

    return 0;
}
```

---

### 193. V0089 — All Subsequences — variation

**Topic:** Subarrays & subsequences  |  **Difficulty:** Hard  |  **Type:** Variation

Given: sequence of n values and requested length k.

**Parent task (context):** Enumerate all index subsequences including empty for n<=15.

**Your modified task:** Enumerate only length-k subsequences.

**Constraints:** 0 <= n <= 15; 0 <= k <= n; |a[i]| <= 10^9

**Input format:** n k, then n integers; masks in increasing order, EMPTY for length zero.

**Sample input**

```text
3 2
5 7 9
```

**Sample output**

```text
5 7
5 9
7 9
```

**Logic — three steps**

1. Every mask represents a unique subsequence of selected positions.
2. Keep only masks with exactly k set bits.
3. Print their selected values in original order.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    for (int mask = 0;mask<(1 << n);mask++) if (__builtin_popcount((unsigned)mask) == k) {
        if (mask == 0) cout << "EMPTY";
        for (int i = 0;i<n;i++) if (mask&(1 << i)) cout << a[i] << " ";
        cout << "\n";
    }

    return 0;
}
```

---

### 194. P0090 — Subset Target Exists

**Topic:** Subarrays & subsequences  |  **Difficulty:** Medium  |  **Type:** Main

Given: integer array a of length n <= 20 and target.

**Your task:** Determine if some subset sums to target for n<=20.

**Constraints:** 0 <= n <= 20; |a[i]| <= 10^9; |k| <= 2*10^10

**Input format:** n k, then n integers.

**Sample input**

```text
4 8
2 4 6 9
```

**Sample output**

```text
YES
```

**Logic — three steps**

1. A subset corresponds to a bitmask of chosen indices.
2. Compute the sum of selected elements for every mask, including mask zero.
3. Stop when a sum equals the target.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    for (int mask = 0;mask<(1 << n);mask++) {
        ll sum = 0;
        for (int i = 0;i<n;i++) if (mask&(1 << i)) sum += a[i];
        if (sum == k) {
            cout << "YES";
            return 0;
        }
    }
    cout << "NO";

    return 0;
}
```

---

### 195. V0090 — Subset Target Exists — variation

**Topic:** Subarrays & subsequences  |  **Difficulty:** Medium  |  **Type:** Variation

Given: integer array a of length n <= 20 and target.

**Parent task (context):** Determine if some subset sums to target for n<=20.

**Your modified task:** Count subsets with sum exactly target, including the empty subset.

**Constraints:** 0 <= n <= 20; |a[i]| <= 10^9; |k| <= 2*10^10

**Input format:** n k, then n integers.

**Sample input**

```text
3 3
1 2 3
```

**Sample output**

```text
2
```

**Logic — three steps**

1. Examine every subset represented by a mask.
2. Compute its sum; increment the answer instead of returning on the first match.
3. Include the empty subset whenever the target is zero.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    ll ans = 0;
    for (int mask = 0;mask<(1 << n);mask++) {
        ll sum = 0;
        for (int i = 0;i<n;i++) if (mask&(1 << i)) sum += a[i];
        ans += sum == k;
    }
    cout << ans;

    return 0;
}
```

---

### 196. P0091 — Frequency Table

**Topic:** Frequency counting  |  **Difficulty:** Medium  |  **Type:** Main

Given: integer array a.

**Your task:** Print each distinct integer and its frequency in sorted order.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
5
3 1 3 -2 1
```

**Sample output**

```text
-2 1
1 2
3 2
```

**Logic — three steps**

1. Use a map from each value to its number of occurrences.
2. A sorted map iterates keys in increasing order automatically.
3. Print each key and its count once.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    map<ll,int> f;
    for (ll x:a) f[x]++;
    for (auto [x,c]:f) cout << x << " " << c << "\n";

    return 0;
}
```

---

### 197. V0091 — Frequency Table — variation

**Topic:** Frequency counting  |  **Difficulty:** Medium  |  **Type:** Variation

Given: integer array a.

**Parent task (context):** Print each distinct integer and its frequency in sorted order.

**Your modified task:** Print distinct values sorted by decreasing frequency then increasing value.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
6
4 2 4 1 2 4
```

**Sample output**

```text
4 2 1
```

**Logic — three steps**

1. Count occurrences of each distinct value first.
2. Sort distinct values by descending frequency, breaking ties by smaller value.
3. Print values in that new order.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    map<ll,int> f;
    for (ll x:a) f[x]++;
    vector<ll> vals;
    for (auto [x,c]:f) vals.push_back(x);
    sort(vals.begin(),vals.end(),[&](ll x,ll y) {
        if (f[x] != f[y]) return f[x]>f[y];
        return x<y;
    });
    for (ll x:vals) cout << x << " ";

    return 0;
}
```

---

### 198. P0092 — First Repeated Value

**Topic:** Frequency counting  |  **Difficulty:** Medium  |  **Type:** Main

Given: integer array a.

**Your task:** Find the first value encountered for a second time.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
5
4 2 3 2 4
```

**Sample output**

```text
2
```

**Logic — three steps**

1. Scan from left to right and remember values already encountered.
2. The first value already in the set is the first second occurrence.
3. If no repetition occurs, print -1.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    unordered_set<ll> seen;
    for (ll x:a) {
        if (!seen.insert(x).second) {
            cout << x;
            return 0;
        }
    }
    cout << -1;

    return 0;
}
```

---

### 199. V0092 — First Repeated Value — variation

**Topic:** Frequency counting  |  **Difficulty:** Medium  |  **Type:** Variation

Given: integer array a.

**Parent task (context):** Find the first value encountered for a second time.

**Your modified task:** Find the earliest original index whose value occurs more than once.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9

**Input format:** n, then n integers; output the earliest zero-based index, or -1.

**Sample input**

```text
5
4 2 3 2 4
```

**Sample output**

```text
0
```

**Logic — three steps**

1. The repeated value must be identified by its earliest original position, not encounter time.
2. Count frequencies in one pass.
3. Scan again and return the first index with frequency greater than one.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    unordered_map<ll,int> f;
    for (ll x:a) f[x]++;
    for (int i = 0;i<n;i++) if (f[a[i]]>1) {
        cout << i;
        return 0;
    }
    cout << -1;

    return 0;
}
```

---

### 200. P0093 — Most Frequent Value

**Topic:** Frequency counting  |  **Difficulty:** Medium  |  **Type:** Main

Given: nonempty integer array a.

**Your task:** Find the mode, breaking ties by smallest value.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
6
5 2 5 2 9 8
```

**Sample output**

```text
2
```

**Logic — three steps**

1. Count all frequencies before deciding the mode.
2. Visit values in ascending order using a map.
3. Update only for a strictly larger count so the smaller value wins ties.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    map<ll,int> f;
    for (ll x:a) f[x]++;
    ll best = 0;
    int count = 0;
    for (auto [x,c]:f) if (c>count) {
        count = c;
        best = x;
    }
    cout << best;

    return 0;
}
```

---

### 201. V0093 — Most Frequent Value — variation

**Topic:** Frequency counting  |  **Difficulty:** Medium  |  **Type:** Variation

Given: nonempty integer array a.

**Parent task (context):** Find the mode, breaking ties by smallest value.

**Your modified task:** Find the least frequent value, breaking ties by largest value.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
6
5 2 5 2 9 8
```

**Sample output**

```text
9
```

**Logic — three steps**

1. Find the smallest frequency among values that actually occur.
2. For a tie, replace the answer as you encounter a larger sorted value.
3. Use <= when comparing frequency in ascending key order.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    map<ll,int> f;
    for (ll x:a) f[x]++;
    ll best = 0;
    int count = INT_MAX;
    for (auto [x,c]:f) if (c <= count) {
        count = c;
        best = x;
    }
    cout << best;

    return 0;
}
```

---

### 202. P0094 — Unique Elements

**Topic:** Frequency counting  |  **Difficulty:** Medium  |  **Type:** Main

Given: integer array a.

**Your task:** Print values that occur exactly once in original order.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
6
3 1 3 2 4 2
```

**Sample output**

```text
1 4
```

**Logic — three steps**

1. Build the total frequency map.
2. Scan the original array, not the sorted map, to preserve order.
3. Print a value precisely if its frequency equals one.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    unordered_map<ll,int> f;
    for (ll x:a) f[x]++;
    for (ll x:a) if (f[x] == 1) cout << x << " ";

    return 0;
}
```

---

### 203. V0094 — Unique Elements — variation

**Topic:** Frequency counting  |  **Difficulty:** Medium  |  **Type:** Variation

Given: integer array a.

**Parent task (context):** Print values that occur exactly once in original order.

**Your modified task:** Remove repeated occurrences while keeping each first appearance.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
6
3 1 3 2 4 2
```

**Sample output**

```text
3 1 2 4
```

**Logic — three steps**

1. Maintain the set of values already seen.
2. A successful insertion means this is the first occurrence.
3. Print successful insertions only, preserving encounter order.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    unordered_set<ll> seen;
    for (ll x:a) if (seen.insert(x).second) cout << x << " ";

    return 0;
}
```

---

### 204. P0095 — Matrix Input and Sum

**Topic:** Matrices  |  **Difficulty:** Medium  |  **Type:** Main

Given: rectangular integer matrix with r rows and c columns.

**Your task:** Sum all values of an r-by-c matrix.

**Constraints:** 1 <= r,c <= 500; |a[i][j]| <= 10^9

**Input format:** r c, then r rows of c integers.

**Sample input**

```text
2 3
1 2 3
4 5 6
```

**Sample output**

```text
21
```

**Logic — three steps**

1. A matrix cell needs two indices: row and column.
2. Every value contributes to the sum exactly once.
3. Visit all rows and columns, using a 64-bit accumulator.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int r,c;
    cin >> r >> c;
    vector<vector<ll >> a(r,vector<ll>(c));
    for (auto &row:a) for (ll &x:row) cin >> x;
    ll ans = 0;
    for (auto &row:a) for (ll x:row) ans += x;
    cout << ans;

    return 0;
}
```

---

### 205. V0095 — Matrix Input and Sum — variation

**Topic:** Matrices  |  **Difficulty:** Medium  |  **Type:** Variation

Given: rectangular integer matrix with r rows and c columns.

**Parent task (context):** Sum all values of an r-by-c matrix.

**Your modified task:** Find the row with maximum sum, using earliest index on ties.

**Constraints:** 1 <= r,c <= 500; |a[i][j]| <= 10^9

**Input format:** r c, then r rows of c integers.

**Sample input**

```text
3 2
1 8
4 5
2 3
```

**Sample output**

```text
0
```

**Logic — three steps**

1. Compute a sum for each row independently.
2. Track the largest row sum and its zero-based index.
3. Update only when strictly larger, preserving the earliest tied row.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int r,c;
    cin >> r >> c;
    vector<vector<ll >> a(r,vector<ll>(c));
    for (auto &row:a) for (ll &x:row) cin >> x;
    ll best = LLONG_MIN;
    int idx = 0;
    for (int i = 0;i<r;i++) {
        ll sum = accumulate(a[i].begin(),a[i].end(),0LL);
        if (sum>best) {
            best = sum;
            idx = i;
        }
    }
    cout << idx;

    return 0;
}
```

---

### 206. P0096 — Matrix Diagonal Sum

**Topic:** Matrices  |  **Difficulty:** Medium  |  **Type:** Main

Given: square integer matrix.

**Your task:** Sum both diagonals of a square matrix, counting center once.

**Constraints:** 1 <= n <= 500; |a[i][j]| <= 10^9

**Input format:** n, then n rows of n integers.

**Sample input**

```text
3
1 2 3
4 5 6
7 8 9
```

**Sample output**

```text
25
```

**Logic — three steps**

1. A principal-diagonal cell is a[i][i]; the other diagonal is a[i][n-1-i].
2. For odd n, the middle cell belongs to both diagonals.
3. Add it once by skipping the second contribution when both columns match.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<vector<ll >> a(n,vector<ll>(n));
    for (auto &row:a) for (ll &x:row) cin >> x;
    ll ans = 0;
    for (int i = 0;i<n;i++) {
        ans += a[i][i];
        if (i != n-1-i) ans += a[i][n-1-i];
    }
    cout << ans;

    return 0;
}
```

---

### 207. V0096 — Matrix Diagonal Sum — variation

**Topic:** Matrices  |  **Difficulty:** Medium  |  **Type:** Variation

Given: square integer matrix.

**Parent task (context):** Sum both diagonals of a square matrix, counting center once.

**Your modified task:** Print the matrix's principal diagonals separately.

**Constraints:** 1 <= n <= 500; |a[i][j]| <= 10^9

**Input format:** n, then n rows of n integers.

**Sample input**

```text
3
1 2 3
4 5 6
7 8 9
```

**Sample output**

```text
1 5 9
3 5 7
```

**Logic — three steps**

1. The main diagonal has column equal to row.
2. The secondary diagonal has column n-1-row.
3. Print the two sequences on separate lines, even if they share the center.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<vector<ll >> a(n,vector<ll>(n));
    for (auto &row:a) for (ll &x:row) cin >> x;
    for (int i = 0;i<n;i++) cout << a[i][i] << " ";
    cout << "\n";
    for (int i = 0;i<n;i++) cout << a[i][n-1-i] << " ";

    return 0;
}
```

---

### 208. P0097 — Matrix Transpose

**Topic:** Matrices  |  **Difficulty:** Medium  |  **Type:** Main

Given: rectangular integer matrix.

**Your task:** Print the transpose of a rectangular matrix.

**Constraints:** 1 <= r,c <= 500; |a[i][j]| <= 10^9

**Input format:** r c, then r rows of c integers.

**Sample input**

```text
2 3
1 2 3
4 5 6
```

**Sample output**

```text
1 4
2 5
3 6
```

**Logic — three steps**

1. Transposition swaps row and column indices.
2. The result has c rows and r columns.
3. Print a[j][i] with output row i and output column j.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int r,c;
    cin >> r >> c;
    vector<vector<ll >> a(r,vector<ll>(c));
    for (auto &row:a) for (ll &x:row) cin >> x;
    for (int i = 0;i<c;i++) {
        for (int j = 0;j<r;j++) cout << a[j][i] << " ";
        cout << "\n";
    }

    return 0;
}
```

---

### 209. V0097 — Matrix Transpose — variation

**Topic:** Matrices  |  **Difficulty:** Medium  |  **Type:** Variation

Given: square integer matrix.

**Parent task (context):** Print the transpose of a rectangular matrix.

**Your modified task:** Check whether a square matrix equals its transpose.

**Constraints:** 1 <= n <= 500; |a[i][j]| <= 10^9

**Input format:** n, then n rows of n integers.

**Sample input**

```text
3
1 2 3
2 4 5
3 5 6
```

**Sample output**

```text
YES
```

**Logic — three steps**

1. A matrix equals its transpose precisely when a[i][j]==a[j][i].
2. Only inspect cells strictly above the main diagonal because each pair is symmetric.
3. Reject on the first unequal pair.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<vector<ll >> a(n,vector<ll>(n));
    for (auto &row:a) for (ll &x:row) cin >> x;
    bool ok = true;
    for (int i = 0;i<n;i++) for (int j = i+1;j<n;j++) if (a[i][j] != a[j][i]) ok = false;
    cout << (ok?"YES":"NO");

    return 0;
}
```

---

### 210. P0098 — Matrix Boundary

**Topic:** Matrices  |  **Difficulty:** Hard  |  **Type:** Main

Given: rectangular integer matrix.

**Your task:** Traverse the outer boundary clockwise without duplicates.

**Constraints:** 1 <= r,c <= 500; |a[i][j]| <= 10^9

**Input format:** r c, then r rows of c integers.

**Sample input**

```text
3 4
1 2 3 4
5 6 7 8
9 10 11 12
```

**Sample output**

```text
1 2 3 4 8 12 11 10 9 5
```

**Logic — three steps**

1. Start at the top-left and traverse the top side, then the right side.
2. Traverse the bottom backwards only if another row exists.
3. Traverse the left upward only if another column exists, skipping used corners.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int r,c;
    cin >> r >> c;
    vector<vector<ll >> a(r,vector<ll>(c));
    for (auto &row:a) for (ll &x:row) cin >> x;
    for (int j = 0;j<c;j++) cout << a[0][j] << " ";
    for (int i = 1;i<r;i++) cout << a[i][c-1] << " ";
    if (r>1) for (int j = c-2;j >= 0;j--) cout << a[r-1][j] << " ";
    if (c>1) for (int i = r-2;i >= 1;i--) cout << a[i][0] << " ";

    return 0;
}
```

---

### 211. V0098 — Matrix Boundary — variation

**Topic:** Matrices  |  **Difficulty:** Hard  |  **Type:** Variation

Given: rectangular integer matrix.

**Parent task (context):** Traverse the outer boundary clockwise without duplicates.

**Your modified task:** Sum all outer-boundary entries.

**Constraints:** 1 <= r,c <= 500; |a[i][j]| <= 10^9

**Input format:** r c, then r rows of c integers.

**Sample input**

```text
3 3
1 2 3
4 5 6
7 8 9
```

**Sample output**

```text
40
```

**Logic — three steps**

1. A boundary cell satisfies at least one edge condition.
2. Check each cell once, even if it belongs to two edges at a corner.
3. Sum only qualifying values.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int r,c;
    cin >> r >> c;
    vector<vector<ll >> a(r,vector<ll>(c));
    for (auto &row:a) for (ll &x:row) cin >> x;
    ll ans = 0;
    for (int i = 0;i<r;i++) for (int j = 0;j<c;j++) if (i == 0 || i == r-1 || j == 0 || j == c-1) ans += a[i][j];
    cout << ans;

    return 0;
}
```

---

### 212. P0099 — Spiral Matrix Traversal

**Topic:** Matrices  |  **Difficulty:** Medium  |  **Type:** Main

Given: rectangular integer matrix.

**Your task:** Print rectangular matrix values in clockwise spiral order.

**Constraints:** 1 <= r,c <= 500; |a[i][j]| <= 10^9

**Input format:** r c, then r rows of c integers.

**Sample input**

```text
3 4
1 2 3 4
5 6 7 8
9 10 11 12
```

**Sample output**

```text
1 2 3 4 8 12 11 10 9 5 6 7
```

**Logic — three steps**

1. Maintain four boundaries for the unvisited rectangle.
2. Traverse top, right, bottom and left, shrinking each boundary after visiting it.
3. Guard the bottom and left traversals so a single row or column is not visited twice.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int r,c;
    cin >> r >> c;
    vector<vector<ll >> a(r,vector<ll>(c));
    for (auto &row:a) for (ll &x:row) cin >> x;
    int top = 0,bottom = r-1,left = 0,right = c-1;
    while (top <= bottom && left <= right) {
        for (int j = left;j <= right;j++) cout << a[top][j] << " ";
        top++;
        for (int i = top;i <= bottom;i++) cout << a[i][right] << " ";
        right--;
        if (top <= bottom) {
            for (int j = right;j >= left;j--) cout << a[bottom][j] << " ";
            bottom--;
        }
        if (left <= right) {
            for (int i = bottom;i >= top;i--) cout << a[i][left] << " ";
            left++;
        }
    }

    return 0;
}
```

---

### 213. V0099 — Spiral Matrix Traversal — variation

**Topic:** Matrices  |  **Difficulty:** Medium  |  **Type:** Variation

Given: positive dimensions r and c.

**Parent task (context):** Print rectangular matrix values in clockwise spiral order.

**Your modified task:** Fill an empty matrix with integers 1..r*c in counterclockwise spiral.

**Constraints:** 1 <= r,c <= 500; r*c <= 250000

**Input format:** r c; no matrix elements are supplied. Start at top-left, moving downward.

**Sample input**

```text
3 4
```

**Sample output**

```text
1 10 9 8
2 11 12 7
3 4 5 6
```

**Logic — three steps**

1. Begin at the top-left, initially moving downward for counterclockwise traversal.
2. Fill the left edge, bottom edge, right edge and top edge in that order.
3. After visiting each edge, shrink the remaining rectangle and avoid revisiting cells.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int r,c;
    cin >> r >> c;
    vector<vector<int >> a(r,vector<int>(c));
    int top = 0,bottom = r-1,left = 0,right = c-1,x = 1;
    while (top <= bottom && left <= right) {
        for (int i = top;i <= bottom;i++) a[i][left] = x++;
        left++;
        for (int j = left;j <= right;j++) a[bottom][j] = x++;
        bottom--;
        if (left <= right) {
            for (int i = bottom;i >= top;i--) a[i][right] = x++;
            right--;
        }
        if (top <= bottom) {
            for (int j = right;j >= left;j--) a[top][j] = x++;
            top++;
        }
    }
    for (auto &row:a) {
        for (int v:row) cout << v << " ";
        cout << "\n";
    }

    return 0;
}
```

---

### 214. P0100 — Rotate Matrix

**Topic:** Matrices  |  **Difficulty:** Medium  |  **Type:** Main

Given: square integer matrix.

**Your task:** Rotate a square matrix 90 degrees clockwise.

**Constraints:** 1 <= n <= 500; |a[i][j]| <= 10^9

**Input format:** n, then n rows of n integers.

**Sample input**

```text
3
1 2 3
4 5 6
7 8 9
```

**Sample output**

```text
7 4 1
8 5 2
9 6 3
```

**Logic — three steps**

1. A clockwise rotation maps cell (i,j) to (j,n-1-i).
2. Transpose the matrix in place by swapping across its main diagonal.
3. Reverse every row to complete the rotation.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<vector<ll >> a(n,vector<ll>(n));
    for (auto &row:a) for (ll &x:row) cin >> x;
    for (int i = 0;i<n;i++) for (int j = i+1;j<n;j++) swap(a[i][j],a[j][i]);
    for (auto &row:a) {
        reverse(row.begin(),row.end());
        for (ll x:row) cout << x << " ";
        cout << "\n";
    }

    return 0;
}
```

---

### 215. V0100 — Rotate Matrix — variation

**Topic:** Matrices  |  **Difficulty:** Medium  |  **Type:** Variation

Given: square integer matrix and nonnegative k.

**Parent task (context):** Rotate a square matrix 90 degrees clockwise.

**Your modified task:** Rotate a square matrix by k quarter-turns without extra matrix storage.

**Constraints:** 1 <= n <= 500; |a[i][j]| <= 10^9; 0 <= k <= 10^18

**Input format:** n k, then n rows of n integers; k clockwise quarter-turns.

**Sample input**

```text
2 3
1 2
3 4
```

**Sample output**

```text
2 4
1 3
```

**Logic — three steps**

1. Four quarter-turns restore the starting matrix, so reduce k modulo 4.
2. For each remaining turn, transpose in place and reverse each row.
3. Only a constant number of scratch variables are needed beyond the matrix.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<vector<ll >> a(n,vector<ll>(n));
    for (auto &row:a) for (ll &x:row) cin >> x;
    k %= 4;
    while (k--) {
        for (int i = 0;i<n;i++) for (int j = i+1;j<n;j++) swap(a[i][j],a[j][i]);
        for (auto &row:a) reverse(row.begin(),row.end());
    }
    for (auto &row:a) {
        for (ll x:row) cout << x << " ";
        cout << "\n";
    }

    return 0;
}
```

---


---

## Strings and string algorithms

### 216. P0101 — String Length

**Topic:** Strings & parsing  |  **Difficulty:** Easy  |  **Type:** Main

Given: a text line.

**Your task:** Count characters in a line without size or length.

**Constraints:** 0 <= |s| <= 100000; one printable ASCII line

**Input format:** One text line s.

**Sample input**

```text
Hello world
```

**Sample output**

```text
11
```

**Logic — three steps**

1. Do not use the built-in string length method.
2. A range-based loop visits each character, including spaces.
3. Increment a counter once per character.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s;
    getline(cin,s);
    ll ans = 0;
    for (char c:s) {
        (void)c;
        ans++;
    }
    cout << ans;

    return 0;
}
```

---

### 217. V0101 — String Length — variation

**Topic:** Strings & parsing  |  **Difficulty:** Medium  |  **Type:** Variation

Given: a text line.

**Parent task (context):** Count characters in a line without size or length.

**Your modified task:** Count words separated by arbitrary whitespace without a tokenizer.

**Constraints:** 0 <= |s| <= 100000; ASCII including tabs and spaces

**Input format:** One text line s.

**Sample input**

```text
  one   two	three 
```

**Sample output**

```text
3
```

**Logic — three steps**

1. A word begins when a non-whitespace character follows a separator or the start.
2. Track whether the previous character belonged to a word.
3. Count only transitions into words, not each character.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s;
    getline(cin,s);
    int ans = 0;
    bool in = false;
    for (unsigned char c:s) {
        if (isspace(c)) in = false;
        else if (!in) {
            ans++;
            in = true;
        }
    }
    cout << ans;

    return 0;
}
```

---

### 218. P0102 — Reverse String

**Topic:** Strings & parsing  |  **Difficulty:** Easy  |  **Type:** Main

Given: a text line.

**Your task:** Reverse all characters of a line in place.

**Constraints:** 0 <= |s| <= 100000; printable ASCII

**Input format:** One text line s.

**Sample input**

```text
abc de
```

**Sample output**

```text
ed cba
```

**Logic — three steps**

1. The first character should exchange places with the last.
2. Continue swapping inward using two indices.
3. Stop when the indices meet; the same string holds the result.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s;
    getline(cin,s);
    int l = 0,r = (int)s.size()-1;
    while (l<r) swap(s[l++],s[r--]);
    cout << s;

    return 0;
}
```

---

### 219. V0102 — Reverse String — variation

**Topic:** Strings & parsing  |  **Difficulty:** Easy  |  **Type:** Variation

Given: a text line.

**Parent task (context):** Reverse all characters of a line in place.

**Your modified task:** Reverse the characters of each word separately.

**Constraints:** 0 <= |s| <= 100000; ASCII including tabs

**Input format:** One text line s.

**Sample input**

```text
abc  de
```

**Sample output**

```text
cba  ed
```

**Logic — three steps**

1. A word is a maximal sequence of non-whitespace characters.
2. Identify its beginning and its ending without moving separators.
3. Reverse each word range independently.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s;
    getline(cin,s);
    for (int i = 0,n = s.size();i<n;) {
        if (isspace((unsigned char)s[i])) {
            i++;
            continue;
        }
        int j = i;
        while (j<n && !isspace((unsigned char)s[j])) j++;
        reverse(s.begin()+i,s.begin()+j);
        i = j;
    }
    cout << s;

    return 0;
}
```

---

### 220. P0103 — Valid Palindrome

**Topic:** Strings & parsing  |  **Difficulty:** Easy  |  **Type:** Main

Given: a text line.

**Your task:** Ignore punctuation and case when checking a palindrome.

**Constraints:** 0 <= |s| <= 100000; printable ASCII

**Input format:** One text line s.

**Sample input**

```text
A man, a plan, a canal: Panama!
```

**Sample output**

```text
YES
```

**Logic — three steps**

1. Discard non-alphanumeric characters and convert letters to lowercase.
2. Palindrome comparison needs only matching characters from both ends.
3. Accept if the cleaned text equals its reversal.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s;
    getline(cin,s);
    string t;
    for (unsigned char c:s) if (isalnum(c)) t += tolower(c);
    string rev = t;
    reverse(rev.begin(),rev.end());
    cout << (t == rev?"YES":"NO");

    return 0;
}
```

---

### 221. V0103 — Valid Palindrome — variation

**Topic:** Strings & parsing  |  **Difficulty:** Medium  |  **Type:** Variation

Given: a text line.

**Parent task (context):** Ignore punctuation and case when checking a palindrome.

**Your modified task:** Return the minimum number of deletions to make a string a palindrome.

**Constraints:** 0 <= |s| <= 2000; printable ASCII (literal characters; case and spaces matter)

**Input format:** One text line s.

**Sample input**

```text
abcda
```

**Sample output**

```text
2
```

**Logic — three steps**

1. Keeping a longest palindromic subsequence minimizes deletions.
2. Its length equals the LCS length of s and its reversal.
3. Compute LCS row by row, then subtract its length from the length of s.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s;
    getline(cin,s);
    string t = s;
    reverse(t.begin(),t.end());
    int n = s.size();
    vector<int> dp(n+1),next(n+1);
    for (int i = 1;i <= n;i++) {
        for (int j = 1;j <= n;j++) next[j] = (s[i-1] == t[j-1]?dp[j-1]+1:max(dp[j],next[j-1]));
        swap(dp,next);
    }
    cout << n-dp[n];

    return 0;
}
```

---

### 222. P0104 — Character Frequency

**Topic:** Strings & parsing  |  **Difficulty:** Easy  |  **Type:** Main

Given: lowercase English string.

**Your task:** Count occurrences of each lowercase letter.

**Constraints:** 1 <= |s| <= 100000; lowercase letters

**Input format:** One text line s.

**Sample input**

```text
abac
```

**Sample output**

```text
2 1 1 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0
```

**Logic — three steps**

1. English lowercase letters map to indices 0..25.
2. Increment a counter at c-'a'.
3. Print all 26 counters, even those that are zero.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s;
    cin >> s;
    int f[26] = {};
    for (char c:s) f[c-'a']++;
    for (int x:f) cout << x << " ";

    return 0;
}
```

---

### 223. V0104 — Character Frequency — variation

**Topic:** Strings & parsing  |  **Difficulty:** Easy  |  **Type:** Variation

Given: a string of characters.

**Parent task (context):** Count occurrences of each lowercase letter.

**Your modified task:** Print characters by decreasing frequency with alphabetical tie-breaks.

**Constraints:** 1 <= |s| <= 100000; English letters

**Input format:** One text line s.

**Sample input**

```text
mississippi
```

**Sample output**

```text
i 4
s 4
p 2
m 1
```

**Logic — three steps**

1. Count each distinct character.
2. Sort the distinct characters by higher count first, then by character order.
3. Output one character-frequency pair per line.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s;
    cin >> s;
    map<char,int> f;
    for (char c:s) f[c]++;
    vector<char> a;
    for (auto [c,n]:f) a.push_back(c);
    sort(a.begin(),a.end(),[&](char x,char y) {
        return f[x] != f[y]?f[x]>f[y]:x<y;
    });
    for (char c:a) cout << c << " " << f[c] << "\n";

    return 0;
}
```

---

### 224. P0105 — Valid Anagram

**Topic:** Strings & parsing  |  **Difficulty:** Easy  |  **Type:** Main

Given: two lowercase strings.

**Your task:** Check whether two lowercase strings have the same multiset.

**Constraints:** 1 <= |s|,|t| <= 100000; lowercase English letters

**Input format:** s t.

**Sample input**

```text
listen silent
```

**Sample output**

```text
YES
```

**Logic — three steps**

1. Anagrams have identical character frequencies, not necessarily identical order.
2. Increment counters for s and decrement for t.
3. Every counter must end at zero.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s,t;
    cin >> s >> t;
    int f[26] = {};
    for (char c:s) f[c-'a']++;
    for (char c:t) f[c-'a']--;
    cout << (all_of(f,f+26,[](int x) {
        return x == 0;
    })?"YES":"NO");

    return 0;
}
```

---

### 225. V0105 — Valid Anagram — variation

**Topic:** Strings & parsing  |  **Difficulty:** Easy  |  **Type:** Variation

Given: two equal-length lowercase strings.

**Parent task (context):** Check whether two lowercase strings have the same multiset.

**Your modified task:** Find the minimum substitutions to make equal-length strings anagrams.

**Constraints:** 1 <= |s|,|t| <= 100000; lowercase English letters; |s|=|t|

**Input format:** s t.

**Sample input**

```text
aabb abcd
```

**Sample output**

```text
2
```

**Logic — three steps**

1. A surplus is how many extra copies of a letter s has relative to t.
2. Changing one character removes one surplus and fills one deficit.
3. Because lengths are equal, the sum of positive differences is the minimum.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s,t;
    cin >> s >> t;
    int f[26] = {};
    for (char c:s) f[c-'a']++;
    for (char c:t) f[c-'a']--;
    int ans = 0;
    for (int x:f) ans += max(0,x);
    cout << ans;

    return 0;
}
```

---

### 226. P0106 — First Unique Character

**Topic:** Strings & parsing  |  **Difficulty:** Easy  |  **Type:** Main

Given: a string.

**Your task:** Return the first nonrepeating character index.

**Constraints:** 0 <= |s| <= 100000; printable ASCII

**Input format:** One text line s.

**Sample input**

```text
leetcode
```

**Sample output**

```text
0
```

**Logic — three steps**

1. Compute total character frequencies first.
2. Scan the original string to preserve encounter order.
3. The first character with count one supplies the zero-based index; otherwise print -1.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s;
    getline(cin,s);
    int f[256] = {};
    for (unsigned char c:s) f[c]++;
    for (int i = 0;i<(int)s.size();i++) if (f[(unsigned char)s[i]] == 1) {
        cout << i;
        return 0;
    }
    cout << -1;

    return 0;
}
```

---

### 227. V0106 — First Unique Character — variation

**Topic:** Strings & parsing  |  **Difficulty:** Medium  |  **Type:** Variation

Given: a string and positive integer k.

**Parent task (context):** Return the first nonrepeating character index.

**Your modified task:** Return the kth nonrepeating character.

**Constraints:** 1 <= |s| <= 100000; ASCII non-whitespace; 1 <= k <= 100000

**Input format:** s k.

**Sample input**

```text
swiss 2
```

**Sample output**

```text
i
```

**Logic — three steps**

1. Count all letters first so uniqueness is known globally.
2. Walk the original sequence and consume one unit of k for every unique letter.
3. Print the kth such character or -1 if fewer exist.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s;
    int k;
    cin >> s >> k;
    int f[256] = {};
    for (unsigned char c:s) f[c]++;
    for (unsigned char c:s) if (f[c] == 1 && --k == 0) {
        cout << c;
        return 0;
    }
    cout << -1;

    return 0;
}
```

---

### 228. P0107 — Remove Duplicate Characters

**Topic:** Strings & parsing  |  **Difficulty:** Easy  |  **Type:** Main

Given: a string.

**Your task:** Keep the first occurrence of each character.

**Constraints:** 1 <= |s| <= 100000; s uses printable ASCII

**Input format:** One text line s.

**Sample input**

```text
banana
```

**Sample output**

```text
ban
```

**Logic — three steps**

1. Seen characters are a membership set.
2. A character not seen before is printed and marked.
3. Subsequent copies are skipped, preserving first occurrence order.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s;
    getline(cin,s);
    bool seen[256] = {};
    for (unsigned char c:s) if (!seen[c]) {
        cout << c;
        seen[c] = true;
    }

    return 0;
}
```

---

### 229. V0107 — Remove Duplicate Characters — variation

**Topic:** Strings & parsing  |  **Difficulty:** Easy  |  **Type:** Variation

Given: a string.

**Parent task (context):** Keep the first occurrence of each character.

**Your modified task:** Keep only the last occurrence of each character in original order.

**Constraints:** 1 <= |s| <= 100000; s uses printable ASCII

**Input format:** One text line s.

**Sample input**

```text
banana
```

**Sample output**

```text
bna
```

**Logic — three steps**

1. Record the last index of every character.
2. Walk the original string once more.
3. Keep a character only if its current index is its last occurrence.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s;
    getline(cin,s);
    int last[256];
    fill(last,last+256,-1);
    for (int i = 0;i<(int)s.size();i++) last[(unsigned char)s[i]] = i;
    for (int i = 0;i<(int)s.size();i++) if (last[(unsigned char)s[i]] == i) cout << s[i];

    return 0;
}
```

---

### 230. P0108 — ASCII Case Toggle

**Topic:** Strings & parsing  |  **Difficulty:** Easy  |  **Type:** Main

Given: a string.

**Your task:** Toggle case of English letters, leaving other characters unchanged.

**Constraints:** 1 <= |s| <= 100000; s uses printable ASCII

**Input format:** One text line s.

**Sample input**

```text
AbC-19x
```

**Sample output**

```text
aBc-19X
```

**Logic — three steps**

1. Uppercase and lowercase ranges are separate.
2. Convert uppercase letters to lowercase and lowercase letters to uppercase.
3. Leave all nonletters unchanged.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s;
    getline(cin,s);
    for (char &c:s) {
        if (c >= 'A' && c <= 'Z') c = c-'A'+'a';
        else if (c >= 'a' && c <= 'z') c = c-'a'+'A';
    }
    cout << s;

    return 0;
}
```

---

### 231. V0108 — ASCII Case Toggle — variation

**Topic:** Strings & parsing  |  **Difficulty:** Easy  |  **Type:** Variation

Given: a string and shift k.

**Parent task (context):** Toggle case of English letters, leaving other characters unchanged.

**Your modified task:** Apply a cyclic shift separately to uppercase and lowercase letters.

**Constraints:** 0 <= |s| <= 100000; printable ASCII; |k| <= 10^18

**Input format:** First line s, next line integer k.

**Sample input**

```text
Zaz-19
2
```

**Sample output**

```text
Bcb-19
```

**Logic — three steps**

1. Convert each letter to a 0..25 alphabet position.
2. Add k modulo 26 and convert back using the same case base.
3. Normalize negative shifts; leave nonletters unchanged.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s;
    getline(cin,s);
    ll k;
    cin >> k;
    k = (k%26+26)%26;
    for (char &c:s) {
        if (c >= 'a' && c <= 'z') c = 'a'+(c-'a'+k)%26;
        else if (c >= 'A' && c <= 'Z') c = 'A'+(c-'A'+k)%26;
    }
    cout << s;

    return 0;
}
```

---

### 232. P0109 — Run Length Encoding

**Topic:** Strings & parsing  |  **Difficulty:** Easy  |  **Type:** Main

Given: a string.

**Your task:** Encode each maximal run as character followed by count.

**Constraints:** 1 <= |s| <= 100000; English letters only

**Input format:** One text line s.

**Sample input**

```text
aaabbcaaaaaaaaaaaa
```

**Sample output**

```text
a3b2c1a12
```

**Logic — three steps**

1. A run is a maximal block of equal consecutive characters.
2. Find its end and count its length.
3. Output the character followed by the decimal length, then start the next run.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s;
    cin >> s;
    int n = s.size();
    for (int i = 0;i<n;) {
        int j = i+1;
        while (j<n && s[j] == s[i]) j++;
        cout << s[i] << j-i;
        i = j;
    }

    return 0;
}
```

---

### 233. V0109 — Run Length Encoding — variation

**Topic:** Strings & parsing  |  **Difficulty:** Easy  |  **Type:** Variation

Given: a valid run-length encoded string.

**Parent task (context):** Encode each maximal run as character followed by count.

**Your modified task:** Decode valid run-length encoding with multi-digit counts.

**Constraints:** Encoded text contains letter/count pairs; each count >=1; total decoded length <= 1000000

**Input format:** One valid encoded token.

**Sample input**

```text
a3b2c12
```

**Sample output**

```text
aaabbcccccccccccc
```

**Logic — three steps**

1. Read one run character followed by all consecutive digits.
2. Accumulate the multi-digit count as a decimal integer.
3. Repeat the run character count times; continue with the next letter.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s;
    cin >> s;
    for (int i = 0,n = s.size();i<n;) {
        char c = s[i++];
        int count = 0;
        while (i<n && isdigit((unsigned char)s[i])) count = count*10+s[i++]-'0';
        cout << string(count,c);
    }

    return 0;
}
```

---

### 234. P0110 — Space20

**Topic:** Strings & parsing  |  **Difficulty:** Easy  |  **Type:** Main

Given: a string.

**Your task:** Replace spaces with %20.

**Constraints:** 0 <= |s| <= 100000; printable ASCII

**Input format:** One text line s.

**Sample input**

```text
a b  c
```

**Sample output**

```text
a%20b%20%20c
```

**Logic — three steps**

1. Review each input character in order.
2. A literal space expands to the three-character sequence %20.
3. Every other character is copied unchanged.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s;
    getline(cin,s);
    for (char c:s) {
        if (c == ' ') cout << "%20";
        else cout << c;
    }

    return 0;
}
```

---

### 235. V0110 — Space20 — variation

**Topic:** Strings & parsing  |  **Difficulty:** Easy  |  **Type:** Variation

Given: a percent-encoded string.

**Parent task (context):** Replace spaces with %20.

**Your modified task:** Decode %20 tokens while leaving all other substrings unchanged.

**Constraints:** 0 <= |s| <= 100000; printable ASCII

**Input format:** One text line s.

**Sample input**

```text
a%20b%2F%20c
```

**Sample output**

```text
a b%2F c
```

**Logic — three steps**

1. At each position test for the exact three-character token %20.
2. If it matches, print a space and advance by three.
3. Otherwise print the current character and advance by one.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s;
    getline(cin,s);
    for (int i = 0,n = s.size();i<n;) {
        if (i+2<n && s.compare(i,3,"%20") == 0) {
            cout << " ";
            i += 3;
        } else cout << s[i++];
    }

    return 0;
}
```

---

### 236. P0111 — Search All Occurrences

**Topic:** Strings & parsing  |  **Difficulty:** Easy  |  **Type:** Main

Given: text s and nonempty pattern p.

**Your task:** Find overlapping occurrences of a pattern in text.

**Constraints:** 1 <= |s| <= 20000; 1 <= |t| <= 1000; non-whitespace ASCII

**Input format:** s t (t is pattern); output matching start indices.

**Sample input**

```text
aaaa aa
```

**Sample output**

```text
0 1 2
```

**Logic — three steps**

1. A pattern can start at any index where its full length fits.
2. Compare the pattern at every possible start, advancing by one even after a match.
3. Print each matching zero-based start to include overlaps.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s,t;
    cin >> s >> t;
    for (int i = 0;i+(int)t.size() <= (int)s.size();i++) if (s.compare(i,t.size(),t) == 0) cout << i << " ";

    return 0;
}
```

---

### 237. V0111 — Search All Occurrences — variation

**Topic:** Strings & parsing  |  **Difficulty:** Easy  |  **Type:** Variation

Given: text s and nonempty pattern p.

**Parent task (context):** Find overlapping occurrences of a pattern in text.

**Your modified task:** Count occurrences that do not overlap, selecting from left to right.

**Constraints:** 1 <= |s| <= 20000; 1 <= |t| <= 1000; non-whitespace ASCII

**Input format:** s t (t is pattern).

**Sample input**

```text
aaaaa aa
```

**Sample output**

```text
2
```

**Logic — three steps**

1. Scan candidate starting positions from left to right.
2. When the pattern matches, consume its entire length so no later match overlaps it.
3. Advance by one only on mismatches.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s,t;
    cin >> s >> t;
    int ans = 0;
    for (int i = 0;i+(int)t.size() <= (int)s.size();) {
        if (s.compare(i,t.size(),t) == 0) {
            ans++;
            i += t.size();
        } else i++;
    }
    cout << ans;

    return 0;
}
```

---

### 238. P0112 — Subsequence Check

**Topic:** Strings & parsing  |  **Difficulty:** Easy  |  **Type:** Main

Given: strings s and t.

**Your task:** Decide whether t is a subsequence of s.

**Constraints:** 1 <= |s|,|t| <= 100000; lowercase English letters

**Input format:** s t.

**Sample input**

```text
abcde ace
```

**Sample output**

```text
YES
```

**Logic — three steps**

1. A subsequence keeps order but may skip characters.
2. Maintain the next unmatched position in t while scanning s.
3. Advance it only when characters agree; success means every character of t matched.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s,t;
    cin >> s >> t;
    int j = 0;
    for (char c:s) if (j<(int)t.size() && c == t[j]) j++;
    cout << (j == (int)t.size()?"YES":"NO");

    return 0;
}
```

---

### 239. V0112 — Subsequence Check — variation

**Topic:** Strings & parsing  |  **Difficulty:** Easy  |  **Type:** Variation

Given: strings s and t.

**Parent task (context):** Decide whether t is a subsequence of s.

**Your modified task:** Find the shortest prefix of s containing t as a subsequence.

**Constraints:** 1 <= |s|,|t| <= 100000; lowercase English letters

**Input format:** s t; both nonempty.

**Sample input**

```text
abcadc adc
```

**Sample output**

```text
6
```

**Logic — three steps**

1. Greedily match each required character at its earliest unused position.
2. As soon as all of t is matched, the current prefix is the shortest possible.
3. Return its length, or -1 if matching never completes.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s,t;
    cin >> s >> t;
    int j = 0;
    for (int i = 0;i<(int)s.size();i++) {
        if (s[i] == t[j]) j++;
        if (j == (int)t.size()) {
            cout << i+1;
            return 0;
        }
    }
    cout << -1;

    return 0;
}
```

---

### 240. P0113 — String Tokenization

**Topic:** Strings & parsing  |  **Difficulty:** Easy  |  **Type:** Main

Given: a text line.

**Your task:** Split a line on whitespace.

**Constraints:** 0 <= |s| <= 100000; ASCII including tabs

**Input format:** One text line s.

**Sample input**

```text
  one   two three
```

**Sample output**

```text
one
two
three
```

**Logic — three steps**

1. Whitespace marks token boundaries.
2. A stringstream extraction skips repeated whitespace and reads one word.
3. Print every extracted token on its own line.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s;
    getline(cin,s);
    istringstream in(s);
    string word;
    while (in >> word) cout << word << "\n";

    return 0;
}
```

---

### 241. V0113 — String Tokenization — variation

**Topic:** Strings & parsing  |  **Difficulty:** Easy  |  **Type:** Variation

Given: a text line and delimiter.

**Parent task (context):** Split a line on whitespace.

**Your modified task:** Split on a given delimiter and preserve empty fields.

**Constraints:** 0 <= |s| <= 100000; delimiter is any printable ASCII character

**Input format:** First line s; second line exactly one delimiter character.

**Sample input**

```text
a,,b,
,
```

**Sample output**

```text
a
EMPTY
b
EMPTY
```

**Logic — three steps**

1. Scan from the previous delimiter to the next one.
2. Emit a field even if its length is zero.
3. Represent empty fields with EMPTY so leading/trailing separators remain observable.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s;
    getline(cin,s);
    char d;
    cin.get(d);
    int l = 0;
    for (int i = 0;i <= (int)s.size();i++) if (i == (int)s.size() || s[i] == d) {
        string t = s.substr(l,i-l);
        cout << (t.empty()?"EMPTY":t) << "\n";
        l = i+1;
    }

    return 0;
}
```

---

### 242. P0114 — String Key Sort

**Topic:** Strings & parsing  |  **Difficulty:** Easy  |  **Type:** Main

Given: n whitespace-delimited records and field position k.

**Your task:** Sort records on the kth whitespace-separated field numerically.

**Constraints:** 1 <= n <= 10000; 1 <= k <= 20; each record has >=k fields, length <=500; numeric key fits signed 64 bits

**Input format:** n k, then n full record lines; k is 1-based; ascending numeric order.

**Sample input**

```text
3 2
pear 12
apple 3
plum 12
```

**Sample output**

```text
apple 3
pear 12
plum 12
```

**Logic — three steps**

1. Extract the requested field from each record and convert it to its numeric value.
2. Keep the original full record together with its key.
3. Stable-sort using that numeric key, preserving earlier order on ties.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n,k;
    cin >> n >> k;
    cin.ignore(numeric_limits<streamsize>::max(),'\n');
    vector<pair<ll,string >> a;
    for (int i = 0;i<n;i++) {
        string line,field;
        getline(cin,line);
        istringstream ss(line);
        for (int j = 0;j<k;j++) ss >> field;
        a.push_back({stoll(field),line});
    }
    stable_sort(a.begin(),a.end(),[](auto &x,auto &y) {
        return x.first<y.first;
    });
    for (auto &x:a) cout << x.second << "\n";

    return 0;
}
```

---

### 243. V0114 — String Key Sort — variation

**Topic:** Strings & parsing  |  **Difficulty:** Easy  |  **Type:** Variation

Given: records and two field positions, types and sort directions.

**Parent task (context):** Sort records on the kth whitespace-separated field numerically.

**Your modified task:** Sort on two typed fields with independent ascending or descending order.

**Constraints:** 1 <= n <= 5000; 1 <= k1,k2 <= 20; every key exists; N keys fit signed 64 bits; records <=500 characters

**Input format:** n k1 type1 dir1 k2 type2 dir2, then n records. Type N=numeric, S=string; direction A=ascending, D=descending.

**Sample input**

```text
4 2 N D 1 S A
bob 8
ann 8
cal 6
dee 9
```

**Sample output**

```text
dee 9
ann 8
bob 8
cal 6
```

**Logic — three steps**

1. Each record needs two independently typed comparison keys.
2. Compare the first key; consult the second only when the first ties.
3. Use stable sort so records with both equal keys preserve their input order.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n,k1,k2;
    char t1,d1,t2,d2;
    cin >> n >> k1 >> t1 >> d1 >> k2 >> t2 >> d2;
    cin.ignore(numeric_limits<streamsize>::max(),'\n');
    struct Row {
        string line;
        vector<string> f;
    };
    vector<Row> a(n);
    for (auto &x:a) {
        getline(cin,x.line);
        istringstream ss(x.line);
        string w;
        while (ss >> w) x.f.push_back(w);
    }
    auto cmp = [](const string &a,const string &b,char t) {
        if (t == 'N') {
            ll x = stoll(a),y = stoll(b);
            return x<y?-1:x>y?1:0;
        }
        return a<b?-1:a>b?1:0;
    };
    stable_sort(a.begin(),a.end(),[&](auto &x,auto &y) {
        int v = cmp(x.f[k1-1],y.f[k1-1],t1);
        if (v) return d1 == 'A'?v<0:v>0;
        v = cmp(x.f[k2-1],y.f[k2-1],t2);
        return d2 == 'A'?v<0:v>0;
    });
    for (auto &x:a) cout << x.line << "\n";

    return 0;
}
```

---

### 244. P0115 — Sort Subsequences

**Topic:** Strings & parsing  |  **Difficulty:** Easy  |  **Type:** Main

Given: string s.

**Your task:** Generate nonempty subsequences sorted by length then lexicographically.

**Constraints:** 1 <= |s| <= 15; lowercase letters

**Input format:** One text line s.

**Sample input**

```text
aba
```

**Sample output**

```text
a
a
b
aa
ab
ba
aba
```

**Logic — three steps**

1. Each nonzero mask selects a nonempty index subsequence.
2. Generate the resulting strings, including duplicates from different masks.
3. Sort by length first and lexical order second.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s;
    cin >> s;
    int n = s.size();
    vector<string> a;
    for (int m = 1;m<(1 << n);m++) {
        string t;
        for (int i = 0;i<n;i++) if (m&(1 << i)) t += s[i];
        a.push_back(t);
    }
    sort(a.begin(),a.end(),[](auto &x,auto &y) {
        return x.size() != y.size()?x.size()<y.size():x<y;
    });
    for (auto &x:a) cout << x << "\n";

    return 0;
}
```

---

### 245. V0115 — Sort Subsequences — variation

**Topic:** Strings & parsing  |  **Difficulty:** Easy  |  **Type:** Variation

Given: string s.

**Parent task (context):** Generate nonempty subsequences sorted by length then lexicographically.

**Your modified task:** Print distinct subsequences in lexicographic order.

**Constraints:** 1 <= |s| <= 15; lowercase letters

**Input format:** One text line s.

**Sample input**

```text
aba
```

**Sample output**

```text
a
aa
ab
aba
b
ba
```

**Logic — three steps**

1. Generate every nonempty index subsequence using masks.
2. Insert results in a sorted set so repeated strings become one key.
3. Iterate the set to print lexical order.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s;
    cin >> s;
    int n = s.size();
    set<string> a;
    for (int m = 1;m<(1 << n);m++) {
        string t;
        for (int i = 0;i<n;i++) if (m&(1 << i)) t += s[i];
        a.insert(t);
    }
    for (auto &x:a) cout << x << "\n";

    return 0;
}
```

---

### 246. P0116 — Digital Clock

**Topic:** Strings & parsing  |  **Difficulty:** Easy  |  **Type:** Main

Given: nonnegative minutes since midnight.

**Your task:** Convert minutes since midnight to HH:MM.

**Constraints:** 0 <= n <= 10^18; wrap after midnight

**Input format:** One integer n.

**Sample input**

```text
545
```

**Sample output**

```text
09:05
```

**Logic — three steps**

1. A day has 1440 minutes, so reduce the elapsed value modulo 1440.
2. Integer division by 60 gives hours and remainder gives minutes.
3. Display each field with exactly two digits.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n;
    cin >> n;
    n %= 1440;
    cout << setfill('0') << setw(2) << n/60 << ":" << setw(2) << n%60;

    return 0;
}
```

---

### 247. V0116 — Digital Clock — variation

**Topic:** Strings & parsing  |  **Difficulty:** Easy  |  **Type:** Variation

Given: two valid clock times.

**Parent task (context):** Convert minutes since midnight to HH:MM.

**Your modified task:** Find the difference in minutes between two clock times allowing midnight wraparound.

**Constraints:** Both times are valid 24-hour HH:MM strings; equal times mean 0 minutes

**Input format:** start end.

**Sample input**

```text
23:50 00:10
```

**Sample output**

```text
20
```

**Logic — three steps**

1. Convert both HH:MM times to minute offsets from midnight.
2. Subtract the start from the end.
3. Add 1440 before taking modulo 1440 to support one midnight wrap.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string a,b;
    cin >> a >> b;
    auto mins = [](string s) {
        return stoi(s.substr(0,2))*60+stoi(s.substr(3,2));
    };
    cout << (mins(b)-mins(a)+1440)%1440;

    return 0;
}
```

---

### 248. P0117 — Biggest Number String

**Topic:** Strings & parsing  |  **Difficulty:** Easy  |  **Type:** Main

Given: list of nonnegative integers.

**Your task:** Concatenate nonnegative integers to maximize the resulting number.

**Constraints:** 1 <= n <= 10000; each input is an integer 0..10^9 without leading zeros

**Input format:** n, then n integers.

**Sample input**

```text
5
3 30 34 5 9
```

**Sample output**

```text
9534330
```

**Logic — three steps**

1. For two chunks x and y, compare the concatenations xy and yx.
2. Putting x first is better precisely when xy>yx.
3. Sort by that comparison and concatenate, collapsing the all-zero result to 0.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<string> a(n);
    for (auto &x:a) cin >> x;
    sort(a.begin(),a.end(),[](auto &x,auto &y) {
        return x+y>y+x;
    });
    if (a[0] == "0") {
        cout << 0;
        return 0;
    }
    for (auto &x:a) cout << x;

    return 0;
}
```

---

### 249. V0117 — Biggest Number String — variation

**Topic:** Strings & parsing  |  **Difficulty:** Easy  |  **Type:** Variation

Given: list of nonnegative integers.

**Parent task (context):** Concatenate nonnegative integers to maximize the resulting number.

**Your modified task:** Concatenate nonnegative integers to minimize the number while forbidding a leading zero when possible.

**Constraints:** 1 <= n <= 200; each integer 0..10^9 without leading zeros

**Input format:** n, then n integers; print 0 if all are zero.

**Sample input**

```text
4
0 1 10 2
```

**Sample output**

```text
10012
```

**Logic — three steps**

1. Sort chunks by xy<yx for the smallest unrestricted concatenation.
2. The first chunk must be nonzero if possible, so try every nonzero choice for it.
3. Append the remaining sorted chunks and retain the lexicographically smallest candidate.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<string> a(n);
    for (auto &x:a) cin >> x;
    sort(a.begin(),a.end(),[](auto &x,auto &y) {
        return x+y<y+x;
    });
    string best;
    for (int i = 0;i<n;i++) if (a[i] != "0") {
        string t = a[i];
        for (int j = 0;j<n;j++) if (i != j) t += a[j];
        if (best.empty() || t<best) best = t;
    }
    cout << (best.empty()?"0":best);

    return 0;
}
```

---

### 250. P0118 — Palindrome Break

**Topic:** Strings & parsing  |  **Difficulty:** Easy  |  **Type:** Main

Given: a lowercase palindrome.

**Your task:** Change one letter to obtain the smallest nonpalindrome from a palindrome.

**Constraints:** 1 <= |s| <= 100000; s is a lowercase palindrome

**Input format:** One text line s.

**Sample input**

```text
abccba
```

**Sample output**

```text
aaccba
```

**Logic — three steps**

1. Changing any noncentral position of a palindrome breaks it.
2. For the smallest result, lower the first non-a letter in the first half to a.
3. If all first-half letters are a, change the last letter to b; length one is impossible.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s;
    cin >> s;
    int n = s.size();
    if (n == 1) {
        cout << -1;
        return 0;
    }
    for (int i = 0;i<n/2;i++) if (s[i] != 'a') {
        s[i] = 'a';
        cout << s;
        return 0;
    }
    s.back() = 'b';
    cout << s;

    return 0;
}
```

---

### 251. V0118 — Palindrome Break — variation

**Topic:** Strings & parsing  |  **Difficulty:** Easy  |  **Type:** Variation

Given: a lowercase palindrome.

**Parent task (context):** Change one letter to obtain the smallest nonpalindrome from a palindrome.

**Your modified task:** Change one letter to obtain the lexicographically largest nonpalindrome.

**Constraints:** 1 <= |s| <= 100000; s is a lowercase palindrome

**Input format:** One text line s.

**Sample input**

```text
abccba
```

**Sample output**

```text
zbccba
```

**Logic — three steps**

1. For lexicographic maximum, increase the earliest non-z letter in the first half to z.
2. Any such noncentral change makes the string nonpalindromic.
3. If all first-half letters are z, reduce the last letter to y; length one is impossible.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s;
    cin >> s;
    int n = s.size();
    if (n == 1) {
        cout << -1;
        return 0;
    }
    for (int i = 0;i<n/2;i++) if (s[i] != 'z') {
        s[i] = 'z';
        cout << s;
        return 0;
    }
    s.back() = 'y';
    cout << s;

    return 0;
}
```

---

### 252. P0119 — String Normalisation

**Topic:** Strings & parsing  |  **Difficulty:** Medium  |  **Type:** Main

Given: a sentence.

**Your task:** Collapse whitespace and capitalize each word.

**Constraints:** 0 <= |s| <= 100000; English letters and ASCII whitespace

**Input format:** One text line s.

**Sample input**

```text
  hELLo   woRLD 
```

**Sample output**

```text
Hello World
```

**Logic — three steps**

1. Extract words using whitespace-delimited scanning.
2. Lowercase all letters in each word, then uppercase its first letter.
3. Join the transformed words with one space and no surrounding spaces.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s;
    getline(cin,s);
    istringstream in(s);
    string w;
    bool first = true;
    while (in >> w) {
        for (char &c:w) c = tolower((unsigned char)c);
        w[0] = toupper((unsigned char)w[0]);
        if (!first) cout << " ";
        cout << w;
        first = false;
    }

    return 0;
}
```

---

### 253. V0119 — String Normalisation — variation

**Topic:** Strings & parsing  |  **Difficulty:** Medium  |  **Type:** Variation

Given: a sentence.

**Parent task (context):** Collapse whitespace and capitalize each word.

**Your modified task:** Normalize punctuation-separated names to lowercase hyphen-separated words.

**Constraints:** 0 <= |s| <= 100000; printable ASCII; words are maximal English-letter runs

**Input format:** One text line s.

**Sample input**

```text
  Mary.JANE__Smith! 
```

**Sample output**

```text
mary-jane-smith
```

**Logic — three steps**

1. Treat every non-letter as a separator between names.
2. Emit a hyphen only when starting a later nonempty word.
3. Lowercase each emitted letter; repeated separators never create empty words.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s;
    getline(cin,s);
    bool in = false,printed = false;
    for (unsigned char c:s) {
        if (isalpha(c)) {
            if (!in && printed) cout << "-";
            cout << char(tolower(c));
            in = true;
            printed = true;
        } else in = false;
    }

    return 0;
}
```

---

### 254. P0120 — Word Reversal

**Topic:** Strings & parsing  |  **Difficulty:** Medium  |  **Type:** Main

Given: a sentence.

**Your task:** Reverse the order of words and normalize spaces.

**Constraints:** 0 <= |s| <= 100000; ASCII including whitespace

**Input format:** One text line s.

**Sample input**

```text
  one   two three
```

**Sample output**

```text
three two one
```

**Logic — three steps**

1. Extract words while ignoring repeated whitespace.
2. Reverse the vector of entire words, not their letters.
3. Print words separated by single spaces.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s;
    getline(cin,s);
    istringstream in(s);
    vector<string> a;
    string w;
    while (in >> w) a.push_back(w);
    reverse(a.begin(),a.end());
    for (int i = 0;i<(int)a.size();i++) {
        if (i) cout << " ";
        cout << a[i];
    }

    return 0;
}
```

---

### 255. V0120 — Word Reversal — variation

**Topic:** Strings & parsing  |  **Difficulty:** Medium  |  **Type:** Variation

Given: a sentence and nonnegative k.

**Parent task (context):** Reverse the order of words and normalize spaces.

**Your modified task:** Rotate the word sequence left by k positions.

**Constraints:** 0 <= |s| <= 100000; 0 <= k <= 10^18

**Input format:** First line k, second line s.

**Sample input**

```text
5
one two three
```

**Sample output**

```text
three one two
```

**Logic — three steps**

1. Read each word into a vector, ignoring separators.
2. Normalize k modulo the word count because a full rotation changes nothing.
3. Print from the new first position, wrapping around the vector.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll k;
    cin >> k;
    cin.ignore(numeric_limits<streamsize>::max(),'\n');
    string s;
    getline(cin,s);
    istringstream in(s);
    vector<string> a;
    string w;
    while (in >> w) a.push_back(w);
    int n = a.size();
    if (n == 0) return 0;
    k %= n;
    for (int i = 0;i<n;i++) {
        if (i) cout << " ";
        cout << a[(i+k)%n];
    }

    return 0;
}
```

---

### 256. P0121 — Longest Common Prefix

**Topic:** String algorithms  |  **Difficulty:** Medium  |  **Type:** Main

Given: list of strings.

**Your task:** Find the common prefix of a list of strings.

**Constraints:** 1 <= n <= 10000; 1 <= |a[i]| <= 1000; total length <= 200000; lowercase letters

**Input format:** n, then n words; print empty line if no common prefix.

**Sample input**

```text
3
flower flow flight
```

**Sample output**

```text
fl
```

**Logic — three steps**

1. Use the first string as a candidate prefix.
2. Shrink the candidate until every subsequent string starts with it.
3. No prefix can grow again after a restriction.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    string ans;
    cin >> ans;
    for (int i = 1;i<n;i++) {
        string t;
        cin >> t;
        int j = 0;
        while (j<(int)ans.size() && j<(int)t.size() && ans[j] == t[j]) j++;
        ans.resize(j);
    }
    cout << ans;

    return 0;
}
```

---

### 257. V0121 — Longest Common Prefix — variation

**Topic:** String algorithms  |  **Difficulty:** Medium  |  **Type:** Variation

Given: list of strings.

**Parent task (context):** Find the common prefix of a list of strings.

**Your modified task:** Find the longest common suffix of a list of strings.

**Constraints:** 1 <= n <= 10000; 1 <= |a[i]| <= 1000; total length <= 200000; lowercase letters

**Input format:** n, then n words; print empty line if no common suffix.

**Sample input**

```text
3
walking talking king
```

**Sample output**

```text
king
```

**Logic — three steps**

1. Suffix comparison is prefix comparison after reversal.
2. Reverse every string and maintain the longest common prefix.
3. Reverse the surviving prefix before printing.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    string ans;
    cin >> ans;
    reverse(ans.begin(),ans.end());
    for (int i = 1;i<n;i++) {
        string t;
        cin >> t;
        reverse(t.begin(),t.end());
        int j = 0;
        while (j<(int)ans.size() && j<(int)t.size() && ans[j] == t[j]) j++;
        ans.resize(j);
    }
    reverse(ans.begin(),ans.end());
    cout << ans;

    return 0;
}
```

---

### 258. P0122 — String Rotation

**Topic:** String algorithms  |  **Difficulty:** Medium  |  **Type:** Main

Given: two strings s and t.

**Your task:** Check whether t is a cyclic rotation of s.

**Constraints:** 1 <= |s|,|t| <= 5000; lowercase letters

**Input format:** s t.

**Sample input**

```text
abcde cdeab
```

**Sample output**

```text
YES
```

**Logic — three steps**

1. A left rotation consists of a suffix followed by a prefix.
2. Every rotation is a substring of s+s having the same length as s.
3. First require equal lengths, then search the doubled string.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s,t;
    cin >> s >> t;
    cout << (s.size() == t.size() && (s+s).find(t) != string::npos?"YES":"NO");

    return 0;
}
```

---

### 259. V0122 — String Rotation — variation

**Topic:** String algorithms  |  **Difficulty:** Medium  |  **Type:** Variation

Given: two strings s and t.

**Parent task (context):** Check whether t is a cyclic rotation of s.

**Your modified task:** Find the smallest nonnegative rotation distance from s to t.

**Constraints:** 1 <= |s|,|t| <= 5000; lowercase letters

**Input format:** s t; output the left rotation distance or -1.

**Sample input**

```text
abab baba
```

**Sample output**

```text
1
```

**Logic — three steps**

1. Every valid left rotation starts at an occurrence of t inside s+s.
2. The first match gives the smallest nonnegative left shift.
3. Reject unequal lengths or no occurrence.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s,t;
    cin >> s >> t;
    if (s.size() != t.size()) {
        cout << -1;
        return 0;
    }
    size_t p = (s+s).find(t);
    cout << (p == string::npos?-1:(ll)p);

    return 0;
}
```

---

### 260. P0123 — Isomorphic Strings

**Topic:** String algorithms  |  **Difficulty:** Medium  |  **Type:** Main

Given: two strings.

**Your task:** Check for a bijection between corresponding characters.

**Constraints:** 1 <= |s|,|t| <= 100000; lowercase English letters

**Input format:** s t.

**Sample input**

```text
egg add
```

**Sample output**

```text
YES
```

**Logic — three steps**

1. A bijection forbids one source character mapping to two targets or vice versa.
2. Store a mapping in both directions with -1 as unassigned.
3. Check consistency for every corresponding position.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s,t;
    cin >> s >> t;
    if (s.size() != t.size()) {
        cout << "NO";
        return 0;
    }
    int a[256],b[256];
    fill(a,a+256,-1);
    fill(b,b+256,-1);
    for (int i = 0;i<(int)s.size();i++) {
        unsigned char x = s[i],y = t[i];
        if ((a[x] != -1 && a[x] != y) || (b[y] != -1 && b[y] != x)) {
            cout << "NO";
            return 0;
        }
        a[x] = y;
        b[y] = x;
    }
    cout << "YES";

    return 0;
}
```

---

### 261. V0123 — Isomorphic Strings — variation

**Topic:** String algorithms  |  **Difficulty:** Medium  |  **Type:** Variation

Given: a pattern and a sequence of words.

**Parent task (context):** Check for a bijection between corresponding characters.

**Your modified task:** Check whether a word pattern matches a sequence of words bijectively.

**Constraints:** 1 <= n,|p| <= 10000; lowercase pattern; total word length <=200000

**Input format:** pattern n, then n words.

**Sample input**

```text
abba 4
dog cat cat dog
```

**Sample output**

```text
YES
```

**Logic — three steps**

1. The pattern must have one symbol per supplied word.
2. Map each symbol to its word and each word back to its symbol.
3. Reject if a previous mapping would be contradicted.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string p;
    int n;
    cin >> p >> n;
    vector<string> w(n);
    for (auto &s:w) cin >> s;
    if ((int)p.size() != n) {
        cout << "NO";
        return 0;
    }
    map<char,string> a;
    map<string,char> b;
    for (int i = 0;i<n;i++) {
        char c = p[i];
        if ((a.count(c) && a[c] != w[i]) || (b.count(w[i]) && b[w[i]] != c)) {
            cout << "NO";
            return 0;
        }
        a[c] = w[i];
        b[w[i]] = c;
    }
    cout << "YES";

    return 0;
}
```

---

### 262. P0124 — String Addition

**Topic:** String algorithms  |  **Difficulty:** Medium  |  **Type:** Main

Given: two nonnegative decimal strings.

**Your task:** Add two arbitrarily long nonnegative decimal strings.

**Constraints:** 1 <= |s|,|t| <= 100000; decimal digits; no leading zero except 0

**Input format:** s t.

**Sample input**

```text
999999 23
```

**Sample output**

```text
1000022
```

**Logic — three steps**

1. Process digits from right to left just like handwritten addition.
2. At each column, add the available two digits and previous carry.
3. Append sum%10, propagate sum/10, and reverse the result at the end.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s,t;
    cin >> s >> t;
    int i = (int)s.size()-1,j = (int)t.size()-1,c = 0;
    string ans;
    while (i >= 0 || j >= 0 || c) {
        int x = c;
        if (i >= 0) x += s[i--]-'0';
        if (j >= 0) x += t[j--]-'0';
        ans += char('0'+x%10);
        c = x/10;
    }
    reverse(ans.begin(),ans.end());
    cout << ans;

    return 0;
}
```

---

### 263. V0124 — String Addition — variation

**Topic:** String algorithms  |  **Difficulty:** Medium  |  **Type:** Variation

Given: two nonnegative decimal strings.

**Parent task (context):** Add two arbitrarily long nonnegative decimal strings.

**Your modified task:** Subtract the smaller decimal string from the larger.

**Constraints:** 1 <= |s|,|t| <= 100000; decimal digits; no leading zero except 0

**Input format:** s t; output |s-t|.

**Sample input**

```text
1000 999
```

**Sample output**

```text
1
```

**Logic — three steps**

1. Choose the larger number by length, then lexicographic comparison for equal lengths.
2. Subtract from the least significant digit, borrowing when a column becomes negative.
3. Remove leading zeros from the reversed result and reverse it.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s,t;
    cin >> s >> t;
    if (s.size()<t.size() || (s.size() == t.size() && s<t)) swap(s,t);
    int i = (int)s.size()-1,j = (int)t.size()-1,borrow = 0;
    string ans;
    while (i >= 0) {
        int x = s[i--]-'0'-borrow-(j >= 0?t[j--]-'0':0);
        borrow = (x<0);
        if (borrow) x += 10;
        ans += char('0'+x);
    }
    while (ans.size()>1 && ans.back() == '0') ans.pop_back();
    reverse(ans.begin(),ans.end());
    cout << ans;

    return 0;
}
```

---

### 264. P0125 — String Multiplication

**Topic:** String algorithms  |  **Difficulty:** Medium  |  **Type:** Main

Given: two nonnegative decimal strings.

**Your task:** Multiply two nonnegative decimal strings.

**Constraints:** 1 <= |s|,|t| <= 1000; decimal digits; no leading zeros except 0

**Input format:** s t.

**Sample input**

```text
123 45
```

**Sample output**

```text
5535
```

**Logic — three steps**

1. Each digit of one number contributes a product with each digit of the other.
2. Store partial products at the correct decimal place in a vector.
3. Propagate carries from least significant positions and skip leading zeros.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s,t;
    cin >> s >> t;
    int n = s.size(),m = t.size();
    vector<int> a(n+m);
    for (int i = n-1;i >= 0;i--) for (int j = m-1;j >= 0;j--) a[i+j+1] += (s[i]-'0')*(t[j]-'0');
    for (int i = n+m-1;i>0;i--) {
        a[i-1] += a[i]/10;
        a[i] %= 10;
    }
    int i = 0;
    while (i<n+m-1 && a[i] == 0) i++;
    for (;i<n+m;i++) cout << a[i];

    return 0;
}
```

---

### 265. V0125 — String Multiplication — variation

**Topic:** String algorithms  |  **Difficulty:** Medium  |  **Type:** Variation

Given: a decimal string and signed 32-bit integer.

**Parent task (context):** Multiply two nonnegative decimal strings.

**Your modified task:** Multiply a decimal string by a signed 32-bit integer.

**Constraints:** 1 <= |s| <= 100000; s is a nonnegative decimal string without leading zeros except 0; -2^31 <= k < 2^31

**Input format:** s k.

**Sample input**

```text
123456 -12
```

**Sample output**

```text
-1481472
```

**Logic — three steps**

1. Handle the sign separately and work with the absolute multiplier.
2. Multiply digit by digit from right to left, carrying the quotient each step.
3. Print the sign only when the result is nonzero.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s;
    ll k;
    cin >> s >> k;
    if (k == 0 || s == "0") {
        cout << 0;
        return 0;
    }
    if (k<0) {
        cout << "-";
        k = -k;
    }
    ll c = 0;
    string ans;
    for (int i = (int)s.size()-1;i >= 0;i--) {
        ll x = (s[i]-'0')*k+c;
        ans += char('0'+x%10);
        c = x/10;
    }
    while (c) {
        ans += char('0'+c%10);
        c /= 10;
    }
    reverse(ans.begin(),ans.end());
    cout << ans;

    return 0;
}
```

---

### 266. P0126 — Longest Palindromic Substring

**Topic:** String algorithms  |  **Difficulty:** Medium  |  **Type:** Main

Given: a string.

**Your task:** Return a longest contiguous palindrome.

**Constraints:** 1 <= |s| <= 5000; lowercase letters

**Input format:** One text line s.

**Sample input**

```text
babad
```

**Sample output**

```text
bab
```

**Logic — three steps**

1. Every palindrome has a center: either a character or a gap.
2. Expand around each center while symmetric characters match.
3. Track the longest span, breaking ties by its earliest start.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s;
    cin >> s;
    int n = s.size(),start = 0,best = 0;
    auto expand = [&](int l,int r) {
        while (l >= 0 && r<n && s[l] == s[r]) {
            int len = r-l+1;
            if (len>best || (len == best && l<start)) {
                best = len;
                start = l;
            }
            l--;
            r++;
        }
    };
    for (int i = 0;i<n;i++) {
        expand(i,i);
        expand(i,i+1);
    }
    cout << s.substr(start,best);

    return 0;
}
```

---

### 267. V0126 — Longest Palindromic Substring — variation

**Topic:** String algorithms  |  **Difficulty:** Medium  |  **Type:** Variation

Given: a string.

**Parent task (context):** Return a longest contiguous palindrome.

**Your modified task:** Count all palindromic substrings by index.

**Constraints:** 1 <= |s| <= 5000; lowercase letters

**Input format:** One text line s.

**Sample input**

```text
aaa
```

**Sample output**

```text
6
```

**Logic — three steps**

1. Each palindrome of odd or even length has one unique center.
2. Expand around each of those centers and count every successful radius.
3. The sum counts occurrences by index, including equal text at different positions.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s;
    cin >> s;
    int n = s.size();
    ll ans = 0;
    auto expand = [&](int l,int r) {
        while (l >= 0 && r<n && s[l] == s[r]) {
            ans++;
            l--;
            r++;
        }
    };
    for (int i = 0;i<n;i++) {
        expand(i,i);
        expand(i,i+1);
    }
    cout << ans;

    return 0;
}
```

---

### 268. P0127 — Palindrome Permutation

**Topic:** String algorithms  |  **Difficulty:** Medium  |  **Type:** Main

Given: a string.

**Your task:** Decide whether a permutation can be palindromic.

**Constraints:** 1 <= |s| <= 100000; lowercase letters

**Input format:** One text line s.

**Sample input**

```text
carrace
```

**Sample output**

```text
YES
```

**Logic — three steps**

1. Every mirrored letter pair needs two occurrences.
2. At most one character can occupy an unpaired center.
3. Count letters with odd frequency and accept if at most one exists.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s;
    cin >> s;
    int f[26] = {};
    for (char c:s) f[c-'a']++;
    int odd = 0;
    for (int x:f) odd += x%2;
    cout << (odd <= 1?"YES":"NO");

    return 0;
}
```

---

### 269. V0127 — Palindrome Permutation — variation

**Topic:** String algorithms  |  **Difficulty:** Medium  |  **Type:** Variation

Given: a string.

**Parent task (context):** Decide whether a permutation can be palindromic.

**Your modified task:** Construct the lexicographically smallest palindromic arrangement or report impossible.

**Constraints:** 1 <= |s| <= 100000; lowercase letters

**Input format:** One text line s.

**Sample input**

```text
aabbc
```

**Sample output**

```text
abcba
```

**Logic — three steps**

1. If more than one letter occurs an odd number of times, no palindrome can use all letters.
2. Build the smallest first half from half the count of every letter, in sorted order.
3. Place the sole odd letter in the center and mirror the first half.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s;
    cin >> s;
    int f[26] = {};
    for (char c:s) f[c-'a']++;
    string half,mid;
    for (int i = 0;i<26;i++) {
        half += string(f[i]/2,'a'+i);
        if (f[i]%2) mid += char('a'+i);
    }
    if (mid.size()>1) {
        cout << -1;
        return 0;
    }
    string t = half;
    reverse(t.begin(),t.end());
    cout << half << mid << t;

    return 0;
}
```

---

### 270. P0128 — Common Characters

**Topic:** String algorithms  |  **Difficulty:** Hard  |  **Type:** Main

Given: two lowercase strings.

**Your task:** Print the multiset intersection of two strings.

**Constraints:** 1 <= |s|,|t| <= 100000; lowercase English letters

**Input format:** s t; output common characters sorted, with multiplicity.

**Sample input**

```text
aabcc abbbc
```

**Sample output**

```text
abc
```

**Logic — three steps**

1. For each letter, only as many copies as appear in both strings can be shared.
2. Count occurrences in the two strings independently.
3. Print the minimum count of each letter, in alphabetical order.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s,t;
    cin >> s >> t;
    int a[26] = {},b[26] = {};
    for (char c:s) a[c-'a']++;
    for (char c:t) b[c-'a']++;
    for (int i = 0;i<26;i++) cout << string(min(a[i],b[i]),'a'+i);

    return 0;
}
```

---

### 271. V0128 — Common Characters — variation

**Topic:** String algorithms  |  **Difficulty:** Expert  |  **Type:** Variation

Given: list of lowercase strings.

**Parent task (context):** Print the multiset intersection of two strings.

**Your modified task:** Return the multiset intersection of an arbitrary list of lowercase strings.

**Constraints:** 1 <= n <= 10000; 1 <= |a[i]| <= 1000; total length <= 200000; lowercase letters

**Input format:** n, then n words; print sorted common characters.

**Sample input**

```text
3
bella label roller
```

**Sample output**

```text
ell
```

**Logic — three steps**

1. For each letter, the intersection count is the smallest frequency over all strings.
2. Compute each string frequency array and update global minima.
3. Print each letter according to its final minimum.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    int f[26];
    fill(f,f+26,INT_MAX);
    while (n--) {
        string s;
        cin >> s;
        int cur[26] = {};
        for (char c:s) cur[c-'a']++;
        for (int i = 0;i<26;i++) f[i] = min(f[i],cur[i]);
    }
    for (int i = 0;i<26;i++) cout << string(f[i],'a'+i);

    return 0;
}
```

---

### 272. P0129 — Group Anagrams

**Topic:** String algorithms  |  **Difficulty:** Hard  |  **Type:** Main

Given: list of strings.

**Your task:** Group strings with identical character multiplicities.

**Constraints:** 1 <= n <= 10000; 1 <= |a[i]| <= 1000; total length <= 200000; lowercase letters

**Input format:** n, then n words. Sort groups by their canonical sorted-letter key.

**Sample input**

```text
6
eat tea tan ate nat bat
```

**Sample output**

```text
bat
ate eat tea
nat tan
```

**Logic — three steps**

1. Sorting a word gives a canonical representation of its multiset of letters.
2. Use that key to collect equivalent words in a map.
3. Print groups by sorted key and sort words within each group for deterministic output.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<string> a(n);
    for (auto &x:a) cin >> x;
    map<string,vector<string >> groups;
    for (auto &s:a) {
        string key = s;
        sort(key.begin(),key.end());
        groups[key].push_back(s);
    }
    for (auto &[key,g]:groups) {
        sort(g.begin(),g.end());
        for (auto &s:g) cout << s << " ";
        cout << "\n";
    }

    return 0;
}
```

---

### 273. V0129 — Group Anagrams — variation

**Topic:** String algorithms  |  **Difficulty:** Hard  |  **Type:** Variation

Given: list of strings.

**Parent task (context):** Group strings with identical character multiplicities.

**Your modified task:** Group strings equivalent under cyclic alphabet shifts.

**Constraints:** 1 <= n <= 10000; 1 <= |a[i]| <= 1000; total length <= 200000; lowercase letters

**Input format:** n, then n words; one group per normalized key in ascending key order.

**Sample input**

```text
5
abc bcd ace xyz bdf
```

**Sample output**

```text
abc bcd xyz
ace bdf
```

**Logic — three steps**

1. A global alphabet shift changes all letters by the same amount modulo 26.
2. Normalize each word by subtracting its first letter from every letter modulo 26.
3. Equal normalized strings mean one shift transforms one word into the other.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<string> a(n);
    for (auto &x:a) cin >> x;
    map<string,vector<string >> groups;
    for (auto &s:a) {
        string key = s;
        for (char &c:key) c = 'a'+(c-s[0]+26)%26;
        groups[key].push_back(s);
    }
    for (auto &[key,g]:groups) {
        sort(g.begin(),g.end());
        for (auto &s:g) cout << s << " ";
        cout << "\n";
    }

    return 0;
}
```

---

### 274. P0130 — Sort Characters by Frequency

**Topic:** String algorithms  |  **Difficulty:** Hard  |  **Type:** Main

Given: a string.

**Your task:** Rearrange characters by descending frequency and ascending character.

**Constraints:** 1 <= |s| <= 100000; lowercase letters

**Input format:** One text line s.

**Sample input**

```text
tree
```

**Sample output**

```text
eert
```

**Logic — three steps**

1. Count occurrences for each character.
2. Sort distinct characters by frequency descending and character ascending.
3. Repeat each character exactly its counted number of times.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s;
    cin >> s;
    map<char,int> f;
    for (char c:s) f[c]++;
    vector<char> a;
    for (auto [c,n]:f) a.push_back(c);
    sort(a.begin(),a.end(),[&](char x,char y) {
        return f[x] != f[y]?f[x]>f[y]:x<y;
    });
    for (char c:a) cout << string(f[c],c);

    return 0;
}
```

---

### 275. V0130 — Sort Characters by Frequency — variation

**Topic:** String algorithms  |  **Difficulty:** Hard  |  **Type:** Variation

Given: a string.

**Parent task (context):** Rearrange characters by descending frequency and ascending character.

**Your modified task:** For each distinct frequency, list its characters alphabetically.

**Constraints:** 1 <= |s| <= 100000; lowercase letters

**Input format:** One text line s.

**Sample input**

```text
mississippi
```

**Sample output**

```text
4 is
2 p
1 m
```

**Logic — three steps**

1. Count character occurrences.
2. Group characters by their frequency rather than sorting the full string.
3. Print frequencies in descending order and their letters alphabetically.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s;
    cin >> s;
    map<char,int> f;
    for (char c:s) f[c]++;
    map<int,string,greater<int >> groups;
    for (auto [c,n]:f) groups[n] += c;
    for (auto &[n,t]:groups) cout << n << " " << t << "\n";

    return 0;
}
```

---


---

## Hashing and sorting

### 276. P0131 — Array Intersection

**Topic:** Hashing & frequency maps  |  **Difficulty:** Medium  |  **Type:** Main

Given: two integer arrays.

**Your task:** Print distinct common integers between two arrays.

**Constraints:** 1 <= n,m <= 200000; |values| <= 10^9

**Input format:** n m, then n integers of A and m integers of B.

**Sample input**

```text
4 4
3 1 2 2
2 2 4 3
```

**Sample output**

```text
2 3
```

**Logic — three steps**

1. The task asks for distinct values, so duplicate indices do not matter.
2. Convert each array to a sorted set.
3. Print values from the first set that also occur in the second.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n,m;
    cin >> n >> m;
    vector<ll> a(n),b(m);
    for (ll &x:a) cin >> x;
    for (ll &x:b) cin >> x;
    set<ll> x(a.begin(),a.end()),y(b.begin(),b.end());
    for (ll v:x) if (y.count(v)) cout << v << " ";

    return 0;
}
```

---

### 277. V0131 — Array Intersection — variation

**Topic:** Hashing & frequency maps  |  **Difficulty:** Medium  |  **Type:** Variation

Given: two integer arrays.

**Parent task (context):** Print distinct common integers between two arrays.

**Your modified task:** Print their multiset intersection with duplicate multiplicities.

**Constraints:** 1 <= n,m <= 200000; |values| <= 10^9

**Input format:** n m, then n integers of A and m integers of B.

**Sample input**

```text
4 4
3 1 2 2
2 2 4 3
```

**Sample output**

```text
2 2 3
```

**Logic — three steps**

1. For each value, preserve the minimum of its two multiplicities.
2. Count frequencies of each array in maps.
3. Visit sorted keys and print a value the minimum number of times.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n,m;
    cin >> n >> m;
    vector<ll> a(n),b(m);
    for (ll &x:a) cin >> x;
    for (ll &x:b) cin >> x;
    map<ll,int> x,y;
    for (ll v:a) x[v]++;
    for (ll v:b) y[v]++;
    for (auto [v,c]:x) for (int j = 0;j<min(c,y[v]);j++) cout << v << " ";

    return 0;
}
```

---

### 278. P0132 — Array Union

**Topic:** Hashing & frequency maps  |  **Difficulty:** Medium  |  **Type:** Main

Given: two integer arrays.

**Your task:** Print all distinct values across two arrays.

**Constraints:** 1 <= n,m <= 200000; |values| <= 10^9

**Input format:** n m, then n integers of A and m integers of B.

**Sample input**

```text
4 3
3 1 2 2
2 4 3
```

**Sample output**

```text
1 2 3 4
```

**Logic — three steps**

1. The union includes a value if it appears in either input.
2. Insert every value into one set to remove duplicates.
3. Iterating a sorted set prints the union in increasing order.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n,m;
    cin >> n >> m;
    vector<ll> a(n),b(m);
    for (ll &x:a) cin >> x;
    for (ll &x:b) cin >> x;
    set<ll> s(a.begin(),a.end());
    s.insert(b.begin(),b.end());
    for (ll x:s) cout << x << " ";

    return 0;
}
```

---

### 279. V0132 — Array Union — variation

**Topic:** Hashing & frequency maps  |  **Difficulty:** Medium  |  **Type:** Variation

Given: two integer arrays.

**Parent task (context):** Print all distinct values across two arrays.

**Your modified task:** Print the symmetric difference of two sets of integers.

**Constraints:** 1 <= n,m <= 200000; |values| <= 10^9

**Input format:** n m, then n integers of A and m integers of B.

**Sample input**

```text
4 3
3 1 2 2
2 4 3
```

**Sample output**

```text
1 4
```

**Logic — three steps**

1. Symmetric difference means membership in exactly one set.
2. Build distinct membership sets for both arrays.
3. Collect keys missing from the other set and print them sorted.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n,m;
    cin >> n >> m;
    vector<ll> a(n),b(m);
    for (ll &x:a) cin >> x;
    for (ll &x:b) cin >> x;
    set<ll> x(a.begin(),a.end()),y(b.begin(),b.end()),ans;
    for (ll v:x) if (!y.count(v)) ans.insert(v);
    for (ll v:y) if (!x.count(v)) ans.insert(v);
    for (ll v:ans) cout << v << " ";

    return 0;
}
```

---

### 280. P0133 — Contains Duplicate

**Topic:** Hashing & frequency maps  |  **Difficulty:** Medium  |  **Type:** Main

Given: integer array a.

**Your task:** Determine whether any array value repeats.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
5
1 2 3 2 4
```

**Sample output**

```text
YES
```

**Logic — three steps**

1. The first encounter of a value inserts it into a set.
2. If insertion fails, some earlier index has the same value.
3. Return YES on that event or NO after the full scan.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    unordered_set<ll> seen;
    for (ll x:a) if (!seen.insert(x).second) {
        cout << "YES";
        return 0;
    }
    cout << "NO";

    return 0;
}
```

---

### 281. V0133 — Contains Duplicate — variation

**Topic:** Hashing & frequency maps  |  **Difficulty:** Medium  |  **Type:** Variation

Given: integer array a and nonnegative distance k.

**Parent task (context):** Determine whether any array value repeats.

**Your modified task:** Determine whether equal values occur within k indices.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; 0 <= k <= 200000

**Input format:** n k, then n integers.

**Sample input**

```text
5 2
1 2 3 1 2
```

**Sample output**

```text
NO
```

**Logic — three steps**

1. Keep the latest index at which each value occurred.
2. A previous equal index is close enough when i-last[x]<=k.
3. Update the latest index after checking it.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    unordered_map<ll,int> last;
    for (int i = 0;i<n;i++) {
        auto it = last.find(a[i]);
        if (it != last.end() && i-it->second <= k) {
            cout << "YES";
            return 0;
        }
        last[a[i]] = i;
    }
    cout << "NO";

    return 0;
}
```

---

### 282. P0134 — Single Number

**Topic:** Hashing & frequency maps  |  **Difficulty:** Medium  |  **Type:** Main

Given: integer array with exactly one singleton and all others twice.

**Your task:** Find the unique integer when every other integer occurs twice.

**Constraints:** 1 <= n <= 200000; 0 <= a[i] <= 10^9; exactly one value occurs once and every other value twice

**Input format:** n, then n integers a[i].

**Sample input**

```text
5
4 1 2 1 2
```

**Sample output**

```text
4
```

**Logic — three steps**

1. XOR of equal values is zero, and XOR with zero changes nothing.
2. XOR is associative and commutative, so all paired elements cancel.
3. The singleton is the XOR of the entire array.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    ll ans = 0;
    for (ll x:a) ans^=x;
    cout << ans;

    return 0;
}
```

---

### 283. V0134 — Single Number — variation

**Topic:** Hashing & frequency maps  |  **Difficulty:** Medium  |  **Type:** Variation

Given: integer array with two singletons and all others twice.

**Parent task (context):** Find the unique integer when every other integer occurs twice.

**Your modified task:** Find two unique integers when all others occur twice.

**Constraints:** 2 <= n <= 200000; 0 <= a[i] <= 10^9; exactly two distinct singletons, other values twice

**Input format:** n, then n integers a[i].

**Sample input**

```text
6
1 2 1 3 2 5
```

**Sample output**

```text
3 5
```

**Logic — three steps**

1. XOR of all elements leaves the XOR of the two singletons.
2. Find a set bit where they differ and split all elements by that bit.
3. XOR each group separately; paired elements cancel within their group.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    ll x = 0;
    for (ll v:a) x^=v;
    ll bit = x&-x,p = 0,q = 0;
    for (ll v:a) {
        if (v&bit) p^=v;
        else q^=v;
    }
    if (p>q) swap(p,q);
    cout << p << " " << q;

    return 0;
}
```

---

### 284. P0135 — Majority Element

**Topic:** Hashing & frequency maps  |  **Difficulty:** Medium  |  **Type:** Main

Given: integer array a.

**Your task:** Find a value appearing more than n/2 times, if one exists.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
7
2 2 1 2 3 2 2
```

**Sample output**

```text
2
```

**Logic — three steps**

1. A majority can survive cancellation with differing elements.
2. Boyer-Moore voting finds a possible majority in one pass.
3. Verify its real frequency since a majority is not guaranteed.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    ll candidate = 0;
    int votes = 0;
    for (ll x:a) {
        if (votes == 0) candidate = x;
        votes += (x == candidate?1:-1);
    }
    cout << (count(a.begin(),a.end(),candidate)>n/2?candidate:-1);

    return 0;
}
```

---

### 285. V0135 — Majority Element — variation

**Topic:** Hashing & frequency maps  |  **Difficulty:** Medium  |  **Type:** Variation

Given: integer array a.

**Parent task (context):** Find a value appearing more than n/2 times, if one exists.

**Your modified task:** Find all values occurring more than n/3 times.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
8
1 2 1 2 1 2 3 4
```

**Sample output**

```text
1 2
```

**Logic — three steps**

1. Count each value in a frequency map.
2. More than n/3 means strictly greater than floor(n/3).
3. Print all qualifying values in increasing order; at most two can qualify.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    map<ll,int> f;
    for (ll x:a) f[x]++;
    for (auto [x,c]:f) if (c>n/3) cout << x << " ";

    return 0;
}
```

---

### 286. P0136 — Mode After Deletion

**Topic:** Hashing & frequency maps  |  **Difficulty:** Medium  |  **Type:** Main

Given: nonempty integer array a.

**Your task:** Find the highest achievable frequency after removing exactly one element.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
5
2 2 2 1 3
```

**Sample output**

```text
3
```

**Logic — three steps**

1. No deletion can create a higher frequency than the original maximum.
2. If a different value exists, remove it and preserve the largest group.
3. If all values are equal, the maximum becomes n-1.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    unordered_map<ll,int> f;
    int best = 0;
    for (ll x:a) best = max(best,++f[x]);
    cout << min(best,n-1);

    return 0;
}
```

---

### 287. V0136 — Mode After Deletion — variation

**Topic:** Hashing & frequency maps  |  **Difficulty:** Medium  |  **Type:** Variation

Given: nonempty integer array a.

**Parent task (context):** Find the highest achievable frequency after removing exactly one element.

**Your modified task:** Find the minimum deletions required so all remaining values are equal.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
5
1 2 2 2 3
```

**Sample output**

```text
2
```

**Logic — three steps**

1. To keep only one value while deleting as few as possible, keep its entire group.
2. Choose the group with maximum frequency.
3. Remove all other n-best elements.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    unordered_map<ll,int> f;
    int best = 0;
    for (ll x:a) best = max(best,++f[x]);
    cout << n-best;

    return 0;
}
```

---

### 288. P0137 — Longest Consecutive Sequence

**Topic:** Hashing & frequency maps  |  **Difficulty:** Medium  |  **Type:** Main

Given: unordered integer array a.

**Your task:** Find longest run of consecutive integer values in an unordered array.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
6
100 4 200 1 3 2
```

**Sample output**

```text
4
```

**Logic — three steps**

1. Only begin a consecutive run at a value x whose predecessor x-1 is absent.
2. Extend from that start while consecutive values exist in a set.
3. Track the maximum run length; no index contiguity is needed.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    unordered_set<ll> s(a.begin(),a.end());
    int best = 0;
    for (ll x:s) if (!s.count(x-1)) {
        ll y = x;
        while (s.count(y)) y++;
        best = max(best,(int)(y-x));
    }
    cout << best;

    return 0;
}
```

---

### 289. V0137 — Longest Consecutive Sequence — variation

**Topic:** Hashing & frequency maps  |  **Difficulty:** Medium  |  **Type:** Variation

Given: unordered integer array a.

**Parent task (context):** Find longest run of consecutive integer values in an unordered array.

**Your modified task:** Return the smallest starting value among longest runs.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
6
8 9 10 1 2 3
```

**Sample output**

```text
1
```

**Logic — three steps**

1. Locate each run start by the absence of its predecessor.
2. Measure the run by walking consecutive set members.
3. Prefer longer runs, then smaller starts when lengths tie.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    unordered_set<ll> s(a.begin(),a.end());
    int best = 0;
    ll start = LLONG_MAX;
    for (ll x:s) if (!s.count(x-1)) {
        ll y = x;
        while (s.count(y)) y++;
        int len = y-x;
        if (len>best || (len == best && x<start)) {
            best = len;
            start = x;
        }
    }
    cout << start;

    return 0;
}
```

---

### 290. P0138 — Common Elements in Three Arrays

**Topic:** Hashing & frequency maps  |  **Difficulty:** Medium  |  **Type:** Main

Given: three sorted arrays.

**Your task:** Find distinct values shared by three sorted arrays.

**Constraints:** 1 <= n,m,k <= 200000; |values| <= 10^9; each array is sorted nondecreasing

**Input format:** n m k, then the three arrays.

**Sample input**

```text
4 3 4
1 2 2 5
2 3 5
2 2 4 5
```

**Sample output**

```text
2 5
```

**Logic — three steps**

1. Each array contributes membership, not occurrence count.
2. Build distinct sets for the second and third arrays.
3. Check first-array values in sorted order and print each shared value once.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n,m,k;
    cin >> n >> m >> k;
    set<ll> a,b,c;
    for (int i = 0;i<n;i++) {
        ll x;
        cin >> x;
        a.insert(x);
    }
    for (int i = 0;i<m;i++) {
        ll x;
        cin >> x;
        b.insert(x);
    }
    for (int i = 0;i<k;i++) {
        ll x;
        cin >> x;
        c.insert(x);
    }
    for (ll x:a) if (b.count(x) && c.count(x)) cout << x << " ";

    return 0;
}
```

---

### 291. V0138 — Common Elements in Three Arrays — variation

**Topic:** Hashing & frequency maps  |  **Difficulty:** Medium  |  **Type:** Variation

Given: k integer arrays.

**Parent task (context):** Find distinct values shared by three sorted arrays.

**Your modified task:** Find values appearing in at least two out of k arrays.

**Constraints:** 2 <= k <= 10000; each array length >=1; total length <=200000; |values| <=10^9

**Input format:** k, then for each array its length followed by its elements.

**Sample input**

```text
3
4 1 1 2 5
3 2 4 5
3 4 4 8
```

**Sample output**

```text
2 4 5
```

**Logic — three steps**

1. Count in how many different arrays a value occurs.
2. Deduplicate within each array before incrementing the global count.
3. Print keys with count at least two in increasing order.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int k;
    cin >> k;
    map<ll,int> f;
    while (k--) {
        int n;
        cin >> n;
        unordered_set<ll> s;
        while (n--) {
            ll x;
            cin >> x;
            s.insert(x);
        }
        for (ll x:s) f[x]++;
    }
    for (auto [x,c]:f) if (c >= 2) cout << x << " ";

    return 0;
}
```

---

### 292. P0139 — Frequency Equality

**Topic:** Hashing & frequency maps  |  **Difficulty:** Medium  |  **Type:** Main

Given: two integer arrays.

**Your task:** Decide if two arrays contain identical multisets.

**Constraints:** 1 <= n,m <= 200000; |values| <= 10^9

**Input format:** n m, then n integers of A and m integers of B.

**Sample input**

```text
4 4
1 3 2 1
2 1 1 3
```

**Sample output**

```text
YES
```

**Logic — three steps**

1. Two multisets are equal if their value multiplicities match.
2. Add counts from A and subtract counts from B.
3. Every resulting difference must equal zero.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n,m;
    cin >> n >> m;
    vector<ll> a(n),b(m);
    for (ll &x:a) cin >> x;
    for (ll &x:b) cin >> x;
    map<ll,int> f;
    for (ll x:a) f[x]++;
    for (ll x:b) f[x]--;
    for (auto [x,c]:f) if (c != 0) {
        cout << "NO";
        return 0;
    }
    cout << "YES";

    return 0;
}
```

---

### 293. V0139 — Frequency Equality — variation

**Topic:** Hashing & frequency maps  |  **Difficulty:** Medium  |  **Type:** Variation

Given: two equal-length arrays.

**Parent task (context):** Decide if two arrays contain identical multisets.

**Your modified task:** Compute the minimum replacements needed to make equal-length multisets identical.

**Constraints:** 1 <= n,m <= 200000; |values| <= 10^9; n=m

**Input format:** n m, then n integers of A and m integers of B.

**Sample input**

```text
4 4
1 3 2 1
2 4 4 3
```

**Sample output**

```text
2
```

**Logic — three steps**

1. Match as many equal values between the arrays as possible.
2. For each value, the positive surplus indicates copies needing replacement.
3. Equal lengths guarantee every surplus can fill a deficit, so sum the positive surpluses.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n,m;
    cin >> n >> m;
    vector<ll> a(n),b(m);
    for (ll &x:a) cin >> x;
    for (ll &x:b) cin >> x;
    map<ll,int> f;
    for (ll x:a) f[x]++;
    for (ll x:b) f[x]--;
    ll ans = 0;
    for (auto [x,c]:f) ans += max(0,c);
    cout << ans;

    return 0;
}
```

---

### 294. P0140 — Pairs with Difference K

**Topic:** Hashing & frequency maps  |  **Difficulty:** Medium  |  **Type:** Main

Given: integer array a and nonnegative k.

**Your task:** Count all pairs of distinct indices with absolute difference k efficiently.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; 0 <= k <= 2*10^9

**Input format:** n k, then n integers.

**Sample input**

```text
4 0
1 1 1 2
```

**Sample output**

```text
3
```

**Logic — three steps**

1. For the current x, earlier partners must be x-k or x+k.
2. Count each earlier occurrence via a hash map.
3. Avoid adding the same complement twice when k=0.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    unordered_map<ll,ll> f;
    ll ans = 0;
    for (ll x:a) {
        ans += f[x-k];
        if (k) ans += f[x+k];
        f[x]++;
    }
    cout << ans;

    return 0;
}
```

---

### 295. V0140 — Pairs with Difference K — variation

**Topic:** Hashing & frequency maps  |  **Difficulty:** Medium  |  **Type:** Variation

Given: integer array a and nonnegative k.

**Parent task (context):** Count all pairs of distinct indices with absolute difference k efficiently.

**Your modified task:** Count unique value pairs rather than index pairs.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; 0 <= k <= 2*10^9

**Input format:** n k, then n integers.

**Sample input**

```text
6 2
1 1 3 3 5 5
```

**Sample output**

```text
2
```

**Logic — three steps**

1. Distinct value pairs differ from counting every pair of indices.
2. When k>0, count each value x once if x+k exists.
3. When k=0, count values with at least two occurrences.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    unordered_map<ll,int> f;
    for (ll x:a) f[x]++;
    ll ans = 0;
    for (auto [x,c]:f) ans += (k == 0?c >= 2:f.count(x+k) != 0);
    cout << ans;

    return 0;
}
```

---

### 296. P0141 — Pairs with Product K

**Topic:** Hashing & frequency maps  |  **Difficulty:** Medium  |  **Type:** Main

Given: integer array a and target.

**Your task:** Count pairs of distinct indices whose product is a given target.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; |k| <= 10^18

**Input format:** n k, then n integers.

**Sample input**

```text
5 0
0 2 0 3 4
```

**Sample output**

```text
7
```

**Logic — three steps**

1. A zero can pair with any earlier element if the target is zero.
2. For nonzero x, check divisibility before looking up k/x.
3. Store frequencies of earlier values and count only distinct indices.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    unordered_map<ll,ll> f;
    ll ans = 0;
    for (int i = 0;i<n;i++) {
        ll x = a[i];
        if (x == 0) {
            if (k == 0) ans += i;
        } else if (k%x == 0) ans += f[k/x];
        f[x]++;
    }
    cout << ans;

    return 0;
}
```

---

### 297. V0141 — Pairs with Product K — variation

**Topic:** Hashing & frequency maps  |  **Difficulty:** Medium  |  **Type:** Variation

Given: integer array a and target.

**Parent task (context):** Count pairs of distinct indices whose product is a given target.

**Your modified task:** Find any index pair with product target, including zero cases.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; |k| <= 10^18

**Input format:** n k, then n integers; any valid zero-based i<j, or -1 -1.

**Sample input**

```text
5 6
-2 3 5 -3 2
```

**Sample output**

```text
0 3
```

**Logic — three steps**

1. A nonzero current value needs an integral complement k/x.
2. For current zero with target zero, any earlier index works.
3. Store earlier indices and return immediately upon finding a valid partner.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    unordered_map<ll,int> pos;
    for (int j = 0;j<n;j++) {
        ll x = a[j];
        if (x == 0) {
            if (k == 0 && j>0) {
                cout << 0 << " " << j;
                return 0;
            }
        } else if (k%x == 0) {
            auto it = pos.find(k/x);
            if (it != pos.end()) {
                cout << it->second << " " << j;
                return 0;
            }
        }
        pos.emplace(x,j);
    }
    cout << "-1 -1";

    return 0;
}
```

---

### 298. P0142 — Pair Sum Closest

**Topic:** Hashing & frequency maps  |  **Difficulty:** Medium  |  **Type:** Main

Given: integer array a of length at least two and target.

**Your task:** Find two distinct elements whose sum is closest to target.

**Constraints:** 2 <= n <= 200000; |a[i]| <= 10^9; |k| <= 2*10^9

**Input format:** n k, then n integers; output any optimal pair of values in nondecreasing order.

**Sample input**

```text
5 10
1 4 6 8 12
```

**Sample output**

```text
4 6
```

**Logic — three steps**

1. Sort the array so pair sums move monotonically with either pointer.
2. Start at both ends and record the smallest error so far.
3. Move the pointer that brings the sum closer to target; an exact sum finishes the search.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    sort(a.begin(),a.end());
    int l = 0,r = n-1;
    ll best = LLONG_MAX,x = 0,y = 0;
    while (l<r) {
        ll s = a[l]+a[r],e = abs(s-k);
        if (e<best) {
            best = e;
            x = a[l];
            y = a[r];
        }
        if (s == k) break;
        if (s<k) l++;
        else r--;
    }
    cout << x << " " << y;

    return 0;
}
```

---

### 299. V0142 — Pair Sum Closest — variation

**Topic:** Hashing & frequency maps  |  **Difficulty:** Medium  |  **Type:** Variation

Given: integer array a of length at least two and target.

**Parent task (context):** Find two distinct elements whose sum is closest to target.

**Your modified task:** Return the smallest absolute error and count all pairs achieving it.

**Constraints:** 2 <= n <= 200000; |a[i]| <= 10^9; |k| <= 2*10^9

**Input format:** n k, then n integers.

**Sample input**

```text
5 5
1 1 4 4 7
```

**Sample output**

```text
0 4
```

**Logic — three steps**

1. First find the minimum error e with sorted two pointers.
2. Every optimal pair has exact sum k-e or k+e.
3. Count those sums with a frequency map, checking only one sum when e=0.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    sort(a.begin(),a.end());
    int l = 0,r = n-1;
    ll best = LLONG_MAX;
    while (l<r) {
        ll s = a[l]+a[r];
        best = min(best,abs(s-k));
        if (s == k) break;
        if (s<k) l++;
        else r--;
    }
    unordered_map<ll,ll> f;
    ll count = 0;
    for (ll x:a) {
        count += f[k-best-x];
        if (best) count += f[k+best-x];
        f[x]++;
    }
    cout << best << " " << count;

    return 0;
}
```

---

### 300. P0143 — Cross-Array Min Difference

**Topic:** Hashing & frequency maps  |  **Difficulty:** Medium  |  **Type:** Main

Given: two nonempty integer arrays.

**Your task:** Find the minimum absolute difference between values from two arrays.

**Constraints:** 1 <= n,m <= 200000; |values| <= 10^9

**Input format:** n m, then n integers of A and m integers of B.

**Sample input**

```text
3 3
1 10 20
4 9 15
```

**Sample output**

```text
1
```

**Logic — three steps**

1. Sort both arrays to make their closest neighbors accessible.
2. Compare values at the two pointers and record the current absolute difference.
3. Advance the smaller value, since larger distances cannot improve by moving the other pointer.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n,m;
    cin >> n >> m;
    vector<ll> a(n),b(m);
    for (ll &x:a) cin >> x;
    for (ll &x:b) cin >> x;
    sort(a.begin(),a.end());
    sort(b.begin(),b.end());
    int i = 0,j = 0;
    ll best = LLONG_MAX;
    while (i<n && j<m) {
        best = min(best,abs(a[i]-b[j]));
        if (a[i]<b[j]) i++;
        else j++;
    }
    cout << best;

    return 0;
}
```

---

### 301. V0143 — Cross-Array Min Difference — variation

**Topic:** Hashing & frequency maps  |  **Difficulty:** Medium  |  **Type:** Variation

Given: two nonempty integer arrays.

**Parent task (context):** Find the minimum absolute difference between values from two arrays.

**Your modified task:** Return indices of a closest pair, breaking ties lexicographically.

**Constraints:** 1 <= n,m <= 200000; |values| <= 10^9

**Input format:** n m, then n integers of A and m integers of B. Output a zero-based index from A and then B.

**Sample input**

```text
3 4
10 4 8
7 11 5 9
```

**Sample output**

```text
0 1
```

**Logic — three steps**

1. Store each value of B with its earliest index in an ordered map.
2. For each A value, only the lower_bound neighbor and its predecessor can be closest.
3. Compare absolute distances, then compare index pairs lexicographically on ties.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n,m;
    cin >> n >> m;
    vector<ll> a(n),b(m);
    for (ll &x:a) cin >> x;
    for (ll &x:b) cin >> x;
    map<ll,int> pos;
    for (int j = 0;j<m;j++) pos.emplace(b[j],j);
    ll best = LLONG_MAX;
    pair<int,int> ans = {INT_MAX,INT_MAX};
    for (int i = 0;i<n;i++) {
        auto it = pos.lower_bound(a[i]);
        auto check = [&](auto jt) {
            ll d = abs(a[i]-jt->first);
            pair<int,int> p = {i,jt->second};
            if (d<best || (d == best && p<ans)) {
                best = d;
                ans = p;
            }
        };
        if (it != pos.end()) check(it);
        if (it != pos.begin()) check(prev(it));
    }
    cout << ans.first << " " << ans.second;

    return 0;
}
```

---

### 302. P0144 — Two Lists Matching

**Topic:** Hashing & frequency maps  |  **Difficulty:** Hard  |  **Type:** Main

Given: supply and request lists.

**Your task:** Determine whether every requested integer can be removed once from a supply multiset.

**Constraints:** 1 <= n,m <= 200000; |values| <= 10^9

**Input format:** n m, then n supply values and m requested values.

**Sample input**

```text
5 3
2 2 5 7 9
2 5 2
```

**Sample output**

```text
YES
```

**Logic — three steps**

1. Each request consumes one copy from the supply.
2. Count supply multiplicities and process requests sequentially.
3. If a requested count is already zero, fulfillment is impossible.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n,m;
    cin >> n >> m;
    vector<ll> a(n),b(m);
    for (ll &x:a) cin >> x;
    for (ll &x:b) cin >> x;
    unordered_map<ll,int> f;
    for (ll x:a) f[x]++;
    for (ll x:b) {
        if (f[x] == 0) {
            cout << "NO";
            return 0;
        }
        f[x]--;
    }
    cout << "YES";

    return 0;
}
```

---

### 303. V0144 — Two Lists Matching — variation

**Topic:** Hashing & frequency maps  |  **Difficulty:** Hard  |  **Type:** Variation

Given: initial multiset and addition/removal operations.

**Parent task (context):** Determine whether every requested integer can be removed once from a supply multiset.

**Your modified task:** Process additions and removals and print remaining multiplicities.

**Constraints:** 0 <= n,q <= 200000; |values| <= 10^9; operation is + or -; absent removal has no effect

**Input format:** n q, n initial values, then q operations with operator and value.

**Sample input**

```text
4 4
1 2 2 5
+ 3
- 2
- 1
+ 5
```

**Sample output**

```text
2 1
3 1
5 2
```

**Logic — three steps**

1. Store current multiplicities in a map.
2. Addition increases a count; successful removal decreases a positive count.
3. Erase zero-count keys, then print the remaining values and counts sorted.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n,q;
    cin >> n >> q;
    map<ll,int> f;
    while (n--) {
        ll x;
        cin >> x;
        f[x]++;
    }
    while (q--) {
        char op;
        ll x;
        cin >> op >> x;
        if (op == '+') f[x]++;
        else {
            auto it = f.find(x);
            if (it != f.end() && --it->second == 0) f.erase(it);
        }
    }
    for (auto [x,c]:f) cout << x << " " << c << "\n";

    return 0;
}
```

---

### 304. P0145 — Largest Common Divisor Pair

**Topic:** Hashing & frequency maps  |  **Difficulty:** Hard  |  **Type:** Main

Given: positive integer array bounded by M.

**Your task:** Find the largest GCD achievable by two array elements bounded by M.

**Constraints:** 2 <= n <= 200000; 1 <= M <= 10^6; 1 <= a[i] <= M

**Input format:** n M, then n positive integers.

**Sample input**

```text
4 20
6 10 15 20
```

**Sample output**

```text
10
```

**Logic — three steps**

1. If two numbers have GCD d, both are divisible by d.
2. Count how many array elements are multiples of each candidate using a frequency array.
3. Search d from M downward; the first with at least two multiples is the maximum possible GCD.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n,M;
    cin >> n >> M;
    vector<int> f(M+1);
    while (n--) {
        int x;
        cin >> x;
        f[x]++;
    }
    for (int d = M;d >= 1;d--) {
        int c = 0;
        for (int v = d;v <= M;v += d) c += f[v];
        if (c >= 2) {
            cout << d;
            return 0;
        }
    }

    return 0;
}
```

---

### 305. V0145 — Largest Common Divisor Pair — variation

**Topic:** Hashing & frequency maps  |  **Difficulty:** Hard  |  **Type:** Variation

Given: positive integer array bounded by M and positive d.

**Parent task (context):** Find the largest GCD achievable by two array elements bounded by M.

**Your modified task:** Count pairs whose GCD equals a given d for small M.

**Constraints:** 1 <= n <= 200000; 1 <= d <= M <= 100000; 1 <= a[i] <= M

**Input format:** n M d, then n positive integers.

**Sample input**

```text
5 10 2
2 4 6 8 9
```

**Sample output**

```text
5
```

**Logic — three steps**

1. For each g, count pairs whose two values are divisible by g.
2. These include pairs having exact GCD equal to any multiple of g.
3. Process g downward, subtracting already known exact counts for larger multiples.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n,M,d;
    cin >> n >> M >> d;
    vector<ll> f(M+1),exact(M+1);
    while (n--) {
        int x;
        cin >> x;
        f[x]++;
    }
    for (int g = M;g >= 1;g--) {
        ll c = 0;
        for (int v = g;v <= M;v += g) c += f[v];
        exact[g] = c*(c-1)/2;
        for (int v = 2*g;v <= M;v += g) exact[g] -= exact[v];
    }
    cout << exact[d];

    return 0;
}
```

---

### 306. P0146 — Sort Ascending

**Topic:** Sorting  |  **Difficulty:** Medium  |  **Type:** Main

Given: integer array a.

**Your task:** Sort integers in nondecreasing order without library sort.

**Constraints:** 1 <= n <= 3000; |a[i]| <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
5
4 1 3 1 2
```

**Sample output**

```text
1 1 2 3 4
```

**Logic — three steps**

1. At position i, the smallest remaining value belongs there.
2. Find that minimum by scanning the suffix.
3. Swap it with a[i] and repeat until the array is sorted.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    for (int i = 0;i<n;i++) {
        int p = i;
        for (int j = i+1;j<n;j++) if (a[j]<a[p]) p = j;
        if (p != i) swap(a[i],a[p]);
    }
    for (ll x:a) cout << x << " ";

    return 0;
}
```

---

### 307. V0146 — Sort Ascending — variation

**Topic:** Sorting  |  **Difficulty:** Medium  |  **Type:** Variation

Given: integer array a.

**Parent task (context):** Sort integers in nondecreasing order without library sort.

**Your modified task:** Implement selection sort and report the number of actual swaps.

**Constraints:** 1 <= n <= 3000; |a[i]| <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
4
4 3 2 1
```

**Sample output**

```text
2
```

**Logic — three steps**

1. Perform selection sort by choosing a minimum suffix position.
2. Count only passes where the chosen index differs from the current index.
3. Swapping an index with itself is not an actual swap.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    int ans = 0;
    for (int i = 0;i<n;i++) {
        int p = i;
        for (int j = i+1;j<n;j++) if (a[j]<a[p]) p = j;
        if (p != i) {
            swap(a[i],a[p]);
            ans++;
        }
    }
    cout << ans;

    return 0;
}
```

---

### 308. P0147 — Bubble Sort Swaps

**Topic:** Sorting  |  **Difficulty:** Medium  |  **Type:** Main

Given: integer array a.

**Your task:** Sort by adjacent swaps and count exchanges.

**Constraints:** 1 <= n <= 3000; |a[i]| <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
4
4 3 2 1
```

**Sample output**

```text
6
```

**Logic — three steps**

1. Bubble sort swaps neighboring elements whenever they are inverted.
2. After each pass, the largest remaining value is at the suffix end.
3. Count every adjacent exchange until all passes finish.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    ll ans = 0;
    for (int end = n-1;end>0;end--) for (int i = 0;i<end;i++) if (a[i]>a[i+1]) {
        swap(a[i],a[i+1]);
        ans++;
    }
    cout << ans;

    return 0;
}
```

---

### 309. V0147 — Bubble Sort Swaps — variation

**Topic:** Sorting  |  **Difficulty:** Medium  |  **Type:** Variation

Given: integer array a.

**Parent task (context):** Sort by adjacent swaps and count exchanges.

**Your modified task:** Stop on a pass with no swaps; report the number of passes.

**Constraints:** 1 <= n <= 3000; |a[i]| <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
5
1 3 2 4 5
```

**Sample output**

```text
2
```

**Logic — three steps**

1. Run a bubble pass and remember whether any pair was swapped.
2. If no swap occurs, the array is already sorted and further passes are unnecessary.
3. Count every executed pass, including the final no-swap pass if it occurs.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    int passes = 0;
    for (int end = n-1;end>0;end--) {
        bool changed = false;
        passes++;
        for (int i = 0;i<end;i++) if (a[i]>a[i+1]) {
            swap(a[i],a[i+1]);
            changed = true;
        }
        if (!changed) break;
    }
    cout << passes;

    return 0;
}
```

---

### 310. P0148 — Insertion Sort

**Topic:** Sorting  |  **Difficulty:** Medium  |  **Type:** Main

Given: integer array a.

**Your task:** Sort an array by inserting each element into the sorted prefix.

**Constraints:** 1 <= n <= 3000; |a[i]| <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
5
5 2 4 6 1
```

**Sample output**

```text
1 2 4 5 6
```

**Logic — three steps**

1. Treat the first i elements as a sorted prefix.
2. Save the next value and shift larger prefix values one position right.
3. Insert the saved value into the resulting gap.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    for (int i = 1;i<n;i++) {
        ll x = a[i];
        int j = i-1;
        while (j >= 0 && a[j]>x) {
            a[j+1] = a[j];
            j--;
        }
        a[j+1] = x;
    }
    for (ll x:a) cout << x << " ";

    return 0;
}
```

---

### 311. V0148 — Insertion Sort — variation

**Topic:** Sorting  |  **Difficulty:** Medium  |  **Type:** Variation

Given: integer array a.

**Parent task (context):** Sort an array by inserting each element into the sorted prefix.

**Your modified task:** Return the array state after each insertion.

**Constraints:** 1 <= n <= 500; |a[i]| <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
4
4 3 2 1
```

**Sample output**

```text
3 4 2 1
2 3 4 1
1 2 3 4
```

**Logic — three steps**

1. Perform one insertion into the sorted prefix for every i=1..n-1.
2. After the shift and insertion, the prefix through i is sorted.
3. Print the entire intermediate array after each insertion.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    for (int i = 1;i<n;i++) {
        ll x = a[i];
        int j = i-1;
        while (j >= 0 && a[j]>x) {
            a[j+1] = a[j];
            j--;
        }
        a[j+1] = x;
        for (ll v:a) cout << v << " ";
        cout << "\n";
    }

    return 0;
}
```

---

### 312. P0149 — Merge Two Sorted Arrays

**Topic:** Sorting  |  **Difficulty:** Medium  |  **Type:** Main

Given: two sorted arrays.

**Your task:** Merge two sorted arrays into one sorted sequence.

**Constraints:** 1 <= n,m <= 200000; |values| <= 10^9; both arrays sorted nondecreasing

**Input format:** n m, then n integers of A and m integers of B.

**Sample input**

```text
3 4
1 4 8
2 3 4 9
```

**Sample output**

```text
1 2 3 4 4 8 9
```

**Logic — three steps**

1. Each input is already sorted, so the next output is the smaller current front.
2. Advance the pointer belonging to that chosen value.
3. When one array ends, output every remaining value from the other.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n,m;
    cin >> n >> m;
    vector<ll> a(n),b(m);
    for (ll &x:a) cin >> x;
    for (ll &x:b) cin >> x;
    int i = 0,j = 0;
    while (i<n || j<m) {
        if (j == m || (i<n && a[i] <= b[j])) cout << a[i++] << " ";
        else cout << b[j++] << " ";
    }

    return 0;
}
```

---

### 313. V0149 — Merge Two Sorted Arrays — variation

**Topic:** Sorting  |  **Difficulty:** Medium  |  **Type:** Variation

Given: two sorted arrays.

**Parent task (context):** Merge two sorted arrays into one sorted sequence.

**Your modified task:** Merge them while preserving counts from each source.

**Constraints:** 1 <= n,m <= 200000; |values| <= 10^9; both arrays sorted nondecreasing

**Input format:** n m, then n integers of A and m integers of B. Output each distinct value, count from A, count from B.

**Sample input**

```text
4 4
1 2 2 4
2 3 4 4
```

**Sample output**

```text
1 1 0
2 2 1
3 0 1
4 1 2
```

**Logic — three steps**

1. Choose the smallest remaining key across both sorted arrays.
2. Consume every occurrence of that key in each array, counting separately.
3. Output the key and its two source counts before moving on.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n,m;
    cin >> n >> m;
    vector<ll> a(n),b(m);
    for (ll &x:a) cin >> x;
    for (ll &x:b) cin >> x;
    int i = 0,j = 0;
    while (i<n || j<m) {
        ll v = (j == m || (i<n && a[i] <= b[j]))?a[i]:b[j];
        int ca = 0,cb = 0;
        while (i<n && a[i] == v) {
            i++;
            ca++;
        } while (j<m && b[j] == v) {
            j++;
            cb++;
        }
        cout << v << " " << ca << " " << cb << "\n";
    }

    return 0;
}
```

---

### 314. P0150 — Merge Sort

**Topic:** Sorting  |  **Difficulty:** Medium  |  **Type:** Main

Given: integer array a.

**Your task:** Implement recursive merge sort.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
6
5 1 4 2 8 3
```

**Sample output**

```text
1 2 3 4 5 8
```

**Logic — three steps**

1. Recursively sort the left and right halves of a half-open interval.
2. Merge the two sorted halves by repeatedly taking the smaller current value.
3. Copy the merged result back to the original interval.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    vector<ll> tmp(n);
    function<void(int,int)> go = [&](int l,int r) {
        if (r-l <= 1) return;
        int m = (l+r)/2;
        go(l,m);
        go(m,r);
        int i = l,j = m,k = l;
        while (i<m || j<r) {
            if (j == r || (i<m && a[i] <= a[j])) tmp[k++] = a[i++];
            else tmp[k++] = a[j++];
        }
        copy(tmp.begin()+l,tmp.begin()+r,a.begin()+l);
    };
    go(0,n);
    for (ll x:a) cout << x << " ";

    return 0;
}
```

---

### 315. V0150 — Merge Sort — variation

**Topic:** Sorting  |  **Difficulty:** Medium  |  **Type:** Variation

Given: integer array a.

**Parent task (context):** Implement recursive merge sort.

**Your modified task:** Implement iterative bottom-up merge sort.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
5
9 -1 4 4 2
```

**Sample output**

```text
-1 2 4 4 9
```

**Logic — three steps**

1. Start with sorted runs of length one.
2. Merge neighboring runs of the current width, doubling width after each complete pass.
3. Use a temporary array to safely merge half-open ranges.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    vector<ll> tmp(n);
    for (int w = 1;w<n;w *= 2) for (int l = 0;l<n;l += 2*w) {
        int m = min(n,l+w),r = min(n,l+2*w),i = l,j = m,k = l;
        while (i<m || j<r) {
            if (j == r || (i<m && a[i] <= a[j])) tmp[k++] = a[i++];
            else tmp[k++] = a[j++];
        }
        copy(tmp.begin()+l,tmp.begin()+r,a.begin()+l);
    }
    for (ll x:a) cout << x << " ";

    return 0;
}
```

---

### 316. P0151 — Inversion Count

**Topic:** Sorting  |  **Difficulty:** Medium  |  **Type:** Main

Given: integer array a.

**Your task:** Count pairs i<j with a[i]>a[j].

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
5
2 4 1 3 5
```

**Sample output**

```text
3
```

**Logic — three steps**

1. Split the array into halves and count inversions within each.
2. During merge, when a right-half element is smaller than the current left element, all remaining left elements form inversions.
3. Add that count before merging the halves.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    vector<ll> tmp(n);
    function<ll(int,int)> go = [&](int l,int r)->ll {
        if (r-l <= 1) return 0;
        int m = (l+r)/2;
        ll cnt = go(l,m)+go(m,r);
        int i = l,j = m,k = l;
        while (i<m && j<r) {
            if (a[i] <= a[j]) tmp[k++] = a[i++];
            else {
                cnt += m-i;
                tmp[k++] = a[j++];
            }
        } while (i<m) tmp[k++] = a[i++];
        while (j<r) tmp[k++] = a[j++];
        copy(tmp.begin()+l,tmp.begin()+r,a.begin()+l);
        return cnt;
    };
    cout << go(0,n);

    return 0;
}
```

---

### 317. V0151 — Inversion Count — variation

**Topic:** Sorting  |  **Difficulty:** Medium  |  **Type:** Variation

Given: integer array a.

**Parent task (context):** Count pairs i<j with a[i]>a[j].

**Your modified task:** Count reverse pairs satisfying a[i]>2*a[j].

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
5
1 3 2 3 1
```

**Sample output**

```text
2
```

**Logic — three steps**

1. Recursively sort halves while counting reverse pairs inside each.
2. For each sorted left value, advance a right pointer while a[i]>2*a[j].
3. Add the number of qualifying right values, then merge the halves normally.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    vector<ll> tmp(n);
    function<ll(int,int)> go = [&](int l,int r)->ll {
        if (r-l <= 1) return 0;
        int m = (l+r)/2;
        ll ans = go(l,m)+go(m,r);
        int j = m;
        for (int i = l;i<m;i++) {
            while (j<r && a[i]>2*a[j]) j++;
            ans += j-m;
        }
        merge(a.begin()+l,a.begin()+m,a.begin()+m,a.begin()+r,tmp.begin()+l);
        copy(tmp.begin()+l,tmp.begin()+r,a.begin()+l);
        return ans;
    };
    cout << go(0,n);

    return 0;
}
```

---

### 318. P0152 — Quicksort

**Topic:** Sorting  |  **Difficulty:** Medium  |  **Type:** Main

Given: integer array a.

**Your task:** Sort with a partition-based recursive algorithm.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
5
4 5 1 2 3
```

**Sample output**

```text
1 2 3 4 5
```

**Logic — three steps**

1. Choose a pivot and partition the interval into values no greater and no smaller than it.
2. Recursively sort the portions after the pointers cross.
3. A randomized pivot reduces the chance of consistently unbalanced splits.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    mt19937 rng(chrono::steady_clock::now().time_since_epoch().count());
    function<void(int,int)> go = [&](int l,int r) {
        if (l >= r) return;
        ll p = a[l+rng()%(r-l+1)];
        int i = l,j = r;
        while (i <= j) {
            while (a[i]<p) i++;
            while (a[j]>p) j--;
            if (i <= j) swap(a[i++],a[j--]);
        }
        if (l<j) go(l,j);
        if (i<r) go(i,r);
    };
    go(0,n-1);
    for (ll x:a) cout << x << " ";

    return 0;
}
```

---

### 319. V0152 — Quicksort — variation

**Topic:** Sorting  |  **Difficulty:** Medium  |  **Type:** Variation

Given: integer array a with repeated values allowed.

**Parent task (context):** Sort with a partition-based recursive algorithm.

**Your modified task:** Sort with a three-way partition to handle many duplicates.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
7
3 1 3 2 3 1 3
```

**Sample output**

```text
1 1 2 3 3 3 3
```

**Logic — three steps**

1. Divide the range into less-than-pivot, equal-to-pivot, and greater-than-pivot areas.
2. Use three pointers to classify each unknown value.
3. Recurse only on the strict less and greater areas, skipping every equal value.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    mt19937 rng(chrono::steady_clock::now().time_since_epoch().count());
    function<void(int,int)> go = [&](int l,int r) {
        if (l >= r) return;
        ll p = a[l+rng()%(r-l+1)];
        int lt = l,i = l,gt = r;
        while (i <= gt) {
            if (a[i]<p) swap(a[i++],a[lt++]);
            else if (a[i]>p) swap(a[i],a[gt--]);
            else i++;
        }
        go(l,lt-1);
        go(gt+1,r);
    };
    go(0,n-1);
    for (ll x:a) cout << x << " ";

    return 0;
}
```

---

### 320. P0153 — Quickselect

**Topic:** Sorting  |  **Difficulty:** Medium  |  **Type:** Main

Given: integer array a and valid rank k.

**Your task:** Find the kth smallest element without fully sorting.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; 1 <= k <= n

**Input format:** n k, then n values; k is 1-based.

**Sample input**

```text
6 3
8 2 5 1 7 3
```

**Sample output**

```text
3
```

**Logic — three steps**

1. Partition around a pivot as in quicksort.
2. The target rank must lie in one of the partitions or in the equal-value region.
3. Discard the irrelevant partitions and continue only with the target region.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    int l = 0,r = n-1,target = k-1;
    mt19937 rng(chrono::steady_clock::now().time_since_epoch().count());
    while (l <= r) {
        ll p = a[l+rng()%(r-l+1)];
        int lt = l,i = l,gt = r;
        while (i <= gt) {
            if (a[i]<p) swap(a[i++],a[lt++]);
            else if (a[i]>p) swap(a[i],a[gt--]);
            else i++;
        }
        if (target<lt) r = lt-1;
        else if (target>gt) l = gt+1;
        else {
            cout << p;
            return 0;
        }
    }

    return 0;
}
```

---

### 321. V0153 — Quickselect — variation

**Topic:** Sorting  |  **Difficulty:** Hard  |  **Type:** Variation

Given: integer array a and valid rank k.

**Parent task (context):** Find the kth smallest element without fully sorting.

**Your modified task:** Find the kth largest distinct value.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; 1 <= k <= n

**Input format:** n k, then n integers.

**Sample input**

```text
6 2
8 8 5 1 7 7
```

**Sample output**

```text
7
```

**Logic — three steps**

1. Duplicates must be removed before selecting a distinct rank.
2. Build a set of distinct numbers and copy them into a vector.
3. Use nth_element with descending comparison to partition around the kth largest.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    unordered_set<ll> s(a.begin(),a.end());
    vector<ll> b(s.begin(),s.end());
    if (k>(ll)b.size()) {
        cout << -1;
        return 0;
    }
    nth_element(b.begin(),b.begin()+k-1,b.end(),greater<ll>());
    cout << b[k-1];

    return 0;
}
```

---

### 322. P0154 — Sort Colors

**Topic:** Sorting  |  **Difficulty:** Medium  |  **Type:** Main

Given: array containing only 0,1,2.

**Your task:** Rearrange an array containing only 0,1,2 in place.

**Constraints:** 1 <= n <= 200000; a[i] in {0,1,2}

**Input format:** n, then n integers a[i].

**Sample input**

```text
6
2 0 2 1 1 0
```

**Sample output**

```text
0 0 1 1 2 2
```

**Logic — three steps**

1. Maintain a front zone of zeros and a back zone of twos.
2. Scan the unknown zone; move a zero to the front and a two to the back.
3. Advance past ones, but recheck values swapped in from the back.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    int l = 0,i = 0,r = n-1;
    while (i <= r) {
        if (a[i] == 0) swap(a[l++],a[i++]);
        else if (a[i] == 2) swap(a[i],a[r--]);
        else i++;
    }
    for (ll x:a) cout << x << " ";

    return 0;
}
```

---

### 323. V0154 — Sort Colors — variation

**Topic:** Sorting  |  **Difficulty:** Hard  |  **Type:** Variation

Given: integer array a and pivot.

**Parent task (context):** Rearrange an array containing only 0,1,2 in place.

**Your modified task:** Partition arbitrary integers into less than, equal to, and greater than pivot.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; -2*10^9 <= k <= 2*10^9

**Input format:** n k, then n values; any valid three-way partition accepted.

**Sample input**

```text
5 3
5 1 3 4 2
```

**Sample output**

```text
2 1 3 4 5
```

**Logic — three steps**

1. Replace the three colors with comparisons to the given pivot.
2. Keep values smaller than k on the left, equal values in the middle, and greater values on the right.
3. Only the unclassified interval needs to be scanned.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    int l = 0,i = 0,r = n-1;
    while (i <= r) {
        if (a[i]<k) swap(a[l++],a[i++]);
        else if (a[i]>k) swap(a[i],a[r--]);
        else i++;
    }
    for (ll x:a) cout << x << " ";

    return 0;
}
```

---

### 324. P0155 — Minimum Swaps to Sort

**Topic:** Sorting  |  **Difficulty:** Medium  |  **Type:** Main

Given: array of distinct integers.

**Your task:** Find min swaps for distinct integers to reach sorted order.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; all values distinct

**Input format:** n, then n integers a[i].

**Sample input**

```text
4
4 3 2 1
```

**Sample output**

```text
2
```

**Logic — three steps**

1. A sorted array determines each unique value's required final position.
2. The mapping from original indices to final positions is a permutation.
3. A cycle of length c needs exactly c-1 swaps to resolve.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    vector<pair<ll,int >> b;
    for (int i = 0;i<n;i++) b.push_back({a[i],i});
    sort(b.begin(),b.end());
    vector<bool> seen(n);
    int ans = 0;
    for (int i = 0;i<n;i++) if (!seen[i]) {
        int c = 0,j = i;
        while (!seen[j]) {
            seen[j] = true;
            c++;
            j = b[j].second;
        }
        ans += c-1;
    }
    cout << ans;

    return 0;
}
```

---

### 325. V0155 — Minimum Swaps to Sort — variation

**Topic:** Sorting  |  **Difficulty:** Medium  |  **Type:** Variation

Given: a permutation.

**Parent task (context):** Find min swaps for distinct integers to reach sorted order.

**Your modified task:** Find minimum swaps needed to sort a permutation into reverse order.

**Constraints:** 1 <= n <= 200000; a is a permutation of 1..n

**Input format:** n, then n integers a[i].

**Sample input**

```text
5
1 2 3 4 5
```

**Sample output**

```text
2
```

**Logic — three steps**

1. For reverse sorted order, the desired value at index i is n-i.
2. Map each index to the index where its current value belongs.
3. Count the swaps required by each permutation cycle.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    vector<bool> seen(n);
    int ans = 0;
    for (int i = 0;i<n;i++) if (!seen[i]) {
        int c = 0,j = i;
        while (!seen[j]) {
            seen[j] = true;
            c++;
            j = n-a[j];
        }
        ans += c-1;
    }
    cout << ans;

    return 0;
}
```

---

### 326. P0156 — Smallest String Concatenation

**Topic:** Custom sorting & ordering  |  **Difficulty:** Medium  |  **Type:** Main

Given: list of nonempty strings.

**Your task:** Order strings to minimize concatenated text.

**Constraints:** 1 <= n <= 10000; nonempty lowercase strings; each length <=100; total length <=200000

**Input format:** n, then n strings.

**Sample input**

```text
3
ba ab b
```

**Sample output**

```text
abbab
```

**Logic — three steps**

1. Compare two strings by their two possible concatenations.
2. For the requested minimum or maximum, place the string first when that order produces the preferred concatenation.
3. Sort all chunks by this comparator and join them.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<string> a(n);
    for (auto &x:a) cin >> x;
    sort(a.begin(),a.end(),[](const string &x,const string &y) {
        return x+y<y+x;
    });
    for (auto &x:a) cout << x;

    return 0;
}
```

---

### 327. V0156 — Smallest String Concatenation — variation

**Topic:** Custom sorting & ordering  |  **Difficulty:** Medium  |  **Type:** Variation

Given: list of nonempty strings.

**Parent task (context):** Order strings to minimize concatenated text.

**Your modified task:** Find the maximum concatenated text over nonempty lowercase strings.

**Constraints:** 1 <= n <= 10000; nonempty lowercase strings; each length <=100; total length <=200000

**Input format:** n, then n strings.

**Sample input**

```text
3
ba ab b
```

**Sample output**

```text
bbaab
```

**Logic — three steps**

1. Compare two strings by their two possible concatenations.
2. For the requested minimum or maximum, place the string first when that order produces the preferred concatenation.
3. Sort all chunks by this comparator and join them.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<string> a(n);
    for (auto &x:a) cin >> x;
    sort(a.begin(),a.end(),[](const string &x,const string &y) {
        return x+y>y+x;
    });
    for (auto &x:a) cout << x;

    return 0;
}
```

---

### 328. P0157 — ICPC Standings

**Topic:** Custom sorting & ordering  |  **Difficulty:** Medium  |  **Type:** Main

Given: desired ranks for n contestants.

**Your task:** Assign distinct ranks 1..n minimizing sum of absolute deviations from desired ranks.

**Constraints:** 1 <= n <= 200000; 1 <= desired rank <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
4
1 1 4 4
```

**Sample output**

```text
2
```

**Logic — three steps**

1. Ranks are unique and must be assigned from 1 to n.
2. Sorting desired ranks and matching them to sorted actual ranks cannot increase total absolute error by crossing assignments.
3. Sum absolute deviations of the paired ranks.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    sort(a.begin(),a.end());
    ll ans = 0;
    for (int i = 0;i<n;i++) ans += abs(a[i]-(i+1));
    cout << ans;

    return 0;
}
```

---

### 329. V0157 — ICPC Standings — variation

**Topic:** Custom sorting & ordering  |  **Difficulty:** Medium  |  **Type:** Variation

Given: desired ranks for n contestants.

**Parent task (context):** Assign distinct ranks 1..n minimizing sum of absolute deviations from desired ranks.

**Your modified task:** Assign distinct ranks minimizing the maximum deviation.

**Constraints:** 1 <= n <= 200000; 1 <= desired rank <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
4
1 1 4 4
```

**Sample output**

```text
1
```

**Logic — three steps**

1. Match sorted desired ranks to ranks 1..n.
2. Crossing two assignments cannot improve their largest absolute deviation over the sorted pairing.
3. Measure the maximum difference instead of the sum.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    sort(a.begin(),a.end());
    ll ans = 0;
    for (int i = 0;i<n;i++) ans = max(ans,abs(a[i]-(i+1)));
    cout << ans;

    return 0;
}
```

---

### 330. P0158 — Sort by Absolute Value

**Topic:** Custom sorting & ordering  |  **Difficulty:** Hard  |  **Type:** Main

Given: integer array a.

**Your task:** Sort by absolute value then numerical value.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
5
-3 2 -2 1 3
```

**Sample output**

```text
1 -2 2 -3 3
```

**Logic — three steps**

1. Each value has a primary key abs(x) and secondary key x.
2. Compare the primary keys first.
3. If absolute values tie, compare the original numerical values.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    sort(a.begin(),a.end(),[](ll x,ll y) {
        return make_pair(abs(x),x)<make_pair(abs(y),y);
    });
    for (ll x:a) cout << x << " ";

    return 0;
}
```

---

### 331. V0158 — Sort by Absolute Value — variation

**Topic:** Custom sorting & ordering  |  **Difficulty:** Hard  |  **Type:** Variation

Given: integer array a and target.

**Parent task (context):** Sort by absolute value then numerical value.

**Your modified task:** Sort by distance to supplied target with smaller values first.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; -2*10^9 <= k <= 2*10^9

**Input format:** n k, then n integers.

**Sample input**

```text
5 4
0 2 6 4 5
```

**Sample output**

```text
4 5 2 6 0
```

**Logic — three steps**

1. Distance from the target is abs(x-k).
2. Rank each value by distance first and its own value second.
3. Sort by the resulting pair of keys.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    sort(a.begin(),a.end(),[&](ll x,ll y) {
        return make_pair(abs(x-k),x)<make_pair(abs(y-k),y);
    });
    for (ll x:a) cout << x << " ";

    return 0;
}
```

---

### 332. P0159 — Sort Intervals

**Topic:** Custom sorting & ordering  |  **Difficulty:** Medium  |  **Type:** Main

Given: list of intervals.

**Your task:** Order intervals by start and then finish.

**Constraints:** 1 <= n <= 200000; -10^9 <= l <= r <= 10^9

**Input format:** n, then n pairs l r.

**Sample input**

```text
4
2 5
1 4
2 3
0 9
```

**Sample output**

```text
0 9
1 4
2 3
2 5
```

**Logic — three steps**

1. Store each interval as a pair of endpoints.
2. Lexicographic pair ordering compares starts, then finishes.
3. Use that ordering to sort intervals and print both endpoints.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<pair<ll,ll >> a(n);
    for (auto &[l,r]:a) cin >> l >> r;
    sort(a.begin(),a.end());
    for (auto [l,r]:a) cout << l << " " << r << "\n";

    return 0;
}
```

---

### 333. V0159 — Sort Intervals — variation

**Topic:** Custom sorting & ordering  |  **Difficulty:** Medium  |  **Type:** Variation

Given: list of rectangles with side lengths.

**Parent task (context):** Order intervals by start and then finish.

**Your modified task:** Sort rectangles by area and perimeter with deterministic ties.

**Constraints:** 1 <= n <= 200000; 1 <= width,height <= 10^9

**Input format:** n, then n width-height pairs; sort ascending in all keys.

**Sample input**

```text
3
3 4
2 6
2 2
```

**Sample output**

```text
2 2
3 4
2 6
```

**Logic — three steps**

1. For each rectangle, compute its area and perimeter.
2. Sort by area, then perimeter, then width, then height.
3. Using a tuple of keys makes the tie-breaking explicit.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<pair<ll,ll >> a(n);
    for (auto &[w,h]:a) cin >> w >> h;
    auto key = [](auto p) {
        auto [w,h] = p;
        return make_tuple(w*h,2*(w+h),w,h);
    };
    sort(a.begin(),a.end(),[&](auto x,auto y) {
        return key(x)<key(y);
    });
    for (auto [w,h]:a) cout << w << " " << h << "\n";

    return 0;
}
```

---

### 334. P0160 — Juggling Balls

**Topic:** Custom sorting & ordering  |  **Difficulty:** Hard  |  **Type:** Main

Given: distinct positions on a line.

**Your task:** Given points along a line, find smallest distance between two distinct positions.

**Constraints:** 2 <= n <= 200000; |positions| <= 10^9; all distinct

**Input format:** n, then n integers a[i].

**Sample input**

```text
5
10 4 17 2 8
```

**Sample output**

```text
2
```

**Logic — three steps**

1. Once positions are sorted, the closest pair must be neighboring points.
2. Compute distances between adjacent positions.
3. The minimum adjacent distance gives the answer.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    sort(a.begin(),a.end());
    ll ans = LLONG_MAX;
    for (int i = 1;i<n;i++) ans = min(ans,a[i]-a[i-1]);
    cout << ans;

    return 0;
}
```

---

### 335. V0160 — Juggling Balls — variation

**Topic:** Custom sorting & ordering  |  **Difficulty:** Hard  |  **Type:** Variation

Given: two sets of equal cardinality of positions.

**Parent task (context):** Given points along a line, find smallest distance between two distinct positions.

**Your modified task:** Given two equal-sized sets of positions, match them minimizing sum of distances.

**Constraints:** 1 <= n <= 200000; |positions| <= 10^9

**Input format:** n, then n positions in A and n positions in B.

**Sample input**

```text
3
1 10 5
2 8 4
```

**Sample output**

```text
4
```

**Logic — three steps**

1. Sort both position sets along the line.
2. Match their ith positions together; uncrossing any crossed pairing cannot increase total distance.
3. Add the absolute distance for every matched pair.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n),b(n);
    for (ll &x:a) cin >> x;
    for (ll &x:b) cin >> x;
    sort(a.begin(),a.end());
    sort(b.begin(),b.end());
    ll ans = 0;
    for (int i = 0;i<n;i++) ans += abs(a[i]-b[i]);
    cout << ans;

    return 0;
}
```

---


---

## Two pointers, prefix sums and array patterns

### 336. P0161 — Remove Duplicates Sorted

**Topic:** Two pointers  |  **Difficulty:** Medium  |  **Type:** Main

Given: sorted integer array a.

**Your task:** Compact a sorted array in place to unique values.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; sorted nondecreasing

**Input format:** n, then n integers a[i].

**Sample input**

```text
7
1 1 2 2 2 4 4
```

**Sample output**

```text
1 2 4
```

**Logic — three steps**

1. In sorted order equal values form a contiguous group.
2. Keep a write index for the next unused position in the compacted prefix.
3. Copy a value only if it differs from the last retained value.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    int w = 0;
    for (ll x:a) if (w == 0 || a[w-1] != x) a[w++] = x;
    for (int i = 0;i<w;i++) cout << a[i] << " ";

    return 0;
}
```

---

### 337. V0161 — Remove Duplicates Sorted — variation

**Topic:** Two pointers  |  **Difficulty:** Medium  |  **Type:** Variation

Given: sorted integer array a.

**Parent task (context):** Compact a sorted array in place to unique values.

**Your modified task:** Allow each value to appear at most twice.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; sorted nondecreasing

**Input format:** n, then n integers a[i].

**Sample input**

```text
7
1 1 2 2 2 4 4
```

**Sample output**

```text
1 1 2 2 4 4
```

**Logic — three steps**

1. The retained prefix may contain at most two copies of any value.
2. When at least two values are retained, compare the current x with a[w-2].
3. Skip a third equal copy; otherwise write x into the next compacted position.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    int w = 0;
    for (ll x:a) if (w<2 || a[w-2] != x) a[w++] = x;
    for (int i = 0;i<w;i++) cout << a[i] << " ";

    return 0;
}
```

---

### 338. P0162 — Move Zeroes

**Topic:** Two pointers  |  **Difficulty:** Medium  |  **Type:** Main

Given: integer array a.

**Your task:** Move zeros to end preserving nonzero order.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
5
0 1 0 3 12
```

**Sample output**

```text
1 3 12 0 0
```

**Logic — three steps**

1. Nonzero values keep their relative order if copied left-to-right.
2. Compact them into the array using a write pointer.
3. Fill every remaining position with zero.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    int w = 0;
    for (ll x:a) if (x != 0) a[w++] = x;
    while (w<n) a[w++] = 0;
    for (ll x:a) cout << x << " ";

    return 0;
}
```

---

### 339. V0162 — Move Zeroes — variation

**Topic:** Two pointers  |  **Difficulty:** Medium  |  **Type:** Variation

Given: integer array a.

**Parent task (context):** Move zeros to end preserving nonzero order.

**Your modified task:** Move negative values to front while preserving order within both groups.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
6
1 -2 0 -5 3 -1
```

**Sample output**

```text
-2 -5 -1 1 0 3
```

**Logic — three steps**

1. Stable partitioning preserves the order within each group.
2. Print negative values first in original order.
3. Then print nonnegative values in original order.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    for (ll x:a) if (x<0) cout << x << " ";
    for (ll x:a) if (x >= 0) cout << x << " ";

    return 0;
}
```

---

### 340. P0163 — Pair Sum Sorted

**Topic:** Two pointers  |  **Difficulty:** Medium  |  **Type:** Main

Given: sorted array a and target.

**Your task:** Find two indices in a sorted array with target sum.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; sorted nondecreasing; |k| <= 2*10^9

**Input format:** n k, then sorted array; any zero-based pair, or -1 -1.

**Sample input**

```text
5 9
1 3 4 6 8
```

**Sample output**

```text
0 4
```

**Logic — three steps**

1. In sorted order the smallest and largest remaining elements define a pair.
2. If their sum is too small, increase the left index; if too large, decrease the right.
3. On equality output the two distinct indices.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    int l = 0,r = n-1;
    while (l<r) {
        ll s = a[l]+a[r];
        if (s == k) {
            cout << l << " " << r;
            return 0;
        }
        if (s<k) l++;
        else r--;
    }
    cout << "-1 -1";

    return 0;
}
```

---

### 341. V0163 — Pair Sum Sorted — variation

**Topic:** Two pointers  |  **Difficulty:** Medium  |  **Type:** Variation

Given: sorted array a and target.

**Parent task (context):** Find two indices in a sorted array with target sum.

**Your modified task:** Count target-sum pairs in a sorted array including multiplicities.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; sorted nondecreasing; |k| <= 2*10^9

**Input format:** n k, then n integers.

**Sample input**

```text
6 5
1 1 2 3 4 4
```

**Sample output**

```text
5
```

**Logic — three steps**

1. When a sorted pointer pair sums to target, duplicates create multiple index pairs.
2. If the values differ, count both equal-value runs and multiply their sizes.
3. If the endpoints are equal, all remaining elements match and contribute choose(length,2).

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    int l = 0,r = n-1;
    ll ans = 0;
    while (l<r) {
        ll s = a[l]+a[r];
        if (s<k) l++;
        else if (s>k) r--;
        else if (a[l] == a[r]) {
            ll c = r-l+1;
            ans += c*(c-1)/2;
            break;
        } else {
            ll x = a[l],y = a[r],c = 0,d = 0;
            while (l <= r && a[l] == x) {
                c++;
                l++;
            } while (r >= l && a[r] == y) {
                d++;
                r--;
            }
            ans += c*d;
        }
    }
    cout << ans;

    return 0;
}
```

---

### 342. P0164 — Squares of Sorted Array

**Topic:** Two pointers  |  **Difficulty:** Medium  |  **Type:** Main

Given: sorted integer array a.

**Your task:** Return sorted squares of a nondecreasing array.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; sorted nondecreasing

**Input format:** n, then n integers a[i].

**Sample input**

```text
5
-4 -1 0 3 10
```

**Sample output**

```text
0 1 9 16 100
```

**Logic — three steps**

1. The largest square of the remaining sorted values lies at one endpoint.
2. Compare absolute values at both ends and take the larger one.
3. Fill the result array from right to left.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    vector<ll> b(n);
    int l = 0,r = n-1;
    for (int i = n-1;i >= 0;i--) {
        ll x = abs(a[l])>abs(a[r])?a[l++]:a[r--];
        b[i] = x*x;
    }
    for (ll x:b) cout << x << " ";

    return 0;
}
```

---

### 343. V0164 — Squares of Sorted Array — variation

**Topic:** Two pointers  |  **Difficulty:** Medium  |  **Type:** Variation

Given: sorted integer array a.

**Parent task (context):** Return sorted squares of a nondecreasing array.

**Your modified task:** Return sorted absolute values without sorting again.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; sorted nondecreasing

**Input format:** n, then n integers a[i].

**Sample input**

```text
5
-4 -1 0 3 10
```

**Sample output**

```text
0 1 3 4 10
```

**Logic — three steps**

1. The largest absolute value of a sorted interval occurs at one endpoint.
2. Choose that value and remove its endpoint.
3. Fill a result from largest to smallest without another sorting step.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    vector<ll> b(n);
    int l = 0,r = n-1;
    for (int i = n-1;i >= 0;i--) b[i] = abs(a[l])>abs(a[r])?abs(a[l++]):abs(a[r--]);
    for (ll x:b) cout << x << " ";

    return 0;
}
```

---

### 344. P0165 — Container With Most Water

**Topic:** Two pointers  |  **Difficulty:** Medium  |  **Type:** Main

Given: nonnegative heights at positions 0..n-1.

**Your task:** Maximize width times smaller boundary height.

**Constraints:** 2 <= n <= 200000; 0 <= a[i] <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
9
1 8 6 2 5 4 8 3 7
```

**Sample output**

```text
49
```

**Logic — three steps**

1. Area equals the width multiplied by the smaller boundary height.
2. Start with the maximum possible width and measure the area.
3. Move the shorter boundary inward: moving the taller one cannot improve the area with the shorter fixed.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    int l = 0,r = n-1;
    ll ans = 0;
    while (l<r) {
        ans = max(ans,(r-l)*min(a[l],a[r]));
        if (a[l]<a[r]) l++;
        else r--;
    }
    cout << ans;

    return 0;
}
```

---

### 345. V0165 — Container With Most Water — variation

**Topic:** Two pointers  |  **Difficulty:** Medium  |  **Type:** Variation

Given: heights and positive minimum width k.

**Parent task (context):** Maximize width times smaller boundary height.

**Your modified task:** Find the maximum container area subject to width at least k.

**Constraints:** 2 <= n <= 200000; 0 <= a[i] <= 10^9; 1 <= k < n

**Input format:** n k, then n integers.

**Sample input**

```text
5 3
4 7 3 2 5
```

**Sample output**

```text
16
```

**Logic — three steps**

1. Use the same two-pointer area argument as the unrestricted container.
2. Continue only while the remaining width is at least k.
3. Moving the shorter side is still safe, and smaller widths cannot be valid.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    int l = 0,r = n-1;
    ll ans = 0;
    while (r-l >= k) {
        ans = max(ans,(r-l)*min(a[l],a[r]));
        if (a[l]<a[r]) l++;
        else r--;
    }
    cout << ans;

    return 0;
}
```

---

### 346. P0166 — Trapping Rain Water

**Topic:** Two pointers  |  **Difficulty:** Medium  |  **Type:** Main

Given: nonnegative heights of unit-width bars.

**Your task:** Compute trapped water between unit-width bars.

**Constraints:** 1 <= n <= 200000; 0 <= heights <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
6
3 0 0 2 0 4
```

**Sample output**

```text
10
```

**Logic — three steps**

1. At each bar, the water level is the smaller of the highest walls to its left and right.
2. Compute those two running maximum arrays.
3. Sum the nonnegative differences between the water level and the bar height.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    vector<ll> l(n),r(n);
    l[0] = a[0];
    r[n-1] = a[n-1];
    for (int i = 1;i<n;i++) l[i] = max(l[i-1],a[i]);
    for (int i = n-2;i >= 0;i--) r[i] = max(r[i+1],a[i]);
    ll ans = 0;
    for (int i = 0;i<n;i++) ans += min(l[i],r[i])-a[i];
    cout << ans;

    return 0;
}
```

---

### 347. V0166 — Trapping Rain Water — variation

**Topic:** Two pointers  |  **Difficulty:** Medium  |  **Type:** Variation

Given: bar heights and corresponding positive widths.

**Parent task (context):** Compute trapped water between unit-width bars.

**Your modified task:** Compute trapped water when each bar has a supplied positive width.

**Constraints:** 1 <= n <= 200000; 0 <= height <= 10^6; 1 <= width <= 10^6

**Input format:** n, then n heights, then n widths.

**Sample input**

```text
4
3 0 1 4
1 2 3 1
```

**Sample output**

```text
12
```

**Logic — three steps**

1. Widths do not change the height of the water trapped above each bar.
2. Compute the minimum of the maximum walls on its two sides.
3. Multiply the trapped height by that bar's width before summing.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n),w(n),l(n),r(n);
    for (ll &x:a) cin >> x;
    for (ll &x:w) cin >> x;
    l[0] = a[0];
    r[n-1] = a[n-1];
    for (int i = 1;i<n;i++) l[i] = max(l[i-1],a[i]);
    for (int i = n-2;i >= 0;i--) r[i] = max(r[i+1],a[i]);
    ll ans = 0;
    for (int i = 0;i<n;i++) ans += (min(l[i],r[i])-a[i])*w[i];
    cout << ans;

    return 0;
}
```

---

### 348. P0167 — Three Sum Closest

**Topic:** Two pointers  |  **Difficulty:** Medium  |  **Type:** Main

Given: integer array a with at least three elements and target.

**Your task:** Find the triplet sum nearest a target.

**Constraints:** 3 <= n <= 3000; |a[i]| <= 10^9; |k| <= 3*10^9

**Input format:** n k, then n integers; any closest sum accepted.

**Sample input**

```text
4 1
-1 2 1 -4
```

**Sample output**

```text
2
```

**Logic — three steps**

1. Sort and fix one of the three values.
2. Use two pointers over the remaining suffix and track error on every sum visited.
3. Move the appropriate pointer toward the target; an exact match is optimal.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    sort(a.begin(),a.end());
    ll best = a[0]+a[1]+a[2];
    for (int i = 0;i+2<n;i++) {
        int l = i+1,r = n-1;
        while (l<r) {
            ll s = a[i]+a[l]+a[r];
            if (abs(s-k)<abs(best-k) || (abs(s-k) == abs(best-k) && s<best)) best = s;
            if (s<k) l++;
            else if (s>k) r--;
            else {
                cout << s;
                return 0;
            }
        }
    }
    cout << best;

    return 0;
}
```

---

### 349. V0167 — Three Sum Closest — variation

**Topic:** Two pointers  |  **Difficulty:** Medium  |  **Type:** Variation

Given: integer array a with at least three elements and target.

**Parent task (context):** Find the triplet sum nearest a target.

**Your modified task:** Find the count of index triplets whose sum is less than target.

**Constraints:** 1 <= n <= 3000; |a[i]| <= 10^9; |k| <= 3*10^9

**Input format:** n k, then n integers.

**Sample input**

```text
4 2
-2 0 1 3
```

**Sample output**

```text
2
```

**Logic — three steps**

1. Sort and fix the first index i.
2. If the sum at l,r is less than the target, every third index from l+1 through r also works with i,l.
3. Add r-l and advance l; otherwise decrease r.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    sort(a.begin(),a.end());
    ll ans = 0;
    for (int i = 0;i+2<n;i++) {
        int l = i+1,r = n-1;
        while (l<r) {
            if (a[i]+a[l]+a[r]<k) {
                ans += r-l;
                l++;
            } else r--;
        }
    }
    cout << ans;

    return 0;
}
```

---

### 350. P0168 — Minimum Pairing Cost

**Topic:** Two pointers  |  **Difficulty:** Medium  |  **Type:** Main

Given: list of 2n integers.

**Your task:** Pair 2n numbers minimizing sum of absolute differences.

**Constraints:** 2 <= n <= 200000; n even (total number of values); |a[i]| <= 10^9

**Input format:** n (even), then n values.

**Sample input**

```text
4
1 2 3 4
```

**Sample output**

```text
2
```

**Logic — three steps**

1. Pair neighboring sorted values; crossing distant pairs cannot reduce their total absolute distance.
2. Sort all values, then take pairs at positions (0,1),(2,3), and so on.
3. Accumulate the corresponding cost for each pair.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    sort(a.begin(),a.end());
    ll ans = 0;
    for (int i = 0;i<n;i += 2) ans += a[i+1]-a[i];
    cout << ans;

    return 0;
}
```

---

### 351. V0168 — Minimum Pairing Cost — variation

**Topic:** Two pointers  |  **Difficulty:** Medium  |  **Type:** Variation

Given: list of 2n integers.

**Parent task (context):** Pair 2n numbers minimizing sum of absolute differences.

**Your modified task:** Pair 2n numbers maximizing sum of the minimum element of each pair.

**Constraints:** 2 <= n <= 200000; n even (total number of values); |a[i]| <= 10^9

**Input format:** n (even), then n values.

**Sample input**

```text
4
1 2 3 4
```

**Sample output**

```text
4
```

**Logic — three steps**

1. Pair neighboring sorted values so the smaller member of each pair is as large as possible.
2. Sort all values, then take pairs at positions (0,1),(2,3), and so on.
3. Accumulate the corresponding cost for each pair.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    sort(a.begin(),a.end());
    ll ans = 0;
    for (int i = 0;i<n;i += 2) ans += a[i];
    cout << ans;

    return 0;
}
```

---

### 352. P0169 — Merge Overlapping Intervals

**Topic:** Intervals  |  **Difficulty:** Medium  |  **Type:** Main

Given: list of closed intervals.

**Your task:** Merge intersecting closed intervals.

**Constraints:** 1 <= n <= 200000; -10^9 <= l <= r <= 10^9

**Input format:** n, then n closed intervals l r.

**Sample input**

```text
4
1 3
2 6
8 10
10 12
```

**Sample output**

```text
1 6
8 12
```

**Logic — three steps**

1. Sort closed intervals by their starting endpoints.
2. Merge into the current interval while the next start is at most the current end.
3. If there is a gap, begin a new merged interval.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<pair<ll,ll >> a(n),b;
    for (auto &[l,r]:a) cin >> l >> r;
    sort(a.begin(),a.end());
    for (auto p:a) {
        if (b.empty() || p.first>b.back().second) b.push_back(p);
        else b.back().second = max(b.back().second,p.second);
    }
    for (auto [l,r]:b) cout << l << " " << r << "\n";

    return 0;
}
```

---

### 353. V0169 — Merge Overlapping Intervals — variation

**Topic:** Intervals  |  **Difficulty:** Medium  |  **Type:** Variation

Given: sorted disjoint closed intervals and new interval.

**Parent task (context):** Merge intersecting closed intervals.

**Your modified task:** Insert a new interval into a sorted disjoint interval list.

**Constraints:** 0 <= n <= 200000; -10^9 <= l <= r <= 10^9; initial intervals sorted and disjoint

**Input format:** n, then n closed intervals, then new interval.

**Sample input**

```text
3
1 2
5 7
9 10
2 6
```

**Sample output**

```text
1 7
9 10
```

**Logic — three steps**

1. Insert the new interval among the existing intervals by start.
2. Scan all intervals in order, merging intersecting closed ranges.
3. Output the resulting sorted disjoint list.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<pair<ll,ll >> a(n+1),b;
    for (auto &[l,r]:a) cin >> l >> r;
    sort(a.begin(),a.end());
    for (auto p:a) {
        if (b.empty() || p.first>b.back().second) b.push_back(p);
        else b.back().second = max(b.back().second,p.second);
    }
    for (auto [l,r]:b) cout << l << " " << r << "\n";

    return 0;
}
```

---

### 354. P0170 — Interval Intersection

**Topic:** Intervals  |  **Difficulty:** Medium  |  **Type:** Main

Given: two sorted disjoint closed interval lists.

**Your task:** Return intersections of two disjoint sorted interval lists.

**Constraints:** 1 <= n,m <= 200000; -10^9 <= l <= r <= 10^9; each list sorted and internally disjoint

**Input format:** n m, then n closed intervals in A and m in B.

**Sample input**

```text
2 2
1 4
6 9
2 7
8 10
```

**Sample output**

```text
2 4
6 7
8 9
```

**Logic — three steps**

1. An overlap is [max(starts), min(ends)] when its start does not exceed its end.
2. Compare the current two intervals and print their overlap if any.
3. Advance the interval with the earlier end because it cannot overlap a later interval in the other list.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n,m;
    cin >> n >> m;
    vector<pair<ll,ll >> a(n),b(m);
    for (auto &[l,r]:a) cin >> l >> r;
    for (auto &[l,r]:b) cin >> l >> r;
    int i = 0,j = 0;
    while (i<n && j<m) {
        ll l = max(a[i].first,b[j].first), r = min(a[i].second,b[j].second);
        if (l <= r) cout << l << " " << r << "\n";
        if (a[i].second<b[j].second) i++;
        else j++;
    }

    return 0;
}
```

---

### 355. V0170 — Interval Intersection — variation

**Topic:** Intervals  |  **Difficulty:** Medium  |  **Type:** Variation

Given: two sorted disjoint half-open interval lists.

**Parent task (context):** Return intersections of two disjoint sorted interval lists.

**Your modified task:** Find the total length covered by both lists of half-open intervals.

**Constraints:** 1 <= n,m <= 200000; -10^9 <= l < r <= 10^9; lists sorted and internally disjoint

**Input format:** n m, then n half-open intervals in A and m in B.

**Sample input**

```text
2 2
1 4
6 9
2 7
8 10
```

**Sample output**

```text
4
```

**Logic — three steps**

1. A half-open overlap contributes max(0,min(ends)-max(starts)).
2. Use two pointers over the disjoint sorted lists.
3. Add the overlap length and advance the interval that ends first.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n,m;
    cin >> n >> m;
    vector<pair<ll,ll >> a(n),b(m);
    for (auto &[l,r]:a) cin >> l >> r;
    for (auto &[l,r]:b) cin >> l >> r;
    int i = 0,j = 0;
    ll ans = 0;
    while (i<n && j<m) {
        ll l = max(a[i].first,b[j].first),r = min(a[i].second,b[j].second);
        ans += max(0LL,r-l);
        if (a[i].second<b[j].second) i++;
        else j++;
    }
    cout << ans;

    return 0;
}
```

---

### 356. P0171 — Prefix Sum Queries

**Topic:** Prefix sums & range queries  |  **Difficulty:** Medium  |  **Type:** Main

Given: integer array a and inclusive range queries.

**Your task:** Answer static inclusive range sums.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; 1 <= q <= 200000; 0 <= l <= r < n

**Input format:** n q, then n values, then q inclusive zero-based ranges l r.

**Sample input**

```text
5 3
1 -2 3 4 5
0 2
2 4
1 1
```

**Sample output**

```text
2
12
-2
```

**Logic — three steps**

1. Build prefix sums where p[i] is the sum of the first i elements.
2. The sum from l to r inclusive is p[r+1]-p[l].
3. Compute prefixes once, then answer each query in constant time.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n,q;
    cin >> n >> q;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    vector<ll> p(n+1);
    for (int i = 0;i<n;i++) p[i+1] = p[i]+a[i];
    while (q--) {
        int l,r;
        cin >> l >> r;
        cout << p[r+1]-p[l] << "\n";
    }

    return 0;
}
```

---

### 357. V0171 — Prefix Sum Queries — variation

**Topic:** Prefix sums & range queries  |  **Difficulty:** Medium  |  **Type:** Variation

Given: integer array a and inclusive range queries.

**Parent task (context):** Answer static inclusive range sums.

**Your modified task:** Answer static range XOR queries.

**Constraints:** 1 <= n,q <= 200000; 0 <= a[i] <= 10^9; 0 <= l <= r < n

**Input format:** n q, then n values, then q inclusive zero-based ranges l r.

**Sample input**

```text
4 2
1 2 3 4
0 2
1 3
```

**Sample output**

```text
0
5
```

**Logic — three steps**

1. XOR cancels equal values, so the XOR of a prefix can remove another XOR prefix.
2. Build cumulative XOR instead of cumulative addition.
3. For [l,r], use p[r+1]^p[l].

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n,q;
    cin >> n >> q;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    vector<ll> p(n+1);
    for (int i = 0;i<n;i++) p[i+1] = p[i]^a[i];
    while (q--) {
        int l,r;
        cin >> l >> r;
        cout << (p[r+1]^p[l]) << "\n";
    }

    return 0;
}
```

---

### 358. P0172 — Prefix Maximum Queries

**Topic:** Prefix sums & range queries  |  **Difficulty:** Medium  |  **Type:** Main

Given: integer array a and valid prefix-end queries.

**Your task:** Answer maximum of prefixes ending at input indices.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; 1 <= q <= 200000; 0 <= i < n

**Input format:** n q, n values, then q ending indices i.

**Sample input**

```text
5 3
2 -1 7 3 8
0
3
4
```

**Sample output**

```text
2
7
8
```

**Logic — three steps**

1. The maximum of prefix i is the larger of a[i] and the preceding prefix maximum.
2. Build this value once for every index.
3. Return the stored maximum for each requested inclusive prefix.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n,q;
    cin >> n >> q;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    vector<ll> p(n);
    p[0] = a[0];
    for (int i = 1;i<n;i++) p[i] = max(p[i-1],a[i]);
    while (q--) {
        int i;
        cin >> i;
        cout << p[i] << "\n";
    }

    return 0;
}
```

---

### 359. V0172 — Prefix Maximum Queries — variation

**Topic:** Prefix sums & range queries  |  **Difficulty:** Medium  |  **Type:** Variation

Given: integer array a and valid suffix-start queries.

**Parent task (context):** Answer maximum of prefixes ending at input indices.

**Your modified task:** Answer minimum of suffixes starting at input indices.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; 1 <= q <= 200000; 0 <= i < n

**Input format:** n q, n values, then q starting indices i.

**Sample input**

```text
5 3
2 -1 7 3 8
0
2
4
```

**Sample output**

```text
-1
3
8
```

**Logic — three steps**

1. Suffix minima follow the same recurrence but in reverse order.
2. Initialize with the last value and walk toward the first.
3. Return the precomputed minimum for the requested starting position.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n,q;
    cin >> n >> q;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    vector<ll> p(n);
    p[n-1] = a[n-1];
    for (int i = n-2;i >= 0;i--) p[i] = min(p[i+1],a[i]);
    while (q--) {
        int i;
        cin >> i;
        cout << p[i] << "\n";
    }

    return 0;
}
```

---

### 360. P0173 — Equilibrium Index

**Topic:** Prefix sums & range queries  |  **Difficulty:** Medium  |  **Type:** Main

Given: integer array a.

**Your task:** Find an index where sums to its left and right match.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
6
-7 1 5 2 -4 3
```

**Sample output**

```text
3
```

**Logic — three steps**

1. Compute the total array sum and maintain a running left sum.
2. At index i, the right sum is total-left-a[i].
3. Return the first equal split, or -1 if no index balances.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    ll total = accumulate(a.begin(),a.end(),0LL),left = 0;
    for (int i = 0;i<n;i++) {
        if (left == total-left-a[i]) {
            cout << i;
            return 0;
        }
        left += a[i];
    }
    cout << -1;

    return 0;
}
```

---

### 361. V0173 — Equilibrium Index — variation

**Topic:** Prefix sums & range queries  |  **Difficulty:** Medium  |  **Type:** Variation

Given: integer array a.

**Parent task (context):** Find an index where sums to its left and right match.

**Your modified task:** Print every equilibrium index in increasing order.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
3
0 0 0
```

**Sample output**

```text
0 1 2
```

**Logic — three steps**

1. At each i, compute the right sum without iterating the suffix.
2. Compare the accumulated left sum with total-left-a[i].
3. Print every matching position and continue the scan.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    ll total = accumulate(a.begin(),a.end(),0LL),left = 0;
    for (int i = 0;i<n;i++) {
        if (left == total-left-a[i]) cout << i << " ";
        left += a[i];
    }

    return 0;
}
```

---

### 362. P0174 — Range Average

**Topic:** Prefix sums & range queries  |  **Difficulty:** Hard  |  **Type:** Main

Given: integer array a and inclusive queries.

**Your task:** Return the average of each queried inclusive range as a reduced fraction.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; 1 <= q <= 200000; 0 <= l <= r < n

**Input format:** n q, then n values, then q inclusive zero-based ranges l r.

**Sample input**

```text
4 2
1 2 4 -3
0 1
1 3
```

**Sample output**

```text
3/2
1/1
```

**Logic — three steps**

1. Compute the interval sum with prefix differences.
2. The denominator is the interval length, always positive.
3. Divide numerator and denominator by their greatest common divisor to reduce the fraction.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n,q;
    cin >> n >> q;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    vector<ll> p(n+1);
    for (int i = 0;i<n;i++) p[i+1] = p[i]+a[i];
    while (q--) {
        int l,r;
        cin >> l >> r;
        ll s = p[r+1]-p[l],d = r-l+1,g = gcd(abs(s),d);
        cout << s/g << "/" << d/g << "\n";
    }

    return 0;
}
```

---

### 363. V0174 — Range Average — variation

**Topic:** Prefix sums & range queries  |  **Difficulty:** Hard  |  **Type:** Variation

Given: integer array a and inclusive queries.

**Parent task (context):** Return the average of each queried inclusive range as a reduced fraction.

**Your modified task:** Find whether a queried range has integer average.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; 1 <= q <= 200000; 0 <= l <= r < n

**Input format:** n q, then n values, then q inclusive zero-based ranges l r.

**Sample input**

```text
4 2
1 2 4 -3
0 1
1 3
```

**Sample output**

```text
NO
YES
```

**Logic — three steps**

1. A range average is an integer exactly when its sum is divisible by its length.
2. Calculate the range sum using the prefix array.
3. Output YES if the remainder is zero.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n,q;
    cin >> n >> q;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    vector<ll> p(n+1);
    for (int i = 0;i<n;i++) p[i+1] = p[i]+a[i];
    while (q--) {
        int l,r;
        cin >> l >> r;
        cout << ((p[r+1]-p[l])%(r-l+1) == 0?"YES":"NO") << "\n";
    }

    return 0;
}
```

---

### 364. P0175 — Sum K Consecutive

**Topic:** Prefix sums & range queries  |  **Difficulty:** Medium  |  **Type:** Main

Given: integer array a and valid positive k.

**Your task:** Print sums of every window of fixed length k.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; 1 <= k <= n

**Input format:** n k, then n values.

**Sample input**

```text
5 3
1 2 3 4 5
```

**Sample output**

```text
6 9 12
```

**Logic — three steps**

1. Compute the first window sum from k elements.
2. Shifting one position removes the old left value and adds the new right value.
3. Print all n-k+1 sums in order.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    ll s = accumulate(a.begin(),a.begin()+k,0LL);
    cout << s;
    for (int i = k;i<n;i++) {
        s += a[i]-a[i-k];
        cout << " " << s;
    }

    return 0;
}
```

---

### 365. V0175 — Sum K Consecutive — variation

**Topic:** Prefix sums & range queries  |  **Difficulty:** Medium  |  **Type:** Variation

Given: integer array a, k and target.

**Parent task (context):** Print sums of every window of fixed length k.

**Your modified task:** Print all fixed windows whose sum equals target.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; 1 <= k <= n; |target| <= 2*10^14

**Input format:** n k target, then n values; output zero-based matching window starts.

**Sample input**

```text
5 2 5
1 4 1 4 2
```

**Sample output**

```text
0 1 2
```

**Logic — three steps**

1. Maintain the sum of exactly k consecutive elements.
2. Compare that sum with the target at each start.
3. Slide by removing the outgoing element and adding the incoming element.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n,k;
    ll target;
    cin >> n >> k >> target;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    ll s = accumulate(a.begin(),a.begin()+k,0LL);
    for (int l = 0;l+k <= n;l++) {
        if (s == target) cout << l << " ";
        if (l+k<n) s += a[l+k]-a[l];
    }

    return 0;
}
```

---

### 366. P0176 — Maximum Fixed Window

**Topic:** Prefix sums & range queries  |  **Difficulty:** Medium  |  **Type:** Main

Given: integer array a and valid positive k.

**Your task:** Find maximum sum among all length-k subarrays.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; 1 <= k <= n

**Input format:** n k, then n values.

**Sample input**

```text
5 2
-5 -1 -3 7 2
```

**Sample output**

```text
9
```

**Logic — three steps**

1. Maintain one running sum for the fixed window size.
2. After every slide, compare with the maximum seen.
3. Initialize the maximum from the first real window to handle all-negative inputs.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    ll s = accumulate(a.begin(),a.begin()+k,0LL),best = s;
    for (int i = k;i<n;i++) {
        s += a[i]-a[i-k];
        best = max(best,s);
    }
    cout << best;

    return 0;
}
```

---

### 367. V0176 — Maximum Fixed Window — variation

**Topic:** Prefix sums & range queries  |  **Difficulty:** Medium  |  **Type:** Variation

Given: integer array a and valid positive k.

**Parent task (context):** Find maximum sum among all length-k subarrays.

**Your modified task:** Find the smallest starting index of a minimum-sum length-k window.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; 1 <= k <= n

**Input format:** n k, then n integers.

**Sample input**

```text
5 2
2 1 2 1 4
```

**Sample output**

```text
0
```

**Logic — three steps**

1. Compare fixed-size window sums as they slide left-to-right.
2. Store the smallest sum and its starting index.
3. Update only for a strictly smaller sum to retain the earliest tied index.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    ll s = accumulate(a.begin(),a.begin()+k,0LL),best = s;
    int idx = 0;
    for (int i = k;i<n;i++) {
        s += a[i]-a[i-k];
        if (s<best) {
            best = s;
            idx = i-k+1;
        }
    }
    cout << idx;

    return 0;
}
```

---

### 368. P0177 — Count Subarray Sum K

**Topic:** Prefix sums & range queries  |  **Difficulty:** Medium  |  **Type:** Main

Given: integer array a and target k.

**Your task:** Count subarrays summing to k including negative values.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; |k| <= 2*10^14

**Input format:** n k, then n values.

**Sample input**

```text
5 3
1 2 -1 3 0
```

**Sample output**

```text
3
```

**Logic — three steps**

1. A subarray ending at the current prefix has sum k when an earlier prefix equals current-k.
2. Count previous prefix sums in a frequency map, starting with the empty prefix zero.
3. Add the number of matching earlier prefixes before recording the current prefix.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    unordered_map<ll,ll> f;
    f[0] = 1;
    ll p = 0,ans = 0;
    for (ll x:a) {
        p += x;
        ans += f[p-k];
        f[p]++;
    }
    cout << ans;

    return 0;
}
```

---

### 369. V0177 — Count Subarray Sum K — variation

**Topic:** Prefix sums & range queries  |  **Difficulty:** Medium  |  **Type:** Variation

Given: integer array a and target k.

**Parent task (context):** Count subarrays summing to k including negative values.

**Your modified task:** Count subarrays with XOR equal to k.

**Constraints:** 1 <= n <= 200000; 0 <= a[i],k <= 10^9

**Input format:** n k, then n integers.

**Sample input**

```text
4 6
4 2 2 6
```

**Sample output**

```text
3
```

**Logic — three steps**

1. Prefix XORs cancel, so a subarray XOR is currentPrefix XOR priorPrefix.
2. To obtain k, the prior prefix must equal currentPrefix XOR k.
3. Count prior prefixes in a hash map, then insert the current one.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    unordered_map<ll,ll> f;
    f[0] = 1;
    ll p = 0,ans = 0;
    for (ll x:a) {
        p^=x;
        ans += f[p^k];
        f[p]++;
    }
    cout << ans;

    return 0;
}
```

---

### 370. P0178 — Longest Subarray Sum K

**Topic:** Prefix sums & range queries  |  **Difficulty:** Medium  |  **Type:** Main

Given: integer array a and target k.

**Your task:** Find longest nonempty subarray with exact sum k.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; |k| <= 2*10^14

**Input format:** n k, then n values; output 0 if no nonempty interval exists.

**Sample input**

```text
6 3
1 -1 5 -2 3 0
```

**Sample output**

```text
4
```

**Logic — three steps**

1. A sum-k interval is identified by two prefix sums differing by k.
2. Store the earliest index of each prefix to maximize a later distance.
3. Look up current-k and update the longest length.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    unordered_map<ll,int> first;
    first[0] = -1;
    ll p = 0;
    int best = 0;
    for (int i = 0;i<n;i++) {
        p += a[i];
        auto it = first.find(p-k);
        if (it != first.end()) best = max(best,i-it->second);
        first.emplace(p,i);
    }
    cout << best;

    return 0;
}
```

---

### 371. V0178 — Longest Subarray Sum K — variation

**Topic:** Prefix sums & range queries  |  **Difficulty:** Medium  |  **Type:** Variation

Given: integer array a and target k.

**Parent task (context):** Find longest nonempty subarray with exact sum k.

**Your modified task:** Find shortest nonempty subarray with exact sum k.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; |k| <= 2*10^14

**Input format:** n k, then n values; output -1 if no nonempty interval exists.

**Sample input**

```text
5 3
1 2 0 3 4
```

**Sample output**

```text
1
```

**Logic — three steps**

1. Use the same prefix difference condition as the longest-sum problem.
2. For the shortest interval, save the most recent index of each earlier prefix.
3. Check before updating so zero-length intervals are not counted.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    unordered_map<ll,int> recent;
    recent[0] = -1;
    ll p = 0;
    int best = INT_MAX;
    for (int i = 0;i<n;i++) {
        p += a[i];
        auto it = recent.find(p-k);
        if (it != recent.end()) best = min(best,i-it->second);
        recent[p] = i;
    }
    cout << (best == INT_MAX?-1:best);

    return 0;
}
```

---

### 372. P0179 — Equal Zeros and Ones

**Topic:** Prefix sums & range queries  |  **Difficulty:** Medium  |  **Type:** Main

Given: a binary array.

**Your task:** Find the longest binary subarray with equal counts.

**Constraints:** 1 <= n <= 200000; a[i] in {0,1}

**Input format:** n, then n integers a[i].

**Sample input**

```text
6
0 1 0 0 1 1
```

**Sample output**

```text
6
```

**Logic — three steps**

1. Treat every zero as -1 and every one as +1.
2. A balanced subarray then has sum zero, so its endpoints have equal prefix sums.
3. Save the earliest occurrence of each prefix and maximize distance.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    unordered_map<int,int> first;
    first[0] = -1;
    int p = 0,best = 0;
    for (int i = 0;i<n;i++) {
        p += (a[i]?1:-1);
        if (first.count(p)) best = max(best,i-first[p]);
        else first[p] = i;
    }
    cout << best;

    return 0;
}
```

---

### 373. V0179 — Equal Zeros and Ones — variation

**Topic:** Prefix sums & range queries  |  **Difficulty:** Medium  |  **Type:** Variation

Given: a binary array.

**Parent task (context):** Find the longest binary subarray with equal counts.

**Your modified task:** Count all balanced binary subarrays.

**Constraints:** 1 <= n <= 200000; a[i] in {0,1}

**Input format:** n, then n integers a[i].

**Sample input**

```text
4
0 1 0 1
```

**Sample output**

```text
4
```

**Logic — three steps**

1. Replace zero by -1 to turn equal counts into zero sum.
2. Each repeated prefix creates one balanced interval with every earlier equal prefix.
3. Accumulate earlier-prefix frequencies.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    unordered_map<int,ll> f;
    f[0] = 1;
    int p = 0;
    ll ans = 0;
    for (ll x:a) {
        p += (x?1:-1);
        ans += f[p];
        f[p]++;
    }
    cout << ans;

    return 0;
}
```

---

### 374. P0180 — Subarrays Divisible by K

**Topic:** Prefix sums & range queries  |  **Difficulty:** Medium  |  **Type:** Main

Given: integer array a and positive k.

**Your task:** Count subarrays whose sum is divisible by k.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; 1 <= k <= 10^9

**Input format:** n k, then n values.

**Sample input**

```text
6 5
4 5 0 -2 -3 1
```

**Sample output**

```text
7
```

**Logic — three steps**

1. An interval sum is divisible by k when both endpoint prefixes have the same remainder modulo k.
2. Normalize negative remainders into 0..k-1.
3. Count earlier prefixes with the same remainder before adding the new one.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    unordered_map<ll,ll> f;
    f[0] = 1;
    ll p = 0,ans = 0;
    for (ll x:a) {
        p = (p+x%k+k)%k;
        ans += f[p];
        f[p]++;
    }
    cout << ans;

    return 0;
}
```

---

### 375. V0180 — Subarrays Divisible by K — variation

**Topic:** Prefix sums & range queries  |  **Difficulty:** Medium  |  **Type:** Variation

Given: integer array a and positive k.

**Parent task (context):** Count subarrays whose sum is divisible by k.

**Your modified task:** Find the longest subarray whose sum is divisible by k.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; 1 <= k <= 10^9

**Input format:** n k, then n integers.

**Sample input**

```text
5 3
2 1 4 5 2
```

**Sample output**

```text
4
```

**Logic — three steps**

1. Equal normalized prefix remainders identify a divisible interval.
2. Remember the earliest index for each remainder.
3. At every repeat, maximize the distance from that earliest index.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    unordered_map<ll,int> first;
    first[0] = -1;
    ll p = 0;
    int best = 0;
    for (int i = 0;i<n;i++) {
        p = (p+a[i]%k+k)%k;
        auto it = first.find(p);
        if (it != first.end()) best = max(best,i-it->second);
        else first[p] = i;
    }
    cout << best;

    return 0;
}
```

---

### 376. P0181 — Difference Array Updates

**Topic:** Prefix sums & range queries  |  **Difficulty:** Medium  |  **Type:** Main

Given: initial array and inclusive range add operations.

**Your task:** Apply offline inclusive range additions then print final values.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; 1 <= q <= 200000; 0 <= l <= r < n; |x| <= 10^9

**Input format:** n q, n initial values, then q updates l r x.

**Sample input**

```text
5 2
1 2 3 4 5
1 3 10
0 1 -2
```

**Sample output**

```text
-1 10 13 14 5
```

**Logic — three steps**

1. A range update can be represented by a start change and an end cancellation.
2. Add x at l and subtract x at r+1 in a difference array.
3. Prefix-sum the changes and add them to the original values.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n,q;
    cin >> n >> q;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    vector<ll> d(n+1);
    while (q--) {
        int l,r;
        ll x;
        cin >> l >> r >> x;
        d[l] += x;
        d[r+1] -= x;
    }
    ll s = 0;
    for (int i = 0;i<n;i++) {
        s += d[i];
        cout << a[i]+s << " ";
    }

    return 0;
}
```

---

### 377. V0181 — Difference Array Updates — variation

**Topic:** Prefix sums & range queries  |  **Difficulty:** Medium  |  **Type:** Variation

Given: initial array and range arithmetic-progression add operations.

**Parent task (context):** Apply offline inclusive range additions then print final values.

**Your modified task:** Apply arithmetic-progression additions to inclusive ranges.

**Constraints:** 1 <= n,q <= 200000; |a[i]|,|s|,|d| <= 10^6; 0 <= l <= r < n

**Input format:** n q, n initial values, q updates l r s d adding s+(i-l)*d.

**Sample input**

```text
5 2
0 0 0 0 0
1 3 2 3
0 2 1 1
```

**Sample output**

```text
1 4 8 8 0
```

**Logic — three steps**

1. On [l,r], the added term at i equals d*i+(s-d*l).
2. Maintain separate difference arrays for the active slope and intercept.
3. Prefix both coefficient arrays and evaluate the resulting linear function at each index.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n,q;
    cin >> n >> q;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    vector<ll> da(n+1),db(n+1);
    while (q--) {
        int l,r;
        ll s,d;
        cin >> l >> r >> s >> d;
        ll b = s-d*l;
        da[l] += d;
        da[r+1] -= d;
        db[l] += b;
        db[r+1] -= b;
    }
    ll d = 0,b = 0;
    for (int i = 0;i<n;i++) {
        d += da[i];
        b += db[i];
        cout << a[i]+d*i+b << " ";
    }

    return 0;
}
```

---

### 378. P0182 — Range Coverage

**Topic:** Prefix sums & range queries  |  **Difficulty:** Medium  |  **Type:** Main

Given: length n and inclusive integer intervals.

**Your task:** Count how many inclusive integer intervals cover each position 1..n.

**Constraints:** 1 <= n <= 200000; 0 <= q <= 200000; 1 <= l <= r <= n

**Input format:** n q, then q inclusive 1-based intervals l r.

**Sample input**

```text
5 3
1 3
2 4
4 5
```

**Sample output**

```text
1 2 2 2 1
```

**Logic — three steps**

1. Each interval starts one new covering segment at l.
2. Remove that contribution immediately after r with a negative difference at r+1.
3. Prefix sums give the coverage at every position.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n,q;
    cin >> n >> q;
    vector<int> d(n+2);
    while (q--) {
        int l,r;
        cin >> l >> r;
        d[l]++;
        d[r+1]--;
    }
    for (int i = 1;i <= n;i++) d[i] += d[i-1];
    for (int i = 1;i <= n;i++) cout << d[i] << " ";

    return 0;
}
```

---

### 379. V0182 — Range Coverage — variation

**Topic:** Prefix sums & range queries  |  **Difficulty:** Medium  |  **Type:** Variation

Given: length n and inclusive integer intervals.

**Parent task (context):** Count how many inclusive integer intervals cover each position 1..n.

**Your modified task:** Find all positions with maximum coverage.

**Constraints:** 1 <= n <= 200000; 0 <= q <= 200000; 1 <= l <= r <= n

**Input format:** n q, then q inclusive 1-based intervals l r.

**Sample input**

```text
5 3
1 3
2 4
4 5
```

**Sample output**

```text
2 3 4
```

**Logic — three steps**

1. Use difference events to compute coverage for every position.
2. Find the largest value in the resulting coverage array.
3. Print all 1-based positions attaining that value.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n,q;
    cin >> n >> q;
    vector<int> d(n+2);
    while (q--) {
        int l,r;
        cin >> l >> r;
        d[l]++;
        d[r+1]--;
    }
    for (int i = 1;i <= n;i++) d[i] += d[i-1];
    int best = *max_element(d.begin()+1,d.begin()+n+1);
    for (int i = 1;i <= n;i++) if (d[i] == best) cout << i << " ";

    return 0;
}
```

---

### 380. P0183 — Product Except Self

**Topic:** Prefix sums & range queries  |  **Difficulty:** Hard  |  **Type:** Main

Given: integer array a.

**Your task:** Return products excluding each index without division.

**Constraints:** 1 <= n <= 200000; |a[i]| <= 10^9; all prefix, suffix, and product-except-self results fit signed 64 bits

**Input format:** n, then n integers a[i].

**Sample input**

```text
4
1 2 3 4
```

**Sample output**

```text
24 12 8 6
```

**Logic — three steps**

1. Compute each position's product of elements strictly before it.
2. Traverse backward while keeping the product strictly after the current position.
3. Multiply the two independent products; no division is necessary, even with zeros.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    vector<ll> ans(n);
    ll p = 1;
    for (int i = 0;i<n;i++) {
        ans[i] = p;
        p *= a[i];
    }
    p = 1;
    for (int i = n-1;i >= 0;i--) {
        ans[i] *= p;
        p *= a[i];
    }
    for (ll x:ans) cout << x << " ";

    return 0;
}
```

---

### 381. V0183 — Product Except Self — variation

**Topic:** Prefix sums & range queries  |  **Difficulty:** Hard  |  **Type:** Variation

Given: integer array a and prime modulus.

**Parent task (context):** Return products excluding each index without division.

**Your modified task:** Return products excluding each index modulo a supplied prime, allowing zeros.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; 2 <= k <= 10^9; k prime

**Input format:** n k, then n integers, where k is the modulus.

**Sample input**

```text
4 7
2 0 3 4
```

**Sample output**

```text
0 3 0 0
```

**Logic — three steps**

1. Prefix and suffix multiplication works modulo m just as it does over integers.
2. Normalize each element before multiplying to avoid negative residues.
3. Multiply the products on either side of each index; zero needs no special division rule.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    vector<ll> ans(n);
    ll p = 1%k;
    auto mod = [&](ll x) {
        return (x%k+k)%k;
    };
    for (int i = 0;i<n;i++) {
        ans[i] = p;
        p = p*mod(a[i])%k;
    }
    p = 1%k;
    for (int i = n-1;i >= 0;i--) {
        ans[i] = ans[i]*p%k;
        p = p*mod(a[i])%k;
    }
    for (ll x:ans) cout << x << " ";

    return 0;
}
```

---

### 382. P0184 — Prefix and Suffix GCD

**Topic:** Prefix sums & range queries  |  **Difficulty:** Medium  |  **Type:** Main

Given: integer array a.

**Your task:** Find GCD of all elements except each index.

**Constraints:** 1 <= n <= 200000; 1 <= a[i] <= 10^9; empty GCD is 0

**Input format:** n, then n integers a[i].

**Sample input**

```text
4
6 10 15 21
```

**Sample output**

```text
1 3 1 1
```

**Logic — three steps**

1. GCD is associative and gcd(0,x)=x.
2. Precompute GCD of all prefixes and suffixes.
3. For each index, combine the prefix strictly before it and the suffix strictly after it.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    vector<ll> p(n+1),s(n+1);
    for (int i = 0;i<n;i++) p[i+1] = gcd(p[i],a[i]);
    for (int i = n-1;i >= 0;i--) s[i] = gcd(s[i+1],a[i]);
    for (int i = 0;i<n;i++) cout << gcd(p[i],s[i+1]) << " ";

    return 0;
}
```

---

### 383. V0184 — Prefix and Suffix GCD — variation

**Topic:** Prefix sums & range queries  |  **Difficulty:** Medium  |  **Type:** Variation

Given: integer array a and ranges to delete.

**Parent task (context):** Find GCD of all elements except each index.

**Your modified task:** Answer GCD queries after deleting an inclusive contiguous range.

**Constraints:** 1 <= n,q <= 200000; 1 <= a[i] <= 10^9; 0 <= l <= r < n

**Input format:** n q, then n values, then q inclusive zero-based ranges l r.

**Sample input**

```text
4 2
6 10 15 21
1 2
0 3
```

**Sample output**

```text
3
0
```

**Logic — three steps**

1. Deleting inclusive range [l,r] leaves only two disjoint portions.
2. Prefix and suffix GCD arrays summarize those portions.
3. Combine p[l] with s[r+1], with gcd of an empty remainder defined as zero.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n,q;
    cin >> n >> q;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    vector<ll> p(n+1),s(n+1);
    for (int i = 0;i<n;i++) p[i+1] = gcd(p[i],a[i]);
    for (int i = n-1;i >= 0;i--) s[i] = gcd(s[i+1],a[i]);
    while (q--) {
        int l,r;
        cin >> l >> r;
        cout << gcd(p[l],s[r+1]) << "\n";
    }

    return 0;
}
```

---

### 384. P0185 — Two-Dimensional Prefix Sum

**Topic:** Prefix sums & range queries  |  **Difficulty:** Medium  |  **Type:** Main

Given: rectangular integer matrix and rectangle queries.

**Your task:** Answer rectangle sum queries on a matrix.

**Constraints:** 1 <= r,c <= 1000; r*c <= 10^6; 1 <= q <= 200000; |a[i][j]| <= 10^9; valid rectangles

**Input format:** r c q, then the matrix and q zero-based inclusive rectangles r1 c1 r2 c2.

**Sample input**

```text
2 3 2
1 2 3
4 5 6
0 0 1 1
1 1 1 2
```

**Sample output**

```text
12
11
```

**Logic — three steps**

1. Build a 2D prefix table of cell values.
2. A prefix rectangle adds the top and left prefixes, subtracts the duplicated overlap, then adds the current cell.
3. Use inclusion-exclusion of four prefix cells for every query.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int r,c,q;
    cin >> r >> c >> q;
    vector<vector<ll >> p(r+1,vector<ll>(c+1));
    for (int i = 1;i <= r;i++) for (int j = 1;j <= c;j++) {
        ll x;
        cin >> x;
        p[i][j] = p[i-1][j]+p[i][j-1]-p[i-1][j-1]+x;
    }
    while (q--) {
        int a,b,d,e;
        cin >> a >> b >> d >> e;
        cout << p[d+1][e+1]-p[a][e+1]-p[d+1][b]+p[a][b] << "\n";
    }

    return 0;
}
```

---

### 385. V0185 — Two-Dimensional Prefix Sum — variation

**Topic:** Prefix sums & range queries  |  **Difficulty:** Medium  |  **Type:** Variation

Given: binary matrix and rectangle queries.

**Parent task (context):** Answer rectangle sum queries on a matrix.

**Your modified task:** Answer counts of cells equal to 1 in queried rectangles.

**Constraints:** 1 <= r,c <= 1000; r*c <= 10^6; 1 <= q <= 200000; |a[i][j]| <= 10^9; valid rectangles

**Input format:** r c q, then the matrix and q zero-based inclusive rectangles r1 c1 r2 c2.

**Sample input**

```text
2 3 2
1 0 1
0 1 1
0 0 1 1
0 2 1 2
```

**Sample output**

```text
2
2
```

**Logic — three steps**

1. Build a 2D prefix table of indicators of cells equal to 1.
2. A prefix rectangle adds the top and left prefixes, subtracts the duplicated overlap, then adds the current cell.
3. Use inclusion-exclusion of four prefix cells for every query.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int r,c,q;
    cin >> r >> c >> q;
    vector<vector<ll >> p(r+1,vector<ll>(c+1));
    for (int i = 1;i <= r;i++) for (int j = 1;j <= c;j++) {
        ll x;
        cin >> x;
        p[i][j] = p[i-1][j]+p[i][j-1]-p[i-1][j-1]+(x == 1);
    }
    while (q--) {
        int a,b,d,e;
        cin >> a >> b >> d >> e;
        cout << p[d+1][e+1]-p[a][e+1]-p[d+1][b]+p[a][b] << "\n";
    }

    return 0;
}
```

---

### 386. P0186 — Matrix Difference Updates

**Topic:** Prefix sums & range queries  |  **Difficulty:** Hard  |  **Type:** Main

Given: zero matrix dimensions and rectangle additions.

**Your task:** Apply offline rectangle additions to a zero matrix.

**Constraints:** 1 <= r,c <= 1000; r*c <= 10^6; 0 <= q <= 200000; |update| <= 10^9; valid zero-based rectangles

**Input format:** r c q, then q lines r1 c1 r2 c2 x.

**Sample input**

```text
3 3 2
0 0 1 1 2
1 1 2 2 3
```

**Sample output**

```text
2 2 0
2 5 3
0 3 3
```

**Logic — three steps**

1. An inclusive rectangle addition has four signed corner events in 2D difference space.
2. Add at its top-left and bottom-right cancellation corner; subtract at the other two corners.
3. Use 2D prefix sums to reconstruct every final cell.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int r,c,q;
    cin >> r >> c >> q;
    vector<vector<ll >> d(r+1,vector<ll>(c+1));
    while (q--) {
        int a,b,h,w;
        ll x;
        cin >> a >> b >> h >> w >> x;
        d[a][b] += x;
        d[h+1][b] -= x;
        d[a][w+1] -= x;
        d[h+1][w+1] += x;
    }
    for (int i = 0;i<r;i++) {
        for (int j = 0;j<c;j++) {
            if (i) d[i][j] += d[i-1][j];
            if (j) d[i][j] += d[i][j-1];
            if (i && j) d[i][j] -= d[i-1][j-1];
            cout << d[i][j] << " ";
        }
        cout << "\n";
    }

    return 0;
}
```

---

### 387. V0186 — Matrix Difference Updates — variation

**Topic:** Prefix sums & range queries  |  **Difficulty:** Expert  |  **Type:** Variation

Given: large dimensions and sparse rectangle additions.

**Parent task (context):** Apply offline rectangle additions to a zero matrix.

**Your modified task:** Find the largest final cell after rectangle updates without storing an enormous grid; coordinates sparse.

**Constraints:** 1 <= r,c <= 10^9; 0 <= q <= 1000; |update| <= 10^9; valid zero-based rectangles

**Input format:** r c q, then q inclusive updates r1 c1 r2 c2 x; initial matrix is zero.

**Sample input**

```text
1000000000 1000000000 2
0 0 4 4 2
2 2 7 7 3
```

**Sample output**

```text
5
```

**Logic — three steps**

1. Only coordinates at rectangle boundaries cause value changes; collect starts and end+1, plus domain boundaries.
2. Compress both dimensions so each compressed cell represents a constant-valued block.
3. Apply 2D corner differences and take the maximum over nonempty compressed blocks.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll r,c;
    int q;
    cin >> r >> c >> q;
    vector<array<ll,5 >> ops(q);
    vector<ll> x = {0,r},y = {0,c};
    for (auto &o:ops) {
        for (ll &v:o) cin >> v;
        o[2]++;
        o[3]++;
        x.push_back(o[0]);
        x.push_back(o[2]);
        y.push_back(o[1]);
        y.push_back(o[3]);
    }
    sort(x.begin(),x.end());
    x.erase(unique(x.begin(),x.end()),x.end());
    sort(y.begin(),y.end());
    y.erase(unique(y.begin(),y.end()),y.end());
    int n = x.size(),m = y.size();
    vector<vector<ll >> d(n,vector<ll>(m));
    for (auto o:ops) {
        int a = lower_bound(x.begin(),x.end(),o[0])-x.begin(),b = lower_bound(y.begin(),y.end(),o[1])-y.begin(),i = lower_bound(x.begin(),x.end(),o[2])-x.begin(),j = lower_bound(y.begin(),y.end(),o[3])-y.begin();
        d[a][b] += o[4];
        d[i][b] -= o[4];
        d[a][j] -= o[4];
        d[i][j] += o[4];
    }
    ll best = LLONG_MIN;
    for (int i = 0;i<n-1;i++) for (int j = 0;j<m-1;j++) {
        if (i)d[i][j] += d[i-1][j];
        if (j)d[i][j] += d[i][j-1];
        if (i && j)d[i][j] -= d[i-1][j-1];
        best = max(best,d[i][j]);
    }
    cout << best;

    return 0;
}
```

---

### 388. P0187 — Minimum Difference Window

**Topic:** Array patterns  |  **Difficulty:** Medium  |  **Type:** Main

Given: integer array a and selection size k.

**Your task:** Choose k values minimizing max-minus-min.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; 1 <= k <= n

**Input format:** n k, then n integers.

**Sample input**

```text
6 3
10 1 20 3 5 8
```

**Sample output**

```text
4
```

**Logic — three steps**

1. In a sorted sequence, any k chosen values can be replaced by a consecutive group between their extremes without increasing the range.
2. Sort and evaluate each consecutive group of length k.
3. Minimize its last value minus its first value.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    sort(a.begin(),a.end());
    ll best = LLONG_MAX;
    for (int i = 0;i+k <= n;i++) best = min(best,a[i+k-1]-a[i]);
    cout << best;

    return 0;
}
```

---

### 389. V0187 — Minimum Difference Window — variation

**Topic:** Array patterns  |  **Difficulty:** Medium  |  **Type:** Variation

Given: integer array a, k and nonnegative d.

**Parent task (context):** Choose k values minimizing max-minus-min.

**Your modified task:** Choose k values maximizing the minimum value subject to max-minus-min at most d.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; 1 <= k <= n; 0 <= d <= 2*10^9

**Input format:** n k d, then n integers. Output the best minimum, or -1 if none.

**Sample input**

```text
6 3 5
10 2 3 4 11 12
```

**Sample output**

```text
10
```

**Logic — three steps**

1. Sort values so each possible minimum can be tested using the next k-1 values.
2. A minimum at i is feasible if a[i+k-1]-a[i]<=d.
3. Keep the largest feasible minimum.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n,k;
    ll d;
    cin >> n >> k >> d;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    sort(a.begin(),a.end());
    ll best = LLONG_MIN;
    for (int i = 0;i+k <= n;i++) if (a[i+k-1]-a[i] <= d) best = max(best,a[i]);
    cout << (best == LLONG_MIN?-1:best);

    return 0;
}
```

---

### 390. P0188 — Housing

**Topic:** Array patterns  |  **Difficulty:** Medium  |  **Type:** Main

Given: positive housing costs and target.

**Your task:** List contiguous positive-cost segments having target sum.

**Constraints:** 1 <= n <= 200000; 1 <= a[i] <= 10^9; 1 <= k <= 2*10^14

**Input format:** n k, then n positive costs; output zero-based inclusive endpoints.

**Sample input**

```text
6 5
1 2 3 2 1 4
```

**Sample output**

```text
1 2
2 3
4 5
```

**Logic — three steps**

1. Because all costs are positive, adding a right element strictly increases the window sum.
2. Move left forward while the total exceeds the target.
3. When the sum equals the target, print the current pair of inclusive boundaries.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    int l = 0;
    ll sum = 0;
    for (int r = 0;r<n;r++) {
        sum += a[r];
        while (l <= r && sum>k) sum -= a[l++];
        if (l <= r && sum == k) cout << l << " " << r << "\n";
    }

    return 0;
}
```

---

### 391. V0188 — Housing — variation

**Topic:** Array patterns  |  **Difficulty:** Medium  |  **Type:** Variation

Given: nonnegative housing costs and budget.

**Parent task (context):** List contiguous positive-cost segments having target sum.

**Your modified task:** Find the longest segment of nonnegative costs with sum at most budget.

**Constraints:** 1 <= n <= 200000; 0 <= a[i] <= 10^9; 0 <= k <= 2*10^14

**Input format:** n k, then n integers.

**Sample input**

```text
6 5
2 0 3 1 0 4
```

**Sample output**

```text
4
```

**Logic — three steps**

1. Nonnegative costs allow a sliding window because removing elements cannot increase the sum.
2. Expand the right end and shrink the left while the sum is over budget.
3. Track the longest remaining feasible window.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    int l = 0,best = 0;
    ll sum = 0;
    for (int r = 0;r<n;r++) {
        sum += a[r];
        while (l <= r && sum>k) sum -= a[l++];
        best = max(best,r-l+1);
    }
    cout << best;

    return 0;
}
```

---

### 392. P0189 — Longest Mountain

**Topic:** Array patterns  |  **Difficulty:** Medium  |  **Type:** Main

Given: integer array a.

**Your task:** Find longest strictly increasing then strictly decreasing contiguous sequence.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
7
2 1 4 7 3 2 5
```

**Sample output**

```text
5
```

**Logic — three steps**

1. For every index, count consecutive increasing steps ending there and decreasing steps starting there.
2. A peak is valid only if both counts are positive.
3. The largest combined length plus the peak is the longest mountain.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    vector<int> up(n),down(n);
    for (int i = 1;i<n;i++) if (a[i]>a[i-1]) up[i] = up[i-1]+1;
    for (int i = n-2;i >= 0;i--) if (a[i]>a[i+1]) down[i] = down[i+1]+1;
    int best = 0;
    for (int i = 0;i<n;i++) if (up[i] && down[i]) best = max(best,up[i]+down[i]+1);
    cout << best;

    return 0;
}
```

---

### 393. V0189 — Longest Mountain — variation

**Topic:** Array patterns  |  **Difficulty:** Medium  |  **Type:** Variation

Given: integer array a.

**Parent task (context):** Find longest strictly increasing then strictly decreasing contiguous sequence.

**Your modified task:** Count all mountain subarrays of length at least 3.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
5
1 2 3 2 1
```

**Sample output**

```text
4
```

**Logic — three steps**

1. Every strict mountain has one unique peak.
2. For each peak, choose a nonempty increasing suffix on its left and a nonempty decreasing prefix on its right.
3. Multiply the numbers of those independent choices and sum over peaks.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    vector<int> up(n),down(n);
    for (int i = 1;i<n;i++) if (a[i]>a[i-1]) up[i] = up[i-1]+1;
    for (int i = n-2;i >= 0;i--) if (a[i]>a[i+1]) down[i] = down[i+1]+1;
    ll ans = 0;
    for (int i = 0;i<n;i++) ans += (ll)up[i]*down[i];
    cout << ans;

    return 0;
}
```

---

### 394. P0190 — Subarray Sort

**Topic:** Array patterns  |  **Difficulty:** Medium  |  **Type:** Main

Given: integer array a.

**Your task:** Find shortest interval whose sorting makes the whole array sorted.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9

**Input format:** n, then n integers; output zero-based inclusive boundaries or -1 -1 if already sorted.

**Sample input**

```text
7
1 2 6 4 5 3 7
```

**Sample output**

```text
2 5
```

**Logic — three steps**

1. Make a sorted copy to know the exact final value at every index.
2. Find the first and last positions where the copy differs from the original.
3. Those endpoints form the shortest interval that must be sorted.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    vector<ll> b = a;
    sort(b.begin(),b.end());
    int l = 0,r = n-1;
    while (l<n && a[l] == b[l]) l++;
    if (l == n) {
        cout << "-1 -1";
        return 0;
    } while (a[r] == b[r]) r--;
    cout << l << " " << r;

    return 0;
}
```

---

### 395. V0190 — Subarray Sort — variation

**Topic:** Array patterns  |  **Difficulty:** Medium  |  **Type:** Variation

Given: integer array a.

**Parent task (context):** Find shortest interval whose sorting makes the whole array sorted.

**Your modified task:** Find whether reversing one contiguous interval can make the array nondecreasing.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
6
1 5 4 3 2 6
```

**Sample output**

```text
YES
```

**Logic — three steps**

1. Compare with a sorted copy to find the outermost mismatch positions.
2. If the array already equals the target, no reversal is needed.
3. Reverse exactly that interval and check whether the entire array now equals the sorted copy.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    vector<ll> b = a;
    sort(b.begin(),b.end());
    int l = 0,r = n-1;
    while (l<n && a[l] == b[l]) l++;
    if (l<n) {
        while (a[r] == b[r]) r--;
        reverse(a.begin()+l,a.begin()+r+1);
    }
    cout << (a == b?"YES":"NO");

    return 0;
}
```

---

### 396. P0191 — Stock Profit One Trade

**Topic:** Array patterns  |  **Difficulty:** Medium  |  **Type:** Main

Given: chronological stock prices.

**Your task:** Maximize later sell price minus earlier buy price, or zero.

**Constraints:** 1 <= n <= 200000; 0 <= a[i] <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
6
7 1 5 3 6 4
```

**Sample output**

```text
5
```

**Logic — three steps**

1. A sale on day j benefits from the cheapest earlier buy price.
2. Maintain that minimum while scanning prices left to right.
3. Track the best positive profit, with zero representing no transaction.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    ll low = a[0],best = 0;
    for (int j = 1;j<n;j++) {
        best = max(best,a[j]-low);
        low = min(low,a[j]);
    }
    cout << best;

    return 0;
}
```

---

### 397. V0191 — Stock Profit One Trade — variation

**Topic:** Array patterns  |  **Difficulty:** Medium  |  **Type:** Variation

Given: chronological stock prices.

**Parent task (context):** Maximize later sell price minus earlier buy price, or zero.

**Your modified task:** Return the earliest cheapest valid buy/sell pair among maximum positive profits.

**Constraints:** 1 <= n <= 200000; 0 <= prices <= 10^9

**Input format:** n, then n prices; output zero-based buy/sell indices, or -1 -1 if no positive profit.

**Sample input**

```text
7
5 1 4 1 4 2 5
```

**Sample output**

```text
1 6
```

**Logic — three steps**

1. For each sale day, use the cheapest earlier buy and keep its earliest index on ties.
2. Compare the resulting profit against the best positive one so far.
3. On equal profit prefer lower buy price, then earlier buy index, then earlier sale index.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    int buy = 0,L = -1,R = -1;
    ll best = 0;
    for (int j = 1;j<n;j++) {
        ll p = a[j]-a[buy];
        if (p>best || (p>0 && p == best && make_tuple(a[buy],buy,j)<make_tuple(a[L],L,R))) {
            best = p;
            L = buy;
            R = j;
        }
        if (a[j]<a[buy]) buy = j;
    }
    cout << L << " " << R;

    return 0;
}
```

---

### 398. P0192 — Best Sightseeing Pair

**Topic:** Array patterns  |  **Difficulty:** Medium  |  **Type:** Main

Given: integer array a with at least two elements.

**Your task:** Maximize a[i]+a[j]+i-j with i<j.

**Constraints:** 2 <= n <= 200000; |a[i]| <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
5
8 1 5 2 6
```

**Sample output**

```text
11
```

**Logic — three steps**

1. Rewrite the pair score as (a[i]+i)+(a[j]-j).
2. When scanning j, maintain the largest earlier a[i]+i.
3. Evaluate a pair before updating the maintained maximum with j.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    ll pref = a[0],best = LLONG_MIN;
    for (int j = 1;j<n;j++) {
        best = max(best,pref+a[j]-j);
        pref = max(pref,a[j]+j);
    }
    cout << best;

    return 0;
}
```

---

### 399. V0192 — Best Sightseeing Pair — variation

**Topic:** Array patterns  |  **Difficulty:** Medium  |  **Type:** Variation

Given: integer array a with at least two elements.

**Parent task (context):** Maximize a[i]+a[j]+i-j with i<j.

**Your modified task:** Maximize a[i]-a[j]+j-i with i<j.

**Constraints:** 2 <= n <= 200000; |a[i]| <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
4
8 1 5 2
```

**Sample output**

```text
9
```

**Logic — three steps**

1. Rewrite a[i]-a[j]+j-i as (a[i]-i)+(j-a[j]).
2. For each right endpoint j, keep the maximum earlier a[i]-i.
3. Combine the two and maximize before adding the current index to the prefix state.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    ll pref = a[0],best = LLONG_MIN;
    for (int j = 1;j<n;j++) {
        best = max(best,pref+j-a[j]);
        pref = max(pref,a[j]-j);
    }
    cout << best;

    return 0;
}
```

---

### 400. P0193 — Maximum Distance

**Topic:** Array patterns  |  **Difficulty:** Hard  |  **Type:** Main

Given: nonempty integer array a.

**Your task:** Find maximum j-i with i<=j and a[i]<=a[j].

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
6
6 0 8 2 1 5
```

**Sample output**

```text
4
```

**Logic — three steps**

1. Only a new prefix minimum can improve the left endpoint of a widest valid pair.
2. Store such indices in a decreasing-value stack.
3. Scan right endpoints backwards and pop while their values are at least the stack top, maximizing distance.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    vector<int> st;
    for (int i = 0;i<n;i++) if (st.empty() || a[i]<a[st.back()]) st.push_back(i);
    int best = 0;
    for (int j = n-1;j >= 0;j--) while (!st.empty() && a[st.back()] <= a[j]) {
        best = max(best,j-st.back());
        st.pop_back();
    }
    cout << best;

    return 0;
}
```

---

### 401. V0193 — Maximum Distance — variation

**Topic:** Array patterns  |  **Difficulty:** Hard  |  **Type:** Variation

Given: nonempty integer array a.

**Parent task (context):** Find maximum j-i with i<=j and a[i]<=a[j].

**Your modified task:** Find maximum distance between identical values.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
6
3 1 3 2 1 3
```

**Sample output**

```text
5
```

**Logic — three steps**

1. For each distinct value, remember its earliest index.
2. Any later matching index is farthest from that earliest one.
3. Update the global maximum with each such distance.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    unordered_map<ll,int> first;
    int best = 0;
    for (int j = 0;j<n;j++) {
        auto [it,added] = first.emplace(a[j],j);
        best = max(best,j-it->second);
    }
    cout << best;

    return 0;
}
```

---

### 402. P0194 — Minimum Swaps to Group Ones

**Topic:** Array patterns  |  **Difficulty:** Medium  |  **Type:** Main

Given: binary array.

**Your task:** Group all ones in a binary linear array with minimum swaps.

**Constraints:** 1 <= n <= 200000; a[i] in {0,1}; swaps may exchange any two positions

**Input format:** n, then n integers a[i].

**Sample input**

```text
7
1 0 1 0 1 0 1
```

**Sample output**

```text
2
```

**Logic — three steps**

1. If there are k ones, their target contiguous block must have length k.
2. Every zero inside a candidate block requires one swap with a one outside it.
3. Find the block containing most ones, then subtract from k.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    int k = count(a.begin(),a.end(),1LL);
    if (k == 0) {
        cout << 0;
        return 0;
    }
    ll sum = accumulate(a.begin(),a.begin()+k,0LL),best = sum;
    for (int i = k;i<n;i++) {
        sum += a[i]-a[i-k];
        best = max(best,sum);
    }
    cout << k-best;

    return 0;
}
```

---

### 403. V0194 — Minimum Swaps to Group Ones — variation

**Topic:** Array patterns  |  **Difficulty:** Medium  |  **Type:** Variation

Given: binary array.

**Parent task (context):** Group all ones in a binary linear array with minimum swaps.

**Your modified task:** Solve the circular-array variant.

**Constraints:** 1 <= n <= 200000; a[i] in {0,1}; any two positions can be swapped

**Input format:** n, then n integers a[i].

**Sample input**

```text
5
1 0 0 1 1
```

**Sample output**

```text
0
```

**Logic — three steps**

1. The target block still contains exactly the total number of ones.
2. A circular block may wrap around the end; access its indices modulo n.
3. Slide through all n possible starts and minimize zeros in the block.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    int k = count(a.begin(),a.end(),1LL);
    if (k == 0) {
        cout << 0;
        return 0;
    }
    ll sum = accumulate(a.begin(),a.begin()+k,0LL),best = sum;
    for (int l = 1;l<n;l++) {
        sum += a[(l+k-1)%n]-a[l-1];
        best = max(best,sum);
    }
    cout << k-best;

    return 0;
}
```

---

### 404. P0195 — Circular Array Rotation

**Topic:** Array patterns  |  **Difficulty:** Medium  |  **Type:** Main

Given: integer array a and nonnegative k.

**Your task:** Rotate right by k in place.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; 0 <= k <= 10^18

**Input format:** n k, then n values.

**Sample input**

```text
5 2
1 2 3 4 5
```

**Sample output**

```text
4 5 1 2 3
```

**Logic — three steps**

1. A right rotation by k is equivalent to k modulo n.
2. Reverse the entire array, then reverse the first k positions and remaining positions separately.
3. Three in-place reversals restore the relative order within both moved blocks.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    k %= n;
    reverse(a.begin(),a.end());
    reverse(a.begin(),a.begin()+k);
    reverse(a.begin()+k,a.end());
    for (ll x:a) cout << x << " ";

    return 0;
}
```

---

### 405. V0195 — Circular Array Rotation — variation

**Topic:** Array patterns  |  **Difficulty:** Medium  |  **Type:** Variation

Given: initial array and rotation and index queries.

**Parent task (context):** Rotate right by k in place.

**Your modified task:** Answer value-at-index queries after many rotations without moving data.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; 1 <= q <= 200000; R 0<=x<=10^18; Q 0<=x<n

**Input format:** n q, n integers, then R k (right-rotate) or Q i (query zero-based index).

**Sample input**

```text
5 4
10 20 30 40 50
R 2
Q 0
R 1
Q 2
```

**Sample output**

```text
40
50
```

**Logic — three steps**

1. Maintain only the total right-shift offset modulo n.
2. A queried current index i corresponds to original index (i-offset+n)%n.
3. Update the offset on rotations instead of physically rearranging the array.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n,q;
    cin >> n >> q;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    ll shift = 0;
    while (q--) {
        char op;
        ll x;
        cin >> op >> x;
        if (op == 'R') shift = (shift+x%n)%n;
        else cout << a[(x-shift+n)%n] << "\n";
    }

    return 0;
}
```

---

### 406. P0196 — Maximum Circular Sum

**Topic:** Array patterns  |  **Difficulty:** Medium  |  **Type:** Main

Given: nonempty integer array a.

**Your task:** Find maximum nonempty circular contiguous sum.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
3
5 -3 5
```

**Sample output**

```text
10
```

**Logic — three steps**

1. A maximum circular interval is either ordinary or wraps around the ends.
2. For a wrapping interval, its sum is total minus a minimum ordinary excluded interval.
3. Use max/min Kadane; if all values are negative, reject the empty wrapped result.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    ll total = a[0],mx = a[0],mn = a[0],best = a[0],worst = a[0];
    for (int i = 1;i<n;i++) {
        total += a[i];
        mx = max(a[i],mx+a[i]);
        mn = min(a[i],mn+a[i]);
        best = max(best,mx);
        worst = min(worst,mn);
    }
    cout << (best<0?best:max(best,total-worst));

    return 0;
}
```

---

### 407. V0196 — Maximum Circular Sum — variation

**Topic:** Array patterns  |  **Difficulty:** Medium  |  **Type:** Variation

Given: integer array a and valid window length k.

**Parent task (context):** Find maximum nonempty circular contiguous sum.

**Your modified task:** Find maximum circular length-k window sum.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; 1 <= k <= n

**Input format:** n k, then n integers.

**Sample input**

```text
5 3
4 -1 2 -3 5
```

**Sample output**

```text
8
```

**Logic — three steps**

1. A circular fixed-length window can be read with array indices modulo n.
2. Compute the first k-element sum.
3. Slide n-1 times, adding the incoming circular index and removing the previous start.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    ll sum = accumulate(a.begin(),a.begin()+k,0LL),best = sum;
    for (int l = 1;l<n;l++) {
        sum += a[(l+k-1)%n]-a[l-1];
        best = max(best,sum);
    }
    cout << best;

    return 0;
}
```

---

### 408. P0197 — Kadane Maximum Sum

**Topic:** Array patterns  |  **Difficulty:** Hard  |  **Type:** Main

Given: nonempty integer array a.

**Your task:** Find the maximum nonempty contiguous subarray sum in linear time.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
9
-2 1 -3 4 -1 2 1 -5 4
```

**Sample output**

```text
6
```

**Logic — three steps**

1. A best interval ending at i either starts at i or extends the best one ending at i-1.
2. Use ending=max(a[i],ending+a[i]) for that decision.
3. Track the largest ending sum across all i, initialized from the first element.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    ll ending = a[0],best = a[0];
    for (int i = 1;i<n;i++) {
        ending = max(a[i],ending+a[i]);
        best = max(best,ending);
    }
    cout << best;

    return 0;
}
```

---

### 409. V0197 — Kadane Maximum Sum — variation

**Topic:** Array patterns  |  **Difficulty:** Hard  |  **Type:** Variation

Given: nonempty integer array a.

**Parent task (context):** Find the maximum nonempty contiguous subarray sum in linear time.

**Your modified task:** Return a maximum-sum interval, preferring shortest length then earliest start.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9

**Input format:** n, then n integers; output zero-based inclusive boundaries.

**Sample input**

```text
5
2 -2 2 0 -1
```

**Sample output**

```text
0 0
```

**Logic — three steps**

1. Maintain the maximum sum ending at the current index and its start.
2. When restarting and extending give equal sums, restart because it produces a shorter interval.
3. Compare global candidates by sum, then shortest length, then earliest start.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    ll ending = a[0],best = a[0];
    int l = 0,L = 0,R = 0;
    for (int i = 1;i<n;i++) {
        if (a[i] >= ending+a[i]) {
            ending = a[i];
            l = i;
        } else ending += a[i];
        if (ending>best || (ending == best && make_pair(i-l,l)<make_pair(R-L,L))) {
            best = ending;
            L = l;
            R = i;
        }
    }
    cout << L << " " << R;

    return 0;
}
```

---

### 410. P0198 — Maximum Product Subarray

**Topic:** Array patterns  |  **Difficulty:** Hard  |  **Type:** Main

Given: nonempty integer array a.

**Your task:** Find maximum product of a nonempty contiguous subarray.

**Constraints:** 1 <= n <= 200000; |a[i]| <= 10^9; products of all contiguous intervals fit signed 64 bits

**Input format:** n, then n integers a[i].

**Sample input**

```text
4
2 3 -2 4
```

**Sample output**

```text
6
```

**Logic — three steps**

1. Keep the largest and smallest product of a nonempty interval ending at the current position.
2. A negative value can swap which previous extreme becomes favorable, so consider both extremes and restarting.
3. Track the global largest of the relevant ending extreme.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    ll hi = a[0],lo = a[0],best = a[0];
    for (int i = 1;i<n;i++) {
        ll x = a[i],p = hi*x,q = lo*x;
        hi = max({x,p,q});
        lo = min({x,p,q});
        best = max(best,hi);
    }
    cout << best;

    return 0;
}
```

---

### 411. V0198 — Maximum Product Subarray — variation

**Topic:** Array patterns  |  **Difficulty:** Hard  |  **Type:** Variation

Given: nonempty integer array a.

**Parent task (context):** Find maximum product of a nonempty contiguous subarray.

**Your modified task:** Find the minimum product of a nonempty contiguous subarray.

**Constraints:** 1 <= n <= 200000; |a[i]| <= 10^9; products of all contiguous intervals fit signed 64 bits

**Input format:** n, then n integers a[i].

**Sample input**

```text
4
2 3 -2 4
```

**Sample output**

```text
-48
```

**Logic — three steps**

1. Keep the largest and smallest product of a nonempty interval ending at the current position.
2. A negative value can swap which previous extreme becomes favorable, so consider both extremes and restarting.
3. Track the global smallest of the relevant ending extreme.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    ll hi = a[0],lo = a[0],best = a[0];
    for (int i = 1;i<n;i++) {
        ll x = a[i],p = hi*x,q = lo*x;
        hi = max({x,p,q});
        lo = min({x,p,q});
        best = min(best,lo);
    }
    cout << best;

    return 0;
}
```

---

### 412. P0199 — Maximum Nonnegative Segment

**Topic:** Array patterns  |  **Difficulty:** Hard  |  **Type:** Main

Given: integer array a.

**Your task:** Return the longest segment of nonnegative elements.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9

**Input format:** n, then n integers; output inclusive zero-based boundaries, or -1 -1 if no nonnegative element.

**Sample input**

```text
7
-1 0 2 3 -2 4 5
```

**Sample output**

```text
1 3
```

**Logic — three steps**

1. A negative value ends a nonnegative segment.
2. Maintain the start of the current block and compare its length as it grows.
3. Keep the longest block, preferring the earliest start if lengths tie.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    int l = 0,L = -1,R = -1,best = 0;
    for (int r = 0;r<n;r++) {
        if (a[r]<0) {
            l = r+1;
            continue;
        }
        if (r-l+1>best) {
            best = r-l+1;
            L = l;
            R = r;
        }
    }
    cout << L << " " << R;

    return 0;
}
```

---

### 413. V0199 — Maximum Nonnegative Segment — variation

**Topic:** Array patterns  |  **Difficulty:** Hard  |  **Type:** Variation

Given: integer array a.

**Parent task (context):** Return the longest segment of nonnegative elements.

**Your modified task:** Return the maximum-sum nonnegative segment, breaking ties by longest then earliest.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9

**Input format:** n, then n integers; output inclusive zero-based boundaries, or -1 -1 if none.

**Sample input**

```text
8
1 2 -1 0 3 0 -2 3
```

**Sample output**

```text
3 5
```

**Logic — three steps**

1. Within a nonnegative block, adding another element never reduces the sum.
2. Scan blocks and compare candidates by sum, then length, then earlier start.
3. Reset the running sum whenever a negative value occurs.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    ll sum = 0,best = -1;
    int l = 0,L = -1,R = -1;
    for (int r = 0;r<n;r++) {
        if (a[r]<0) {
            l = r+1;
            sum = 0;
            continue;
        }
        sum += a[r];
        if (sum>best || (sum == best && make_pair(r-l,-l)>make_pair(R-L,-L))) {
            best = sum;
            L = l;
            R = r;
        }
    }
    cout << L << " " << R;

    return 0;
}
```

---

### 414. P0200 — Peak and Valley Count

**Topic:** Array patterns  |  **Difficulty:** Hard  |  **Type:** Main

Given: integer array a.

**Your task:** Count strict interior local maxima and minima.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9

**Input format:** n, then n integers; output peak count and valley count.

**Sample input**

```text
6
1 3 2 4 1 2
```

**Sample output**

```text
2 2
```

**Logic — three steps**

1. An interior peak is larger than both adjacent values.
2. An interior valley is smaller than both neighbors.
3. Inspect indices 1 through n-2; equal neighbors create neither strict extremum.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    int peaks = 0,valleys = 0;
    for (int i = 1;i+1<n;i++) {
        peaks += a[i]>a[i-1] && a[i]>a[i+1];
        valleys += a[i]<a[i-1] && a[i]<a[i+1];
    }
    cout << peaks << " " << valleys;

    return 0;
}
```

---

### 415. V0200 — Peak and Valley Count — variation

**Topic:** Array patterns  |  **Difficulty:** Hard  |  **Type:** Variation

Given: integer array a.

**Parent task (context):** Count strict interior local maxima and minima.

**Your modified task:** Count strict peaks in a circular array.

**Constraints:** 3 <= n <= 200000; |a[i]| <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
5
5 2 4 1 3
```

**Sample output**

```text
2
```

**Logic — three steps**

1. In a circular array, the previous neighbor of index zero is n-1 and the next neighbor of n-1 is zero.
2. Use modulo indexing to find the two neighbors of every position.
3. Count values strictly larger than both.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    int ans = 0;
    for (int i = 0;i<n;i++) ans += a[i]>a[(i+n-1)%n] && a[i]>a[(i+1)%n];
    cout << ans;

    return 0;
}
```

---


---

## Sliding windows

### 416. P0201 — Longest Unique Substring

**Topic:** Sliding window  |  **Difficulty:** Medium  |  **Type:** Main

Given: a string.

**Your task:** Find longest substring without repeating characters.

**Constraints:** 1 <= |s| <= 200000; lowercase English letters

**Input format:** One lowercase word s.

**Sample input**

```text
abcabcbb
```

**Sample output**

```text
3
```

**Logic — three steps**

1. Maintain a window containing no repeated character.
2. When a new character was last seen inside the window, jump the left boundary past that occurrence.
3. Keep the greatest length of all duplicate-free windows.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s;
    cin >> s;
    int l = 0,best = 0;
    int last[26];
    fill(last,last+26,-1);
    vector<int> starts;
    for (int r = 0;r<(int)s.size();r++) {
        int c = s[r]-'a';
        l = max(l,last[c]+1);
        last[c] = r;
        int len = r-l+1;
        if (len>best) {
            best = len;
            starts.clear();
        }
        if (len == best) starts.push_back(l);
    }
    cout << best;

    return 0;
}
```

---

### 417. V0201 — Longest Unique Substring — variation

**Topic:** Sliding window  |  **Difficulty:** Hard  |  **Type:** Variation

Given: a string.

**Parent task (context):** Find longest substring without repeating characters.

**Your modified task:** Return all distinct starting indices of longest valid substrings.

**Constraints:** 1 <= |s| <= 200000; lowercase English letters

**Input format:** One lowercase word s.

**Sample input**

```text
abca
```

**Sample output**

```text
0 1
```

**Logic — three steps**

1. Maintain a window containing no repeated character.
2. When a new character was last seen inside the window, jump the left boundary past that occurrence.
3. Reset the list whenever a longer window is found, then record each tied window start.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s;
    cin >> s;
    int l = 0,best = 0;
    int last[26];
    fill(last,last+26,-1);
    vector<int> starts;
    for (int r = 0;r<(int)s.size();r++) {
        int c = s[r]-'a';
        l = max(l,last[c]+1);
        last[c] = r;
        int len = r-l+1;
        if (len>best) {
            best = len;
            starts.clear();
        }
        if (len == best) starts.push_back(l);
    }
    for (int i = 0;i<(int)starts.size();i++) {
        if (i) cout << " ";
        cout << starts[i];
    }

    return 0;
}
```

---

### 418. P0202 — Minimum Window Substring

**Topic:** Sliding window  |  **Difficulty:** Medium  |  **Type:** Main

Given: strings s and t.

**Your task:** Find shortest substring containing all characters of t with multiplicity.

**Constraints:** 1 <= |s|,|t| <= 100000; lowercase English letters

**Input format:** s t; output the shortest substring or -1.

**Sample input**

```text
adobecodebanc abc
```

**Sample output**

```text
banc
```

**Logic — three steps**

1. Count how many copies of each pattern character the window still needs.
2. Expand until all required copies are present, then shrink while still valid.
3. Keep the shortest valid window, using the earlier one for ties.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s,t;
    cin >> s >> t;
    int need[26] = {};
    for (char c:t) need[c-'a']++;
    int missing = t.size(),l = 0,best = INT_MAX,start = -1;
    for (int r = 0;r<(int)s.size();r++) {
        int c = s[r]-'a';
        if (need[c]-- >0) missing--;
        while (missing == 0) {
            if (r-l+1<best) {
                best = r-l+1;
                start = l;
            }
            int x = s[l++]-'a';
            if (++need[x]>0) missing++;
        }
    }
    cout << (start<0?"-1":s.substr(start,best));

    return 0;
}
```

---

### 419. V0202 — Minimum Window Substring — variation

**Topic:** Sliding window  |  **Difficulty:** Medium  |  **Type:** Variation

Given: strings s and t.

**Parent task (context):** Find shortest substring containing all characters of t with multiplicity.

**Your modified task:** Find shortest substring containing t as a subsequence.

**Constraints:** 1 <= |s|,|t| <= 2000; lowercase letters

**Input format:** s t; shortest containing substring or -1; earliest on ties.

**Sample input**

```text
abcdebdde bde
```

**Sample output**

```text
bcde
```

**Logic — three steps**

1. For every position maintain the latest possible start of a subsequence matching each prefix of t.
2. Update required-prefix states backward so one s character is used at most once.
3. Each completed state gives a candidate containing window; minimize its length and then start.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s,t;
    cin >> s >> t;
    int n = s.size(),m = t.size();
    vector<int> start(m,-1);
    int best = INT_MAX,pos = -1;
    for (int i = 0;i<n;i++) {
        for (int j = m-1;j >= 0;j--) if (s[i] == t[j]) {
            if (j == 0) start[0] = i;
            else if (start[j-1] != -1) start[j] = start[j-1];
        }
        if (s[i] == t[m-1] && start[m-1] != -1 && i-start[m-1]+1<best) {
            best = i-start[m-1]+1;
            pos = start[m-1];
        }
    }
    cout << (pos == -1?"-1":s.substr(pos,best));

    return 0;
}
```

---

### 420. P0203 — Smallest Distinct Window

**Topic:** Sliding window  |  **Difficulty:** Medium  |  **Type:** Main

Given: a string.

**Your task:** Find shortest substring containing every distinct character in s.

**Constraints:** 1 <= |s| <= 200000; lowercase English letters

**Input format:** One lowercase word s; earliest on ties.

**Sample input**

```text
aabcbcdbca
```

**Sample output**

```text
dbca
```

**Logic — three steps**

1. The target set is all distinct letters of s.
2. Expand a window until every target letter is present.
3. Shrink it as long as it still contains them all; save the shortest window.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s;
    cin >> s;
    set<char> all(s.begin(),s.end());
    int f[26] = {},have = 0,l = 0,best = INT_MAX,pos = 0;
    for (int r = 0;r<(int)s.size();r++) {
        if (++f[s[r]-'a'] == 1) have++;
        while (have == (int)all.size()) {
            if (r-l+1<best) {
                best = r-l+1;
                pos = l;
            }
            if (--f[s[l++]-'a'] == 0) have--;
        }
    }
    cout << s.substr(pos,best);

    return 0;
}
```

---

### 421. V0203 — Smallest Distinct Window — variation

**Topic:** Sliding window  |  **Difficulty:** Medium  |  **Type:** Variation

Given: integer array a.

**Parent task (context):** Find shortest substring containing every distinct character in s.

**Your modified task:** Find all minimum-length windows containing every distinct value of an integer array.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9

**Input format:** n, then n values; output inclusive zero-based window boundaries, one per line.

**Sample input**

```text
6
1 2 1 3 2 1
```

**Sample output**

```text
1 3
2 4
3 5
```

**Logic — three steps**

1. Determine how many distinct values occur globally.
2. Expand until the window contains that many values, then shrink until it would lose a type.
3. Collect every smallest valid interval, clearing the list when a smaller one appears.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    unordered_set<ll> all(a.begin(),a.end());
    unordered_map<ll,int> f;
    int l = 0,best = INT_MAX;
    vector<pair<int,int >> ans;
    for (int r = 0;r<n;r++) {
        f[a[r]]++;
        while (f.size() == all.size()) {
            int len = r-l+1;
            if (len<best) {
                best = len;
                ans.clear();
            }
            if (len == best) ans.push_back({l,r});
            if (--f[a[l]] == 0) f.erase(a[l]);
            l++;
        }
    }
    for (auto [l,r]:ans) cout << l << " " << r << "\n";

    return 0;
}
```

---

### 422. P0204 — At Most K Distinct

**Topic:** Sliding window  |  **Difficulty:** Medium  |  **Type:** Main

Given: string s and nonnegative k.

**Your task:** Find longest substring with at most k distinct characters.

**Constraints:** 1 <= |s| <= 200000; lowercase English letters; 0 <= k <= 26

**Input format:** s k.

**Sample input**

```text
eceba 2
```

**Sample output**

```text
3
```

**Logic — three steps**

1. Use character counts and the number of distinct characters in the current window.
2. Expand the right side, then shrink left until the number of distinct characters is at most k.
3. Track the longest valid window.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s;
    int k;
    cin >> s >> k;
    int f[26] = {},d = 0,l = 0,best = 0;
    ll ans = 0;
    for (int r = 0;r<(int)s.size();r++) {
        if (++f[s[r]-'a'] == 1) d++;
        while (d>k) {
            if (--f[s[l++]-'a'] == 0)d--;
        }
        best = max(best,r-l+1);
    }
    cout << best;

    return 0;
}
```

---

### 423. V0204 — At Most K Distinct — variation

**Topic:** Sliding window  |  **Difficulty:** Medium  |  **Type:** Variation

Given: string s and nonnegative k.

**Parent task (context):** Find longest substring with at most k distinct characters.

**Your modified task:** Count substrings with at most k distinct characters.

**Constraints:** 1 <= |s| <= 200000; lowercase English letters; 0 <= k <= 26

**Input format:** s k.

**Sample input**

```text
aba 2
```

**Sample output**

```text
6
```

**Logic — three steps**

1. Use character counts and the number of distinct characters in the current window.
2. Expand the right side, then shrink left until the number of distinct characters is at most k.
3. Every suffix of a valid window is also valid, so add r-l+1 endings.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s;
    int k;
    cin >> s >> k;
    int f[26] = {},d = 0,l = 0,best = 0;
    ll ans = 0;
    for (int r = 0;r<(int)s.size();r++) {
        if (++f[s[r]-'a'] == 1) d++;
        while (d>k) {
            if (--f[s[l++]-'a'] == 0)d--;
        }
        ans += r-l+1;
    }
    cout << ans;

    return 0;
}
```

---

### 424. P0205 — Exactly K Distinct

**Topic:** Sliding window  |  **Difficulty:** Medium  |  **Type:** Main

Given: integer array a and positive k.

**Your task:** Count subarrays with exactly k distinct integers.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; 1 <= k <= n

**Input format:** n k, then n integers.

**Sample input**

```text
5 2
1 2 1 2 3
```

**Sample output**

```text
7
```

**Logic — three steps**

1. Counting exactly k distinct is harder directly than counting at most k.
2. Compute atMost(k) and atMost(k-1) using two valid sliding windows.
3. Their difference counts precisely the subarrays with k distinct values.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    auto atMost = [&](ll lim) {
        if (lim<0) return 0LL;
        unordered_map<ll,int> f;
        int l = 0;
        ll ans = 0;
        for (int r = 0;r<n;r++) {
            f[a[r]]++;
            while ((ll)f.size()>lim) {
                if (--f[a[l]] == 0)f.erase(a[l]);
                l++;
            }
            ans += r-l+1;
        }
        return ans;
    };
    cout << atMost(k)-atMost(k-1);

    return 0;
}
```

---

### 425. V0205 — Exactly K Distinct — variation

**Topic:** Sliding window  |  **Difficulty:** Hard  |  **Type:** Variation

Given: integer array a and positive k.

**Parent task (context):** Count subarrays with exactly k distinct integers.

**Your modified task:** Find the longest subarray containing exactly k distinct integers.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; 1 <= k <= n

**Input format:** n k, then n integers.

**Sample input**

```text
6 2
1 2 1 3 3 2
```

**Sample output**

```text
3
```

**Logic — three steps**

1. Maintain a window with at most k distinct values.
2. Whenever it has exactly k, its earliest valid start gives the longest such window ending here.
3. Update the maximum only when the distinct count equals k.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    unordered_map<ll,int> f;
    int l = 0,best = 0;
    for (int r = 0;r<n;r++) {
        f[a[r]]++;
        while ((ll)f.size()>k) {
            if (--f[a[l]] == 0)f.erase(a[l]);
            l++;
        }
        if ((ll)f.size() == k) best = max(best,r-l+1);
    }
    cout << best;

    return 0;
}
```

---

### 426. P0206 — Maximum Consecutive Ones

**Topic:** Sliding window  |  **Difficulty:** Medium  |  **Type:** Main

Given: binary array and nonnegative flip limit k.

**Your task:** Find longest binary segment after at most k zero flips.

**Constraints:** 1 <= n <= 200000; a[i] in {0,1}; 0 <= k <= n

**Input format:** n k, then n bits.

**Sample input**

```text
7 1
1 1 0 1 0 1 1
```

**Sample output**

```text
4
```

**Logic — three steps**

1. A window can become all ones if it contains at most k zeros.
2. Expand right and track zero count.
3. Shrink when the count exceeds k, then maximize valid window length.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    int l = 0,z = 0,best = 0;
    for (int r = 0;r<n;r++) {
        z += a[r] == 0;
        while (z>k) z -= a[l++] == 0;
        best = max(best,r-l+1);
    }
    cout << best;

    return 0;
}
```

---

### 427. V0206 — Maximum Consecutive Ones — variation

**Topic:** Sliding window  |  **Difficulty:** Medium  |  **Type:** Variation

Given: binary array.

**Parent task (context):** Find longest binary segment after at most k zero flips.

**Your modified task:** Find longest segment of ones after deleting exactly one element.

**Constraints:** 1 <= n <= 200000; a[i] in {0,1}

**Input format:** n, then n integers a[i].

**Sample input**

```text
5
1 1 0 1 1
```

**Sample output**

```text
4
```

**Logic — three steps**

1. Deleting exactly one element lets a window with at most one zero become a run of ones.
2. Maintain that constraint while sliding.
3. Candidate length is window length minus one, even for a window of all ones.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    int l = 0,z = 0,best = 0;
    for (int r = 0;r<n;r++) {
        z += a[r] == 0;
        while (z>1) z -= a[l++] == 0;
        best = max(best,r-l);
    }
    cout << best;

    return 0;
}
```

---

### 428. P0207 — Longest Repeating Character Replacement

**Topic:** Sliding window  |  **Difficulty:** Medium  |  **Type:** Main

Given: string s and nonnegative replacement limit k.

**Your task:** Find longest substring convertible to one letter with k replacements.

**Constraints:** 1 <= |s| <= 200000; lowercase English letters; 0 <= k <= |s|

**Input format:** s k.

**Sample input**

```text
aababba 1
```

**Sample output**

```text
4
```

**Logic — three steps**

1. In a window of length L, retaining its most common character needs L-maxFrequency replacements.
2. Maintain exact letter frequencies; shrink while this replacement count exceeds k.
3. Track the longest valid window after shrinking.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s;
    int k;
    cin >> s >> k;
    int f[26] = {},l = 0,best = 0;
    for (int r = 0;r<(int)s.size();r++) {
        f[s[r]-'a']++;
        while (r-l+1-*max_element(f,f+26)>k) f[s[l++]-'a']--;
        best = max(best,r-l+1);
    }
    cout << best;

    return 0;
}
```

---

### 429. V0207 — Longest Repeating Character Replacement — variation

**Topic:** Sliding window  |  **Difficulty:** Medium  |  **Type:** Variation

Given: binary string and k.

**Parent task (context):** Find longest substring convertible to one letter with k replacements.

**Your modified task:** Find longest binary segment convertible to alternating bits with at most k replacements.

**Constraints:** 1 <= n <= 200000; a[i] in {0,1}; 0 <= k <= n

**Input format:** n k, then n integers.

**Sample input**

```text
6 1
0 0 1 0 1 0
```

**Sample output**

```text
6
```

**Logic — three steps**

1. An alternating target is determined by its bit at an even global index: 0 or 1.
2. For each of these two patterns, count mismatches in a sliding window.
3. Shrink when mismatches exceed k and maximize over both patterns.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    int best = 0;
    for (int p = 0;p<2;p++) {
        int l = 0,bad = 0;
        for (int r = 0;r<n;r++) {
            bad += a[r] != (p^(r%2));
            while (bad>k) {
                bad -= a[l] != (p^(l%2));
                l++;
            }
            best = max(best,r-l+1);
        }
    }
    cout << best;

    return 0;
}
```

---

### 430. P0208 — Sliding Window Maximum

**Topic:** Sliding window  |  **Difficulty:** Medium  |  **Type:** Main

Given: integer array a and valid k.

**Your task:** Print maximum in every length-k window.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; 1 <= k <= n

**Input format:** n k, then n integers.

**Sample input**

```text
8 3
1 3 -1 -3 5 3 6 7
```

**Sample output**

```text
3 3 5 5 6 7
```

**Logic — three steps**

1. Maintain a decreasing deque of candidate maximum indices and an increasing deque for minima.
2. A new value discards dominated candidates at the back; expired indices leave the front.
3. Once the window has k values, its extremum is at the front of the corresponding deque.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    deque<int> hi,lo;
    for (int i = 0;i<n;i++) {
        while (!hi.empty() && a[hi.back()] <= a[i])hi.pop_back();
        while (!lo.empty() && a[lo.back()] >= a[i])lo.pop_back();
        hi.push_back(i);
        lo.push_back(i);
        if (hi.front() <= i-k)hi.pop_front();
        if (lo.front() <= i-k)lo.pop_front();
        if (i >= k-1) {
            cout << a[hi.front()] << " ";
        }
    }

    return 0;
}
```

---

### 431. V0208 — Sliding Window Maximum — variation

**Topic:** Sliding window  |  **Difficulty:** Medium  |  **Type:** Variation

Given: integer array a and valid k.

**Parent task (context):** Print maximum in every length-k window.

**Your modified task:** Print both minimum and maximum in every length-k window.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; 1 <= k <= n

**Input format:** n k, then n integers.

**Sample input**

```text
5 2
3 1 4 2 5
```

**Sample output**

```text
1 3
1 4
2 4
2 5
```

**Logic — three steps**

1. Maintain a decreasing deque of candidate maximum indices and an increasing deque for minima.
2. A new value discards dominated candidates at the back; expired indices leave the front.
3. Once the window has k values, its extremum is at the front of the corresponding deque.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    deque<int> hi,lo;
    for (int i = 0;i<n;i++) {
        while (!hi.empty() && a[hi.back()] <= a[i])hi.pop_back();
        while (!lo.empty() && a[lo.back()] >= a[i])lo.pop_back();
        hi.push_back(i);
        lo.push_back(i);
        if (hi.front() <= i-k)hi.pop_front();
        if (lo.front() <= i-k)lo.pop_front();
        if (i >= k-1) {
            cout << a[lo.front()] << " " << a[hi.front()] << "\n";
        }
    }

    return 0;
}
```

---

### 432. P0209 — Window Range Limit

**Topic:** Sliding window  |  **Difficulty:** Medium  |  **Type:** Main

Given: integer array a and nonnegative limit.

**Your task:** Find longest subarray whose maximum minus minimum is at most limit.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; 0 <= k <= 2*10^9

**Input format:** n k, then n integers.

**Sample input**

```text
4 4
8 2 4 7
```

**Sample output**

```text
2
```

**Logic — three steps**

1. Use a monotonic max deque and min deque to track the current window range.
2. While max-min exceeds k, remove the outgoing index from either deque if necessary and advance left.
3. Track the longest valid window.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    deque<int> hi,lo;
    int l = 0,best = 0;
    ll count = 0;
    for (int r = 0;r<n;r++) {
        while (!hi.empty() && a[hi.back()] <= a[r])hi.pop_back();
        while (!lo.empty() && a[lo.back()] >= a[r])lo.pop_back();
        hi.push_back(r);
        lo.push_back(r);
        while (a[hi.front()]-a[lo.front()]>k) {
            if (hi.front() == l)hi.pop_front();
            if (lo.front() == l)lo.pop_front();
            l++;
        }
        best = max(best,r-l+1);
    }
    cout << best;

    return 0;
}
```

---

### 433. V0209 — Window Range Limit — variation

**Topic:** Sliding window  |  **Difficulty:** Medium  |  **Type:** Variation

Given: integer array a and nonnegative limit.

**Parent task (context):** Find longest subarray whose maximum minus minimum is at most limit.

**Your modified task:** Count all subarrays satisfying the same range limit.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; 0 <= k <= 2*10^9

**Input format:** n k, then n integers.

**Sample input**

```text
4 4
8 2 4 7
```

**Sample output**

```text
6
```

**Logic — three steps**

1. Use a monotonic max deque and min deque to track the current window range.
2. While max-min exceeds k, remove the outgoing index from either deque if necessary and advance left.
3. All suffixes of the valid window satisfy the bound; add their count.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    deque<int> hi,lo;
    int l = 0,best = 0;
    ll count = 0;
    for (int r = 0;r<n;r++) {
        while (!hi.empty() && a[hi.back()] <= a[r])hi.pop_back();
        while (!lo.empty() && a[lo.back()] >= a[r])lo.pop_back();
        hi.push_back(r);
        lo.push_back(r);
        while (a[hi.front()]-a[lo.front()]>k) {
            if (hi.front() == l)hi.pop_front();
            if (lo.front() == l)lo.pop_front();
            l++;
        }
        count += r-l+1;
    }
    cout << count;

    return 0;
}
```

---

### 434. P0210 — Sliding Window Median

**Topic:** Sliding window  |  **Difficulty:** Medium  |  **Type:** Main

Given: integer array a and valid window length k.

**Your task:** Print exact median of each length-k window.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; 1 <= k <= n

**Input format:** n k, then n integers; output exact medians, odd numerator as p/2.

**Sample input**

```text
6 2
1 3 -1 -3 5 3
```

**Sample output**

```text
2 1 -2 1 4
```

**Logic — three steps**

1. Split the window into a lower and upper multiset; keep lower size equal to or one larger than upper.
2. Insert and remove values while restoring this balance; the largest lower value is the lower median.
3. For even k average it with the smallest upper value, printing an exact integer or fraction.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    multiset<ll> lo,hi;
    ll sl = 0,sh = 0;
    auto balance = [&]() {
        while (lo.size()>hi.size()+1) {
            auto it = prev(lo.end());
            ll x = *it;
            lo.erase(it);
            sl -= x;
            hi.insert(x);
            sh += x;
        }
        while (lo.size()<hi.size()) {
            auto it = hi.begin();
            ll x = *it;
            hi.erase(it);
            sh -= x;
            lo.insert(x);
            sl += x;
        }
    };
    auto add = [&](ll x) {
        if (lo.empty() || x <= *lo.rbegin()) {
            lo.insert(x);
            sl += x;
        } else {
            hi.insert(x);
            sh += x;
        }
        balance();
    };
    auto remove = [&](ll x) {
        auto it = lo.find(x);
        if (it != lo.end()) {
            lo.erase(it);
            sl -= x;
        } else {
            hi.erase(hi.find(x));
            sh -= x;
        }
        balance();
    };
    for (int i = 0;i<n;i++) {
        add(a[i]);
        if (i >= k) remove(a[i-k]);
        if (i >= k-1) {
            ll m = *lo.rbegin();
            if (k%2) cout << m;
            else {
                ll sum = m+*hi.begin();
                if (sum%2 == 0) cout << sum/2;
                else cout << sum << "/2";
            }
            cout << " ";
        }
    }

    return 0;
}
```

---

### 435. V0210 — Sliding Window Median — variation

**Topic:** Sliding window  |  **Difficulty:** Medium  |  **Type:** Variation

Given: integer array a and valid window length k.

**Parent task (context):** Print exact median of each length-k window.

**Your modified task:** Print sum of absolute deviations from each window's median.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; 1 <= k <= n

**Input format:** n k, then n integers.

**Sample input**

```text
5 3
1 5 2 8 3
```

**Sample output**

```text
4 6 6
```

**Logic — three steps**

1. Maintain two balanced multisets and the sum of values in each half.
2. The lower median m minimizes total absolute distance, including even-sized windows.
3. Compute m*lowerSize-lowerSum + upperSum-m*upperSize for each window.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    multiset<ll> lo,hi;
    ll sl = 0,sh = 0;
    auto balance = [&]() {
        while (lo.size()>hi.size()+1) {
            auto it = prev(lo.end());
            ll x = *it;
            lo.erase(it);
            sl -= x;
            hi.insert(x);
            sh += x;
        }
        while (lo.size()<hi.size()) {
            auto it = hi.begin();
            ll x = *it;
            hi.erase(it);
            sh -= x;
            lo.insert(x);
            sl += x;
        }
    };
    auto add = [&](ll x) {
        if (lo.empty() || x <= *lo.rbegin()) {
            lo.insert(x);
            sl += x;
        } else {
            hi.insert(x);
            sh += x;
        }
        balance();
    };
    auto remove = [&](ll x) {
        auto it = lo.find(x);
        if (it != lo.end()) {
            lo.erase(it);
            sl -= x;
        } else {
            hi.erase(hi.find(x));
            sh -= x;
        }
        balance();
    };
    for (int i = 0;i<n;i++) {
        add(a[i]);
        if (i >= k) remove(a[i-k]);
        if (i >= k-1) {
            ll m = *lo.rbegin();
            cout << m*(ll)lo.size()-sl+sh-m*(ll)hi.size() << " ";
        }
    }

    return 0;
}
```

---

### 436. P0211 — Find Anagrams in Text

**Topic:** Sliding window  |  **Difficulty:** Medium  |  **Type:** Main

Given: text s and pattern p.

**Your task:** Return indices where a permutation of pattern occurs.

**Constraints:** 1 <= |s|,|t| <= 100000; lowercase English letters

**Input format:** s t; t is the nonempty pattern.

**Sample input**

```text
cbaebabacd abc
```

**Sample output**

```text
0 6
```

**Logic — three steps**

1. Track frequency differences between a fixed-length text window and the pattern.
2. Slide one step by decrementing the outgoing and incrementing the incoming character.
3. A permutation matches exactly when all 26 frequency differences are zero.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s,t;
    cin >> s >> t;
    int n = s.size(),m = t.size();
    int f[26] = {};
    for (char c:t) f[c-'a']--;
    set<string> found;
    for (int r = 0;r<n;r++) {
        f[s[r]-'a']++;
        if (r >= m)f[s[r-m]-'a']--;
        if (r+1 >= m) {
            int l = r-m+1,diff = 0;
            for (int x:f) diff += abs(x);
            if (diff == 0) cout << l << " ";
        }
    }

    return 0;
}
```

---

### 437. V0211 — Find Anagrams in Text — variation

**Topic:** Sliding window  |  **Difficulty:** Medium  |  **Type:** Variation

Given: text s and pattern p.

**Parent task (context):** Return indices where a permutation of pattern occurs.

**Your modified task:** Find all fixed-length windows differing from pattern by at most one replacement in multiset.

**Constraints:** 1 <= |s|,|t| <= 100000; lowercase English letters

**Input format:** s t; t is the nonempty pattern.

**Sample input**

```text
abca abb
```

**Sample output**

```text
0 1
```

**Logic — three steps**

1. Track frequency differences between a fixed-length text window and the pattern.
2. Slide one step by decrementing the outgoing and incrementing the incoming character.
3. One replacement can remove one surplus and fill one deficit, so total absolute frequency difference at most two qualifies.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s,t;
    cin >> s >> t;
    int n = s.size(),m = t.size();
    int f[26] = {};
    for (char c:t) f[c-'a']--;
    set<string> found;
    for (int r = 0;r<n;r++) {
        f[s[r]-'a']++;
        if (r >= m)f[s[r-m]-'a']--;
        if (r+1 >= m) {
            int l = r-m+1,diff = 0;
            for (int x:f) diff += abs(x);
            if (diff <= 2) cout << l << " ";
        }
    }

    return 0;
}
```

---

### 438. P0212 — Permutation in String

**Topic:** Sliding window  |  **Difficulty:** Medium  |  **Type:** Main

Given: strings s and t.

**Your task:** Test whether s contains a permutation of t.

**Constraints:** 1 <= |s|,|t| <= 100000; lowercase English letters

**Input format:** s t; t is the nonempty pattern.

**Sample input**

```text
eidbaooo ab
```

**Sample output**

```text
YES
```

**Logic — three steps**

1. Track frequency differences between a fixed-length text window and the pattern.
2. Slide one step by decrementing the outgoing and incrementing the incoming character.
3. Return YES as soon as a window has identical multiplicities.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s,t;
    cin >> s >> t;
    int n = s.size(),m = t.size();
    int f[26] = {};
    for (char c:t) f[c-'a']--;
    set<string> found;
    for (int r = 0;r<n;r++) {
        f[s[r]-'a']++;
        if (r >= m)f[s[r-m]-'a']--;
        if (r+1 >= m) {
            int l = r-m+1,diff = 0;
            for (int x:f) diff += abs(x);
            if (diff == 0) {
                cout << "YES";
                return 0;
            }
        }
    }
    cout << "NO";

    return 0;
}
```

---

### 439. V0212 — Permutation in String — variation

**Topic:** Sliding window  |  **Difficulty:** Medium  |  **Type:** Variation

Given: strings s and t.

**Parent task (context):** Test whether s contains a permutation of t.

**Your modified task:** Count permutations of t that occur as distinct substring values for small t.

**Constraints:** 1 <= |s| <= 100000; 1 <= |t| <= 10; lowercase letters

**Input format:** s t; t is the nonempty pattern.

**Sample input**

```text
ababa ab
```

**Sample output**

```text
2
```

**Logic — three steps**

1. Track frequency differences between a fixed-length text window and the pattern.
2. Slide one step by decrementing the outgoing and incrementing the incoming character.
3. Record each matching substring in a set so repeated texts count once.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s,t;
    cin >> s >> t;
    int n = s.size(),m = t.size();
    int f[26] = {};
    for (char c:t) f[c-'a']--;
    set<string> found;
    for (int r = 0;r<n;r++) {
        f[s[r]-'a']++;
        if (r >= m)f[s[r-m]-'a']--;
        if (r+1 >= m) {
            int l = r-m+1,diff = 0;
            for (int x:f) diff += abs(x);
            if (diff == 0) found.insert(s.substr(l,m));
        }
    }
    cout << found.size();

    return 0;
}
```

---

### 440. P0213 — Minimum Size Subarray Sum

**Topic:** Sliding window  |  **Difficulty:** Medium  |  **Type:** Main

Given: positive integer array and target.

**Your task:** Find shortest positive-integer subarray with sum at least target.

**Constraints:** 1 <= n <= 200000; 1 <= a[i] <= 10^9; 1 <= k <= 2*10^14

**Input format:** n k, then n positive values.

**Sample input**

```text
6 7
2 3 1 2 4 3
```

**Sample output**

```text
2
```

**Logic — three steps**

1. Positive values make the window sum increase when the right side expands.
2. As soon as sum>=target, shrink from the left while saving the length of each feasible window.
3. Return the minimum length, or zero if none exists.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    int l = 0,best = INT_MAX;
    ll sum = 0;
    for (int r = 0;r<n;r++) {
        sum += a[r];
        while (sum >= k) {
            best = min(best,r-l+1);
            sum -= a[l++];
        }
    }
    cout << (best == INT_MAX?0:best);

    return 0;
}
```

---

### 441. V0213 — Minimum Size Subarray Sum — variation

**Topic:** Sliding window  |  **Difficulty:** Medium  |  **Type:** Variation

Given: signed integer array and target.

**Parent task (context):** Find shortest positive-integer subarray with sum at least target.

**Your modified task:** Find shortest subarray with sum at least target when negatives are allowed.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; 1 <= k <= 2*10^14

**Input format:** n k, then n integers; output -1 if no valid interval.

**Sample input**

```text
3 3
2 -1 2
```

**Sample output**

```text
3
```

**Logic — three steps**

1. With negative values, a simple shrinking window is not monotonic.
2. Maintain a deque of indices with strictly increasing prefix sums.
3. Pop qualifying front prefixes to get shortest feasible intervals, and pop dominated back prefixes.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    vector<ll> p(n+1);
    for (int i = 0;i<n;i++) p[i+1] = p[i]+a[i];
    deque<int> dq;
    int best = INT_MAX;
    for (int i = 0;i <= n;i++) {
        while (!dq.empty() && p[i]-p[dq.front()] >= k) {
            best = min(best,i-dq.front());
            dq.pop_front();
        } while (!dq.empty() && p[dq.back()] >= p[i])dq.pop_back();
        dq.push_back(i);
    }
    cout << (best == INT_MAX?-1:best);

    return 0;
}
```

---

### 442. P0214 — Subarray Product Less Than K

**Topic:** Sliding window  |  **Difficulty:** Hard  |  **Type:** Main

Given: positive integer array and positive k.

**Your task:** Count positive-integer contiguous products strictly below k.

**Constraints:** 1 <= n <= 200000; 1 <= a[i] <= 10^6; 0 <= k <= 10^12

**Input format:** n k, then n positive integers.

**Sample input**

```text
4 100
10 5 2 6
```

**Sample output**

```text
8
```

**Logic — three steps**

1. All elements are positive, so multiplying by a new value cannot shrink the product.
2. Maintain the product of a feasible window, removing left elements until it is below k.
3. Every suffix of that window is also feasible, so add its length.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    if (k <= 1) {
        cout << 0;
        return 0;
    }
    int l = 0;
    ll prod = 1,ans = 0;
    for (int r = 0;r<n;r++) {
        prod *= a[r];
        while (prod >= k)prod /= a[l++];
        ans += r-l+1;
    }
    cout << ans;

    return 0;
}
```

---

### 443. V0214 — Subarray Product Less Than K — variation

**Topic:** Sliding window  |  **Difficulty:** Hard  |  **Type:** Variation

Given: nonnegative integer array and positive k.

**Parent task (context):** Count positive-integer contiguous products strictly below k.

**Your modified task:** Count subarrays with product at most k when zeros are permitted.

**Constraints:** 1 <= n <= 200000; 0 <= a[i] <= 10^6; 0 <= k <= 10^12

**Input format:** n k, then n integers.

**Sample input**

```text
4 2
1 0 2 3
```

**Sample output**

```text
8
```

**Logic — three steps**

1. Every interval containing a zero has product zero, so count all such intervals by subtracting zero-free intervals from the total.
2. For each positive run, use the product window to count positive products at most k.
3. Add the two disjoint counts; k=0 accepts only zero-containing intervals.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    ll ans = (ll)n*(n+1)/2,prod = 1,positive = 0;
    int run = 0,l = 0;
    for (int r = 0;r<n;r++) {
        if (a[r] == 0) {
            ans -= (ll)run*(run+1)/2;
            run = 0;
            l = r+1;
            prod = 1;
            continue;
        }
        run++;
        if (k == 0)continue;
        prod *= a[r];
        while (l <= r && prod>k)prod /= a[l++];
        positive += r-l+1;
    }
    ans -= (ll)run*(run+1)/2;
    cout << ans+positive;

    return 0;
}
```

---

### 444. P0215 — Exactly K Odd Numbers

**Topic:** Sliding window  |  **Difficulty:** Hard  |  **Type:** Main

Given: integer array and nonnegative k.

**Your task:** Count subarrays containing exactly k odd elements.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; 0 <= k <= n

**Input format:** n k, then n integers.

**Sample input**

```text
5 3
1 1 2 1 1
```

**Sample output**

```text
2
```

**Logic — three steps**

1. Map each odd number to 1 and each even number to 0.
2. The desired interval has exactly k in transformed prefix difference.
3. Count earlier prefixes equal to current-k before recording current.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    vector<ll> f(n+1);
    f[0] = 1;
    int p = 0;
    ll ans = 0;
    for (ll x:a) {
        p += x%2 != 0;
        if (p >= k)ans += f[p-k];
        f[p]++;
    }
    cout << ans;

    return 0;
}
```

---

### 445. V0215 — Exactly K Odd Numbers — variation

**Topic:** Sliding window  |  **Difficulty:** Hard  |  **Type:** Variation

Given: integer array and nonnegative k.

**Parent task (context):** Count subarrays containing exactly k odd elements.

**Your modified task:** Find longest subarray containing at most k multiples of three.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; 0 <= k <= n

**Input format:** n k, then n integers.

**Sample input**

```text
6 1
1 3 4 6 2 5
```

**Sample output**

```text
4
```

**Logic — three steps**

1. Convert each value to a flag indicating divisibility by three, including zero.
2. Maintain a window with at most k such flags.
3. Expand and shrink using the flag count, recording the maximum valid length.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    int l = 0,c = 0,best = 0;
    for (int r = 0;r<n;r++) {
        c += a[r]%3 == 0;
        while (c>k)c -= a[l++]%3 == 0;
        best = max(best,r-l+1);
    }
    cout << best;

    return 0;
}
```

---

### 446. P0216 — Maximum Points From Ends

**Topic:** Sliding window  |  **Difficulty:** Medium  |  **Type:** Main

Given: integer array and selection count k.

**Your task:** Maximize sum of exactly k elements selected only from either end.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; 0 <= k <= n

**Input format:** n k, then n values.

**Sample input**

```text
7 3
1 2 3 4 5 6 1
```

**Sample output**

```text
12
```

**Logic — three steps**

1. If i picks come from the left, the remaining k-i picks must come from the right.
2. Start with all k picks on the left; exchange its last picked value for the next value from the right.
3. Compare all k+1 possibilities using a running sum.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    ll sum = accumulate(a.begin(),a.begin()+k,0LL),best = sum;
    for (int i = 1;i <= k;i++) {
        sum += a[n-i]-a[k-i];
        best = max(best,sum);
    }
    cout << best;

    return 0;
}
```

---

### 447. V0216 — Maximum Points From Ends — variation

**Topic:** Sliding window  |  **Difficulty:** Hard  |  **Type:** Variation

Given: integer array and selection count k.

**Parent task (context):** Maximize sum of exactly k elements selected only from either end.

**Your modified task:** Minimize sum of exactly k elements selected from either end.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; 0 <= k <= n

**Input format:** n k, then n values.

**Sample input**

```text
5 2
5 2 9 1 4
```

**Sample output**

```text
5
```

**Logic — three steps**

1. If i picks come from the left, the remaining k-i picks must come from the right.
2. Start with all k picks on the left; exchange its last picked value for the next value from the right.
3. Compare all k+1 possibilities using a running sum.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    ll sum = accumulate(a.begin(),a.begin()+k,0LL),best = sum;
    for (int i = 1;i <= k;i++) {
        sum += a[n-i]-a[k-i];
        best = min(best,sum);
    }
    cout << best;

    return 0;
}
```

---

### 448. P0217 — Fruit Baskets

**Topic:** Sliding window  |  **Difficulty:** Medium  |  **Type:** Main

Given: sequence of fruit types.

**Your task:** Find longest range containing at most two fruit types.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
5
1 2 1 3 3
```

**Sample output**

```text
3
```

**Logic — three steps**

1. The fruit-type rule is a maximum of two distinct window values.
2. Maintain a count per type and shrink whenever a third type appears.
3. Track the longest valid window after shrinking.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    unordered_map<ll,int> f;
    int l = 0,best = 0;
    for (int r = 0;r<n;r++) {
        f[a[r]]++;
        while (f.size()>2) {
            if (--f[a[l]] == 0)f.erase(a[l]);
            l++;
        }
        best = max(best,r-l+1);
    }
    cout << best;

    return 0;
}
```

---

### 449. V0217 — Fruit Baskets — variation

**Topic:** Sliding window  |  **Difficulty:** Medium  |  **Type:** Variation

Given: sequence of fruit types and occurrence limit c.

**Parent task (context):** Find longest range containing at most two fruit types.

**Your modified task:** Find longest range with at most two types and at most c occurrences per type.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; 1 <= k <= n

**Input format:** n k, then n integers; k is maximum occurrence count per type.

**Sample input**

```text
6 2
1 1 2 2 1 2
```

**Sample output**

```text
4
```

**Logic — three steps**

1. Maintain counts for at most two fruit types in the valid window.
2. Adding x can violate the type limit or x's occurrence limit.
3. Shrink until neither condition is violated, then update the longest length.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    unordered_map<ll,int> f;
    int l = 0,best = 0;
    for (int r = 0;r<n;r++) {
        f[a[r]]++;
        while (f.size()>2 || f[a[r]]>k) {
            if (--f[a[l]] == 0)f.erase(a[l]);
            l++;
        }
        best = max(best,r-l+1);
    }
    cout << best;

    return 0;
}
```

---

### 450. P0218 — Equal Substrings Within Budget

**Topic:** Sliding window  |  **Difficulty:** Medium  |  **Type:** Main

Given: two equal-length strings and budget.

**Your task:** Find longest aligned range convertible between s and t under absolute-letter-difference budget.

**Constraints:** 1 <= |s|,|t| <= 100000; lowercase English letters; |s|=|t|; 0 <= k <= 10^9

**Input format:** s t k; k is the budget.

**Sample input**

```text
abcd bcdf 3
```

**Sample output**

```text
3
```

**Logic — three steps**

1. The conversion cost at a position is the absolute difference of the aligned letters.
2. All costs are nonnegative, so expand a window and shrink while its total exceeds the budget.
3. Track the longest affordable aligned range.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s,t;
    cin >> s >> t;
    ll k;
    cin >> k;
    int l = 0,best = 0;
    ll sum = 0;
    for (int r = 0;r<(int)s.size();r++) {
        sum += abs(s[r]-t[r]);
        while (sum>k)sum -= abs(s[l]-t[l]),l++;
        best = max(best,r-l+1);
    }
    cout << best;

    return 0;
}
```

---

### 451. V0218 — Equal Substrings Within Budget — variation

**Topic:** Sliding window  |  **Difficulty:** Medium  |  **Type:** Variation

Given: two equal-length strings and valid length k.

**Parent task (context):** Find longest aligned range convertible between s and t under absolute-letter-difference budget.

**Your modified task:** Find the minimum aligned range of length k by conversion cost.

**Constraints:** 1 <= |s|,|t| <= 100000; lowercase English letters; |s|=|t|; 1 <= k <= |s|

**Input format:** s t k; output minimum cost of a length-k range.

**Sample input**

```text
abcd azcf 2
```

**Sample output**

```text
2
```

**Logic — three steps**

1. Convert aligned characters into a nonnegative cost array.
2. Maintain the sum of exactly k consecutive costs while sliding.
3. The smallest such sum is the minimum conversion cost.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s,t;
    cin >> s >> t;
    int k;
    cin >> k;
    ll sum = 0,best = LLONG_MAX;
    for (int i = 0;i<(int)s.size();i++) {
        sum += abs(s[i]-t[i]);
        if (i >= k)sum -= abs(s[i-k]-t[i-k]);
        if (i >= k-1)best = min(best,sum);
    }
    cout << best;

    return 0;
}
```

---

### 452. P0219 — Maximum Vowels Window

**Topic:** Sliding window  |  **Difficulty:** Hard  |  **Type:** Main

Given: string s and window length k.

**Your task:** Find max vowel count in a length-k substring.

**Constraints:** 1 <= |s| <= 200000; lowercase English letters; 1 <= k <= |s|

**Input format:** s k.

**Sample input**

```text
abciiidef 3
```

**Sample output**

```text
3
```

**Logic — three steps**

1. A window vowel count changes only by the incoming and outgoing letters.
2. Use a boolean vowel test to maintain the count in constant time per slide.
3. Record the maximum over all windows of exactly k characters.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s;
    int k;
    cin >> s >> k;
    auto vowel = [](char c) {
        return string("aeiou").find(c) != string::npos;
    };
    int count = 0,best = -1,pos = 0;
    for (int i = 0;i<(int)s.size();i++) {
        count += vowel(s[i]);
        if (i >= k)count -= vowel(s[i-k]);
        if (i >= k-1 && count>best) {
            best = count;
            pos = i-k+1;
        }
    }
    cout << best;

    return 0;
}
```

---

### 453. V0219 — Maximum Vowels Window — variation

**Topic:** Sliding window  |  **Difficulty:** Hard  |  **Type:** Variation

Given: string s and window length k.

**Parent task (context):** Find max vowel count in a length-k substring.

**Your modified task:** Find the earliest length-k substring with maximum vowel-to-consonant difference.

**Constraints:** 1 <= |s| <= 200000; lowercase English letters; 1 <= k <= |s|

**Input format:** s k; output the earliest best substring.

**Sample input**

```text
aeiboub 3
```

**Sample output**

```text
aei
```

**Logic — three steps**

1. For fixed window length k, vowel-minus-consonant count equals 2*vowels-k.
2. Maximizing the difference is therefore identical to maximizing vowels.
3. Keep the first strictly best window and print its actual substring.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s;
    int k;
    cin >> s >> k;
    auto vowel = [](char c) {
        return string("aeiou").find(c) != string::npos;
    };
    int count = 0,best = -1,pos = 0;
    for (int i = 0;i<(int)s.size();i++) {
        count += vowel(s[i]);
        if (i >= k)count -= vowel(s[i-k]);
        if (i >= k-1 && count>best) {
            best = count;
            pos = i-k+1;
        }
    }
    cout << s.substr(pos,k);

    return 0;
}
```

---

### 454. P0220 — Binary Subarray Sum

**Topic:** Sliding window  |  **Difficulty:** Medium  |  **Type:** Main

Given: binary array and nonnegative goal.

**Your task:** Count binary-array subarrays summing to goal.

**Constraints:** 1 <= n <= 200000; a[i] in {0,1}; 0 <= k <= n

**Input format:** n k, then n bits.

**Sample input**

```text
5 2
1 0 1 0 1
```

**Sample output**

```text
4
```

**Logic — three steps**

1. A subarray with goal sum is a pair of prefix sums differing by goal.
2. Count how many earlier prefix sums equal current-goal.
3. Record prefix zero before scanning and include zero-sum intervals correctly.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    vector<ll> f(n+1);
    f[0] = 1;
    int p = 0;
    ll ans = 0;
    for (ll x:a) {
        p += x;
        if (p >= k)ans += f[p-k];
        f[p]++;
    }
    cout << ans;

    return 0;
}
```

---

### 455. V0220 — Binary Subarray Sum — variation

**Topic:** Sliding window  |  **Difficulty:** Medium  |  **Type:** Variation

Given: nonnegative integer array and endpoints l,r.

**Parent task (context):** Count binary-array subarrays summing to goal.

**Your modified task:** Count nonnegative integer subarrays with sum in [l,r].

**Constraints:** 1 <= n <= 200000; 0 <= a[i] <= 10^9; 0 <= low <= high <= 2*10^14

**Input format:** n low high, then n values.

**Sample input**

```text
4 2 3
1 2 0 3
```

**Sample output**

```text
6
```

**Logic — three steps**

1. For nonnegative values, the number of intervals with sum <=x is computable by a monotonic sliding window.
2. Count every suffix of each feasible window.
3. Subtract atMost(l-1) from atMost(r) to isolate the inclusive sum range.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll low,high;
    cin >> n >> low >> high;
    vector<ll>a(n);
    for (ll&x:a)cin >> x;
    auto atMost = [&](ll k) {
        if (k<0)return 0LL;
        int l = 0;
        ll sum = 0,ans = 0;
        for (int r = 0;r<n;r++) {
            sum += a[r];
            while (sum>k)sum -= a[l++];
            ans += r-l+1;
        }
        return ans;
    };
    cout << atMost(high)-atMost(low-1);

    return 0;
}
```

---

### 456. P0221 — Longest Ones With Weighted Flips

**Topic:** Sliding window  |  **Difficulty:** Medium  |  **Type:** Main

Given: binary array with flip costs and budget.

**Your task:** Find longest binary range whose zero positions can be flipped under given costs and budget.

**Constraints:** 1 <= n <= 200000; a[i] in {0,1}; 0 <= c[i] <= 10^9; 0 <= budget <= 2*10^14

**Input format:** n budget, then n bits, then n flip costs.

**Sample input**

```text
5 5
1 0 1 0 1
0 2 0 4 0
```

**Sample output**

```text
3
```

**Logic — three steps**

1. A one costs nothing to retain; a zero contributes its specified flip cost.
2. Expand a window, maintaining the sum of flip costs and number of zeros.
3. Shrink until every supplied budget constraint holds; maximize the feasible length.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll budget;
    cin >> n >> budget;
    int maxz = n;
    vector<int>a(n);
    vector<ll>c(n);
    for (int&x:a)cin >> x;
    for (ll&x:c)cin >> x;
    int l = 0,z = 0,best = 0;
    ll sum = 0;
    for (int r = 0;r<n;r++) {
        if (a[r] == 0) {
            z++;
            sum += c[r];
        } while (sum>budget || z>maxz) {
            if (a[l] == 0) {
                z--;
                sum -= c[l];
            }
            l++;
        }
        best = max(best,r-l+1);
    }
    cout << best;

    return 0;
}
```

---

### 457. V0221 — Longest Ones With Weighted Flips — variation

**Topic:** Sliding window  |  **Difficulty:** Medium  |  **Type:** Variation

Given: binary array, flip costs, budget and nonnegative zero limit.

**Parent task (context):** Find longest binary range whose zero positions can be flipped under given costs and budget.

**Your modified task:** Find longest range exceeding neither a flip-cost budget nor a limit on number of zeros.

**Constraints:** 1 <= n <= 200000; a[i] in {0,1}; 0 <= c[i] <= 10^9; 0 <= budget <= 2*10^14; 0 <= maxz <= n

**Input format:** n budget maxz, then n bits, then n flip costs.

**Sample input**

```text
5 7 1
1 0 1 0 1
0 2 0 4 0
```

**Sample output**

```text
3
```

**Logic — three steps**

1. A one costs nothing to retain; a zero contributes its specified flip cost.
2. Expand a window, maintaining the sum of flip costs and number of zeros.
3. Shrink until every supplied budget constraint holds; maximize the feasible length.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll budget;
    cin >> n >> budget;
    int maxz = n;
    cin >> maxz;
    vector<int>a(n);
    vector<ll>c(n);
    for (int&x:a)cin >> x;
    for (ll&x:c)cin >> x;
    int l = 0,z = 0,best = 0;
    ll sum = 0;
    for (int r = 0;r<n;r++) {
        if (a[r] == 0) {
            z++;
            sum += c[r];
        } while (sum>budget || z>maxz) {
            if (a[l] == 0) {
                z--;
                sum -= c[l];
            }
            l++;
        }
        best = max(best,r-l+1);
    }
    cout << best;

    return 0;
}
```

---

### 458. P0222 — Minimum Swaps to Group K Ones

**Topic:** Sliding window  |  **Difficulty:** Hard  |  **Type:** Main

Given: binary array and positive k.

**Your task:** Find minimum adjacent swaps to make k ones consecutive.

**Constraints:** 1 <= n <= 200000; a[i] in {0,1}; 1 <= k <= n; output -1 if fewer than k desired bits

**Input format:** n k, then n bits.

**Sample input**

```text
6 2
1 0 0 1 0 1
```

**Sample output**

```text
1
```

**Logic — three steps**

1. Collect positions of the desired bits; an optimal group takes consecutive occurrences in this list.
2. Subtract occurrence index from each position so making positions consecutive becomes making the adjusted values equal.
3. For each k-block, use its median and prefix sums to obtain minimum absolute movement cost.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    vector<ll> v;
    for (int i = 0;i<n;i++)if (a[i] == 1) {
        v.push_back(i-(ll)v.size());
    }
    int m = v.size();
    if (k>m) {
        cout << -1;
        return 0;
    }
    vector<ll>p(m+1);
    for (int i = 0;i<m;i++)p[i+1] = p[i]+v[i];
    ll best = LLONG_MAX;
    for (int l = 0;l+k <= m;l++) {
        int mid = l+k/2,r = l+k;
        ll x = v[mid];
        ll cost = x*(mid-l)-(p[mid]-p[l])+(p[r]-p[mid+1])-x*(r-mid-1);
        best = min(best,cost);
    }
    cout << best;

    return 0;
}
```

---

### 459. V0222 — Minimum Swaps to Group K Ones — variation

**Topic:** Sliding window  |  **Difficulty:** Hard  |  **Type:** Variation

Given: binary array and positive k.

**Parent task (context):** Find minimum adjacent swaps to make k ones consecutive.

**Your modified task:** Find minimum adjacent swaps to make k zeros consecutive.

**Constraints:** 1 <= n <= 200000; a[i] in {0,1}; 1 <= k <= n; output -1 if fewer than k desired bits

**Input format:** n k, then n bits.

**Sample input**

```text
6 2
0 1 1 0 1 0
```

**Sample output**

```text
1
```

**Logic — three steps**

1. Collect positions of the desired bits; an optimal group takes consecutive occurrences in this list.
2. Subtract occurrence index from each position so making positions consecutive becomes making the adjusted values equal.
3. For each k-block, use its median and prefix sums to obtain minimum absolute movement cost.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    vector<ll> v;
    for (int i = 0;i<n;i++)if (a[i] == 0) {
        v.push_back(i-(ll)v.size());
    }
    int m = v.size();
    if (k>m) {
        cout << -1;
        return 0;
    }
    vector<ll>p(m+1);
    for (int i = 0;i<m;i++)p[i+1] = p[i]+v[i];
    ll best = LLONG_MAX;
    for (int l = 0;l+k <= m;l++) {
        int mid = l+k/2,r = l+k;
        ll x = v[mid];
        ll cost = x*(mid-l)-(p[mid]-p[l])+(p[r]-p[mid+1])-x*(r-mid-1);
        best = min(best,cost);
    }
    cout << best;

    return 0;
}
```

---

### 460. P0223 — Longest Uniform Cost Window

**Topic:** Sliding window  |  **Difficulty:** Hard  |  **Type:** Main

Given: string s and replacement limit k.

**Your task:** Find longest string segment whose maximum character frequency reaches length minus k.

**Constraints:** 1 <= |s| <= 200000; lowercase English letters; 0 <= k <= |s|

**Input format:** s k.

**Sample input**

```text
aababba 1
```

**Sample output**

```text
4
```

**Logic — three steps**

1. A uniform window can preserve the most frequent character.
2. Its minimum replacement count is window length minus maximum frequency.
3. Maintain frequencies and shrink until that count is within k.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s;
    int k;
    cin >> s >> k;
    int f[26] = {},l = 0,best = 0;
    for (int r = 0;r<(int)s.size();r++) {
        f[s[r]-'a']++;
        while (r-l+1-*max_element(f,f+26)>k)f[s[l++]-'a']--;
        best = max(best,r-l+1);
    }
    cout << best;

    return 0;
}
```

---

### 461. V0223 — Longest Uniform Cost Window — variation

**Topic:** Sliding window  |  **Difficulty:** Hard  |  **Type:** Variation

Given: string s, k and target character.

**Parent task (context):** Find longest string segment whose maximum character frequency reaches length minus k.

**Your modified task:** Require the transformed character to be a supplied target letter.

**Constraints:** 1 <= |s| <= 200000; lowercase English letters; 0 <= k <= |s|; c lowercase letter

**Input format:** s k c.

**Sample input**

```text
abacaa 1 a
```

**Sample output**

```text
4
```

**Logic — three steps**

1. With a fixed target letter, only characters different from it need replacement.
2. Track the number of mismatches in a window.
3. Shrink until at most k remain, then maximize its length.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s;
    int k;
    cin >> s >> k;
    char c;
    cin >> c;
    int l = 0,bad = 0,best = 0;
    for (int r = 0;r<(int)s.size();r++) {
        bad += s[r] != c;
        while (bad>k)bad -= s[l++] != c;
        best = max(best,r-l+1);
    }
    cout << best;

    return 0;
}
```

---

### 462. P0224 — Minimum Recolors

**Topic:** Sliding window  |  **Difficulty:** Hard  |  **Type:** Main

Given: string of black and white cells and k.

**Your task:** Find min changes to obtain k consecutive black cells.

**Constraints:** 1 <= |s| <= 200000; s contains B or W; 1 <= k <= |s|

**Input format:** s k.

**Sample input**

```text
WBBWWBBWBW 7
```

**Sample output**

```text
3
```

**Logic — three steps**

1. For a length-k black segment, each white cell needs exactly one recolor.
2. Slide a fixed-length window maintaining its number of W characters.
3. Choose the smallest white count over all windows.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s;
    int k;
    cin >> s >> k;
    int count = 0,best = INT_MAX;
    for (int i = 0;i<(int)s.size();i++) {
        count += s[i] == 'W';
        if (i >= k)count -= s[i-k] == 'W';
        if (i >= k-1)best = min(best,count);
    }
    cout << best;

    return 0;
}
```

---

### 463. V0224 — Minimum Recolors — variation

**Topic:** Sliding window  |  **Difficulty:** Hard  |  **Type:** Variation

Given: cell colors, recolor costs and k.

**Parent task (context):** Find min changes to obtain k consecutive black cells.

**Your modified task:** Find min cost to obtain k consecutive black cells with per-cell recolor prices.

**Constraints:** 1 <= |s| <= 200000; s contains B or W; 1 <= k <= |s|; 0 <= c[i] <= 10^9

**Input format:** s k, then |s| costs.

**Sample input**

```text
WBWWB 3
4 0 2 8 0
```

**Sample output**

```text
6
```

**Logic — three steps**

1. A black cell needs no change; a white cell contributes its cost.
2. Turn the window objective into a fixed-length sum of weighted white cells.
3. Slide over all starts to find the minimum.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s;
    int k;
    cin >> s >> k;
    int n = s.size();
    vector<ll>c(n);
    for (ll&x:c)cin >> x;
    ll sum = 0,best = LLONG_MAX;
    for (int i = 0;i<n;i++) {
        sum += (s[i] == 'W'?c[i]:0);
        if (i >= k)sum -= (s[i-k] == 'W'?c[i-k]:0);
        if (i >= k-1)best = min(best,sum);
    }
    cout << best;

    return 0;
}
```

---

### 464. P0225 — Distinct Values in Windows

**Topic:** Sliding window  |  **Difficulty:** Hard  |  **Type:** Main

Given: integer array a and valid k.

**Your task:** Print distinct count in every length-k window.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; 1 <= k <= n

**Input format:** n k, then n integers.

**Sample input**

```text
5 3
1 2 1 3 4
```

**Sample output**

```text
2 3 3
```

**Logic — three steps**

1. Keep a frequency map of the current fixed-length window.
2. Increment the incoming element and remove zero-frequency outgoing keys.
3. The number of keys is the count of distinct values.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    unordered_map<ll,int> f;
    for (int i = 0;i<n;i++) {
        f[a[i]]++;
        if (i >= k && --f[a[i-k]] == 0)f.erase(a[i-k]);
        if (i >= k-1)cout << f.size() << " ";
    }

    return 0;
}
```

---

### 465. V0225 — Distinct Values in Windows — variation

**Topic:** Sliding window  |  **Difficulty:** Hard  |  **Type:** Variation

Given: integer array a and valid k.

**Parent task (context):** Print distinct count in every length-k window.

**Your modified task:** Print number of values occurring exactly once in each window.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; 1 <= k <= n

**Input format:** n k, then n integers.

**Sample input**

```text
5 3
1 2 1 3 4
```

**Sample output**

```text
1 3 3
```

**Logic — three steps**

1. Maintain the number of keys whose frequency is exactly one.
2. Before changing a count, remove its old singleton contribution; after changing, add its new one.
3. Report the maintained singleton count after every full window.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    unordered_map<ll,int> f;
    int single = 0;
    auto change = [&](ll x,int d) {
        int &c = f[x];
        single -= c == 1;
        c += d;
        single += c == 1;
        if (c == 0)f.erase(x);
    };
    for (int i = 0;i<n;i++) {
        change(a[i],1);
        if (i >= k)change(a[i-k],-1);
        if (i >= k-1)cout << single << " ";
    }

    return 0;
}
```

---


---

## Binary search and answer search

### 466. P0226 — Binary Search Exact

**Topic:** Binary search  |  **Difficulty:** Easy  |  **Type:** Main

Given: sorted integer array and target.

**Your task:** Find a target in sorted array or -1.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; sorted nondecreasing; |k| <= 10^9

**Input format:** n k, then n sorted integers.

**Sample input**

```text
5 7
1 3 5 7 9
```

**Sample output**

```text
3
```

**Logic — three steps**

1. A sorted array lets us discard half the search interval after each comparison.
2. If the middle value is too small, move left boundary above it; if too large, move right below it.
3. Return a matching index or -1 after the interval becomes empty.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    int l = 0,r = n-1;
    while (l <= r) {
        int m = l+(r-l)/2;
        if (a[m] == k) {
            cout << m;
            return 0;
        }
        if (a[m]<k)l = m+1;
        else r = m-1;
    }
    cout << -1;

    return 0;
}
```

---

### 467. V0226 — Binary Search Exact — variation

**Topic:** Binary search  |  **Difficulty:** Easy  |  **Type:** Variation

Given: sorted integer array and target.

**Parent task (context):** Find a target in sorted array or -1.

**Your modified task:** Return index of nearest value in sorted array with smaller-value tie-break.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; sorted nondecreasing; |k| <= 10^9

**Input format:** n k, then n sorted integers. Output the first index of nearest value; if distances tie choose smaller value.

**Sample input**

```text
5 6
1 3 5 7 9
```

**Sample output**

```text
2
```

**Logic — three steps**

1. Lower_bound locates the first value at least k.
2. Only that value or its predecessor can be nearest.
3. Compare their distances, prefer the smaller value on ties, then return its first index.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    int p = lower_bound(a.begin(),a.end(),k)-a.begin();
    int idx;
    if (p == 0)idx = 0;
    else if (p == n)idx = n-1;
    else idx = (k-a[p-1] <= a[p]-k?p-1:p);
    cout << (lower_bound(a.begin(),a.end(),a[idx])-a.begin());

    return 0;
}
```

---

### 468. P0227 — First Occurrence Binary Search

**Topic:** Binary search  |  **Difficulty:** Easy  |  **Type:** Main

Given: sorted integer array and target.

**Your task:** Find first index of target in sorted array.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; sorted nondecreasing; |k| <= 10^9

**Input format:** n k, then n sorted integers.

**Sample input**

```text
6 3
1 3 3 3 5 7
```

**Sample output**

```text
1
```

**Logic — three steps**

1. Use a half-open range [l,r), initially [0,n).
2. At midpoint, discard the portion that cannot contain the desired boundary; preserve r as a possible answer.
3. Find the first position with value >=k, then verify equality.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    int l = 0,r = n;
    while (l<r) {
        int m = l+(r-l)/2;
        if (a[m]<k)l = m+1;
        else r = m;
    }
    cout << (l<n && a[l] == k?l:-1);

    return 0;
}
```

---

### 469. V0227 — First Occurrence Binary Search — variation

**Topic:** Binary search  |  **Difficulty:** Easy  |  **Type:** Variation

Given: sorted integer array and target.

**Parent task (context):** Find first index of target in sorted array.

**Your modified task:** Implement a lower bound without library functions.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; sorted nondecreasing; |k| <= 10^9

**Input format:** n k, then n sorted integers.

**Sample input**

```text
6 4
1 3 3 3 5 7
```

**Sample output**

```text
4
```

**Logic — three steps**

1. Use a half-open range [l,r), initially [0,n).
2. At midpoint, discard the portion that cannot contain the desired boundary; preserve r as a possible answer.
3. Return the first position with value >=k, or n if none exists.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    int l = 0,r = n;
    while (l<r) {
        int m = l+(r-l)/2;
        if (a[m]<k)l = m+1;
        else r = m;
    }
    cout << l;

    return 0;
}
```

---

### 470. P0228 — Last Occurrence Binary Search

**Topic:** Binary search  |  **Difficulty:** Easy  |  **Type:** Main

Given: sorted integer array and target.

**Your task:** Find last index of target in sorted array.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; sorted nondecreasing; |k| <= 10^9

**Input format:** n k, then n sorted integers.

**Sample input**

```text
6 3
1 3 3 3 5 7
```

**Sample output**

```text
3
```

**Logic — three steps**

1. Use a half-open range [l,r), initially [0,n).
2. At midpoint, discard the portion that cannot contain the desired boundary; preserve r as a possible answer.
3. Find the first value >k and verify the preceding position equals k.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    int l = 0,r = n;
    while (l<r) {
        int m = l+(r-l)/2;
        if (a[m] <= k)l = m+1;
        else r = m;
    }
    cout << (l>0 && a[l-1] == k?l-1:-1);

    return 0;
}
```

---

### 471. V0228 — Last Occurrence Binary Search — variation

**Topic:** Binary search  |  **Difficulty:** Easy  |  **Type:** Variation

Given: sorted integer array and target.

**Parent task (context):** Find last index of target in sorted array.

**Your modified task:** Implement an upper bound without library functions.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; sorted nondecreasing; |k| <= 10^9

**Input format:** n k, then n sorted integers.

**Sample input**

```text
6 3
1 3 3 3 5 7
```

**Sample output**

```text
4
```

**Logic — three steps**

1. Use a half-open range [l,r), initially [0,n).
2. At midpoint, discard the portion that cannot contain the desired boundary; preserve r as a possible answer.
3. Return the first position whose value is strictly >k, or n if absent.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    int l = 0,r = n;
    while (l<r) {
        int m = l+(r-l)/2;
        if (a[m] <= k)l = m+1;
        else r = m;
    }
    cout << l;

    return 0;
}
```

---

### 472. P0229 — Frequency Count Sorted

**Topic:** Binary search  |  **Difficulty:** Easy  |  **Type:** Main

Given: sorted integer array and target.

**Your task:** Count target occurrences using binary search.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; sorted nondecreasing; |k| <= 10^9

**Input format:** n k, then n sorted integers.

**Sample input**

```text
6 4
1 4 4 4 8 9
```

**Sample output**

```text
3
```

**Logic — three steps**

1. The equal-value block begins at lower_bound(k) and ends just before upper_bound(k).
2. Both boundaries can be found with logarithmic binary searches.
3. Subtract the first boundary from the second to count occurrences.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    cout << upper_bound(a.begin(),a.end(),k)-lower_bound(a.begin(),a.end(),k);

    return 0;
}
```

---

### 473. V0229 — Frequency Count Sorted — variation

**Topic:** Binary search  |  **Difficulty:** Easy  |  **Type:** Variation

Given: sorted array and inclusive value queries.

**Parent task (context):** Count target occurrences using binary search.

**Your modified task:** Count numbers in each supplied inclusive value range.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; sorted nondecreasing; 1<=q<=200000; -10^9<=L<=R<=10^9

**Input format:** n q, sorted array, then q inclusive value ranges.

**Sample input**

```text
6 3
1 2 2 4 7 9
2 7
0 1
3 3
```

**Sample output**

```text
4
1
0
```

**Logic — three steps**

1. For a range [L,R], lower_bound(L) finds the first qualifying index.
2. Upper_bound(R) finds the first index after all qualifying values.
3. The difference is the number of values inside the inclusive range.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n,q;
    cin >> n >> q;
    vector<ll>a(n);
    for (ll&x:a)cin >> x;
    while (q--) {
        ll l,r;
        cin >> l >> r;
        cout << upper_bound(a.begin(),a.end(),r)-lower_bound(a.begin(),a.end(),l) << "\n";
    }

    return 0;
}
```

---

### 474. P0230 — Search Insert Position

**Topic:** Binary search  |  **Difficulty:** Easy  |  **Type:** Main

Given: sorted integer array and target.

**Your task:** Return index where target should be inserted before equals.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; sorted nondecreasing; |k| <= 10^9

**Input format:** n k, then n sorted integers.

**Sample input**

```text
5 4
1 3 5 6 9
```

**Sample output**

```text
2
```

**Logic — three steps**

1. Use a half-open range [l,r), initially [0,n).
2. At midpoint, discard the portion that cannot contain the desired boundary; preserve r as a possible answer.
3. The insertion point before equal values is the lower bound.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    int l = 0,r = n;
    while (l<r) {
        int m = l+(r-l)/2;
        if (a[m]<k)l = m+1;
        else r = m;
    }
    cout << l;

    return 0;
}
```

---

### 475. V0230 — Search Insert Position — variation

**Topic:** Binary search  |  **Difficulty:** Easy  |  **Type:** Variation

Given: sorted integer array and target.

**Parent task (context):** Return index where target should be inserted before equals.

**Your modified task:** Return index where target should be inserted after equals.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; sorted nondecreasing; |k| <= 10^9

**Input format:** n k, then n sorted integers.

**Sample input**

```text
5 5
1 3 5 5 9
```

**Sample output**

```text
4
```

**Logic — three steps**

1. Use a half-open range [l,r), initially [0,n).
2. At midpoint, discard the portion that cannot contain the desired boundary; preserve r as a possible answer.
3. The insertion point after equal values is the upper bound.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    int l = 0,r = n;
    while (l<r) {
        int m = l+(r-l)/2;
        if (a[m] <= k)l = m+1;
        else r = m;
    }
    cout << l;

    return 0;
}
```

---

### 476. P0231 — Rotated Search

**Topic:** Binary search  |  **Difficulty:** Easy  |  **Type:** Main

Given: rotated sorted distinct integers and target.

**Your task:** Find target in rotated sorted distinct array.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; rotated sorted distinct; |k|<=10^9

**Input format:** n k, then n rotated values; any matching zero-based index, or -1.

**Sample input**

```text
7 0
4 5 6 7 0 1 2
```

**Sample output**

```text
4
```

**Logic — three steps**

1. At least one half of a rotated sorted interval is normally sorted.
2. Check whether the target lies within that sorted half and discard the other half accordingly.
3. For duplicate ambiguity, shrink equal endpoints; the worst case becomes linear.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    int l = 0,r = n-1;
    while (l <= r) {
        int m = l+(r-l)/2;
        if (a[m] == k) {
            cout << m;
            return 0;
        }
        if (a[l] <= a[m]) {
            if (a[l] <= k && k<a[m])r = m-1;
            else l = m+1;
        } else {
            if (a[m]<k && k <= a[r])l = m+1;
            else r = m-1;
        }
    }
    cout << -1;

    return 0;
}
```

---

### 477. V0231 — Rotated Search — variation

**Topic:** Binary search  |  **Difficulty:** Easy  |  **Type:** Variation

Given: rotated nondecreasing integer array and target.

**Parent task (context):** Find target in rotated sorted distinct array.

**Your modified task:** Search a rotated nondecreasing array containing duplicates.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; rotated nondecreasing; |k|<=10^9

**Input format:** n k, then n rotated values; any matching zero-based index, or -1.

**Sample input**

```text
7 0
2 5 6 0 0 1 2
```

**Sample output**

```text
3
```

**Logic — three steps**

1. At least one half of a rotated sorted interval is normally sorted.
2. Check whether the target lies within that sorted half and discard the other half accordingly.
3. For duplicate ambiguity, shrink equal endpoints; the worst case becomes linear.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    int l = 0,r = n-1;
    while (l <= r) {
        int m = l+(r-l)/2;
        if (a[m] == k) {
            cout << m;
            return 0;
        }
        if (a[l] == a[m] && a[m] == a[r]) {
            l++;
            r--;
            continue;
        }
        if (a[l] <= a[m]) {
            if (a[l] <= k && k<a[m])r = m-1;
            else l = m+1;
        } else {
            if (a[m]<k && k <= a[r])l = m+1;
            else r = m-1;
        }
    }
    cout << -1;

    return 0;
}
```

---

### 478. P0232 — Find Rotation Count

**Topic:** Binary search  |  **Difficulty:** Easy  |  **Type:** Main

Given: rotated sorted distinct array.

**Your task:** Find index of minimum in rotated sorted distinct array.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; rotated sorted distinct

**Input format:** n, then n integers a[i].

**Sample input**

```text
6
5 6 7 1 2 3
```

**Sample output**

```text
3
```

**Logic — three steps**

1. Compare the middle value to the current right endpoint.
2. If middle exceeds right, the minimum must lie strictly to the right of middle.
3. Otherwise preserve middle and search left until one candidate remains.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    int l = 0,r = n-1;
    while (l<r) {
        int m = l+(r-l)/2;
        if (a[m]>a[r])l = m+1;
        else r = m;
    }
    cout << l;

    return 0;
}
```

---

### 479. V0232 — Find Rotation Count — variation

**Topic:** Binary search  |  **Difficulty:** Easy  |  **Type:** Variation

Given: rotated nondecreasing array.

**Parent task (context):** Find index of minimum in rotated sorted distinct array.

**Your modified task:** Find minimum value in a rotated array with duplicates.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; rotated nondecreasing

**Input format:** n, then n integers a[i].

**Sample input**

```text
5
2 2 0 1 2
```

**Sample output**

```text
0
```

**Logic — three steps**

1. Compare midpoint to the right endpoint as in rotated minimum search.
2. When they tie, discarding just the right endpoint cannot lose the only minimum value.
3. Return the remaining minimum value, not its index.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    int l = 0,r = n-1;
    while (l<r) {
        int m = l+(r-l)/2;
        if (a[m]>a[r])l = m+1;
        else if (a[m]<a[r])r = m;
        else r--;
    }
    cout << a[l];

    return 0;
}
```

---

### 480. P0233 — Sparse Search

**Topic:** Binary search  |  **Difficulty:** Medium  |  **Type:** Main

Given: sorted strings including empty strings and nonempty target.

**Your task:** Find a target in sorted strings interspersed with empty strings.

**Constraints:** 1 <= n <= 20000; length of nonempty strings <=100; nonempty strings sorted; target nonempty; EMPTY is reserved

**Input format:** n target, then n tokens; EMPTY denotes an empty string; output index or -1.

**Sample input**

```text
7 car
at EMPTY ball EMPTY car EMPTY dog
```

**Sample output**

```text
4
```

**Logic — three steps**

1. Empty strings cannot be used to decide the sorted direction.
2. If midpoint is empty, search outward for a nonempty string still within the current interval.
3. Compare that string with the target; continue left on equality when the first occurrence is required.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    string target;
    cin >> n >> target;
    vector<string>a(n);
    for (auto&s:a) {
        cin >> s;
        if (s == "EMPTY")s.clear();
    }
    int l = 0,r = n-1,ans = -1;
    while (l <= r) {
        int m = l+(r-l)/2;
        if (a[m].empty()) {
            int x = m-1,y = m+1;
            m = -1;
            while (x >= l || y <= r) {
                if (x >= l && !a[x].empty()) {
                    m = x;
                    break;
                }
                if (y <= r && !a[y].empty()) {
                    m = y;
                    break;
                }
                x--;
                y++;
            }
            if (m == -1)break;
        }
        if (a[m] == target) {
            cout << m;
            return 0;
        }
        if (a[m]<target)l = m+1;
        else r = m-1;
    }
    cout << ans;

    return 0;
}
```

---

### 481. V0233 — Sparse Search — variation

**Topic:** Binary search  |  **Difficulty:** Medium  |  **Type:** Variation

Given: sorted strings including empty strings and nonempty target.

**Parent task (context):** Find a target in sorted strings interspersed with empty strings.

**Your modified task:** Return the first occurrence if nonempty strings can repeat.

**Constraints:** 1 <= n <= 20000; length of nonempty strings <=100; nonempty strings sorted; target nonempty; EMPTY is reserved

**Input format:** n target, then n tokens; EMPTY denotes an empty string; output index or -1.

**Sample input**

```text
7 car
at EMPTY car EMPTY car EMPTY dog
```

**Sample output**

```text
2
```

**Logic — three steps**

1. Empty strings cannot be used to decide the sorted direction.
2. If midpoint is empty, search outward for a nonempty string still within the current interval.
3. Compare that string with the target; continue left on equality when the first occurrence is required.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    string target;
    cin >> n >> target;
    vector<string>a(n);
    for (auto&s:a) {
        cin >> s;
        if (s == "EMPTY")s.clear();
    }
    int l = 0,r = n-1,ans = -1;
    while (l <= r) {
        int m = l+(r-l)/2;
        if (a[m].empty()) {
            int x = m-1,y = m+1;
            m = -1;
            while (x >= l || y <= r) {
                if (x >= l && !a[x].empty()) {
                    m = x;
                    break;
                }
                if (y <= r && !a[y].empty()) {
                    m = y;
                    break;
                }
                x--;
                y++;
            }
            if (m == -1)break;
        }
        if (a[m] == target) {
            ans = m;
            r = m-1;
            continue;
        }
        if (a[m]<target)l = m+1;
        else r = m-1;
    }
    cout << ans;

    return 0;
}
```

---

### 482. P0234 — Staircase Search

**Topic:** Binary search  |  **Difficulty:** Medium  |  **Type:** Main

Given: row- and column-sorted rectangular matrix and target.

**Your task:** Find a value in a row- and column-sorted matrix.

**Constraints:** 1<=r,c<=1000; r*c<=10^6; |values|,|x|<=10^9; rows and columns nondecreasing

**Input format:** r c x, then r rows; output any matching zero-based row and column, or -1 -1.

**Sample input**

```text
3 3 6
1 3 5
2 4 6
7 8 9
```

**Sample output**

```text
1 2
```

**Logic — three steps**

1. Start at the top-right corner of the sorted matrix.
2. If the current value is too large, every value below it is too large, so move left.
3. If the value is too small, move down; stop when equality is found.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int r,c;
    ll x;
    cin >> r >> c >> x;
    vector<vector<ll >> a(r,vector<ll>(c));
    for (auto&row:a)for (ll&v:row)cin >> v;
    int i = 0,j = c-1;
    while (i<r && j >= 0) {
        if (a[i][j] == x) {
            cout << i << " " << j;
            return 0;
        }
        if (a[i][j]>x)j--;
        else i++;
    }
    cout << "-1 -1";

    return 0;
}
```

---

### 483. V0234 — Staircase Search — variation

**Topic:** Binary search  |  **Difficulty:** Medium  |  **Type:** Variation

Given: same matrix and x.

**Parent task (context):** Find a value in a row- and column-sorted matrix.

**Your modified task:** Count entries at most x in such a matrix.

**Constraints:** 1<=r,c<=1000; r*c<=10^6; |values|,|x|<=10^9; rows and columns nondecreasing

**Input format:** r c x, then r rows; count entries <=x.

**Sample input**

```text
3 3 4
1 3 5
2 4 6
7 8 9
```

**Sample output**

```text
4
```

**Logic — three steps**

1. At top-right cell, if it is <=x then every cell in that row to its left also qualifies.
2. Add j+1 entries and move down; if too large, move left.
3. The column pointer never moves right. 

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int r,c;
    ll x;
    cin >> r >> c >> x;
    vector<vector<ll >> a(r,vector<ll>(c));
    for (auto&row:a)for (ll&v:row)cin >> v;
    int i = 0,j = c-1;
    ll ans = 0;
    while (i<r && j >= 0) {
        if (a[i][j] <= x) {
            ans += j+1;
            i++;
        } else j--;
    }
    cout << ans;

    return 0;
}
```

---

### 484. P0235 — Peak Element

**Topic:** Binary search  |  **Difficulty:** Medium  |  **Type:** Main

Given: nonempty array with distinct neighbors.

**Your task:** Find any strict peak in array with no equal neighbors.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; adjacent values distinct

**Input format:** n, then n values; any peak index accepted; imaginary outside neighbors are -infinity.

**Sample input**

```text
5
1 3 2 5 4
```

**Sample output**

```text
3
```

**Logic — three steps**

1. When a[m]<a[m+1], a peak exists to the right.
2. Otherwise a peak exists on the left including midpoint.
3. Binary-search the slope transition, treating out-of-array neighbors as negative infinity.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    int l = 0,r = n-1;
    while (l<r) {
        int m = l+(r-l)/2;
        if (a[m]<a[m+1])l = m+1;
        else r = m;
    }
    cout << l;

    return 0;
}
```

---

### 485. V0235 — Peak Element — variation

**Topic:** Binary search  |  **Difficulty:** Medium  |  **Type:** Variation

Given: matrix with distinct adjacent entries.

**Parent task (context):** Find any strict peak in array with no equal neighbors.

**Your modified task:** Find a peak in a matrix with distinct adjacent cells.

**Constraints:** 1<=n,m<=1000; n*m<=10^6; |values|<=10^9; all orthogonally adjacent cells distinct

**Input format:** n m, then matrix; output any zero-based peak row and column.

**Sample input**

```text
3 3
1 4 2
3 8 6
2 5 1
```

**Sample output**

```text
1 1
```

**Logic — three steps**

1. Take the middle column and locate its largest element; it is already greater than adjacent vertical cells.
2. If an adjacent horizontal neighbor is greater, move the search to that half of the columns.
3. Otherwise this cell exceeds every real neighbor and is a peak.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n,m;
    cin >> n >> m;
    vector<vector<ll >> a(n,vector<ll>(m));
    for (auto&r:a)for (ll&x:r)cin >> x;
    int l = 0,r = m-1;
    while (l <= r) {
        int c = l+(r-l)/2,i = 0;
        for (int j = 1;j<n;j++)if (a[j][c]>a[i][c])i = j;
        ll v = a[i][c];
        if (c>0 && a[i][c-1]>v)r = c-1;
        else if (c+1<m && a[i][c+1]>v)l = c+1;
        else {
            cout << i << " " << c;
            return 0;
        }
    }

    return 0;
}
```

---

### 486. P0236 — Mountain Array Search

**Topic:** Binary search  |  **Difficulty:** Medium  |  **Type:** Main

Given: strictly increasing then strictly decreasing array and target.

**Your task:** Find target in a strictly increasing then decreasing array.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; n>=3; strictly increasing then strictly decreasing, both slopes nonempty; |k|<=10^9

**Input format:** n k, then n mountain values; earliest matching index or -1.

**Sample input**

```text
7 4
1 2 4 8 6 4 1
```

**Sample output**

```text
2
```

**Logic — three steps**

1. First binary-search the peak by comparing adjacent elements.
2. Search the left increasing slope using ordinary binary search; this gives the earlier match if both slopes contain the target.
3. If absent, search the decreasing slope with reversed comparison.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    int l = 0,r = n-1;
    while (l<r) {
        int m = l+(r-l)/2;
        if (a[m]<a[m+1])l = m+1;
        else r = m;
    }
    int peak = l;
    l = 0;
    r = peak;
    while (l <= r) {
        int m = l+(r-l)/2;
        if (a[m] == k) {
            cout << m;
            return 0;
        }
        if (a[m]<k)l = m+1;
        else r = m-1;
    }
    l = peak+1;
    r = n-1;
    while (l <= r) {
        int m = l+(r-l)/2;
        if (a[m] == k) {
            cout << m;
            return 0;
        }
        if (a[m]>k)l = m+1;
        else r = m-1;
    }
    cout << -1;

    return 0;
}
```

---

### 487. V0236 — Mountain Array Search — variation

**Topic:** Binary search  |  **Difficulty:** Medium  |  **Type:** Variation

Given: strictly increasing then strictly decreasing array and target.

**Parent task (context):** Find target in a strictly increasing then decreasing array.

**Your modified task:** Find earliest occurrence when both slopes contain target.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; n>=3; strictly increasing then strictly decreasing, both slopes nonempty; |k|<=10^9

**Input format:** n k, then n mountain values; earliest matching index or -1.

**Sample input**

```text
7 4
1 2 4 8 6 4 1
```

**Sample output**

```text
2
```

**Logic — three steps**

1. First binary-search the peak by comparing adjacent elements.
2. Search the left increasing slope using ordinary binary search; this gives the earlier match if both slopes contain the target.
3. If absent, search the decreasing slope with reversed comparison.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    int l = 0,r = n-1;
    while (l<r) {
        int m = l+(r-l)/2;
        if (a[m]<a[m+1])l = m+1;
        else r = m;
    }
    int peak = l;
    l = 0;
    r = peak;
    while (l <= r) {
        int m = l+(r-l)/2;
        if (a[m] == k) {
            cout << m;
            return 0;
        }
        if (a[m]<k)l = m+1;
        else r = m-1;
    }
    l = peak+1;
    r = n-1;
    while (l <= r) {
        int m = l+(r-l)/2;
        if (a[m] == k) {
            cout << m;
            return 0;
        }
        if (a[m]>k)l = m+1;
        else r = m-1;
    }
    cout << -1;

    return 0;
}
```

---

### 488. P0237 — Single Element Sorted

**Topic:** Binary search  |  **Difficulty:** Medium  |  **Type:** Main

Given: sorted array with one singleton and every other value twice.

**Your task:** Find sole unpaired value in sorted array where all others occur twice.

**Constraints:** 1<=n<=200001; n odd; sorted; exactly one value appears once, all others twice; |values|<=10^9

**Input format:** n, then n integers a[i].

**Sample input**

```text
7
1 1 2 3 3 4 4
```

**Sample output**

```text
2
```

**Logic — three steps**

1. Before the singleton, pairs begin at even indices; afterward they begin at odd indices.
2. Force midpoint to an even index and test whether its pair is intact.
3. If intact, singleton lies after that pair; otherwise it lies at or before midpoint.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    int l = 0,r = n-1;
    while (l<r) {
        int m = l+(r-l)/2;
        m -= m%2;
        if (a[m] == a[m+1])l = m+2;
        else r = m;
    }
    cout << a[l];

    return 0;
}
```

---

### 489. V0237 — Single Element Sorted — variation

**Topic:** Binary search  |  **Difficulty:** Medium  |  **Type:** Variation

Given: sorted distinct integers.

**Parent task (context):** Find sole unpaired value in sorted array where all others occur twice.

**Your modified task:** Find first missing nonnegative integer in sorted distinct array.

**Constraints:** 0<=n<=200000; 0<=a[i]<=10^9; distinct and sorted

**Input format:** n, then n integers a[i].

**Sample input**

```text
5
0 1 2 4 5
```

**Sample output**

```text
3
```

**Logic — three steps**

1. A sorted distinct nonnegative array with no missing values before i satisfies a[i]==i.
2. After the first missing value, a[i]>i always holds.
3. Binary-search the first index where equality breaks, using n when every index matches.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    int l = 0,r = n;
    while (l<r) {
        int m = l+(r-l)/2;
        if (a[m] == m)l = m+1;
        else r = m;
    }
    cout << l;

    return 0;
}
```

---

### 490. P0238 — Kth Missing Positive

**Topic:** Binary search  |  **Difficulty:** Medium  |  **Type:** Main

Given: sorted distinct positive integers and positive k.

**Your task:** Find kth missing positive from sorted distinct positive values.

**Constraints:** 1<=n<=200000; sorted distinct positive values <=10^9; 1<=k<=10^12

**Input format:** n k, then sorted distinct positive values.

**Sample input**

```text
5 5
2 3 4 7 11
```

**Sample output**

```text
9
```

**Logic — three steps**

1. The count of positive integers missing through a[i] is a[i]-(i+1).
2. Find the first index with missing count at least k.
3. At position l, l present values precede the kth missing number, so its value is k+l.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    int l = 0,r = n;
    while (l<r) {
        int m = l+(r-l)/2;
        if (a[m]-m-1 >= k)r = m;
        else l = m+1;
    }
    cout << k+l;

    return 0;
}
```

---

### 491. V0238 — Kth Missing Positive — variation

**Topic:** Binary search  |  **Difficulty:** Hard  |  **Type:** Variation

Given: sorted distinct integers, start s and positive k.

**Parent task (context):** Find kth missing positive from sorted distinct positive values.

**Your modified task:** Find kth missing integer at least supplied start s.

**Constraints:** 1 <= n <= 200000; -10^9 <= a[i] <= 10^9; sorted distinct; |s|<=10^9; 1<=k<=10^12

**Input format:** n k s, then n sorted distinct integers.

**Sample input**

```text
5 3 10
1 10 11 14 15
```

**Sample output**

```text
16
```

**Logic — three steps**

1. Ignore array values smaller than the requested starting integer s.
2. At relative index i, missing count through a[i] equals a[i]-s-i.
3. Binary-search the first count at least k, then add the number of existing earlier values to s+k-1.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k,s;
    cin >> n >> k >> s;
    vector<ll>a(n);
    for (ll&x:a)cin >> x;
    int b = lower_bound(a.begin(),a.end(),s)-a.begin(),l = b,r = n;
    while (l<r) {
        int m = l+(r-l)/2;
        if (a[m]-s-(m-b) >= k)r = m;
        else l = m+1;
    }
    cout << s+k-1+(l-b);

    return 0;
}
```

---

### 492. P0239 — Find Integer Nth Root

**Topic:** Binary search  |  **Difficulty:** Medium  |  **Type:** Main

Given: nonnegative integer m and positive n.

**Your task:** Find floor of nth root of m for positive n.

**Constraints:** 1<=n<=60; 0<=m<=10^18

**Input format:** n m; find nonnegative nth root.

**Sample input**

```text
3 80
```

**Sample output**

```text
4
```

**Logic — three steps**

1. For nonnegative x, x raised to a positive integer power increases monotonically.
2. Compare x^n with m using multiplication guarded by division to prevent overflow.
3. Binary-search the greatest x whose power does not exceed m; check equality for exact-root variant.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll m;
    cin >> n >> m;
    auto compare = [&](ll x) {
        if (x == 0)return m == 0?0:-1;
        ll p = 1;
        for (int i = 0;i<n;i++) {
            if (p>m/x)return 1;
            p *= x;
        }
        return p<m?-1:p>m?1:0;
    };
    ll l = 0,r = m,ans = 0;
    while (l <= r) {
        ll mid = l+(r-l)/2;
        if (compare(mid) <= 0) {
            ans = mid;
            l = mid+1;
        } else r = mid-1;
    }
    cout << ans;

    return 0;
}
```

---

### 493. V0239 — Find Integer Nth Root — variation

**Topic:** Binary search  |  **Difficulty:** Medium  |  **Type:** Variation

Given: nonnegative integer m and positive n.

**Parent task (context):** Find floor of nth root of m for positive n.

**Your modified task:** Decide whether an exact integer nth root exists.

**Constraints:** 1<=n<=60; 0<=m<=10^18

**Input format:** n m; find nonnegative nth root.

**Sample input**

```text
3 64
```

**Sample output**

```text
YES
```

**Logic — three steps**

1. For nonnegative x, x raised to a positive integer power increases monotonically.
2. Compare x^n with m using multiplication guarded by division to prevent overflow.
3. Binary-search the greatest x whose power does not exceed m; check equality for exact-root variant.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll m;
    cin >> n >> m;
    auto compare = [&](ll x) {
        if (x == 0)return m == 0?0:-1;
        ll p = 1;
        for (int i = 0;i<n;i++) {
            if (p>m/x)return 1;
            p *= x;
        }
        return p<m?-1:p>m?1:0;
    };
    ll l = 0,r = m,ans = 0;
    while (l <= r) {
        ll mid = l+(r-l)/2;
        if (compare(mid) <= 0) {
            ans = mid;
            l = mid+1;
        } else r = mid-1;
    }
    cout << (compare(ans) == 0?"YES":"NO");

    return 0;
}
```

---

### 494. P0240 — Search Infinite Sorted Array

**Topic:** Binary search  |  **Difficulty:** Medium  |  **Type:** Main

Given: conceptual sorted unbounded stream with indexed lookup and target.

**Your task:** Search a conceptual unbounded sorted array using indexed queries.

**Constraints:** 1<=n<=200000; sorted distinct simulated values and target in [-10^9,10^9]

**Input format:** Local simulator: n k, then n sorted values. Search through accessor; beyond end returns infinity.

**Sample input**

```text
6 15
1 3 8 15 22 40
```

**Sample output**

```text
3
```

**Logic — three steps**

1. The algorithm can only query a value at a chosen index, not use the length to set its initial search bound.
2. Double an upper index until its value reaches or exceeds target; an out-of-range query returns infinity in this simulator.
3. Binary-search inside the discovered bound.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll>a(n);
    for (ll&x:a)cin >> x;
    auto get = [&](ll i) {
        return i<n?a[i]:LLONG_MAX;
    };
    ll l = 0,r = 1;
    while (get(r)<k) {
        l = r+1;
        r *= 2;
    } while (l <= r) {
        ll m = l+(r-l)/2,v = get(m);
        if (v == k) {
            cout << m;
            return 0;
        }
        if (v<k)l = m+1;
        else r = m-1;
    }
    cout << -1;

    return 0;
}
```

---

### 495. V0240 — Search Infinite Sorted Array — variation

**Topic:** Binary search  |  **Difficulty:** Medium  |  **Type:** Variation

Given: monotone Boolean predicate on nonnegative indices.

**Parent task (context):** Search a conceptual unbounded sorted array using indexed queries.

**Your modified task:** Find first index satisfying monotonic true predicate with unknown upper bound.

**Constraints:** 0<=hidden threshold t<=10^18; indices nonnegative

**Input format:** One integer t for the local predicate simulator.

**Sample input**

```text
37
```

**Sample output**

```text
37
```

**Logic — three steps**

1. In the local simulation, a hidden threshold t defines check(i) = i>=t.
2. Double the bound until the predicate is true.
3. Binary-search the first true index in the resulting interval; never use t as the search boundary.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll t;
    cin >> t;
    auto check = [&](ll i) {
        return i >= t;
    };
    ll l = 0,r = 1;
    while (!check(r))r *= 2;
    while (l<r) {
        ll m = l+(r-l)/2;
        if (check(m))r = m;
        else l = m+1;
    }
    cout << l;

    return 0;
}
```

---

### 496. P0241 — Aggressive Cows

**Topic:** Binary search on answer  |  **Difficulty:** Medium  |  **Type:** Main

Given: positions and number k of cows.

**Your task:** Place k cows at positions maximizing minimum separation.

**Constraints:** 2<=n<=200000; 2<=k<=n; distinct positions in [0,10^9]

**Input format:** n k, then n stall positions.

**Sample input**

```text
5 3
1 2 4 8 9
```

**Sample output**

```text
3
```

**Logic — three steps**

1. For a proposed minimum distance D, place each next cow at the earliest available position at least D away.
2. If at least k cows fit, D is feasible and every smaller distance is feasible too.
3. Binary-search the greatest feasible D after sorting the stalls.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    sort(a.begin(),a.end());
    auto ok = [&](ll d) {
        int c = 1;
        ll last = a[0];
        for (int i = 1;i<n;i++)if (a[i]-last >= d) {
            c++;
            last = a[i];
        }
        return c >= k;
    };
    ll l = 0,r = a.back()-a.front(),ans = 0;
    while (l <= r) {
        ll m = l+(r-l)/2;
        if (ok(m)) {
            ans = m;
            l = m+1;
        } else r = m-1;
    }
    cout << ans;

    return 0;
}
```

---

### 497. V0241 — Aggressive Cows — variation

**Topic:** Binary search on answer  |  **Difficulty:** Medium  |  **Type:** Variation

Given: circle circumference, positions and number k of transmitters.

**Parent task (context):** Place k cows at positions maximizing minimum separation.

**Your modified task:** Place k transmitters on a circle maximizing minimum cyclic separation.

**Constraints:** 2<=n<=1000; 2<=k<=n; 2<=C<=10^9; distinct positions in [0,C-1]

**Input format:** n k C, then n positions around circle of circumference C.

**Sample input**

```text
4 3 12
0 3 6 9
```

**Sample output**

```text
3
```

**Logic — three steps**

1. For distance D, duplicate the sorted positions with circumference added to simulate wraparound.
2. Try each original point as the first transmitter, greedily choosing the earliest next point at distance at least D.
3. Check that the final gap back to the first is at least D; binary-search the greatest feasible D.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n,k;
    ll C;
    cin >> n >> k >> C;
    vector<ll>a(2*n);
    for (int i = 0;i<n;i++)cin >> a[i];
    sort(a.begin(),a.begin()+n);
    for (int i = 0;i<n;i++)a[n+i] = a[i]+C;
    auto ok = [&](ll d) {
        for (int i = 0;i<n;i++) {
            int c = 1;
            ll last = a[i];
            for (int j = i+1;j<i+n && c<k;j++)if (a[j]-last >= d && a[i]+C-a[j] >= d) {
                last = a[j];
                c++;
            }
            if (c >= k)return true;
        }
        return false;
    };
    ll l = 0,r = C/k,ans = 0;
    while (l <= r) {
        ll m = l+(r-l)/2;
        if (ok(m)) {
            ans = m;
            l = m+1;
        } else r = m-1;
    }
    cout << ans;

    return 0;
}
```

---

### 498. P0242 — Reading Books

**Topic:** Binary search on answer  |  **Difficulty:** Medium  |  **Type:** Main

Given: ordered book page counts and reader count k.

**Your task:** Partition ordered pages among k readers minimizing maximum allocation.

**Constraints:** 1<=n<=200000; 1<=k<=n; 1<=a[i]<=10^9

**Input format:** n k, then n book page counts; exactly k nonempty contiguous allocations.

**Sample input**

```text
4 2
12 34 67 90
```

**Sample output**

```text
113
```

**Logic — three steps**

1. For a proposed maximum load C, greedily fill each contiguous group until the next item would exceed C.
2. This uses the fewest groups possible for that C; feasibility means no more than k groups.
3. Feasibility is monotone in C, so binary-search its smallest true value.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    auto ok = [&](ll cap) {
        int groups = 1;
        ll load = 0;
        for (ll x:a) {
            if (x>cap)return false;
            if (load+x>cap) {
                groups++;
                load = x;
            } else load += x;
        }
        return groups <= k;
    };
    ll l = *max_element(a.begin(),a.end()),r = accumulate(a.begin(),a.end(),0LL);
    while (l<r) {
        ll m = l+(r-l)/2;
        if (ok(m))r = m;
        else l = m+1;
    }
    cout << l;

    return 0;
}
```

---

### 499. V0242 — Reading Books — variation

**Topic:** Binary search on answer  |  **Difficulty:** Medium  |  **Type:** Variation

Given: ordered job durations and worker limit k.

**Parent task (context):** Partition ordered pages among k readers minimizing maximum allocation.

**Your modified task:** Partition jobs among at most k workers minimizing maximum workload.

**Constraints:** 1<=n,k<=200000; 1<=a[i]<=10^9

**Input format:** n k, then n jobs in fixed order; at most k contiguous workers.

**Sample input**

```text
5 2
7 2 5 10 8
```

**Sample output**

```text
18
```

**Logic — three steps**

1. For a proposed maximum load C, greedily fill each contiguous group until the next item would exceed C.
2. This uses the fewest groups possible for that C; feasibility means no more than k groups.
3. Feasibility is monotone in C, so binary-search its smallest true value.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    auto ok = [&](ll cap) {
        int groups = 1;
        ll load = 0;
        for (ll x:a) {
            if (x>cap)return false;
            if (load+x>cap) {
                groups++;
                load = x;
            } else load += x;
        }
        return groups <= k;
    };
    ll l = *max_element(a.begin(),a.end()),r = accumulate(a.begin(),a.end(),0LL);
    while (l<r) {
        ll m = l+(r-l)/2;
        if (ok(m))r = m;
        else l = m+1;
    }
    cout << l;

    return 0;
}
```

---

### 500. P0243 — Ship Packages

**Topic:** Binary search on answer  |  **Difficulty:** Medium  |  **Type:** Main

Given: ordered positive package weights and day limit d.

**Your task:** Find minimum capacity to ship ordered packages in d days.

**Constraints:** 1<=n<=200000; 1<=k<=n; 1<=a[i]<=10^9

**Input format:** n k, then ordered package weights; k days.

**Sample input**

```text
5 3
1 2 3 4 5
```

**Sample output**

```text
6
```

**Logic — three steps**

1. For a proposed maximum load C, greedily fill each contiguous group until the next item would exceed C.
2. This uses the fewest groups possible for that C; feasibility means no more than k groups.
3. Feasibility is monotone in C, so binary-search its smallest true value.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    auto ok = [&](ll cap) {
        int groups = 1;
        ll load = 0;
        for (ll x:a) {
            if (x>cap)return false;
            if (load+x>cap) {
                groups++;
                load = x;
            } else load += x;
        }
        return groups <= k;
    };
    ll l = *max_element(a.begin(),a.end()),r = accumulate(a.begin(),a.end(),0LL);
    while (l<r) {
        ll m = l+(r-l)/2;
        if (ok(m))r = m;
        else l = m+1;
    }
    cout << l;

    return 0;
}
```

---

### 501. V0243 — Ship Packages — variation

**Topic:** Binary search on answer  |  **Difficulty:** Medium  |  **Type:** Variation

Given: ordered positive package weights and capacity.

**Parent task (context):** Find minimum capacity to ship ordered packages in d days.

**Your modified task:** Find minimum days needed under a specified capacity.

**Constraints:** 1<=n<=200000; 1<=a[i]<=10^9; 1<=k<=2*10^14

**Input format:** n capacity, then n weights.

**Sample input**

```text
5 6
1 2 3 4 5
```

**Sample output**

```text
3
```

**Logic — three steps**

1. A day can carry consecutive packages until loading the next would exceed capacity.
2. Starting a new day only when necessary minimizes the day count.
3. Reject the input with -1 if a single package exceeds the given capacity.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    int days = 1;
    ll load = 0;
    for (ll x:a) {
        if (x>k) {
            cout << -1;
            return 0;
        }
        if (load+x>k) {
            days++;
            load = x;
        } else load += x;
    }
    cout << days;

    return 0;
}
```

---

### 502. P0244 — Koko Eating Bananas

**Topic:** Binary search on answer  |  **Difficulty:** Medium  |  **Type:** Main

Given: positive pile sizes and time limit h.

**Your task:** Find minimum integer speed to finish piles within h hours.

**Constraints:** 1<=n<=200000; 1<=a[i]<=10^9; 1<=k<=2*10^14

**Input format:** n h, then n nonempty piles.

**Sample input**

```text
4 8
3 6 7 11
```

**Sample output**

```text
4
```

**Logic — three steps**

1. At speed S, a pile p consumes ceil(p/S) hours.
2. Total hours decrease monotonically as speed increases.
3. Binary-search the lowest speed with total hours at most the deadline.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    if (k<n) {
        cout << -1;
        return 0;
    }
    auto ok = [&](ll s) {
        ll h = 0;
        for (ll x:a) {
            h += (x+s-1)/s;
            if (h>k)return false;
        }
        return true;
    };
    ll l = 1,r = *max_element(a.begin(),a.end());
    while (l<r) {
        ll m = l+(r-l)/2;
        if (ok(m))r = m;
        else l = m+1;
    }
    cout << l;

    return 0;
}
```

---

### 503. V0244 — Koko Eating Bananas — variation

**Topic:** Binary search on answer  |  **Difficulty:** Medium  |  **Type:** Variation

Given: pile sizes, setup time and time limit.

**Parent task (context):** Find minimum integer speed to finish piles within h hours.

**Your modified task:** Given setup time per nonempty pile, find minimum feasible speed.

**Constraints:** 1<=n<=200000; 1<=pile<=10^9; 1<=h<=2*10^14; 0<=c<=10^9

**Input format:** n h c, then n nonempty piles; setup consumes c hours per pile.

**Sample input**

```text
3 9 1
4 7 8
```

**Sample output**

```text
4
```

**Logic — three steps**

1. Every nonempty pile adds the same setup cost c regardless of speed.
2. Subtract the unavoidable n*c setup hours from the deadline.
3. On remaining hours, apply the monotonic sum of ceil(pile/speed) feasibility test.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll h,c;
    cin >> n >> h >> c;
    vector<ll>a(n);
    for (ll&x:a)cin >> x;
    h -= n*c;
    if (h<n) {
        cout << -1;
        return 0;
    }
    auto ok = [&](ll s) {
        ll t = 0;
        for (ll x:a) {
            t += (x+s-1)/s;
            if (t>h)return false;
        }
        return true;
    };
    ll l = 1,r = *max_element(a.begin(),a.end());
    while (l<r) {
        ll m = l+(r-l)/2;
        if (ok(m))r = m;
        else l = m+1;
    }
    cout << l;

    return 0;
}
```

---

### 504. P0245 — Game of Greed

**Topic:** Binary search on answer  |  **Difficulty:** Medium  |  **Type:** Main

Given: positive array and requested part count k.

**Your task:** Split positive array into at least k contiguous parts maximizing minimum part sum.

**Constraints:** 1<=n<=200000; 1<=k<=n; 1<=a[i]<=10^9

**Input format:** n k, then n positive integers.

**Sample input**

```text
5 3
1 2 3 4 5
```

**Sample output**

```text
4
```

**Logic — three steps**

1. For a proposed minimum group sum D, greedily cut each positive-sum group as soon as it reaches D.
2. This creates the maximum number of groups meeting D; any leftover tail can be attached to the final group.
3. Binary-search the largest D with at least k completed groups.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    auto ok = [&](ll d) {
        int c = 0;
        ll sum = 0;
        for (ll x:a) {
            sum += x;
            if (sum >= d) {
                c++;
                sum = 0;
            }
        }
        return c >= k;
    };
    ll l = 1,r = accumulate(a.begin(),a.end(),0LL)/k,ans = 0;
    while (l <= r) {
        ll m = l+(r-l)/2;
        if (ok(m)) {
            ans = m;
            l = m+1;
        } else r = m-1;
    }
    cout << ans;

    return 0;
}
```

---

### 505. V0245 — Game of Greed — variation

**Topic:** Binary search on answer  |  **Difficulty:** Hard  |  **Type:** Variation

Given: positive array and requested part count k.

**Parent task (context):** Split positive array into at least k contiguous parts maximizing minimum part sum.

**Your modified task:** Split into exactly k nonempty parts minimizing maximum part sum.

**Constraints:** 1<=n<=200000; 1<=k<=n; 1<=a[i]<=10^9

**Input format:** n k, then n values; exactly k nonempty contiguous parts.

**Sample input**

```text
5 2
7 2 5 10 8
```

**Sample output**

```text
18
```

**Logic — three steps**

1. For a proposed maximum load C, greedily fill each contiguous group until the next item would exceed C.
2. This uses the fewest groups possible for that C; feasibility means no more than k groups.
3. Feasibility is monotone in C, so binary-search its smallest true value.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    auto ok = [&](ll cap) {
        int groups = 1;
        ll load = 0;
        for (ll x:a) {
            if (x>cap)return false;
            if (load+x>cap) {
                groups++;
                load = x;
            } else load += x;
        }
        return groups <= k;
    };
    ll l = *max_element(a.begin(),a.end()),r = accumulate(a.begin(),a.end(),0LL);
    while (l<r) {
        ll m = l+(r-l)/2;
        if (ok(m))r = m;
        else l = m+1;
    }
    cout << l;

    return 0;
}
```

---

### 506. P0246 — Minimum Bouquet Day

**Topic:** Binary search on answer  |  **Difficulty:** Medium  |  **Type:** Main

Given: flower availability days, m and k.

**Your task:** Find earliest day permitting m disjoint bouquets of k adjacent flowers.

**Constraints:** 1<=n,m,k<=200000; 1<=bloom day<=10^9

**Input format:** n m k, then n bloom days; m bouquets, k flowers each.

**Sample input**

```text
5 3 1
1 10 3 10 2
```

**Sample output**

```text
3
```

**Logic — three steps**

1. On day D, only flowers blooming on or before D are usable.
2. Scan consecutive usable runs and greedily form disjoint bouquets once k adjacent flowers are accumulated.
3. The number of bouquets never decreases as day increases, so binary-search the first feasible day.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n,m,k;
    cin >> n >> m >> k;
    vector<int>a(n);
    for (int&x:a)cin >> x;
    if ((ll)m*k>n) {
        cout << -1;
        return 0;
    }
    auto ok = [&](int day) {
        int run = 0,c = 0;
        for (int x:a) {
            if (x>day)run = 0;
            else if (++run == k) {
                c++;
                run = 0;
            }
        }
        return c >= m;
    };
    int l = 1,r = *max_element(a.begin(),a.end());
    while (l<r) {
        int d = l+(r-l)/2;
        if (ok(d))r = d;
        else l = d+1;
    }
    cout << l;

    return 0;
}
```

---

### 507. V0246 — Minimum Bouquet Day — variation

**Topic:** Binary search on answer  |  **Difficulty:** Medium  |  **Type:** Variation

Given: availability days and ordered required group lengths.

**Parent task (context):** Find earliest day permitting m disjoint bouquets of k adjacent flowers.

**Your modified task:** Find earliest day to make m disjoint groups with supplied variable lengths in fixed order.

**Constraints:** 1<=n,m<=200000; 1<=days<=10^9; 1<=required lengths<=n

**Input format:** n m, then n bloom days, then m required group lengths in order; groups respect array order.

**Sample input**

```text
6 2
1 3 2 9 4 4
2 2
```

**Sample output**

```text
4
```

**Logic — three steps**

1. For fixed day, scan usable adjacent flowers while tracking the next required group length.
2. Place each group at the earliest possible ending position and reset its run count.
3. This greedy test is monotonic in day; binary-search the first day that finishes all required groups.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n,m;
    cin >> n >> m;
    vector<int>a(n),len(m);
    for (int&x:a)cin >> x;
    for (int&x:len)cin >> x;
    if (accumulate(len.begin(),len.end(),0LL)>n) {
        cout << -1;
        return 0;
    }
    auto ok = [&](int d) {
        int run = 0,j = 0;
        for (int x:a) {
            if (x>d)run = 0;
            else if (++run == len[j]) {
                run = 0;
                if (++j == m)return true;
            }
        }
        return false;
    };
    int l = 1,r = *max_element(a.begin(),a.end());
    while (l<r) {
        int d = l+(r-l)/2;
        if (ok(d))r = d;
        else l = d+1;
    }
    cout << l;

    return 0;
}
```

---

### 508. P0247 — Minimize Maximum Bag Size

**Topic:** Binary search on answer  |  **Difficulty:** Hard  |  **Type:** Main

Given: bag sizes and maximum splits k.

**Your task:** Split bags at most k times to minimize largest size.

**Constraints:** 1<=n<=200000; 1<=a[i]<=10^9; 0<=k<=2*10^14

**Input format:** n k, then n initial bag sizes.

**Sample input**

```text
1 2
9
```

**Sample output**

```text
3
```

**Logic — three steps**

1. To limit each bag to size S, a bag of x needs ceil(x/S)-1 splits.
2. This equals (x-1)/S using integer division.
3. Sum required splits and binary-search the smallest S within the budget.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    auto ok = [&](ll s) {
        ll count = 0;
        for (ll x:a) {
            count += (x-1)/s;
            if (count>k)return false;
        }
        return true;
    };
    ll l = 1,r = *max_element(a.begin(),a.end());
    while (l<r) {
        ll m = l+(r-l)/2;
        if (ok(m))r = m;
        else l = m+1;
    }
    cout << l;

    return 0;
}
```

---

### 509. V0247 — Minimize Maximum Bag Size — variation

**Topic:** Binary search on answer  |  **Difficulty:** Expert  |  **Type:** Variation

Given: bag sizes and positive size bound.

**Parent task (context):** Split bags at most k times to minimize largest size.

**Your modified task:** Choose minimum number of splits so no bag exceeds bound.

**Constraints:** 1<=n<=200000; 1<=a[i],k<=10^9

**Input format:** n maximum_size, then n bag sizes.

**Sample input**

```text
3 3
9 6 1
```

**Sample output**

```text
3
```

**Logic — three steps**

1. For a single bag, at least ceil(x/k) pieces are required to respect the size bound.
2. Splitting into that many pieces takes one fewer split than the number of pieces.
3. Add independently required split counts for every original bag.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    ll ans = 0;
    for (ll x:a)ans += (x-1)/k;
    cout << ans;

    return 0;
}
```

---

### 510. P0248 — Minimum Train Speed

**Topic:** Binary search on answer  |  **Difficulty:** Hard  |  **Type:** Main

Given: positive travel distances and deadline.

**Your task:** Find integer speed meeting travel deadline with waiting after intermediate legs.

**Constraints:** 1<=n<=200000; 1<=distance<=10^9; 1<=T<=10^14 (hundredths of one hour); search speeds 1..10^9

**Input format:** n T, then distances; T is deadline in hundredths of an hour (270 means 2.70 hours); -1 if none within speed bound.

**Sample input**

```text
3 270
1 3 2
```

**Sample output**

```text
3
```

**Logic — three steps**

1. Intermediate legs must consume ceil(distance/speed) whole hours due to departure scheduling.
2. The final leg uses its exact fractional duration; compare rational quantities by integer multiplication.
3. Travel time is nonincreasing with speed, so binary-search its first feasible integer value.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll T;
    cin >> n >> T;
    vector<ll>a(n);
    for (ll&x:a)cin >> x;
    auto ok = [&](ll s) {
        ll h = 0;
        for (int i = 0;i<n-1;i++) {
            h += (a[i]+s-1)/s;
            if (h*100 >= T)return false;
        }
        return (__int128)100*h*s+100*a.back() <= (__int128)T*s;
    };
    ll l = 1,r = 1000000000;
    if (!ok(r)) {
        cout << -1;
        return 0;
    } while (l<r) {
        ll m = l+(r-l)/2;
        if (ok(m))r = m;
        else l = m+1;
    }
    cout << l;

    return 0;
}
```

---

### 511. V0248 — Minimum Train Speed — variation

**Topic:** Binary search on answer  |  **Difficulty:** Hard  |  **Type:** Variation

Given: positive travel distances and deadline.

**Parent task (context):** Find integer speed meeting travel deadline with waiting after intermediate legs.

**Your modified task:** Find minimum speed under a fixed integer total time without departure rounding.

**Constraints:** 1<=n<=200000; 1<=distance<=10^9; 1<=k<=10^14

**Input format:** n H, then n distances; no departure rounding.

**Sample input**

```text
3 3
3 4 5
```

**Sample output**

```text
4
```

**Logic — three steps**

1. Without rounded intermediate waits, total travel time is total distance divided by speed.
2. The minimum integer speed meeting H hours is ceil(totalDistance/H).
3. Compute the ceiling using integer arithmetic.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    ll sum = accumulate(a.begin(),a.end(),0LL);
    cout << (sum/k+(sum%k != 0));

    return 0;
}
```

---

### 512. P0249 — Kth Smallest Pair Distance

**Topic:** Binary search on answer  |  **Difficulty:** Hard  |  **Type:** Main

Given: integer array a and valid pair-distance rank k.

**Your task:** Find kth smallest absolute difference among unordered pairs.

**Constraints:** 2<=n<=200000; |a[i]|<=10^9; 1<=k<=n*(n-1)/2

**Input format:** n k, then n integers; duplicate distances count separately.

**Sample input**

```text
3 1
1 3 1
```

**Sample output**

```text
0
```

**Logic — three steps**

1. Sort the values; for a distance bound D, maintain the earliest left index such that a[r]-a[l]<=D.
2. Every later left index before r contributes one pair, so sum r-l.
3. Binary-search the smallest D whose count reaches k.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (ll &x:a) cin >> x;
    sort(a.begin(),a.end());
    auto count = [&](ll d) {
        ll ans = 0;
        int l = 0;
        for (int r = 0;r<n;r++) {
            while (a[r]-a[l]>d)l++;
            ans += r-l;
        }
        return ans;
    };
    ll l = 0,r = a.back()-a.front();
    while (l<r) {
        ll m = l+(r-l)/2;
        if (count(m) >= k)r = m;
        else l = m+1;
    }
    cout << l;

    return 0;
}
```

---

### 513. V0249 — Kth Smallest Pair Distance — variation

**Topic:** Binary search on answer  |  **Difficulty:** Hard  |  **Type:** Variation

Given: array a and distance interval [l,r].

**Parent task (context):** Find kth smallest absolute difference among unordered pairs.

**Your modified task:** Count pairs with distance in a supplied range [l,r].

**Constraints:** 1<=n<=200000; |a[i]|<=10^9; 0<=low<=high<=2*10^9

**Input format:** n low high, then n values.

**Sample input**

```text
4 1 3
1 2 4 7
```

**Sample output**

```text
4
```

**Logic — three steps**

1. Sort the array so a pair's distance is a[right]-a[left].
2. A sliding left pointer counts all distances at most a supplied bound in linear time.
3. Subtract count(<=L-1) from count(<=R) to isolate the range.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    ll low,high;
    cin >> n >> low >> high;
    vector<ll>a(n);
    for (ll&x:a)cin >> x;
    sort(a.begin(),a.end());
    auto count = [&](ll d) {
        if (d<0)return 0LL;
        ll ans = 0;
        int l = 0;
        for (int r = 0;r<n;r++) {
            while (a[r]-a[l]>d)l++;
            ans += r-l;
        }
        return ans;
    };
    cout << count(high)-count(low-1);

    return 0;
}
```

---

### 514. P0250 — Kth Smallest Matrix Value

**Topic:** Binary search on answer  |  **Difficulty:** Hard  |  **Type:** Main

Given: row- and column-sorted matrix and valid rank k.

**Your task:** Find kth smallest element of row- and column-sorted matrix.

**Constraints:** 1<=n,m<=1000; n*m<=10^6; |values|<=10^9; 1<=k<=n*m; rows and columns nondecreasing

**Input format:** n m k, then n rows of m integers.

**Sample input**

```text
3 3 8
1 5 9
10 11 13
12 13 15
```

**Sample output**

```text
13
```

**Logic — three steps**

1. For a candidate value x, count entries <=x using upper_bound in every sorted row.
2. That count increases monotonically as x increases.
3. Binary-search the smallest value whose rank count is at least k.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n,m;
    ll k;
    cin >> n >> m >> k;
    vector<vector<ll >> a(n,vector<ll>(m));
    for (auto&r:a)for (ll&x:r)cin >> x;
    ll l = a[0][0],r = a[n-1][m-1];
    while (l<r) {
        ll mid = l+(r-l)/2,c = 0;
        for (auto&row:a)c += upper_bound(row.begin(),row.end(),mid)-row.begin();
        if (c >= k)r = mid;
        else l = mid+1;
    }
    cout << l;

    return 0;
}
```

---

### 515. V0250 — Kth Smallest Matrix Value — variation

**Topic:** Binary search on answer  |  **Difficulty:** Hard  |  **Type:** Variation

Given: row-sorted possibly unequal-length rows.

**Parent task (context):** Find kth smallest element of row- and column-sorted matrix.

**Your modified task:** Find median in row-sorted matrix with uneven row lengths.

**Constraints:** 1<=n<=200000; every row nonempty and sorted; total entries<=200000; |values|<=10^9

**Input format:** n, then each row has its length followed by values; output lower median when total length is even.

**Sample input**

```text
3
3 1 3 5
2 2 6
1 4
```

**Sample output**

```text
3
```

**Logic — three steps**

1. Uneven rows can still be counted independently with upper_bound.
2. Find the global value bounds and total number of elements; the lower median has rank (total+1)/2.
3. Binary-search the smallest value with at least that many entries no greater than it.

**Complete C++17 solution**

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

int main()
{
#ifdef LOCAL
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<vector<ll >> a(n);
    ll total = 0,l = LLONG_MAX,r = LLONG_MIN;
    for (auto&row:a) {
        int m;
        cin >> m;
        row.resize(m);
        for (ll&x:row)cin >> x;
        total += m;
        l = min(l,row.front());
        r = max(r,row.back());
    }
    ll k = (total+1)/2;
    while (l<r) {
        ll mid = l+(r-l)/2,c = 0;
        for (auto&row:a)c += upper_bound(row.begin(),row.end(),mid)-row.begin();
        if (c >= k)r = mid;
        else l = mid+1;
    }
    cout << l;

    return 0;
}
```

---

## End of installment 1

Completed: P0001–P0250, V0001–V0250, B01–B15 (515 entries).

Next unfinished entry: P0251, followed by V0251. Remaining: 1,500 entries.
