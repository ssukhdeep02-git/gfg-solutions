## 01. All Prime Factors in Any Order

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/prime-factor-of-a-number/1)

### Problem Description

**Task:** You are given a positive integer n, return its prime factors in any order. A prime number is a natural number greater than 1 that has no positive divisors other than 1 and itself.Examples:Input: n = 18 Output: [2, 3, 3]Explanation: Prime Factorization of 18 is 2 * 3².Input: n = 25Output: [5, 5]Explanation: Prime Factorization of 25 is 5².

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(sqrt(n))
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-11-27 08:46:40
- **Status:** Correct
- **Marks:** 4

```cpp
class Solution {
  public:
    vector<int> primeFactors(int n) {
        // code here
        vector <int> list;
        
        for(int i=2; i*i<=n; i++)
        {
            
                
                while(n%i == 0)
                {
                    list.push_back(i);
                    n/=i;
                }
            
        }
        
        if(n>1) list.push_back(n);
        
        return list;
    }
};
```

*Generated on: 11/27/2026, 8:48:41 AM*