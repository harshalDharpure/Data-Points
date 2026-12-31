# C++ SIMPLE PRACTICE BOOK — 100 SOLUTIONS
50 original problems + 50 variations, in attachment order.
Use GNU C++17. D = digit count; R = range length; U = sieve limit.
Assumptions: valid inputs; all arithmetic intermediates fit long long; for modular arithmetic use modulus <= 10^9+7. Range and vector problems must fit memory. Positions are 1-based from left unless specified. YES/NO for checks. Lists start with count where needed. Zero has one digit. These simpler versions prioritize learning over extreme input sizes; Fibonacci sum uses iteration and two missing numbers uses a presence array.

## 001. Last Digit
**Logic / reusable pattern:** Remainder modulo 10 isolates the units digit.
**Complexity:** Time O(1); Space O(1).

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

**Sample input**

```text
12345
```

**Sample output**

```text
5
```

---

## 002. Last Digit — variation
**Logic / reusable pattern:** Discard k-1 digits; if the number is exhausted before the requested position, return -1. Zero has one digit.
**Complexity:** Time O(min(k,D)); Space O(1).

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

**Sample input**

```text
12345 3
```

**Sample output**

```text
3
```

---

## 003. Remove Last Digit
**Logic / reusable pattern:** Integer division discards the remainder.
**Complexity:** Time O(1); Space O(1).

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

**Sample input**

```text
12345
```

**Sample output**

```text
1234
```

---

## 004. Remove Last Digit — variation
**Logic / reusable pattern:** Divide repeatedly, stopping early at zero.
**Complexity:** Time O(min(k,D)); Space O(1).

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

**Sample input**

```text
12345 2
```

**Sample output**

```text
123
```

---

## 005. First Digit
**Logic / reusable pattern:** Discard units until only one digit remains.
**Complexity:** Time O(D); Space O(1).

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

**Sample input**

```text
9876
```

**Sample output**

```text
9
```

---

## 006. First Digit — variation
**Logic / reusable pattern:** Count digits, then discard D-k digits.
**Complexity:** Time O(D); Space O(1).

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

**Sample input**

```text
9876 2
```

**Sample output**

```text
8
```

---

## 007. Count Digits
**Logic / reusable pattern:** Each division removes one digit; do-while counts zero correctly.
**Complexity:** Time O(D); Space O(1).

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

**Sample input**

```text
0
```

**Sample output**

```text
1
```

---

## 008. Count Digits — variation
**Logic / reusable pattern:** The same invariant works in any base.
**Complexity:** Time O(log_b(n+1)+1); Space O(1).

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

**Sample input**

```text
16 2
```

**Sample output**

```text
5
```

---

## 009. Sum of Digits
**Logic / reusable pattern:** Extract and accumulate each digit once.
**Complexity:** Time O(D); Space O(1).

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

**Sample input**

```text
1234
```

**Sample output**

```text
10
```

---

## 010. Sum of Digits — variation
**Logic / reusable pattern:** Use remainder and division by the supplied base.
**Complexity:** Time O(log_b(n+1)+1); Space O(1).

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

**Sample input**

```text
13 2
```

**Sample output**

```text
3
```

---

## 011. Product of Digits
**Logic / reusable pattern:** Start with multiplicative identity 1; process zero as a digit.
**Complexity:** Time O(D); Space O(1).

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

**Sample input**

```text
203
```

**Sample output**

```text
0
```

---

## 012. Product of Digits — variation
**Logic / reusable pattern:** Skip zero factors; empty product remains 1.
**Complexity:** Time O(D); Space O(1).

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

**Sample input**

```text
203
```

**Sample output**

```text
6
```

---

## 013. Reverse Number
**Logic:** Take the last digit and append it to the answer.
**Complexity:** O(D) time, O(1) space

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

**Sample input**

```text
12030
```

**Sample output**

```text
3021
```

---

## 014. Reverse Number — variation
**Logic / reusable pattern:** Reverse the selected substring; positions are 1-based from the left.
**Complexity:** Time O(D); Space O(D).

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

**Sample input**

```text
123456 2 5
```

**Sample output**

```text
154326
```

---

## 015. Palindrome Number
**Logic / reusable pattern:** Reverse only half the digits; compare halves, ignoring the middle digit for odd lengths.
**Complexity:** Time O(D); Space O(1).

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

**Sample input**

```text
12321
```

**Sample output**

```text
YES
```

---

## 016. Palindrome Number — variation
**Logic / reusable pattern:** For a small range, test each candidate using symmetric digit comparisons.
**Complexity:** Time O(R D); Space O(D).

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

**Sample input**

```text
10 30
```

**Sample output**

```text
2
```

---

## 017. Largest Digit
**Logic / reusable pattern:** Maintain the maximum digit seen.
**Complexity:** Time O(D); Space O(1).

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

**Sample input**

```text
3928
```

**Sample output**

```text
9
```

---

## 018. Largest Digit — variation
**Logic / reusable pattern:** Reset frequency when a larger digit appears; increment on ties.
**Complexity:** Time O(D); Space O(1).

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

**Sample input**

```text
9939
```

**Sample output**

```text
3
```

---

## 019. Smallest Digit
**Logic / reusable pattern:** Maintain minimum, initialized above all digits.
**Complexity:** Time O(D); Space O(1).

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

**Sample input**

```text
3920
```

**Sample output**

```text
0
```

---

## 020. Smallest Digit — variation
**Logic / reusable pattern:** Ignore zero; sentinel 10 indicates no nonzero digit.
**Complexity:** Time O(D); Space O(1).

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

**Sample input**

```text
9023
```

**Sample output**

```text
2
```

---

## 021. Count Even Digits
**Logic / reusable pattern:** Count digits satisfying the parity predicate; zero is even.
**Complexity:** Time O(D); Space O(1).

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

**Sample input**

```text
12340
```

**Sample output**

```text
3
```

---

## 022. Count Even Digits — variation
**Logic / reusable pattern:** Replace parity predicate with divisibility by k.
**Complexity:** Time O(D); Space O(1).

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

**Sample input**

```text
12360 3
```

**Sample output**

```text
3
```

---

## 023. Count Odd Digits
**Logic / reusable pattern:** Count odd digits in one pass.
**Complexity:** Time O(D); Space O(1).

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

**Sample input**

```text
12345
```

**Sample output**

```text
3
```

---

## 024. Count Odd Digits — variation
**Logic / reusable pattern:** Maintain current run and best run; reset on even digits. Reversing traversal does not change run length.
**Complexity:** Time O(D); Space O(1).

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

**Sample input**

```text
13524679
```

**Sample output**

```text
3
```

---

## 025. Digit Frequency
**Logic / reusable pattern:** Increment only when the extracted digit equals the target.
**Complexity:** Time O(D); Space O(1).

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

**Sample input**

```text
12232 2
```

**Sample output**

```text
3
```

---

## 026. Digit Frequency — variation
**Logic / reusable pattern:** Use a fixed ten-element frequency array.
**Complexity:** Time O(D); Space O(1).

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

**Sample input**

```text
1002
```

**Sample output**

```text
2 1 1 0 0 0 0 0 0 0
```

---

## 027. Sum of Even Digits
**Logic / reusable pattern:** Accumulate only even digits.
**Complexity:** Time O(D); Space O(1).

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

**Sample input**

```text
12346
```

**Sample output**

```text
12
```

---

## 028. Sum of Even Digits — variation
**Logic / reusable pattern:** Track 1-based position from the right, independent of digit parity.
**Complexity:** Time O(D); Space O(1).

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

**Sample input**

```text
12345
```

**Sample output**

```text
6
```

---

## 029. Sum of Odd Digits
**Logic / reusable pattern:** Accumulate only odd digits.
**Complexity:** Time O(D); Space O(1).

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

**Sample input**

```text
12345
```

**Sample output**

```text
9
```

---

## 030. Sum of Odd Digits — variation
**Logic / reusable pattern:** Count digits first to map right positions to left positions.
**Complexity:** Time O(D); Space O(1).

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

**Sample input**

```text
12345
```

**Sample output**

```text
9
```

---

## 031. Difference of Digit Sums
**Logic / reusable pattern:** Add even digits and subtract odd digits in one pass.
**Complexity:** Time O(D); Space O(1).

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

**Sample input**

```text
1234
```

**Sample output**

```text
2
```

---

## 032. Difference of Digit Sums — variation
**Logic / reusable pattern:** Alternate signs; absolute value makes traversal direction irrelevant.
**Complexity:** Time O(D); Space O(1).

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

**Sample input**

```text
12345
```

**Sample output**

```text
3
```

---

## 033. Replace Zeros With Ones
**Logic / reusable pattern:** Replace characters directly; avoids numeric overflow.
**Complexity:** Time O(D); Space O(D).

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

**Sample input**

```text
1002
```

**Sample output**

```text
1112
```

---

## 034. Replace Zeros With Ones — variation
**Logic / reusable pattern:** Replace target digit and normalize leading zeros.
**Complexity:** Time O(D); Space O(D).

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

**Sample input**

```text
1223 1 0
```

**Sample output**

```text
223
```

---

## 035. Remove All Zeros
**Logic / reusable pattern:** Filter out zeros, preserving order.
**Complexity:** Time O(D); Space O(D).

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

**Sample input**

```text
102030
```

**Sample output**

```text
123
```

---

## 036. Remove All Zeros — variation
**Logic / reusable pattern:** Filter target digit, then strip leading zeros.
**Complexity:** Time O(D); Space O(D).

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

**Sample input**

```text
10021 1
```

**Sample output**

```text
2
```

---

## 037. Second Largest Distinct Digit
**Logic / reusable pattern:** Mark present digits, scan descending and select the second distinct digit.
**Complexity:** Time O(D); Space O(1).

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

**Sample input**

```text
99872
```

**Sample output**

```text
8
```

---

## 038. Second Largest Distinct Digit — variation
**Logic / reusable pattern:** Scan presence array ascending and select third distinct digit.
**Complexity:** Time O(D); Space O(1).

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

**Sample input**

```text
991203
```

**Sample output**

```text
2
```

---

## 039. Swap First and Last Digits
**Logic / reusable pattern:** Swap outer characters and normalize leading zeros.
**Complexity:** Time O(D); Space O(D).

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

**Sample input**

```text
12340
```

**Sample output**

```text
2341
```

---

## 040. Swap First and Last Digits — variation
**Logic / reusable pattern:** Use direct indexing with 1-based positions from the left.
**Complexity:** Time O(D); Space O(D).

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

**Sample input**

```text
12345 2 4
```

**Sample output**

```text
14325
```

---

## 041. Armstrong Number
**Logic / reusable pattern:** Precompute ten integer digit powers; avoid floating-point pow.
**Complexity:** Time O(D); Space O(1).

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

**Sample input**

```text
153
```

**Sample output**

```text
YES
```

---

## 042. Armstrong Number — variation
**Logic / reusable pattern:** Reuse the Armstrong predicate for each candidate in the small range.
**Complexity:** Time O(R D); Space O(1).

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

**Sample input**

```text
150 160
```

**Sample output**

```text
153
```

---

## 043. Strong Number
**Logic / reusable pattern:** Precompute 0! through 9!, then sum table lookups.
**Complexity:** Time O(D); Space O(1).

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

**Sample input**

```text
145
```

**Sample output**

```text
YES
```

---

## 044. Strong Number — variation
**Logic / reusable pattern:** Reuse factorial table for all candidates.
**Complexity:** Time O(R D); Space O(1).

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

**Sample input**

```text
1 150
```

**Sample output**

```text
1 2 145
```

---

## 045. Digital Root
**Logic / reusable pattern:** Since 10 ≡ 1 modulo 9, positive digital root is 1+(n-1)%9.
**Complexity:** Time O(1); Space O(1).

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

**Sample input**

```text
9875
```

**Sample output**

```text
2
```

---

## 046. Digital Root — variation
**Logic / reusable pattern:** Simulate digit sums until a single digit remains; count rounds.
**Complexity:** Time O(D); Space O(1).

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

**Sample input**

```text
9875
```

**Sample output**

```text
3
```

---

## 047. Increasing Digits
**Logic / reusable pattern:** When scanning right to left, each next digit must be strictly smaller.
**Complexity:** Time O(D); Space O(1).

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

**Sample input**

```text
12349
```

**Sample output**

```text
YES
```

---

## 048. Increasing Digits — variation
**Logic / reusable pattern:** Scan increasing phase then decreasing phase; require both nonempty and no equal neighbors.
**Complexity:** Time O(D); Space O(D).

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

**Sample input**

```text
12321
```

**Sample output**

```text
YES
```

---

## 049. Count Distinct Digits
**Logic:** Mark each digit in an array of ten elements. Count marked digits.
**Complexity:** O(D) time, O(1) space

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

**Sample input**

```text
11230
```

**Sample output**

```text
4
```

---

## 050. Count Distinct Digits — variation
**Logic:** Mark each digit in an array of ten elements. Print unmarked digits.
**Complexity:** O(D) time, O(1) space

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

**Sample input**

```text
123
```

**Sample output**

```text
0 4 5 6 7 8 9
```

---

## 051. Sum of Natural Numbers
**Logic / reusable pattern:** Pair first and last terms: n(n+1)/2.
**Complexity:** O(1) time, O(1) space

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

**Sample input**

```text
10
```

**Sample output**

```text
55
```

---

## 052. Sum of Natural Numbers — variation
**Logic / reusable pattern:** Subtract prefix sum through l-1 from prefix sum through r.
**Complexity:** O(1) time, O(1) space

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

**Sample input**

```text
3 7
```

**Sample output**

```text
25
```

---

## 053. Sum of Squares
**Logic / reusable pattern:** Use the closed form n(n+1)(2n+1)/6.
**Complexity:** O(1) time, O(1) space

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

**Sample input**

```text
5
```

**Sample output**

```text
55
```

---

## 054. Sum of Squares — variation
**Logic / reusable pattern:** Sum of cubes equals square of triangular number.
**Complexity:** O(1) time, O(1) space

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

**Sample input**

```text
4
```

**Sample output**

```text
100
```

---

## 055. Count Multiples
**Logic / reusable pattern:** Every multiple is k times an integer from 1 to floor(n/k).
**Complexity:** Time O(1); Space O(1).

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

**Sample input**

```text
20 3
```

**Sample output**

```text
6
```

---

## 056. Count Multiples — variation
**Logic / reusable pattern:** Subtract counts of multiples in two prefixes.
**Complexity:** Time O(1); Space O(1).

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

**Sample input**

```text
5 20 3
```

**Sample output**

```text
5
```

---

## 057. Sum of Multiples
**Logic / reusable pattern:** Sum k times the first floor(n/k) integers.
**Complexity:** O(1) time, O(1) space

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

**Sample input**

```text
10 3
```

**Sample output**

```text
18
```

---

## 058. Sum of Multiples — variation
**Logic / reusable pattern:** Use prefix sums of multiples and subtract.
**Complexity:** O(1) time, O(1) space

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

**Sample input**

```text
5 10 3
```

**Sample output**

```text
15
```

---

## 059. Print All Divisors
**Logic / reusable pattern:** Divisors occur in pairs i and n/i; buffer larger partners for sorted output.
**Complexity:** Time O(sqrt(n)); Space O(tau(n)).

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

**Sample input**

```text
12
```

**Sample output**

```text
1 2 3 4 6 12
```

---

## 060. Print All Divisors — variation
**Logic / reusable pattern:** Strip powers of two, then enumerate odd divisor pairs in descending order.
**Complexity:** Time O(sqrt(n)); Space O(tau(n)).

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

**Sample input**

```text
36
```

**Sample output**

```text
9 3 1
```

---

## 061. Count Divisors
**Logic / reusable pattern:** Count paired divisors once each; a square root contributes one.
**Complexity:** Time O(sqrt(n)); Space O(1).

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

**Sample input**

```text
36
```

**Sample output**

```text
9
```

---

## 062. Count Divisors — variation
**Logic / reusable pattern:** Count all divisors then exclude 1 and n, handling n=1.
**Complexity:** Time O(sqrt(n)); Space O(1).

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

**Sample input**

```text
12
```

**Sample output**

```text
4
```

---

## 063. Sum of Divisors
**Logic / reusable pattern:** Sum paired divisors, avoiding duplicate square roots.
**Complexity:** Time O(sqrt(n))*; Space O(1).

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

**Sample input**

```text
12
```

**Sample output**

```text
28
```

---

## 064. Sum of Divisors — variation
**Logic / reusable pattern:** Sum only odd paired divisors that are strictly less than n.
**Complexity:** Time O(sqrt(n))*; Space O(1).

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

**Sample input**

```text
12
```

**Sample output**

```text
4
```

---

## 065. Prime Number
**Logic / reusable pattern:** A composite number has a factor at most sqrt(n); skip even candidates.
**Complexity:** Time O(sqrt(n)); Space O(1).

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

**Sample input**

```text
97
```

**Sample output**

```text
YES
```

---

## 066. Prime Number — variation
**Logic / reusable pattern:** Test successive candidates, skipping even values after 2.
**Complexity:** Time O(g sqrt(p)); Space O(1).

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

**Sample input**

```text
14
```

**Sample output**

```text
17
```

---

## 067. Prime Numbers in Range
**Logic / reusable pattern:** Sieve marks composites from p*p; then scan requested interval.
**Complexity:** Time O(r log log r); Space O(r).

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

**Sample input**

```text
10 20
```

**Sample output**

```text
11 13 17 19
```

---

## 068. Prime Numbers in Range — variation
**Logic / reusable pattern:** Sieve once, count pairs (i,i+2) with both endpoints inside range.
**Complexity:** Time O(r log log r); Space O(r).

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

**Sample input**

```text
1 20
```

**Sample output**

```text
4
```

---

## 069. Prime Factorization
**Logic / reusable pattern:** Repeatedly divide by smallest possible factor; remaining n>1 is prime.
**Complexity:** Time O(sqrt(n)); Space O(1).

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

**Sample input**

```text
84
```

**Sample output**

```text
2 2 3 7
```

---

## 070. Prime Factorization — variation
**Logic / reusable pattern:** Count repeated divisions to obtain each exponent.
**Complexity:** Time O(sqrt(n)); Space O(1).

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

---

## 071. Greatest Common Divisor
**Logic / reusable pattern:** Euclidean invariant: gcd(a,b)=gcd(b,a%b).
**Complexity:** Time O(log min(a,b)); Space O(1).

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

**Sample input**

```text
48 18
```

**Sample output**

```text
6
```

---

## 072. Greatest Common Divisor — variation
**Logic / reusable pattern:** GCD is associative; fold the list into one accumulator.
**Complexity:** Time O(N log M); Space O(1).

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

**Sample input**

```text
4
12 18 24 30
```

**Sample output**

```text
6
```

---

## 073. Least Common Multiple
**Logic / reusable pattern:** LCM = a/gcd(a,b)*b; divide first to reduce overflow.
**Complexity:** Time O(log min(a,b))*; Space O(1).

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

**Sample input**

```text
12 18
```

**Sample output**

```text
36
```

---

## 074. Least Common Multiple — variation
**Logic / reusable pattern:** Fold pairwise LCM; final result fits signed 64 bits.
**Complexity:** Time O(log M); Space O(1).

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

**Sample input**

```text
4 6 10
```

**Sample output**

```text
60
```

---

## 075. Coprime Numbers
**Logic / reusable pattern:** Two numbers are coprime exactly when gcd equals one.
**Complexity:** Time O(log min(a,b)); Space O(1).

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

**Sample input**

```text
14 25
```

**Sample output**

```text
YES
```

---

## 076. Coprime Numbers — variation
**Logic / reusable pattern:** Euler totient: for each distinct prime factor p, subtract ans/p.
**Complexity:** Time O(sqrt(n)); Space O(1).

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

**Sample input**

```text
12
```

**Sample output**

```text
4
```

---

## 077. Perfect Number
**Logic / reusable pattern:** Sum proper divisors in pairs, excluding n itself.
**Complexity:** Time O(sqrt(n)); Space O(1).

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

**Sample input**

```text
28
```

**Sample output**

```text
YES
```

---

## 078. Perfect Number — variation
**Logic / reusable pattern:** Compare proper divisor sum with n.
**Complexity:** Time O(sqrt(n)); Space O(1).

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

**Sample input**

```text
12
```

**Sample output**

```text
abundant
```

---

## 079. Perfect Square
**Logic / reusable pattern:** Binary search integer root, then verify square exactly.
**Complexity:** Time O(log(n+1)+1); Space O(1).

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

**Sample input**

```text
49
```

**Sample output**

```text
YES
```

---

## 080. Perfect Square — variation
**Logic / reusable pattern:** Binary search cube root using division to avoid overflow.
**Complexity:** Time O(log(n+1)+1); Space O(1).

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

**Sample input**

```text
27
```

**Sample output**

```text
YES
```

---

## 081. Integer Square Root
**Logic / reusable pattern:** Binary search last m satisfying m*m<=n using m<=n/m.
**Complexity:** Time O(log(n+1)+1); Space O(1).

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

**Sample input**

```text
30
```

**Sample output**

```text
5
```

---

## 082. Integer Square Root — variation
**Logic / reusable pattern:** Use monotonic predicate m<=n/m/m for positive m.
**Complexity:** Time O(log(n+1)+1); Space O(1).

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

**Sample input**

```text
30
```

**Sample output**

```text
3
```

---

## 083. Power of Two
**Logic / reusable pattern:** A positive power of two has exactly one set bit.
**Complexity:** Time O(1); Space O(1).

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

**Sample input**

```text
16
```

**Sample output**

```text
YES
```

---

## 084. Power of Two — variation
**Logic / reusable pattern:** Repeatedly divide by b while divisible; only powers reach 1.
**Complexity:** Time O(log_b(n+1)+1); Space O(1).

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

**Sample input**

```text
81 3
```

**Sample output**

```text
YES
```

---

## 085. Fast Exponentiation
**Logic / reusable pattern:** Binary exponentiation squares the base and consumes exponent bits.
**Complexity:** Time O(log(b+1)+1); Space O(1).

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

**Sample input**

```text
2 10
```

**Sample output**

```text
1024
```

---

## 086. Fast Exponentiation — variation
**Logic / reusable pattern:** Use 128-bit intermediate products to avoid 64-bit modular multiplication overflow.
**Complexity:** Time O(log(b+1)+1); Space O(1).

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

**Sample input**

```text
2 10 1000
```

**Sample output**

```text
24
```

---

## 087. Factorial
**Logic / reusable pattern:** Multiply 1 through n; 20! fits signed 64 bits.
**Complexity:** Time O(n); Space O(1).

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

**Sample input**

```text
5
```

**Sample output**

```text
120
```

---

## 088. Factorial — variation
**Logic / reusable pattern:** Use recurrence D(n)=D(n/5)*D(n%5)*2^(n/5) mod 10; powers of 2 cycle every four for positive exponents.
**Complexity:** Time O(log(n+1)+1); Space O(1).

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

**Sample input**

```text
10
```

**Sample output**

```text
8
```

---

## 089. Trailing Zeros
**Logic / reusable pattern:** Each factor 5 contributes a trailing zero; count multiples of 5,25,... .
**Complexity:** Time O(log(n+1)+1); Space O(1).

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

**Sample input**

```text
100
```

**Sample output**

```text
24
```

---

## 090. Trailing Zeros — variation
**Logic / reusable pattern:** Factor base b; answer is min of v_p(n!)/exponent in b.
**Complexity:** Time O(sqrt(b)+log b log(n+1)); Space O(1).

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

**Sample input**

```text
10 12
```

**Sample output**

```text
4
```

---

## 091. Fibonacci Number
**Logic / reusable pattern:** Iterate with two variables; stop at F(n) to avoid computing F(93) in signed 64 bits.
**Complexity:** Time O(n); Space O(1).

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

**Sample input**

```text
10
```

**Sample output**

```text
55
```

---

## 092. Fibonacci Number — variation
**Logic:** Generate Fibonacci numbers using two variables and add each to the sum modulo m.
**Complexity:** O(n) time, O(1) space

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

**Sample input**

```text
5 100
```

**Sample output**

```text
12
```

---

## 093. Missing Number
**Logic / reusable pattern:** XOR all expected and actual values; duplicates cancel.
**Complexity:** Time O(n); Space O(1).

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

**Sample input**

```text
5
1 2 4 5
```

**Sample output**

```text
3
```

---

## 094. Missing Number — variation
**Logic:** Mark the numbers that appear. Print the two unmarked numbers.
**Complexity:** O(n) time, O(n) space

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

**Sample input**

```text
6
1 3 4 6
```

**Sample output**

```text
2 5
```

---

## 095. Josephus Survivor
**Logic / reusable pattern:** Zero-based Josephus recurrence J(i)=(J(i-1)+k)%i.
**Complexity:** Time O(n); Space O(1).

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

**Sample input**

```text
7 3
```

**Sample output**

```text
4
```

---

## 096. Josephus Survivor — variation
**Logic / reusable pattern:** For small n, vector simulation is simple; erase selected index and continue from its successor.
**Complexity:** Time O(n^2); Space O(n).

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

**Sample input**

```text
7 3
```

**Sample output**

```text
3 6 2 7 5 1 4
```

---

## 097. Minimum Operations
**Logic:** Halve even numbers and subtract one from odd numbers until reaching 1.
**Complexity:** O(log n) time, O(1) space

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

**Sample input**

```text
13
```

**Sample output**

```text
5
```

---

## 098. Minimum Operations — variation
**Logic / reusable pattern:** Greedy: halve even n; decrement odd n. For even n=2m, decrementing twice then halving reaches m-1 in 3 steps, while halving then decrementing takes 2.
**Complexity:** Time O(log n); Space O(1).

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

**Sample input**

```text
13
```

**Sample output**

```text
5
```

---

## 099. Prime Queries
**Logic / reusable pattern:** Precompute primality once with sieve, answer each query by lookup.
**Complexity:** Time O(U log log U + q); Space O(U).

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

**Sample input**

```text
3
2 9 17
```

**Sample output**

```text
YES
NO
YES
```

---

## 100. Prime Queries — variation
**Logic / reusable pattern:** Build prefix counts over sieve; each interval answer is prefix[r]-prefix[l-1].
**Complexity:** Time O(U log log U + q); Space O(U).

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

**Sample input**

```text
2
1 10
10 20
```

**Sample output**

```text
4
4
```

---

