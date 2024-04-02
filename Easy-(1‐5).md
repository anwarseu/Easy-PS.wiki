# 1. Two Sum

![Two Sum](https://github.com/anwarseu/ProblemSolving/assets/16984558/715f5b2e-054c-46ac-bffa-a40dd2726f42)

```kotlin
/**
 * 1. Two Sum - Input array is not sorted
 */
fun twoSum(nums: IntArray, target: Int): IntArray {
    val map = HashMap<Int, Int>()

    for (i in nums.indices) {
        val complement = target - nums[i]
        if (map.containsKey(complement)) {
            return intArrayOf(map[complement]!!, i)
        }
        map[nums[i]] = i
    }

    throw IllegalArgumentException("No two sum solution")
}
```
# 242. Valid Anagram
![Valid Anagram](https://github.com/anwarseu/ProblemSolving/assets/16984558/c071901a-007a-4778-aca4-9f7398079c80)

```kotlin
/**
 * 242. Valid Anagram
 */
fun isAnagram(s: String, t: String): Boolean {
    // If lengths are not equal, they can't be anagrams
    if (s.length != t.length) return false

    val charArrayS = s.lowercase().toCharArray().sortedArray()
    val charArrayT = t.lowercase().toCharArray().sortedArray()

    return charArrayS.contentEquals(charArrayT)
}
```
# 53. Maximum Subarray
<img width="839" alt="53  Maximum Subarray" src="https://github.com/anwarseu/ProblemSolving/assets/16984558/8ece06b7-6def-43c8-8c29-2b4670f27f50">
```kotlin
/**
 * 53. Maximum Subarray
 */
fun maxSubArray(nums: IntArray): Int {
    if (nums.isEmpty()) return 0

    var maxEndingHere = nums[0]
    var maxSoFar = nums[0]

    for (i in 1..<nums.size) {
        maxEndingHere = maxOf(nums[i], maxEndingHere + nums[i])
        maxSoFar = maxOf(maxSoFar, maxEndingHere)
    }

    return maxSoFar
}
```

