# 1. Two Sum
![Two Sum](https://github.com/anwarseu/ProblemSolving/assets/16984558/aff6b300-b631-4381-9441-8e86d240a812)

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
![Valid Anagram](https://github.com/anwarseu/ProblemSolving/assets/16984558/e9dca2f9-7cff-4f99-ae88-db9ec785a615)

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

![53  Maximum Subarray](https://github.com/anwarseu/ProblemSolving/assets/16984558/3cda92dd-2f5c-4c9a-980d-40e0e2f092d2)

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
# 167. Two Sum II - Input array is sorted
![167. Two Sum II](https://github.com/anwarseu/ProblemSolving/assets/16984558/00310ef4-ca05-4f82-b207-b16bb9e0d46a)
```kotlin
/**
 * 167. Two Sum II - Input array is sorted
 */
fun twoSumII(nums: IntArray, target: Int): IntArray {
    var left = 0
    var right = nums.size - 1

    while (left < right) {
        val sum = nums[left] + nums[right]
        when {
            sum == target -> return intArrayOf(left + 1, right + 1) // Indices are 1-based
            sum < target -> left++
            else -> right--
        }
    }

    throw IllegalArgumentException("No two sum solution")
}
```
![]()