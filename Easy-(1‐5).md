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
# 198. House Robber
![198. House Robber](https://github.com/anwarseu/ProblemSolving/assets/16984558/9a902a63-9dc2-4c3a-9101-36c4d448fcf0)

```kotlin 
/**
 * 198. House Robber
 */
fun robberHouse(nums: IntArray): Int {
    if (nums.isEmpty()) return 0
    if (nums.size == 1) return nums[0]

    val dp = IntArray(nums.size)
    dp[0] = nums[0]
    dp[1] = maxOf(nums[0], nums[1])

    for (i in 2..<nums.size) {
        // At each house, decide whether to rob it or not
        // If we rob the current house, the maximum amount will be the current house's value plus the amount robbed from two houses before
        // If we don't rob the current house, the maximum amount will be the maximum amount robbed from the previous house
        dp[i] = maxOf(dp[i - 1], dp[i - 2] + nums[i])
    }

    return dp[nums.size - 1]
}
```
# All Five Solution's Test Case in Main Method
```kotlin
fun main() {
    //Two Sum
    val nums1 = intArrayOf(2, 7, 11, 15)
    val target = 9
    val result = twoSum(nums1, target)
    println("Indices of the two numbers that add up to $target: ${result.joinToString()}")
    //Output: Indices of the two numbers that add up to 9: 0, 1
    
    
    //Valid Anagram
    val s1 = "anagram"
    val t1 = "nagaram"
    println("Are '$s1' and '$t1' valid anagrams? ${isAnagram(s1, t1)}")
    //Output: Are 'anagram' and 'nagaram' valid anagrams? true
    

    val s2 = "rat"
    val t2 = "car"
    println("Are '$s2' and '$t2' valid anagrams? ${isAnagram(s2, t2)}")
    //Output: Are 'rat' and 'car' valid anagrams? false

    
    //Maximum Subarray
    val nums2 = intArrayOf(-2, 1, -3, 4, -1, 2, 1, -5, 4)
    val maxSum = maxSubArray(nums2)
    println("Maximum sum of contiguous subarray: $maxSum")
    //Output: Maximum sum of contiguous subarray: 6
    

    //Two Sum - Input array is sorted
    val nums3 = intArrayOf(2, 7, 11, 15)
    val target1 = 9
    val result1 = twoSumII(nums3, target1)
    println("Indices of the two numbers that add up to $target1: ${result1.joinToString()}")
    //Output: Indices of the two numbers that add up to 9: 1, 2
    

    //House Robber
    val nums = intArrayOf(2, 7, 9, 3, 1)
    val maxAmount = robberHouse(nums)
    println("Maximum amount that can be robbed: $maxAmount")
    //Output: Maximum amount that can be robbed: 12
}
```