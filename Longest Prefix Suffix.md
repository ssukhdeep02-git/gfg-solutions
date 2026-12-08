## 01. Longest Prefix Suffix

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/longest-prefix-suffix2527/1)

### Problem Description

**Task:** Given a string s, of lowercase english alphabets, find the length of the longest proper prefix which is also a suffix.Note: Prefix and suffix can be overlapping but they should not be equal to the entire string.Examples :Input: s = "abab"

#### Examples

##### Example 1

- **Output:**
```text
3
```
- **Explanation:** "aaa" is the longest prefix and suffix.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-08 12:28:09
- **Status:** Correct
- **Marks:** 8

```cpp
class Solution {
  public:
    int getLPSLength(string &s) {
        // code here
        int n = s.size();
        vector <int> lps(n,0);
        //[lps[0]] = 0; //always
        int len = 0;

        for(int i=1; i<n;)
        {
            if(s[i] == s[len])
            {
                len++;
                lps[i] = len; //char matches
                i++;
            }
            else if(len > 0)
                {
                    len = lps[len - 1];
                }
            else {
                lps[i] = 0;
                i++;
            }
        }
        return lps[n-1];
    }
};
```

*Generated on: 12/8/2026, 12:28:40 PM*