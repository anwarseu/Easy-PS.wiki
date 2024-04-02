# 21. Merge Two Sorted Lists
![21. Merge Two Sorted Lists](https://github.com/anwarseu/ProblemSolving/assets/16984558/00793529-c0f0-4c0e-b71c-6ba704c2bc03)
```kotlin
/**
 * 21. Merge Two Sorted Lists
 */
fun mergeTwoLists(l1: ListNode?, l2: ListNode?): ListNode? {
    val dummy = ListNode(0)
    var current = dummy
    var p1 = l1
    var p2 = l2

    while (p1 != null && p2 != null) {
        if (p1.`val` < p2.`val`) {
            current.next = p1
            p1 = p1.next
        } else {
            current.next = p2
            p2 = p2.next
        }
        current = current.next!!
    }

    if (p1 != null) current.next = p1
    if (p2 != null) current.next = p2

    return dummy.next
}
```
# 121. Best Time to Buy and Sell Stock
![121. Best Time to Buy and Sell Stock](https://github.com/anwarseu/ProblemSolving/assets/16984558/0145a676-32ee-410e-b721-65e491f70316)
```kotlin
/**
 * 121. Best Time to Buy and Sell Stock
 */
fun maxProfit(prices: IntArray): Int {
    var left = 0
    var right = 1 // Pointer for buying
    var maxProfit = 0 // Pointer for selling

    while (right < prices.size) {
        if (prices[left] < prices[right]){
            maxProfit = maxOf(maxProfit, prices[right] - prices[left])
        }else{
            left++
        }
        right++
    }

    return maxProfit
}
```
# 88. Merge Sorted Array
![88. Merge Sorted Array](https://github.com/anwarseu/ProblemSolving/assets/16984558/627f37c6-52c8-4056-9570-0cceedb2860d)
```kotlin
/**
 * 88. Merge Sorted Array
 */
fun mergeSortedArrays(nums1: IntArray, nums2: IntArray): IntArray {
    val mergedArray = IntArray(nums1.size + nums2.size)
    var i = 0 // Pointer for nums1
    var j = 0 // Pointer for nums2
    var k = 0 // Pointer for mergedArray

    // Merge the two arrays
    while (i < nums1.size && j < nums2.size) {
        if (nums1[i] < nums2[j]) {
            mergedArray[k++] = nums1[i++]
        } else {
            mergedArray[k++] = nums2[j++]
        }
    }

    // If there are remaining elements in nums1 or nums2, append them to the merged array
    while (i < nums1.size) {
        mergedArray[k++] = nums1[i++]
    }

    while (j < nums2.size) {
        mergedArray[k++] = nums2[j++]
    }

    return mergedArray
}
```
# 70. Climbing Stairs
![70. Climbing Stairs](https://github.com/anwarseu/ProblemSolving/assets/16984558/6b9e2922-3be2-406e-8f99-033566edba4f)
```kotlin
/**
 * 70. Climbing Stairs
 */
fun climbStairs(n: Int): Int {
    if (n <= 1) return 1 // Base cases: 0 or 1 step

    val dp = IntArray(n + 1)
    dp[0] = 1
    dp[1] = 1

    for (i in 2..n) {
        // Number of ways to reach step i = Number of ways to reach step (i - 1) + Number of ways to reach step (i - 2)
        dp[i] = dp[i - 1] + dp[i - 2]
    }

    return dp[n]
}
```
# 206. Reverse Linkedlist
![206. Reverse Linkedlist](https://github.com/anwarseu/ProblemSolving/assets/16984558/a18dde41-7142-4ca8-b882-b862f110e64e)
```kotlin
/**
 * 206. Reverse Linkedlist
 */
fun reverseList(head: ListNode?): ListNode? {
    var prev: ListNode? = null
    var current = head

    while (current != null) {
        val nextNode = current.next
        current.next = prev
        prev = current
        current = nextNode
    }

    return prev
}
```
# All Five Solution's Test Case in Main Method
```kotlin
fun main() {
    //Merge two sorted list
    val list1 = ListNode(1)
    list1.next = ListNode(2)
    list1.next!!.next = ListNode(4)

    val list2 = ListNode(1)
    list2.next = ListNode(3)
    list2.next!!.next = ListNode(4)

    val mergedList = mergeTwoLists(list1, list2)
    println("Merged list:")
    printLinkedListV1(mergedList)
    //Output: Merged list:1 -> 1 -> 2 -> 3 -> 4 -> 4 -> null
   

    //Best Time to Buy and Sell Stock
    val prices = intArrayOf(7, 1, 5, 3, 6, 4)
    val maxProfit = maxProfit(prices)
    println("Maximum profit: $maxProfit")
    //Output: Maximum profit: 5
    

    //Merge Sorted Array
    val nums1 = intArrayOf(1, 3, 5, 7, 9)
    val nums2 = intArrayOf(2, 4, 6, 8, 10)
    val mergedArray = mergeSortedArrays(nums1, nums2)
    println("Merged Array: ${mergedArray.joinToString()}")
    //Output: Merged Array: 1, 2, 3, 4, 5, 6, 7, 8, 9, 10
    

    //Climbing Stairs
    val n = 5
    val ways = climbStairs(n)
    println("Number of distinct ways to climb $n stairs: $ways")
    //Output: Number of distinct ways to climb 5 stairs: 8
    

    //Reverse Linklist
    val head = ListNode(1).apply {
        next = ListNode(2).apply {
            next = ListNode(3).apply {
                next = ListNode(4).apply {
                    next = ListNode(5)
                }
            }
        }
    }

    println("Original List:")
    printLinkedListV1(head)
    //Output: Original List: 1 -> 2 -> 3 -> 4 -> 5 -> null
    
    val reversedHead = reverseList(head)
    println("Reversed List:")
    printLinkedListV1(reversedHead)
    //Output: Reversed List: 5 -> 4 -> 3 -> 2 -> 1 -> null
}
```