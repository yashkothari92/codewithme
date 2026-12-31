# DSA Week 1: Patterns
**Core question:** what should I remember so I don't search again?
 
**Memory hook:** Window, Partner, Count, Group, Column
 
| When you see | Do this | Problem | Trap |
|---|---|---|---|
| Match within distance k | HashSet sliding window | 219 Contains Duplicate II | Check, add, evict `nums[i-k]` |
| Find a partner | HashMap value → index | 1 Two Sum | Check before adding |
| Same letters, any order | `int[26]` count | 242 Valid Anagram | Compare lengths first |
| Group equivalent items | HashMap signature → list | 49 Group Anagrams | New `count` for each word |
| Common start of all words | Column by column | 14 Longest Common Prefix | `j = 1`, not `i + 1` |
 
> Revising? Say the approach aloud **before** reading the code.
 
---
 
## 1. Contains Duplicate II: Window
Keep only the last k values. **Time** O(n), **space** O(min(n, k)).
 
```java
Set<Integer> set = new HashSet<>();
for (int i = 0; i < nums.length; i++) {
    if (set.contains(nums[i])) return true;
    set.add(nums[i]);
    if (set.size() > k) set.remove(nums[i - k]);
}
return false;
```
 
## 2. Two Sum: Partner
The partner is `target - nums[i]`. **Time** O(n), **space** O(n).
 
```java
Map<Integer, Integer> seen = new HashMap<>(); // value -> index
for (int i = 0; i < nums.length; i++) {
    Integer j = seen.get(target - nums[i]);
    if (j != null) return new int[]{j, i};
    seen.put(nums[i], i);
}
throw new IllegalArgumentException("No pair found");
```
 
## 3. Valid Anagram: Count
Up for `s`, down for `t`, all zeros. **Time** O(n), **space** O(1). Lowercase letters only.
 
```java
if (s.length() != t.length()) return false;
int[] count = new int[26];
for (int i = 0; i < s.length(); i++) {
    count[s.charAt(i) - 'a']++;
    count[t.charAt(i) - 'a']--;
}
for (int c : count) {
    if (c != 0) return false;
}
return true;
```
 
## 4. Group Anagrams: Group
Sorted word is the key. **Time** O(n · k log k), **space** O(n · k).
 
```java
Map<String, List<String>> groups = new HashMap<>();
for (String str : strs) {
    char[] chars = str.toCharArray();
    Arrays.sort(chars);
    groups.computeIfAbsent(new String(chars), x -> new ArrayList<>()).add(str);
}
return new ArrayList<>(groups.values());
```
 
Without sorting: count into a **new** `int[26]` per word and use `Arrays.toString(count)` as the key. **Time** O(n · k).
 
## 5. Longest Common Prefix: Column
`i` = letter (across), `j` = word (down). **Time** O(n · m), m = shortest length.
 
```
f l o w
f l o w
f l i g   <- stop at i = 2, answer "fl"
```
 
```java
int minLen = Integer.MAX_VALUE;
for (String s : strs) minLen = Math.min(minLen, s.length());
 
StringBuilder sb = new StringBuilder();
for (int i = 0; i < minLen; i++) {
    char c = strs[0].charAt(i);
    for (int j = 1; j < strs.length; j++) {
        if (strs[j].charAt(i) != c) return sb.toString();
    }
    sb.append(c);
}
return sb.toString();
```
 
---
 
## My mistakes to watch
- Loop limits: test a match at the very end, and `k` larger than the array
- Using an index where the value is needed
- Declaring per-item state outside the loop
- Copying `j = i + 1` when the two loops walk different things
