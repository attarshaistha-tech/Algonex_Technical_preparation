# Arrays & Strings — Complete Interview Guide (Infosys 2026 Batch)

## 0. How Infosys Actually Tests DSA

Infosys (and most Indian service-based companies) don't ask Google/Amazon-level hard DSA. Their pattern is usually:

| Round | What they test | Difficulty |
|---|---|---|
| Online Test (HackerRank/AMCAT-style) | 1-2 coding questions on Arrays/Strings | Easy–Medium (LeetCode Easy, occasional Medium) |
| Technical Interview | "Explain your approach", write code on paper/whiteboard, explain time complexity | Easy–Medium |
| Follow-up | Optimize brute force → better solution | They test *thinking process*, not memorization |

**Key insight:** Infosys interviewers care more about:
- Can you explain your logic out loud clearly?
- Do you know Time/Space complexity (Big-O)?
- Can you optimize from brute-force → better solution when asked "can you do better?"
- Clean code, correct edge cases (empty array, single element, duplicates, negative numbers)

So the goal isn't "solve 500 hard problems" — it's "master ~15 patterns cold."

---

## 1. Big-O Cheat Sheet (You MUST say this out loud in interviews)

| Notation | Name | Example |
|---|---|---|
| O(1) | Constant | Array index access |
| O(log n) | Logarithmic | Binary search |
| O(n) | Linear | Single loop through array |
| O(n log n) | Linearithmic | Sorting (merge/quick sort) |
| O(n²) | Quadratic | Nested loops, brute force pairs |
| O(2ⁿ) | Exponential | Recursive subsets (avoid in interviews) |

**Rule of thumb they expect:** Given `n` elements, if brute force is O(n²), they will ask "can you reduce it to O(n) or O(n log n)?" — this is the #1 follow-up question pattern.

---

## 2. ARRAYS — Core Concepts

An array is contiguous memory, O(1) access by index, O(n) search (unsorted), O(log n) search (sorted, binary search).

### 2.1 Pattern: Two Pointer
Use when array is **sorted** or you need to compare elements from both ends.

**Problem: Pair with given sum (Two Sum, sorted array)**
```java
// Given sorted array, find if pair exists with sum = target
public boolean pairSum(int[] arr, int target) {
    int left = 0, right = arr.length - 1;
    while (left < right) {
        int sum = arr[left] + arr[right];
        if (sum == target) return true;
        else if (sum < target) left++;
        else right--;
    }
    return false;
}
```
Time: O(n), Space: O(1)

**LeetCode:** #1 Two Sum, #167 Two Sum II, #15 3Sum, #11 Container With Most Water

### 2.2 Pattern: Sliding Window
Use for **subarray/substring problems** — "contiguous", "max/min sum/length of size k".

**Problem: Maximum sum subarray of size k**
```java
public int maxSumSubarray(int[] arr, int k) {
    int windowSum = 0, maxSum = 0;
    for (int i = 0; i < k; i++) windowSum += arr[i];
    maxSum = windowSum;
    for (int i = k; i < arr.length; i++) {
        windowSum += arr[i] - arr[i - k]; // slide: add new, remove old
        maxSum = Math.max(maxSum, windowSum);
    }
    return maxSum;
}
```
Time: O(n), Space: O(1)

**LeetCode:** #209 Minimum Size Subarray Sum, #3 Longest Substring Without Repeating Characters, #76 Minimum Window Substring

### 2.3 Pattern: Kadane's Algorithm (Maximum Subarray Sum)
Very commonly asked at Infosys.

```java
public int maxSubArray(int[] nums) {
    int maxSoFar = nums[0], maxEndingHere = nums[0];
    for (int i = 1; i < nums.length; i++) {
        maxEndingHere = Math.max(nums[i], maxEndingHere + nums[i]);
        maxSoFar = Math.max(maxSoFar, maxEndingHere);
    }
    return maxSoFar;
}
```
Time: O(n), Space: O(1) — **LeetCode #53 Maximum Subarray**

### 2.4 Pattern: Prefix Sum
Use for "sum of subarray from i to j" repeated queries, or "subarray sum equals k".

```java
// Subarray sum equals K — using HashMap of prefix sums
public int subarraySum(int[] nums, int k) {
    Map<Integer, Integer> prefixCount = new HashMap<>();
    prefixCount.put(0, 1);
    int sum = 0, count = 0;
    for (int num : nums) {
        sum += num;
        count += prefixCount.getOrDefault(sum - k, 0);
        prefixCount.put(sum, prefixCount.getOrDefault(sum, 0) + 1);
    }
    return count;
}
```
Time: O(n), Space: O(n) — **LeetCode #560 Subarray Sum Equals K**

### 2.5 Pattern: Sorting-based
Many array problems become trivial once sorted (O(n log n) then O(n) scan).

**LeetCode:** #56 Merge Intervals, #75 Sort Colors (Dutch National Flag), #280 Wiggle Sort

### 2.6 Pattern: Binary Search on sorted array / answer
```java
public int binarySearch(int[] arr, int target) {
    int lo = 0, hi = arr.length - 1;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;
        if (arr[mid] == target) return mid;
        else if (arr[mid] < target) lo = mid + 1;
        else hi = mid - 1;
    }
    return -1;
}
```
Time: O(log n) — **LeetCode #33 Search in Rotated Sorted Array, #153 Find Minimum in Rotated Sorted Array**

### 2.7 Array Rotation
Classic Infosys favorite: "Rotate array by k positions"
```java
// Rotate right by k using reversal algorithm — O(n) time, O(1) space
public void rotate(int[] nums, int k) {
    k %= nums.length;
    reverse(nums, 0, nums.length - 1);
    reverse(nums, 0, k - 1);
    reverse(nums, k, nums.length - 1);
}
private void reverse(int[] arr, int i, int j) {
    while (i < j) {
        int temp = arr[i]; arr[i] = arr[j]; arr[j] = temp;
        i++; j--;
    }
}
```
**LeetCode #189 Rotate Array**

### 2.8 Frequency counting (HashMap approach)
Used constantly: duplicates, majority element, first non-repeating element.

```java
// Moore's Voting Algorithm — Majority Element in O(n) time, O(1) space
public int majorityElement(int[] nums) {
    int count = 0, candidate = 0;
    for (int num : nums) {
        if (count == 0) candidate = num;
        count += (num == candidate) ? 1 : -1;
    }
    return candidate;
}
```
**LeetCode #169 Majority Element, #217 Contains Duplicate, #136 Single Number**

---

## 3. STRINGS — Core Concepts

Strings in Java are **immutable** — say this in the interview, it's a common question ("Why is String immutable in Java?" and "difference between String, StringBuilder, StringBuffer").

### 3.1 Pattern: Two Pointer on Strings
**Palindrome check**
```java
public boolean isPalindrome(String s) {
    int left = 0, right = s.length() - 1;
    while (left < right) {
        if (s.charAt(left) != s.charAt(right)) return false;
        left++; right--;
    }
    return true;
}
```
**LeetCode #125 Valid Palindrome, #5 Longest Palindromic Substring, #680 Valid Palindrome II**

### 3.2 Pattern: HashMap / Frequency array for Anagrams
```java
public boolean isAnagram(String s, String t) {
    if (s.length() != t.length()) return false;
    int[] freq = new int[26];
    for (char c : s.toCharArray()) freq[c - 'a']++;
    for (char c : t.toCharArray()) freq[c - 'a']--;
    for (int f : freq) if (f != 0) return false;
    return true;
}
```
Time: O(n) — **LeetCode #242 Valid Anagram, #49 Group Anagrams**

### 3.3 Pattern: Sliding Window on Strings
**Longest substring without repeating characters**
```java
public int lengthOfLongestSubstring(String s) {
    Set<Character> set = new HashSet<>();
    int left = 0, maxLen = 0;
    for (int right = 0; right < s.length(); right++) {
        while (set.contains(s.charAt(right))) {
            set.remove(s.charAt(left));
            left++;
        }
        set.add(s.charAt(right));
        maxLen = Math.max(maxLen, right - left + 1);
    }
    return maxLen;
}
```
Time: O(n) — **LeetCode #3, #438 Find All Anagrams in a String**

### 3.4 Reverse words / string manipulation (very common in Infosys!)
```java
// Reverse each word in a sentence but keep word order
public String reverseWords(String s) {
    String[] words = s.trim().split("\\s+");
    StringBuilder sb = new StringBuilder();
    for (int i = words.length - 1; i >= 0; i--) {
        sb.append(words[i]);
        if (i != 0) sb.append(" ");
    }
    return sb.toString();
}
```
**LeetCode #151 Reverse Words in a String, #557 Reverse Words III**

### 3.5 String to Integer / Integer to String (atoi, itoa) — asked often as a "write from scratch" question
```java
public int myAtoi(String s) {
    s = s.trim();
    if (s.isEmpty()) return 0;
    int i = 0, sign = 1, result = 0;
    if (s.charAt(0) == '+' || s.charAt(0) == '-') {
        sign = (s.charAt(0) == '-') ? -1 : 1;
        i++;
    }
    while (i < s.length() && Character.isDigit(s.charAt(i))) {
        int digit = s.charAt(i) - '0';
        if (result > (Integer.MAX_VALUE - digit) / 10) 
            return sign == 1 ? Integer.MAX_VALUE : Integer.MIN_VALUE;
        result = result * 10 + digit;
        i++;
    }
    return result * sign;
}
```
**LeetCode #8 String to Integer (atoi)**

### 3.6 Pattern Matching (basic — know the concept, not full KMP implementation)
- **Brute Force:** O(n*m) — check every position
- **KMP (Knuth-Morris-Pratt):** O(n+m) — mention you know it exists and improves substring search; full implementation rarely required at Infosys level, but be ready to explain the *idea* (prefix function to avoid re-checking).
- Java's built-in: `str.indexOf(substr)`, `str.contains(substr)` — know these exist.

**LeetCode #28 Find the Index of the First Occurrence in a String**

---

## 4. Must-Know Java String/Array Utility Methods (Infosys loves asking these directly)

| Method | Use |
|---|---|
| `Arrays.sort(arr)` | Sort array O(n log n) |
| `Arrays.toString(arr)` | Print array |
| `Collections.sort(list)` | Sort a List |
| `str.charAt(i)`, `str.length()` | Basic access |
| `str.substring(i, j)` | Extract substring |
| `str.split(regex)` | Split into words |
| `str.toCharArray()` | Convert to char[] |
| `StringBuilder.append()/reverse()/deleteCharAt()` | Mutable string ops |
| `Character.isDigit()`, `isAlphabetic()`, `isUpperCase()` | Char checks |

---

## 5. The 20 LeetCode Problems to Master (in order — this covers ~90% of Infosys array/string questions)

**Easy (do these first, must be 100% comfortable):**
1. Two Sum (#1)
2. Valid Anagram (#242)
3. Valid Palindrome (#125)
4. Reverse String (#344)
5. Move Zeroes (#283)
6. Best Time to Buy and Sell Stock (#121)
7. Majority Element (#169)
8. Contains Duplicate (#217)
9. Merge Sorted Array (#88)
10. Single Number (#136)

**Medium (do these after Easy set is solid):**
11. Longest Substring Without Repeating Characters (#3)
12. 3Sum (#15)
13. Group Anagrams (#49)
14. Maximum Subarray (#53)
15. Product of Array Except Self (#238)
16. Rotate Array (#189)
17. Longest Palindromic Substring (#5)
18. Subarray Sum Equals K (#560)
19. Find First and Last Position in Sorted Array (#34)
20. String to Integer / atoi (#8)

---

## 6. How to Answer in the Interview (Structure Template)

When given a problem, **always talk through this sequence** — this is what Infosys interviewers score you on:

1. **Clarify:** "Is the array sorted? Can it have negatives/duplicates? What if it's empty?"
2. **Brute force first:** State the O(n²) or O(n³) obvious approach, even if you know better. Shows you can think.
3. **Optimize:** "We can improve this using [two-pointer/hashmap/sliding window] to get O(n)."
4. **Code it:** Clean variable names, handle edge cases (empty, single element).
5. **Trace through an example** out loud.
6. **State complexity:** "Time: O(n), Space: O(1)" — always say this at the end without being asked.

---

## 7. 2-Week Study Plan

| Days | Focus |
|---|---|
| Day 1-2 | Big-O basics + Two Pointer pattern (arrays + strings) |
| Day 3-4 | Sliding Window pattern |
| Day 5-6 | HashMap/Frequency counting pattern |
| Day 7-8 | Prefix Sum + Kadane's Algorithm |
| Day 9-10 | Sorting-based problems + Binary Search |
| Day 11-12 | String manipulation (reverse, atoi, anagrams) |
| Day 13 | Full mock: solve 5 random problems from the list above, timed (20 min each) |
| Day 14 | Revise weak areas, practice explaining solutions out loud |

---

### Final Tip
Practice explaining your solution **out loud** (even alone) — Infosys technical interviews are conversational, not silent coding tests. Being able to say "I'll use a sliding window here because we need a contiguous subarray, this brings it from O(n²) to O(n)" is worth more than knowing 100 problems you can't explain.
