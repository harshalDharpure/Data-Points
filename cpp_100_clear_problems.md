# C++ Practice Book — 100 Problems

50 original problems and 50 variations. Each variation is a modified version of the preceding original problem.

Use GNU C++17. D = number of digits; R = range length; U = sieve limit. Assume valid inputs and arithmetic fitting long long; modulus at most 10^9+7. Positions start at 1 from the left unless stated otherwise. Zero has one digit. Lists with unspecified length start with the count. The original simple implementations are retained.

## 001. Last Digit

**Problem:** Print the final digit of a nonnegative integer.

**Given:** nonnegative integer n.

**Input:** `12345`

**Output:** `5`

**Simple logic:** Remainder modulo 10 isolates the units digit.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    long long n;
    cin>>n;
    cout<<n%10;
    return 0;
}
```

**Complexity:** Time O(1); Space O(1).

---

## 002. Last Digit — variation

**Variation:** Find the kth digit from the right. If the number has fewer than k digits, print -1.

**Given:** n and positive index k.

**Input:** `12345 3`

**Output:** `3`

**Simple logic:** Remove the last digit k-1 times using division by 10. Then use % 10 to get the required digit. If there are not enough digits, print -1. For 12345 and k = 3, remove 5 and 4; the next digit is 3.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    long long n,k;
    cin>>n>>k;
    while(k>1 && n>=10){
        n/=10;
        --k;
    }
    cout<<(k==1?n%10:-1);
    return 0;
}
```

**Complexity:** Time O(min(k,D)); Space O(1).

---

## 003. Remove Last Digit

**Problem:** Remove the final decimal digit.

**Given:** nonnegative integer n.

**Input:** `12345`

**Output:** `1234`

**Simple logic:** Integer division discards the remainder.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    long long n;
    cin>>n;
    cout<<n/10;
    return 0;
}
```

**Complexity:** Time O(1); Space O(1).

---

## 004. Remove Last Digit — variation

**Variation:** Remove the last k digits.

**Given:** n and nonnegative integer k.

**Input:** `12345 2`

**Output:** `123`

**Simple logic:** Divide repeatedly, stopping early at zero.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    long long n,k;
    cin>>n>>k;
    while(k-- >0 && n) n/=10;
    cout<<n;
    return 0;
}
```

**Complexity:** Time O(min(k,D)); Space O(1).

---

## 005. First Digit

**Problem:** Find the leading digit without strings.

**Given:** nonnegative integer n.

**Input:** `9876`

**Output:** `9`

**Simple logic:** Discard units until only one digit remains.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    long long n;
    cin>>n;
    while(n>=10)n/=10;
    cout<<n;
    return 0;
}
```

**Complexity:** Time O(D); Space O(1).

---

## 006. First Digit — variation

**Variation:** Find the kth digit from the left without strings.

**Given:** n and positive index k.

**Input:** `9876 2`

**Output:** `8`

**Simple logic:** Count digits, then discard D-k digits.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    long long n,k;
    cin>>n>>k;
    int d=1;
    for(long long x=n;x>=10;x/=10)++d;
    if(k>d||k<1)cout<<-1;
    else {
        while(d-- >k)n/=10;
        cout<<n%10;
    }
    return 0;
}
```

**Complexity:** Time O(D); Space O(1).

---

## 007. Count Digits

**Problem:** Count decimal digits, including zero.

**Given:** nonnegative integer n.

**Input:** `0`

**Output:** `1`

**Simple logic:** Each division removes one digit; do-while counts zero correctly.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    long long n;
    cin>>n;
    int c=0;
    do{
        ++c;
        n/=10;
    }
    while(n);
    cout<<c;
    return 0;
}
```

**Complexity:** Time O(D); Space O(1).

---

## 008. Count Digits — variation

**Variation:** Count digits in an arbitrary base b.

**Given:** n and integer base b >= 2.

**Input:** `16 2`

**Output:** `5`

**Simple logic:** The same invariant works in any base.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    long long n,b;
    cin>>n>>b;
    int c=0;
    do{
        ++c;
        n/=b;
    }
    while(n);
    cout<<c;
    return 0;
}
```

**Complexity:** Time O(log_b(n+1)+1); Space O(1).

---

## 009. Sum of Digits

**Problem:** Sum the decimal digits.

**Given:** nonnegative integer n.

**Input:** `1234`

**Output:** `10`

**Simple logic:** Extract and accumulate each digit once.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    long long n;
    cin>>n;
    int s=0;
    do{
        s+=n%10;
        n/=10;
    }
    while(n);
    cout<<s;
    return 0;
}
```

**Complexity:** Time O(D); Space O(1).

---

## 010. Sum of Digits — variation

**Variation:** Sum digits in base b.

**Given:** n and base b >= 2.

**Input:** `13 2`

**Output:** `3`

**Simple logic:** Use remainder and division by the supplied base.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    long long n,b;
    cin>>n>>b;
    long long s=0;
    do{
        s+=n%b;
        n/=b;
    }
    while(n);
    cout<<s;
    return 0;
}
```

**Complexity:** Time O(log_b(n+1)+1); Space O(1).

---

## 011. Product of Digits

**Problem:** Multiply all decimal digits.

**Given:** nonnegative integer n.

**Input:** `203`

**Output:** `0`

**Simple logic:** Start with multiplicative identity 1; process zero as a digit.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    long long n,p=1;
    cin>>n;
    do{
        p*=n%10;
        n/=10;
    }
    while(n);
    cout<<p;
    return 0;
}
```

**Complexity:** Time O(D); Space O(1).

---

## 012. Product of Digits — variation

**Variation:** Multiply only nonzero digits; define empty product as 1.

**Given:** nonnegative integer n.

**Input:** `203`

**Output:** `6`

**Simple logic:** Skip zero factors; empty product remains 1.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    long long n,p=1;
    cin>>n;
    while(n){
        if(n%10)p*=n%10;
        n/=10;
    }
    cout<<p;
    return 0;
}
```

**Complexity:** Time O(D); Space O(1).

---

## 013. Reverse Number

**Problem:** Reverse decimal digits.

**Given:** nonnegative integer n.

**Input:** `12030`

**Output:** `3021`

**Simple logic:** Take the last digit and append it to the answer.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    long long n, rev = 0;
    cin >> n;
    while (n > 0) {
        rev = rev * 10 + n % 10;
        n /= 10;
    }
    cout << rev;

    return 0;
}
```

**Complexity:** O(D) time, O(1) space

---

## 014. Reverse Number — variation

**Variation:** Reverse only the digits between two given positions.

**Given:** n and two valid decimal-digit positions.

**Input:** `123456 2 5`

**Output:** `154326`

**Simple logic:** Reverse the selected substring; positions are 1-based from the left.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    string n;
    int l,r;
    cin>>n>>l>>r;
    reverse(n.begin()+l-1,n.begin()+r);
    auto p=n.find_first_not_of('0');
    cout<<(p==string::npos?"0":n.substr(p));
    return 0;
}
```

**Complexity:** Time O(D); Space O(D).

---

## 015. Palindrome Number

**Problem:** Check whether decimal digits read the same backward.

**Given:** nonnegative integer n.

**Input:** `12321`

**Output:** `YES`

**Simple logic:** Reverse only half the digits; compare halves, ignoring the middle digit for odd lengths.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    long long n;
    cin>>n;
    if(n!=0 && n%10==0){
        cout<<"NO";
        return 0;
    }
    long long rev=0;
    while(n>rev){
        rev=rev*10+n%10;
        n/=10;
    }
    cout<<((n==rev||n==rev/10)?"YES":"NO");
    return 0;
}
```

**Complexity:** Time O(D); Space O(1).

---

## 016. Palindrome Number — variation

**Variation:** Count palindromic integers in a small inclusive range.

**Given:** nonnegative integers l and r.

**Input:** `10 30`

**Output:** `2`

**Simple logic:** For a small range, test each candidate using symmetric digit comparisons.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    long long l,r,c=0;
    cin>>l>>r;
    for(long long x=l;;++x){
        string s=to_string(x);
        if(equal(s.begin(),s.begin()+s.size()/2,s.rbegin()))++c;
        if(x==r)break;
    }
    cout<<c;
    return 0;
}
```

**Complexity:** Time O(R D); Space O(D).

---

## 017. Largest Digit

**Problem:** Find the maximum digit.

**Given:** nonnegative integer n.

**Input:** `3928`

**Output:** `9`

**Simple logic:** Maintain the maximum digit seen.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    long long n;
    cin>>n;
    int m=0;
    do{
        m=max(m,int(n%10));
        n/=10;
    }
    while(n);
    cout<<m;
    return 0;
}
```

**Complexity:** Time O(D); Space O(1).

---

## 018. Largest Digit — variation

**Variation:** Report its number of occurrences.

**Given:** nonnegative integer n.

**Input:** `9939`

**Output:** `3`

**Simple logic:** Reset frequency when a larger digit appears; increment on ties.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    long long n;
    cin>>n;
    int m=-1,c=0;
    do{
        int d=n%10;
        if(d>m){
            m=d;
            c=1;
        }
        else if(d==m)++c;
        n/=10;
    }
    while(n);
    cout<<c;
    return 0;
}
```

**Complexity:** Time O(D); Space O(1).

---

## 019. Smallest Digit

**Problem:** Find the minimum digit.

**Given:** nonnegative integer n.

**Input:** `3920`

**Output:** `0`

**Simple logic:** Maintain minimum, initialized above all digits.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    long long n;
    cin>>n;
    int m=10;
    do{
        m=min(m,int(n%10));
        n/=10;
    }
    while(n);
    cout<<m;
    return 0;
}
```

**Complexity:** Time O(D); Space O(1).

---

## 020. Smallest Digit — variation

**Variation:** Find the smallest nonzero digit or -1.

**Given:** nonnegative integer n.

**Input:** `9023`

**Output:** `2`

**Simple logic:** Ignore zero; sentinel 10 indicates no nonzero digit.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    long long n;
    cin>>n;
    int m=10;
    while(n){
        int d=n%10;
        if(d)m=min(m,d);
        n/=10;
    }
    cout<<(m==10?-1:m);
    return 0;
}
```

**Complexity:** Time O(D); Space O(1).

---

## 021. Count Even Digits

**Problem:** Count even decimal digits.

**Given:** nonnegative integer n.

**Input:** `12340`

**Output:** `3`

**Simple logic:** Count digits satisfying the parity predicate; zero is even.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    long long n;
    cin>>n;
    int c=0;
    do{
        c+=(n%10)%2==0;
        n/=10;
    }
    while(n);
    cout<<c;
    return 0;
}
```

**Complexity:** Time O(D); Space O(1).

---

## 022. Count Even Digits — variation

**Variation:** Count digits divisible by k.

**Given:** n and positive integer k.

**Input:** `12360 3`

**Output:** `3`

**Simple logic:** Replace parity predicate with divisibility by k.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    long long n,k;
    cin>>n>>k;
    int c=0;
    do{
        c+=(n%10)%k==0;
        n/=10;
    }
    while(n);
    cout<<c;
    return 0;
}
```

**Complexity:** Time O(D); Space O(1).

---

## 023. Count Odd Digits

**Problem:** Count odd decimal digits.

**Given:** nonnegative integer n.

**Input:** `12345`

**Output:** `3`

**Simple logic:** Count odd digits in one pass.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    long long n;
    cin>>n;
    int c=0;
    do{
        c+=(n%10)%2;
        n/=10;
    }
    while(n);
    cout<<c;
    return 0;
}
```

**Complexity:** Time O(D); Space O(1).

---

## 024. Count Odd Digits — variation

**Variation:** Find the longest consecutive run of odd digits.

**Given:** nonnegative integer n.

**Input:** `13524679`

**Output:** `3`

**Simple logic:** Maintain current run and best run; reset on even digits. Reversing traversal does not change run length.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    long long n;
    cin>>n;
    int cur=0,best=0;
    do{
        cur=(n%10)%2?cur+1:0;
        best=max(best,cur);
        n/=10;
    }
    while(n);
    cout<<best;
    return 0;
}
```

**Complexity:** Time O(D); Space O(1).

---

## 025. Digit Frequency

**Problem:** Count occurrences of a supplied digit.

**Given:** nonnegative integer n and digit d.

**Input:** `12232 2`

**Output:** `3`

**Simple logic:** Increment only when the extracted digit equals the target.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    long long n;
    int d,c=0;
    cin>>n>>d;
    do{
        c+=n%10==d;
        n/=10;
    }
    while(n);
    cout<<c;
    return 0;
}
```

**Complexity:** Time O(D); Space O(1).

---

## 026. Digit Frequency — variation

**Variation:** Print frequencies of all ten digits.

**Given:** nonnegative integer n.

**Input:** `1002`

**Output:** `2 1 1 0 0 0 0 0 0 0`

**Simple logic:** Use a fixed ten-element frequency array.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    long long n;
    cin>>n;
    int f[10]={};
    do{
        ++f[n%10];
        n/=10;
    }
    while(n);
    for(int i=0;i<10;++i)cout<<f[i]<<" ";
    return 0;
}
```

**Complexity:** Time O(D); Space O(1).

---

## 027. Sum of Even Digits

**Problem:** Sum even digits.

**Given:** nonnegative integer n.

**Input:** `12346`

**Output:** `12`

**Simple logic:** Accumulate only even digits.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    long long n;
    cin>>n;
    int s=0;
    do{
        int d=n%10;
        if(d%2==0)s+=d;
        n/=10;
    }
    while(n);
    cout<<s;
    return 0;
}
```

**Complexity:** Time O(D); Space O(1).

---

## 028. Sum of Even Digits — variation

**Variation:** Sum digits at even positions counted from the right.

**Given:** nonnegative integer n.

**Input:** `12345`

**Output:** `6`

**Simple logic:** Track 1-based position from the right, independent of digit parity.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    long long n;
    cin>>n;
    int s=0,p=1;
    do{
        if(p%2==0)s+=n%10;
        ++p;
        n/=10;
    }
    while(n);
    cout<<s;
    return 0;
}
```

**Complexity:** Time O(D); Space O(1).

---

## 029. Sum of Odd Digits

**Problem:** Sum odd digits.

**Given:** nonnegative integer n.

**Input:** `12345`

**Output:** `9`

**Simple logic:** Accumulate only odd digits.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    long long n;
    cin>>n;
    int s=0;
    do{
        int d=n%10;
        if(d%2)s+=d;
        n/=10;
    }
    while(n);
    cout<<s;
    return 0;
}
```

**Complexity:** Time O(D); Space O(1).

---

## 030. Sum of Odd Digits — variation

**Variation:** Sum digits at odd positions counted from the left.

**Given:** nonnegative integer n.

**Input:** `12345`

**Output:** `9`

**Simple logic:** Count digits first to map right positions to left positions.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    long long n;
    cin>>n;
    int p=1,s=0;
    for(long long x=n;x>=10;x/=10)++p;
    do{
        if(p%2)s+=n%10;
        --p;
        n/=10;
    }
    while(n);
    cout<<s;
    return 0;
}
```

**Complexity:** Time O(D); Space O(1).

---

## 031. Difference of Digit Sums

**Problem:** Subtract odd-digit sum from even-digit sum.

**Given:** nonnegative integer n.

**Input:** `1234`

**Output:** `2`

**Simple logic:** Add even digits and subtract odd digits in one pass.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    long long n;
    cin>>n;
    int s=0;
    do{
        int d=n%10;
        s+=d%2?-d:d;
        n/=10;
    }
    while(n);
    cout<<s;
    return 0;
}
```

**Complexity:** Time O(D); Space O(1).

---

## 032. Difference of Digit Sums — variation

**Variation:** Find the absolute difference between sums at alternate positions.

**Given:** nonnegative integer n.

**Input:** `12345`

**Output:** `3`

**Simple logic:** Alternate signs; absolute value makes traversal direction irrelevant.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    long long n;
    cin>>n;
    int s=0,sign=1;
    do{
        s+=sign*(n%10);
        sign=-sign;
        n/=10;
    }
    while(n);
    cout<<abs(s);
    return 0;
}
```

**Complexity:** Time O(D); Space O(1).

---

## 033. Replace Zeros With Ones

**Problem:** Replace all zero digits with one.

**Given:** nonnegative integer n.

**Input:** `1002`

**Output:** `1112`

**Simple logic:** Replace characters directly; avoids numeric overflow.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    string n;
    cin>>n;
    for(char &c:n)if(c=='0')c='1';
    cout<<n;
    return 0;
}
```

**Complexity:** Time O(D); Space O(D).

---

## 034. Replace Zeros With Ones — variation

**Variation:** Replace every occurrence of a supplied digit d with e.

**Given:** n and decimal digits d and e.

**Input:** `1223 1 0`

**Output:** `223`

**Simple logic:** Replace target digit and normalize leading zeros.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    string n;
    char d,e;
    cin>>n>>d>>e;
    for(char &c:n)if(c==d)c=e;
    auto p=n.find_first_not_of('0');
    cout<<(p==string::npos?"0":n.substr(p));
    return 0;
}
```

**Complexity:** Time O(D); Space O(D).

---

## 035. Remove All Zeros

**Problem:** Delete zero digits and print the resulting integer.

**Given:** nonnegative integer n.

**Input:** `102030`

**Output:** `123`

**Simple logic:** Filter out zeros, preserving order.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    string n;
    cin>>n;
    n.erase(remove(n.begin(),n.end(),'0'),n.end());
    cout<<(n.empty()?"0":n);
    return 0;
}
```

**Complexity:** Time O(D); Space O(D).

---

## 036. Remove All Zeros — variation

**Variation:** Delete every occurrence of digit d; output 0 if nothing remains.

**Given:** n and digit d.

**Input:** `10021 1`

**Output:** `2`

**Simple logic:** Filter target digit, then strip leading zeros.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    string n;
    char d;
    cin>>n>>d;
    n.erase(remove(n.begin(),n.end(),d),n.end());
    auto p=n.find_first_not_of('0');
    cout<<(p==string::npos?"0":n.substr(p));
    return 0;
}
```

**Complexity:** Time O(D); Space O(D).

---

## 037. Second Largest Distinct Digit

**Problem:** Find the second largest distinct digit.

**Given:** nonnegative integer n.

**Input:** `99872`

**Output:** `8`

**Simple logic:** Mark present digits, scan descending and select the second distinct digit.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    long long n;
    cin>>n;
    bool f[10]={};
    do{
        f[n%10]=true;
        n/=10;
    }
    while(n);
    int k=2,ans=-1;
    for(int d=9;d>=0;--d)if(f[d]&&--k==0){
        ans=d;
        break;
    }
    cout<<ans;
    return 0;
}
```

**Complexity:** Time O(D); Space O(1).

---

## 038. Second Largest Distinct Digit — variation

**Variation:** Find the third smallest distinct digit or -1.

**Given:** nonnegative integer n.

**Input:** `991203`

**Output:** `2`

**Simple logic:** Scan presence array ascending and select third distinct digit.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    long long n;
    cin>>n;
    bool f[10]={};
    do{
        f[n%10]=true;
        n/=10;
    }
    while(n);
    int k=3,ans=-1;
    for(int d=0;d<10;++d)if(f[d]&&--k==0){
        ans=d;
        break;
    }
    cout<<ans;
    return 0;
}
```

**Complexity:** Time O(D); Space O(1).

---

## 039. Swap First and Last Digits

**Problem:** Swap the outer decimal digits.

**Given:** nonnegative integer n.

**Input:** `12340`

**Output:** `2341`

**Simple logic:** Swap outer characters and normalize leading zeros.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    string n;
    cin>>n;
    swap(n.front(),n.back());
    auto p=n.find_first_not_of('0');
    cout<<(p==string::npos?"0":n.substr(p));
    return 0;
}
```

**Complexity:** Time O(D); Space O(D).

---

## 040. Swap First and Last Digits — variation

**Variation:** Swap digits at arbitrary specified positions.

**Given:** n and two valid decimal-digit positions.

**Input:** `12345 2 4`

**Output:** `14325`

**Simple logic:** Use direct indexing with 1-based positions from the left.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    string n;
    int i,j;
    cin>>n>>i>>j;
    swap(n[i-1],n[j-1]);
    auto p=n.find_first_not_of('0');
    cout<<(p==string::npos?"0":n.substr(p));
    return 0;
}
```

**Complexity:** Time O(D); Space O(D).

---

## 041. Armstrong Number

**Problem:** Check whether the sum of digits raised to digit count equals the number.

**Given:** nonnegative integer n.

**Input:** `153`

**Output:** `YES`

**Simple logic:** Precompute ten integer digit powers; avoid floating-point pow.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

bool arm(long long n) {
    int d=1;
    for(long long x=n;x>=10;x/=10)++d;
    long long p[10]={
    }
    ,s=0;
    for(int i=0;i<10;++i){
        p[i]=1;
        for(int j=0;j<d;++j)p[i]*=i;
    }
    long long x=n;
    do{
        s+=p[x%10];
        x/=10;
    }
    while(x);
    return s==n;
}

int main() {
    long long n;
    cin>>n;
    cout<<(arm(n)?"YES":"NO");
    return 0;
}
```

**Complexity:** Time O(D); Space O(1).

---

## 042. Armstrong Number — variation

**Variation:** List Armstrong numbers in a given small range.

**Given:** nonnegative range [l,r].

**Input:** `150 160`

**Output:** `153`

**Simple logic:** Reuse the Armstrong predicate for each candidate in the small range.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

bool arm(long long n) {
    int d=1;
    for(long long x=n;x>=10;x/=10)++d;
    long long p[10]={
    }
    ,s=0;
    for(int i=0;i<10;++i){
        p[i]=1;
        for(int j=0;j<d;++j)p[i]*=i;
    }
    long long x=n;
    do{
        s+=p[x%10];
        x/=10;
    }
    while(x);
    return s==n;
}

int main() {
    long long l,r;
    cin>>l>>r;
    for(long long x=l;;++x){
        if(arm(x))cout<<x<<" ";
        if(x==r)break;
    }
    return 0;
}
```

**Complexity:** Time O(R D); Space O(1).

---

## 043. Strong Number

**Problem:** Check whether the sum of digit factorials equals the number.

**Given:** nonnegative integer n.

**Input:** `145`

**Output:** `YES`

**Simple logic:** Precompute 0! through 9!, then sum table lookups.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    int f[10]={
    1};
    for(int i=1;i<10;++i)f[i]=f[i-1]*i;
    auto strong=[&](long long n){
        long long x=n;
        long long s=0;
        do{
            s+=f[x%10];
            x/=10;
        }
        while(x);
        return s==n;
    };
    long long n;
    cin>>n;
    cout<<(strong(n)?"YES":"NO");
    return 0;
}
```

**Complexity:** Time O(D); Space O(1).

---

## 044. Strong Number — variation

**Variation:** Find all strong numbers in a supplied range.

**Given:** nonnegative range [l,r].

**Input:** `1 150`

**Output:** `1 2 145`

**Simple logic:** Reuse factorial table for all candidates.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    int f[10]={
    1};
    for(int i=1;i<10;++i)f[i]=f[i-1]*i;
    auto strong=[&](long long n){
        long long x=n;
        long long s=0;
        do{
            s+=f[x%10];
            x/=10;
        }
        while(x);
        return s==n;
    };
    long long l,r;
    cin>>l>>r;
    for(long long x=l;;++x){
        if(strong(x))cout<<x<<" ";
        if(x==r)break;
    }
    return 0;
}
```

**Complexity:** Time O(R D); Space O(1).

---

## 045. Digital Root

**Problem:** Repeatedly sum digits until one remains.

**Given:** nonnegative integer n.

**Input:** `9875`

**Output:** `2`

**Simple logic:** Since 10 ≡ 1 modulo 9, positive digital root is 1+(n-1)%9.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    long long n;
    cin>>n;
    cout<<(n?1+(n-1)%9:0);
    return 0;
}
```

**Complexity:** Time O(1); Space O(1).

---

## 046. Digital Root — variation

**Variation:** Count how many digit-sum rounds are needed.

**Given:** nonnegative integer n.

**Input:** `9875`

**Output:** `3`

**Simple logic:** Simulate digit sums until a single digit remains; count rounds.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    long long n;
    cin>>n;
    int c=0;
    while(n>=10){
        long long s=0;
        while(n){
            s+=n%10;
            n/=10;
        }
        n=s;
        ++c;
    }
    cout<<c;
    return 0;
}
```

**Complexity:** Time O(D); Space O(1).

---

## 047. Increasing Digits

**Problem:** Check whether digits strictly increase from left to right.

**Given:** nonnegative integer n.

**Input:** `12349`

**Output:** `YES`

**Simple logic:** When scanning right to left, each next digit must be strictly smaller.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    long long n;
    cin>>n;
    int prev=10;
    bool ok=true;
    do{
        int d=n%10;
        if(d>=prev)ok=false;
        prev=d;
        n/=10;
    }
    while(n);
    cout<<(ok?"YES":"NO");
    return 0;
}
```

**Complexity:** Time O(D); Space O(1).

---

## 048. Increasing Digits — variation

**Variation:** Check whether digits first strictly increase and then strictly decrease.

**Given:** nonnegative integer n.

**Input:** `12321`

**Output:** `YES`

**Simple logic:** Scan increasing phase then decreasing phase; require both nonempty and no equal neighbors.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    string n;
    cin>>n;
    size_t i=1;
    while(i<n.size()&&n[i]>n[i-1])++i;
    bool up=i>1,down=i<n.size();
    while(i<n.size()&&n[i]<n[i-1])++i;
    cout<<(up&&down&&i==n.size()?"YES":"NO");
    return 0;
}
```

**Complexity:** Time O(D); Space O(D).

---

## 049. Count Distinct Digits

**Problem:** Count different decimal digits.

**Given:** nonnegative integer n.

**Input:** `11230`

**Output:** `4`

**Simple logic:** Mark each digit in an array of ten elements. Count marked digits.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    long long n;
    cin >> n;
    bool seen[10] = {};
    do {
        seen[n % 10] = true;
        n /= 10;
    } while (n > 0);
    int count = 0;
    for (int i = 0; i < 10; i++) {
        if (seen[i]) count++;
    }
    cout << count;

    return 0;
}
```

**Complexity:** O(D) time, O(1) space

---

## 050. Count Distinct Digits — variation

**Variation:** Find every digit absent from the number.

**Given:** nonnegative integer n.

**Input:** `123`

**Output:** `0 4 5 6 7 8 9`

**Simple logic:** Mark each digit in an array of ten elements. Print unmarked digits.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    long long n;
    cin >> n;
    bool seen[10] = {};
    do {
        seen[n % 10] = true;
        n /= 10;
    } while (n > 0);
    for (int i = 0; i < 10; i++) {
        if (!seen[i]) cout << i << " ";
    }

    return 0;
}
```

**Complexity:** O(D) time, O(1) space

---

## 051. Sum of Natural Numbers

**Problem:** Sum integers from 1 through n.

**Given:** positive integer n.

**Input:** `10`

**Output:** `55`

**Simple logic:** Pair first and last terms: n(n+1)/2.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    long long n;
    cin >> n;
    cout << n * (n + 1) / 2;

    return 0;
}
```

**Complexity:** O(1) time, O(1) space

---

## 052. Sum of Natural Numbers — variation

**Variation:** Sum integers in an inclusive range [l,r].

**Given:** positive endpoints l and r.

**Input:** `3 7`

**Output:** `25`

**Simple logic:** Subtract prefix sum through l-1 from prefix sum through r.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    long long l, r;
    cin >> l >> r;
    cout << r * (r + 1) / 2 - (l - 1) * l / 2;

    return 0;
}
```

**Complexity:** O(1) time, O(1) space

---

## 053. Sum of Squares

**Problem:** Sum squares from 1 through n.

**Given:** positive integer n.

**Input:** `5`

**Output:** `55`

**Simple logic:** Use the closed form n(n+1)(2n+1)/6.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    long long n;
    cin >> n;
    cout << n * (n + 1) * (2 * n + 1) / 6;

    return 0;
}
```

**Complexity:** O(1) time, O(1) space

---

## 054. Sum of Squares — variation

**Variation:** Sum cubes from 1 through n.

**Given:** positive integer n.

**Input:** `4`

**Output:** `100`

**Simple logic:** Sum of cubes equals square of triangular number.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    long long n;
    cin >> n;
    long long sum = n * (n + 1) / 2;
    cout << sum * sum;

    return 0;
}
```

**Complexity:** O(1) time, O(1) space

---

## 055. Count Multiples

**Problem:** Count positive multiples of k not exceeding n.

**Given:** positive integers n and k.

**Input:** `20 3`

**Output:** `6`

**Simple logic:** Every multiple is k times an integer from 1 to floor(n/k).

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    long long n,k;
    cin>>n>>k;
    cout<<n/k;
    return 0;
}
```

**Complexity:** Time O(1); Space O(1).

---

## 056. Count Multiples — variation

**Variation:** Count multiples of k in [l,r].

**Given:** positive endpoints l and r and positive divisor k.

**Input:** `5 20 3`

**Output:** `5`

**Simple logic:** Subtract counts of multiples in two prefixes.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    long long l,r,k;
    cin>>l>>r>>k;
    cout<<r/k-(l-1)/k;
    return 0;
}
```

**Complexity:** Time O(1); Space O(1).

---

## 057. Sum of Multiples

**Problem:** Sum positive multiples of k not exceeding n.

**Given:** positive integers n and k.

**Input:** `10 3`

**Output:** `18`

**Simple logic:** Sum k times the first floor(n/k) integers.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    long long n, k;
    cin >> n >> k;
    long long t = n / k;
    cout << k * t * (t + 1) / 2;

    return 0;
}
```

**Complexity:** O(1) time, O(1) space

---

## 058. Sum of Multiples — variation

**Variation:** Sum multiples of k in [l,r].

**Given:** positive endpoints l and r and positive divisor k.

**Input:** `5 10 3`

**Output:** `15`

**Simple logic:** Use prefix sums of multiples and subtract.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    long long l, r, k;
    cin >> l >> r >> k;
    long long a = (l - 1) / k, b = r / k;
    cout << k * (b * (b + 1) / 2 - a * (a + 1) / 2);

    return 0;
}
```

**Complexity:** O(1) time, O(1) space

---

## 059. Print All Divisors

**Problem:** Print positive divisors in increasing order.

**Given:** positive integer n.

**Input:** `12`

**Output:** `1 2 3 4 6 12`

**Simple logic:** Divisors occur in pairs i and n/i; buffer larger partners for sorted output.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    long long n;
    cin>>n;
    vector<long long> v;
    for(long long i=1;i<=n/i;++i)if(n%i==0){
        cout<<i<<" ";
        if(i!=n/i)v.push_back(n/i);
    }
    for(auto it=v.rbegin();it!=v.rend();++it)cout<<*it<<" ";
    return 0;
}
```

**Complexity:** Time O(sqrt(n)); Space O(tau(n)).

---

## 060. Print All Divisors — variation

**Variation:** Print only odd positive divisors in decreasing order.

**Given:** positive integer n.

**Input:** `36`

**Output:** `9 3 1`

**Simple logic:** Strip powers of two, then enumerate odd divisor pairs in descending order.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    long long n;
    cin>>n;
    while(n%2==0)n/=2;
    vector<long long> v;
    for(long long i=1;i<=n/i;i+=2)if(n%i==0){
        if(i!=n/i)cout<<n/i<<" ";
        v.push_back(i);
    }
    for(auto it=v.rbegin();it!=v.rend();++it)cout<<*it<<" ";
    return 0;
}
```

**Complexity:** Time O(sqrt(n)); Space O(tau(n)).

---

## 061. Count Divisors

**Problem:** Count positive divisors.

**Given:** positive integer n.

**Input:** `36`

**Output:** `9`

**Simple logic:** Count paired divisors once each; a square root contributes one.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    long long n,c=0;
    cin>>n;
    for(long long i=1;i<=n/i;++i)if(n%i==0)c+=i==n/i?1:2;
    cout<<c;
    return 0;
}
```

**Complexity:** Time O(sqrt(n)); Space O(1).

---

## 062. Count Divisors — variation

**Variation:** Count proper divisors of n other than 1 and n.

**Given:** positive integer n.

**Input:** `12`

**Output:** `4`

**Simple logic:** Count all divisors then exclude 1 and n, handling n=1.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    long long n,c=0;
    cin>>n;
    for(long long i=1;i<=n/i;++i)if(n%i==0)c+=i==n/i?1:2;
    cout<<max(0LL,c-2);
    return 0;
}
```

**Complexity:** Time O(sqrt(n)); Space O(1).

---

## 063. Sum of Divisors

**Problem:** Sum all positive divisors.

**Given:** positive integer n.

**Input:** `12`

**Output:** `28`

**Simple logic:** Sum paired divisors, avoiding duplicate square roots.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    long long n;
    cin>>n;
    long long s=0;
    for(long long i=1;i<=n/i;++i)if(n%i==0){
        s+=i;
        if(i!=n/i)s+=n/i;
    }
    cout << (s);
    return 0;
}
```

**Complexity:** Time O(sqrt(n))*; Space O(1).

---

## 064. Sum of Divisors — variation

**Variation:** Sum only proper odd divisors.

**Given:** positive integer n.

**Input:** `12`

**Output:** `4`

**Simple logic:** Sum only odd paired divisors that are strictly less than n.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    long long n;
    cin>>n;
    long long s=0;
    for(long long i=1;i<=n/i;++i)if(n%i==0){
        long long j=n/i;
        if(i%2&&i<n)s+=i;
        if(j!=i&&j%2&&j<n)s+=j;
    }
    cout << (s);
    return 0;
}
```

**Complexity:** Time O(sqrt(n))*; Space O(1).

---

## 065. Prime Number

**Problem:** Decide whether n is prime.

**Given:** nonnegative integer n.

**Input:** `97`

**Output:** `YES`

**Simple logic:** A composite number has a factor at most sqrt(n); skip even candidates.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

bool prime(long long n) {
    if(n<2)return false;
    if(n%2==0)return n==2;
    for(long long i=3;i<=n/i;i+=2)if(n%i==0)return false;
    return true;
}

int main() {
    long long n;
    cin>>n;
    cout<<(prime(n)?"YES":"NO");
    return 0;
}
```

**Complexity:** Time O(sqrt(n)); Space O(1).

---

## 066. Prime Number — variation

**Variation:** Find the next prime strictly greater than n.

**Given:** nonnegative integer n.

**Input:** `14`

**Output:** `17`

**Simple logic:** Test successive candidates, skipping even values after 2.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

bool prime(long long n) {
    if(n<2)return false;
    if(n%2==0)return n==2;
    for(long long i=3;i<=n/i;i+=2)if(n%i==0)return false;
    return true;
}

int main() {
    long long n;
    cin>>n;
    if(n<2){
        cout<<2;
        return 0;
    }
    long long x=n+1;
    if(x%2==0)++x;
    while(!prime(x))x+=2;
    cout<<x;
    return 0;
}
```

**Complexity:** Time O(g sqrt(p)); Space O(1).

---

## 067. Prime Numbers in Range

**Problem:** List primes in [l,r].

**Given:** positive endpoints l and r.

**Input:** `10 20`

**Output:** `11 13 17 19`

**Simple logic:** Sieve marks composites from p*p; then scan requested interval.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    int l,r;
    cin>>l>>r;
    vector<bool> p(r+1,true);
    p[0]=false;
    if(r>=1)p[1]=false;
    for(long long i=2;i<=r/i;++i)if(p[i])for(long long j=i*i;j<=r;j+=i)p[j]=false;
    for(int i=l;i<=r;++i)if(p[i])cout<<i<<" ";
    return 0;
}
```

**Complexity:** Time O(r log log r); Space O(r).

---

## 068. Prime Numbers in Range — variation

**Variation:** Count twin-prime pairs fully inside [l,r].

**Given:** positive endpoints l and r.

**Input:** `1 20`

**Output:** `4`

**Simple logic:** Sieve once, count pairs (i,i+2) with both endpoints inside range.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    int l,r;
    cin>>l>>r;
    vector<bool> p(r+1,true);
    p[0]=false;
    if(r>=1)p[1]=false;
    for(long long i=2;i<=r/i;++i)if(p[i])for(long long j=i*i;j<=r;j+=i)p[j]=false;
    int c=0;
    for(int i=l;i<=r-2;++i)c+=p[i]&&p[i+2];
    cout<<c;
    return 0;
}
```

**Complexity:** Time O(r log log r); Space O(r).

---

## 069. Prime Factorization

**Problem:** Print prime factors with multiplicity in sorted order.

**Given:** integer n >= 2.

**Input:** `84`

**Output:** `2 2 3 7`

**Simple logic:** Repeatedly divide by smallest possible factor; remaining n>1 is prime.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    long long n;
    cin>>n;
    for(long long p=2;p<=n/p;p+=(p==2?1:2))while(n%p==0){
        cout<<p<<" ";
        n/=p;
    }
    if(n>1)cout<<n;
    return 0;
}
```

**Complexity:** Time O(sqrt(n)); Space O(1).

---

## 070. Prime Factorization — variation

**Variation:** Print each distinct prime factor with its exponent.

**Given:** integer n >= 2.

**Input:** `84`

**Output:** 

```text
2 2
3 1
7 1
```

**Simple logic:** Count repeated divisions to obtain each exponent.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    long long n;
    cin>>n;
    for(long long p=2;p<=n/p;p+=(p==2?1:2)){
        int e=0;
        while(n%p==0){
            ++e;
            n/=p;
        }
        if(e)cout<<p<<" "<<e<<"\n";
    }
    if(n>1)cout<<n<<" 1";
    return 0;
}
```

**Complexity:** Time O(sqrt(n)); Space O(1).

---

## 071. Greatest Common Divisor

**Problem:** Find GCD of two positive integers without a built-in GCD.

**Given:** two positive integers a and b.

**Input:** `48 18`

**Output:** `6`

**Simple logic:** Euclidean invariant: gcd(a,b)=gcd(b,a%b).

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

long long gcd(long long a,long long b) {
    while(b){
        long long t=a%b;
        a=b;
        b=t;
    }
    return a;
}

int main() {
    long long a,b;
    cin>>a>>b;
    cout<<gcd(a,b);
    return 0;
}
```

**Complexity:** Time O(log min(a,b)); Space O(1).

---

## 072. Greatest Common Divisor — variation

**Variation:** Find GCD of an entire list of integers.

**Given:** list of positive integers.

**Input:** 

```text
4
12 18 24 30
```

**Output:** `6`

**Simple logic:** GCD is associative; fold the list into one accumulator.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

long long gcd(long long a,long long b) {
    while(b){
        long long t=a%b;
        a=b;
        b=t;
    }
    return a;
}

int main() {
    int n;
    cin>>n;
    long long g=0,x;
    while(n--){
        cin>>x;
        g=gcd(g,x);
    }
    cout<<g;
    return 0;
}
```

**Complexity:** Time O(N log M); Space O(1).

---

## 073. Least Common Multiple

**Problem:** Find LCM of two positive integers.

**Given:** two positive integers a and b.

**Input:** `12 18`

**Output:** `36`

**Simple logic:** LCM = a/gcd(a,b)*b; divide first to reduce overflow.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

long long gcd(long long a,long long b) {
    while(b){
        long long t=a%b;
        a=b;
        b=t;
    }
    return a;
}

int main() {
    long long a,b;
    cin>>a>>b;
    cout << ((a/gcd(a,b))*b);
    return 0;
}
```

**Complexity:** Time O(log min(a,b))*; Space O(1).

---

## 074. Least Common Multiple — variation

**Variation:** Find LCM of three integers whose result fits 64 bits.

**Given:** three positive integers.

**Input:** `4 6 10`

**Output:** `60`

**Simple logic:** Fold pairwise LCM; final result fits signed 64 bits.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

long long gcd(long long a,long long b) {
    while(b){
        long long t=a%b;
        a=b;
        b=t;
    }
    return a;
}

int main() {
    long long a,b,c;
    cin>>a>>b>>c;
    long long x=a/gcd(a,b)*b;
    cout<<x/gcd(x,c)*c;
    return 0;
}
```

**Complexity:** Time O(log M); Space O(1).

---

## 075. Coprime Numbers

**Problem:** Determine whether two positive integers are coprime.

**Given:** two positive integers a and b.

**Input:** `14 25`

**Output:** `YES`

**Simple logic:** Two numbers are coprime exactly when gcd equals one.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

long long gcd(long long a,long long b) {
    while(b){
        long long t=a%b;
        a=b;
        b=t;
    }
    return a;
}

int main() {
    long long a,b;
    cin>>a>>b;
    cout<<(gcd(a,b)==1?"YES":"NO");
    return 0;
}
```

**Complexity:** Time O(log min(a,b)); Space O(1).

---

## 076. Coprime Numbers — variation

**Variation:** Count integers from 1 to n coprime to n.

**Given:** positive integer n.

**Input:** `12`

**Output:** `4`

**Simple logic:** Euler totient: for each distinct prime factor p, subtract ans/p.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    long long n;
    cin>>n;
    long long ans=n;
    for(long long p=2;p<=n/p;++p)if(n%p==0){
        ans-=ans/p;
        while(n%p==0)n/=p;
    }
    if(n>1)ans-=ans/n;
    cout<<ans;
    return 0;
}
```

**Complexity:** Time O(sqrt(n)); Space O(1).

---

## 077. Perfect Number

**Problem:** Check whether proper divisor sum equals n.

**Given:** positive integer n.

**Input:** `28`

**Output:** `YES`

**Simple logic:** Sum proper divisors in pairs, excluding n itself.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

long long sum(long long n) {
    long long s=n>1?1:0;
    for(long long i=2;i<=n/i;++i)if(n%i==0){
        s+=i;
        if(i!=n/i)s+=n/i;
    }
    return s;
}

int main() {
    long long n;
    cin>>n;
    cout<<(sum(n)==n?"YES":"NO");
    return 0;
}
```

**Complexity:** Time O(sqrt(n)); Space O(1).

---

## 078. Perfect Number — variation

**Variation:** Classify a number as deficient, perfect or abundant.

**Given:** positive integer n.

**Input:** `12`

**Output:** `abundant`

**Simple logic:** Compare proper divisor sum with n.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

long long sum(long long n) {
    long long s=n>1?1:0;
    for(long long i=2;i<=n/i;++i)if(n%i==0){
        s+=i;
        if(i!=n/i)s+=n/i;
    }
    return s;
}

int main() {
    long long n;
    cin>>n;
    long long s=sum(n);
    cout<<(s==n?"perfect":s<n?"deficient":"abundant");
    return 0;
}
```

**Complexity:** Time O(sqrt(n)); Space O(1).

---

## 079. Perfect Square

**Problem:** Decide whether a nonnegative integer has an integer square root.

**Given:** nonnegative integer n.

**Input:** `49`

**Output:** `YES`

**Simple logic:** Binary search integer root, then verify square exactly.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

long long root(long long n) {
    long long l=0,r=n,ans=0;
    while(l<=r){
        long long m=l+(r-l)/2;
        bool ok=m==0||m<=n/m;
        if(ok){
            ans=m;
            if(m==r)break;
            l=m+1;
        }
        else r=m-1;
    }
    return ans;
}

int main() {
    long long n;
    cin>>n;
    long long x=root(n);
    cout<<(x*x==n?"YES":"NO");
    return 0;
}
```

**Complexity:** Time O(log(n+1)+1); Space O(1).

---

## 080. Perfect Square — variation

**Variation:** Determine whether a nonnegative integer is a perfect cube.

**Given:** nonnegative integer n.

**Input:** `27`

**Output:** `YES`

**Simple logic:** Binary search cube root using division to avoid overflow.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

long long root(long long n) {
    long long l=0,r=n,ans=0;
    while(l<=r){
        long long m=l+(r-l)/2;
        bool ok=m==0||m<=n/m/m;
        if(ok){
            ans=m;
            if(m==r)break;
            l=m+1;
        }
        else r=m-1;
    }
    return ans;
}

int main() {
    long long n;
    cin>>n;
    long long x=root(n);
    cout<<(x*x*x==n?"YES":"NO");
    return 0;
}
```

**Complexity:** Time O(log(n+1)+1); Space O(1).

---

## 081. Integer Square Root

**Problem:** Find floor square root without sqrt.

**Given:** nonnegative integer n.

**Input:** `30`

**Output:** `5`

**Simple logic:** Binary search last m satisfying m*m<=n using m<=n/m.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

long long root(long long n) {
    long long l=0,r=n,ans=0;
    while(l<=r){
        long long m=l+(r-l)/2;
        bool ok=m==0||m<=n/m;
        if(ok){
            ans=m;
            if(m==r)break;
            l=m+1;
        }
        else r=m-1;
    }
    return ans;
}

int main() {
    long long n;
    cin>>n;
    cout<<root(n);
    return 0;
}
```

**Complexity:** Time O(log(n+1)+1); Space O(1).

---

## 082. Integer Square Root — variation

**Variation:** Find floor cube root without floating point.

**Given:** nonnegative integer n.

**Input:** `30`

**Output:** `3`

**Simple logic:** Use monotonic predicate m<=n/m/m for positive m.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

long long root(long long n) {
    long long l=0,r=n,ans=0;
    while(l<=r){
        long long m=l+(r-l)/2;
        bool ok=m==0||m<=n/m/m;
        if(ok){
            ans=m;
            if(m==r)break;
            l=m+1;
        }
        else r=m-1;
    }
    return ans;
}

int main() {
    long long n;
    cin>>n;
    cout<<root(n);
    return 0;
}
```

**Complexity:** Time O(log(n+1)+1); Space O(1).

---

## 083. Power of Two

**Problem:** Check whether n is a nonnegative integer power of two.

**Given:** nonnegative integer n.

**Input:** `16`

**Output:** `YES`

**Simple logic:** A positive power of two has exactly one set bit.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    long long n;
    cin>>n;
    cout<<(n>0&&(n&(n-1))==0?"YES":"NO");
    return 0;
}
```

**Complexity:** Time O(1); Space O(1).

---

## 084. Power of Two — variation

**Variation:** Determine whether n is a power of a supplied base b greater than 1.

**Given:** nonnegative integer n and integer b > 1.

**Input:** `81 3`

**Output:** `YES`

**Simple logic:** Repeatedly divide by b while divisible; only powers reach 1.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    long long n,b;
    cin>>n>>b;
    while(n>1&&n%b==0)n/=b;
    cout<<(n==1?"YES":"NO");
    return 0;
}
```

**Complexity:** Time O(log_b(n+1)+1); Space O(1).

---

## 085. Fast Exponentiation

**Problem:** Compute a^b modulo 1000000007.

**Given:** positive base a and nonnegative exponent b.

**Input:** `2 10`

**Output:** `1024`

**Simple logic:** Binary exponentiation squares the base and consumes exponent bits.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    long long a,b,m;
    cin>>a>>b;
    m=1000000007;
    long long ans=1%m;
    a%=m;
    while(b){
        if(b%2==1)ans=ans*a%m;
        a=a*a%m;
        b/=2;
    }
    cout<<ans;
    return 0;
}
```

**Complexity:** Time O(log(b+1)+1); Space O(1).

---

## 086. Fast Exponentiation — variation

**Variation:** Compute a^b modulo a supplied modulus safely.

**Given:** a, b and positive modulus m.

**Input:** `2 10 1000`

**Output:** `24`

**Simple logic:** Use 128-bit intermediate products to avoid 64-bit modular multiplication overflow.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    long long a,b,m;
    cin>>a>>b;
    cin>>m;
    long long ans=1%m;
    a%=m;
    while(b){
        if(b%2==1)ans=ans*a%m;
        a=a*a%m;
        b/=2;
    }
    cout<<ans;
    return 0;
}
```

**Complexity:** Time O(log(b+1)+1); Space O(1).

---

## 087. Factorial

**Problem:** Compute n! for 0 through 20.

**Given:** integer n, 0 <= n <= 20.

**Input:** `5`

**Output:** `120`

**Simple logic:** Multiply 1 through n; 20! fits signed 64 bits.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    int n;
    cin>>n;
    long long f=1;
    for(int i=2;i<=n;++i)f*=i;
    cout<<f;
    return 0;
}
```

**Complexity:** Time O(n); Space O(1).

---

## 088. Factorial — variation

**Variation:** Compute the last nonzero digit of n! for small n.

**Given:** nonnegative integer n.

**Input:** `10`

**Output:** `8`

**Simple logic:** Use recurrence D(n)=D(n/5)*D(n%5)*2^(n/5) mod 10; powers of 2 cycle every four for positive exponents.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    long long n;
    cin>>n;
    int d[]={
    1,1,2,6,4}
    ,p[]={
    6,2,4,8};
    int ans=1;
    while(n>=5){
        long long q=n/5;
        ans=ans*d[n%5]*p[q%4]%10;
        n=q;
    }
    cout<<ans*d[n]%10;
    return 0;
}
```

**Complexity:** Time O(log(n+1)+1); Space O(1).

---

## 089. Trailing Zeros

**Problem:** Count trailing zeros of n!.

**Given:** nonnegative integer n.

**Input:** `100`

**Output:** `24`

**Simple logic:** Each factor 5 contributes a trailing zero; count multiples of 5,25,... .

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    long long n,s=0;
    cin>>n;
    while(n){
        n/=5;
        s+=n;
    }
    cout<<s;
    return 0;
}
```

**Complexity:** Time O(log(n+1)+1); Space O(1).

---

## 090. Trailing Zeros — variation

**Variation:** Count trailing zeros of n! in base b.

**Given:** n and integer base b >= 2.

**Input:** `10 12`

**Output:** `4`

**Simple logic:** Factor base b; answer is min of v_p(n!)/exponent in b.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    long long n,b;
    cin>>n>>b;
    long long ans=LLONG_MAX;
    auto use=[&](long long p,int e){
        long long x=n,s=0;
        while(x){
            x/=p;
            s+=x;
        }
        ans=min(ans,s/e);
    };
    for(long long p=2;p<=b/p;++p)if(b%p==0){
        int e=0;
        while(b%p==0){
            b/=p;
            ++e;
        }
        use(p,e);
    }
    if(b>1)use(b,1);
    cout<<ans;
    return 0;
}
```

**Complexity:** Time O(sqrt(b)+log b log(n+1)); Space O(1).

---

## 091. Fibonacci Number

**Problem:** Compute F(n) with F(0)=0 and F(1)=1.

**Given:** integer n, 0 <= n <= 92.

**Input:** `10`

**Output:** `55`

**Simple logic:** Iterate with two variables; stop at F(n) to avoid computing F(93) in signed 64 bits.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    int n;
    cin>>n;
    long long a=0,b=1;
    if(n==0){
        cout<<0;
        return 0;
    }
    for(int i=1;i<n;++i){
        long long c=a+b;
        a=b;
        b=c;
    }
    cout<<b;
    return 0;
}
```

**Complexity:** Time O(n); Space O(1).

---

## 092. Fibonacci Number — variation

**Variation:** Compute the sum of Fibonacci numbers F(0) through F(n) modulo m.

**Given:** nonnegative integer n and positive modulus m.

**Input:** `5 100`

**Output:** `12`

**Simple logic:** Generate Fibonacci numbers using two variables and add each to the sum modulo m.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    long long n, m;
    cin >> n >> m;
    long long a = 0, b = 1 % m, sum = 0;
    for (long long i = 0; i <= n; i++) {
        sum = (sum + a) % m;
        long long c = (a + b) % m;
        a = b;
        b = c;
    }
    cout << sum;

    return 0;
}
```

**Complexity:** O(n) time, O(1) space

---

## 093. Missing Number

**Problem:** Find the sole missing member of 1..n.

**Given:** positive n and n-1 distinct integers from 1..n.

**Input:** 

```text
5
1 2 4 5
```

**Output:** `3`

**Simple logic:** XOR all expected and actual values; duplicates cancel.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    long long n;
    cin>>n;
    long long x=n;
    for(long long i=1;i<n;++i){
        long long v;
        cin>>v;
        x^=i^v;
    }
    cout<<x;
    return 0;
}
```

**Complexity:** Time O(n); Space O(1).

---

## 094. Missing Number — variation

**Variation:** Find the two missing members when n-2 distinct values are given.

**Given:** n and n-2 distinct integers from 1..n.

**Input:** 

```text
6
1 3 4 6
```

**Output:** `2 5`

**Simple logic:** Mark the numbers that appear. Print the two unmarked numbers.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    int n;
    cin >> n;
    vector<bool> seen(n + 1, false);
    for (int i = 0; i < n - 2; i++) {
        int x;
        cin >> x;
        seen[x] = true;
    }
    for (int i = 1; i <= n; i++) {
        if (!seen[i]) cout << i << " ";
    }

    return 0;
}
```

**Complexity:** O(n) time, O(n) space

---

## 095. Josephus Survivor

**Problem:** Find the survivor when every kth remaining person is removed.

**Given:** positive integers n and k.

**Input:** `7 3`

**Output:** `4`

**Simple logic:** Zero-based Josephus recurrence J(i)=(J(i-1)+k)%i.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    long long n,k;
    cin>>n>>k;
    long long j=0;
    for(long long i=2;i<=n;++i)j=(j+k)%i;
    cout<<j+1;
    return 0;
}
```

**Complexity:** Time O(n); Space O(1).

---

## 096. Josephus Survivor — variation

**Variation:** Print the full removal order for small n.

**Given:** positive integers n and k.

**Input:** `7 3`

**Output:** `3 6 2 7 5 1 4`

**Simple logic:** For small n, vector simulation is simple; erase selected index and continue from its successor.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    int n;
    long long k;
    cin>>n>>k;
    vector<int> v(n);
    iota(v.begin(),v.end(),1);
    long long p=0;
    while(!v.empty()){
        p=(p+(k-1)%v.size())%v.size();
        cout<<v[p]<<" ";
        v.erase(v.begin()+p);
    }
    return 0;
}
```

**Complexity:** Time O(n^2); Space O(n).

---

## 097. Minimum Operations

**Problem:** Reduce n to 1 by halving even n and decrementing odd n; count steps.

**Given:** positive integer n.

**Input:** `13`

**Output:** `5`

**Simple logic:** Halve even numbers and subtract one from odd numbers until reaching 1.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    long long n;
    cin >> n;
    int steps = 0;
    while (n > 1) {
        if (n % 2 == 0) n /= 2;
        else n--;
        steps++;
    }
    cout << steps;

    return 0;
}
```

**Complexity:** O(log n) time, O(1) space

---

## 098. Minimum Operations — variation

**Variation:** Allow either decrement or halving when even; find the minimum number of steps.

**Given:** positive integer n.

**Input:** `13`

**Output:** `5`

**Simple logic:** Greedy: halve even n; decrement odd n. For even n=2m, decrementing twice then halving reaches m-1 in 3 steps, while halving then decrementing takes 2.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    long long n;
    cin>>n;
    int steps=0;
    while(n>1){
        if(n%2==0)n/=2;
        else --n;
        ++steps;
    }
    cout<<steps;
    return 0;
}
```

**Complexity:** Time O(log n); Space O(1).

---

## 099. Prime Queries

**Problem:** Answer many primality queries up to 10^6.

**Given:** q integers x, each between 0 and 10^6.

**Input:** 

```text
3
2 9 17
```

**Output:** 

```text
YES
NO
YES
```

**Simple logic:** Precompute primality once with sieve, answer each query by lookup.

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    const int r=1000000;
    vector<bool> p(r+1,true);
    p[0]=false;
    if(r>=1)p[1]=false;
    for(long long i=2;i<=r/i;++i)if(p[i])for(long long j=i*i;j<=r;j+=i)p[j]=false;
    int q,x;
    cin>>q;
    while(q--){
        cin>>x;
        cout<<(p[x]?"YES":"NO")<<"\n";
    }
    return 0;
}
```

**Complexity:** Time O(U log log U + q); Space O(U).

---

## 100. Prime Queries — variation

**Variation:** Answer queries asking how many primes lie in [l,r].

**Given:** q inclusive intervals [l,r] within 0..10^6.

**Input:** 

```text
2
1 10
10 20
```

**Output:** 

```text
4
4
```

**Simple logic:** Build prefix counts over sieve; each interval answer is prefix[r]-prefix[l-1].

### C++ code

```cpp
#include<bits/stdc++.h>
using namespace std;

int main() {
    const int r=1000000;
    vector<bool> p(r+1,true);
    p[0]=false;
    if(r>=1)p[1]=false;
    for(long long i=2;i<=r/i;++i)if(p[i])for(long long j=i*i;j<=r;j+=i)p[j]=false;
    vector<int> pref(r+2);
    for(int i=0;i<=r;++i)pref[i+1]=pref[i]+p[i];
    int q,l,h;
    cin>>q;
    while(q--){
        cin>>l>>h;
        cout<<pref[h+1]-pref[l]<<"\n";
    }
    return 0;
}
```

**Complexity:** Time O(U log log U + q); Space O(U).

---

