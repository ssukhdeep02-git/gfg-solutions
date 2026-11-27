## 01. Least Prime Factor

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/least-prime-factor5216/1)

### Problem Description

**Task:** Given an integer n, find the least prime factor (LPF) of every integer from 1 to n.
The least prime factor of an integer x is the smallest prime number that divides x.
Return an array of size n+1, using 1-based indexing, where the ith element stores the least prime factor of the (i + 1)th integer.
For i = 1, the least prime factor is defined as 1.

#### Examples

##### Example 1

- **Input:**
```text
n = 6
```
- **Output:**
```text
[1, 2, 3, 2, 5, 2]
```
- **Explanation:** least prime factor of 1 = 1, least prime factor of 2 = 2, least prime factor of 3 = 3, least prime factor of 4 = 2, least prime factor of 5 = 5, least prime factor of 6 = 2.

##### Example 2

- **Input:**
```text
n = 4
```
- **Output:**
```text
[1, 2, 3, 2]
```
- **Explanation:** least prime factor of 1 = 1, least prime factor of 2 = 2, least prime factor of 3 = 3, least prime factor of 4 = 2.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n log n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-11-27 09:08:05
- **Status:** Correct
- **Marks:** 2

```cpp
class Solution {
  public:
    vector<int> leastPrimeFactor(int n) {
        // code here
        vector <int> spf(n+1);
        
        for(int i=0; i<=n; i++)
        {
            spf[i] = i; //smallest prime factors array with numbers itself as entries
        }
        
        spf[1] = 1;
        
        for(int i=2; i*i<=n; i++)
        {
            if(spf[i] == i)
            {
                for(int j=i*i; j<=n; j+=i)
                {
                    if(spf[j] == j) //it is not marked until this point
                    {
                        spf[j] = i;
                    }
                }
            }
        }
        
        
        
        return spf;
    }
};
```

*Generated on: 11/27/2026, 9:08:36 AM*