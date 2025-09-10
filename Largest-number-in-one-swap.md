Given a string s, return the lexicographically largest string that can be obtained by swapping at most one pair of characters in s.

Examples:
```
Input: s = "768"
Output: "867"
Explanation: Swapping the 1st and 3rd characters(7 and 8 respectively), gives the lexicographically largest string.
```
Input: s = "333"
Output: "333"
Explanation: Performing any swaps gives the same result i.e "333".
```
Constraints:
1 ≤ |s| ≤ 105
'0' ≤ s[i] ≤ '9'

```cpp
class Solution {
  public:
    string largestSwap(string &s) {
       string s1 = s;
        sort(s1.begin(),s1.end());
        int i=0;
        int n = s.size();
        int j=n-1;
        
        
        int id;
        char ch;
        bool flag = true;
        while(i<n && j>=0){
            if(s[i]!=s1[j]){
                id = i;
                ch = s1[j];
                flag = false;
                break;
            }
            i++;
            j--;
        }
        
        if(flag) return s;
        
        int pt = n-1;
        int idx = -1;
        while(pt>=0){
            if(ch==s[pt]){
                idx = pt;
                break;
            }
            pt--;
        }
        
        swap(s[id],s[idx]);
        
        return s;
    }
};
```
