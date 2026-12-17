# 4098. Longest Non-Decreasing Subarray After Replacing at Most One Element
  
<br>**Problem:** https://leetcode.com/problems/longest-non-decreasing-subarray-after-replacing-at-most-one-element/<br>

**Difficulty:** Medium<br>
**Topics:** Array, Dynamic Programming<br>
**Language:** python3<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-17 21:35 local time

**Runtime:** 235 ms (beats 84.22380000000004%)
**Memory:** 31.4 MB (beats 82.59870000000001%)


<!-- leetgit:submissionId=2219272098 codeHash=6bfc4f51f570a7900e904f8f84f67f989d05ca62f6c18b7735d313ab59fb5690 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python3
class Solution:
    def longestSubarray(self, nums: List[int]) -> int:
        n=len(nums)
        ans,prev=0,1
        l=0
        while l<n:
            r=l
            while r+1<n and nums[r]<=nums[r+1]:
                r+=1
            length=r-l+1
            ans=max(ans,min(n,length+1))
            leftPossible,rightPossible=False,False
            if l-2>=0:
                leftPossible=nums[l-2]<=nums[l]
                rightPossible=l+1<n and nums[l-1]<=nums[l+1]
            if leftPossible or rightPossible:
                ans=max(ans,prev+length)
            prev=length
            l=r+1
        return ans
```
