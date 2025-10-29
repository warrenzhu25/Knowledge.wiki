# LeetCode Python Templates - Interview Preparation Guide

## Table of Contents
1. [Array & String Patterns](#array--string-patterns)
2. [Two Pointers](#two-pointers)
3. [Sliding Window](#sliding-window)
4. [Binary Search](#binary-search)
5. [Tree Patterns](#tree-patterns)
6. [Graph Patterns](#graph-patterns)
7. [Dynamic Programming](#dynamic-programming)
8. [Backtracking](#backtracking)
9. [LinkedList Patterns](#linkedlist-patterns)
10. [Stack & Queue](#stack--queue)
11. [Heap Patterns](#heap-patterns)
12. [Bit Manipulation](#bit-manipulation)
13. [Monotonic Stack/Queue](#monotonic-stackqueue)
14. [Trie](#trie)
15. [Union Find](#union-find)

---

## Array & String Patterns

### 1. Prefix Sum

**Use when:** Need to quickly calculate sum of subarrays

```python
def prefix_sum_template(nums):
    """
    Build prefix sum array
    prefix[i] = sum of nums[0:i]
    Sum of nums[i:j] = prefix[j] - prefix[i]

    Time: O(n) build, O(1) query
    Space: O(n)
    """
    n = len(nums)
    prefix = [0] * (n + 1)  # prefix[0] = 0 for convenience

    # Build prefix sum
    for i in range(n):
        prefix[i + 1] = prefix[i] + nums[i]

    return prefix

def range_sum(prefix, left, right):
    """Get sum of nums[left:right+1]"""
    return prefix[right + 1] - prefix[left]

# Example: LeetCode 303 - Range Sum Query
class NumArray:
    def __init__(self, nums):
        self.prefix = [0]
        for num in nums:
            self.prefix.append(self.prefix[-1] + num)

    def sumRange(self, left, right):
        return self.prefix[right + 1] - self.prefix[left]

# Example usage
nums = [1, 2, 3, 4, 5]
obj = NumArray(nums)
print(obj.sumRange(1, 3))  # Sum of [2,3,4] = 9
```

### 2. Difference Array

**Use when:** Need multiple range updates efficiently

```python
def difference_array_template(n):
    """
    Difference array for range updates
    To add 'val' to nums[left:right+1], just:
    - diff[left] += val
    - diff[right+1] -= val

    Time: O(1) per update, O(n) to reconstruct
    Space: O(n)
    """
    diff = [0] * (n + 1)
    return diff

def range_update(diff, left, right, val):
    """Add val to range [left, right]"""
    diff[left] += val
    diff[right + 1] -= val

def reconstruct(diff):
    """Reconstruct original array from difference array"""
    n = len(diff) - 1
    nums = [0] * n
    nums[0] = diff[0]

    for i in range(1, n):
        nums[i] = nums[i - 1] + diff[i]

    return nums

# Example: LeetCode 1109 - Corporate Flight Bookings
def corpFlightBookings(bookings, n):
    diff = [0] * (n + 1)

    # Apply all updates
    for first, last, seats in bookings:
        diff[first - 1] += seats      # 1-indexed to 0-indexed
        diff[last] -= seats

    # Reconstruct
    answer = [0] * n
    answer[0] = diff[0]
    for i in range(1, n):
        answer[i] = answer[i - 1] + diff[i]

    return answer
```

---

## Two Pointers

### 1. Opposite Direction (left & right)

**Use when:** Array is sorted or need to check pairs

```python
def two_pointers_opposite(nums, target):
    """
    Two pointers moving from both ends
    Common for: pair sum, container with most water, trapping rain water

    Time: O(n)
    Space: O(1)
    """
    left, right = 0, len(nums) - 1
    result = []

    while left < right:
        current_sum = nums[left] + nums[right]

        if current_sum == target:
            result.append([nums[left], nums[right]])
            left += 1
            right -= 1
        elif current_sum < target:
            left += 1  # Need larger sum
        else:
            right -= 1  # Need smaller sum

    return result

# Example: LeetCode 167 - Two Sum II (sorted array)
def twoSum(numbers, target):
    left, right = 0, len(numbers) - 1

    while left < right:
        curr_sum = numbers[left] + numbers[right]

        if curr_sum == target:
            return [left + 1, right + 1]  # 1-indexed
        elif curr_sum < target:
            left += 1
        else:
            right -= 1

    return []

# Example: LeetCode 11 - Container With Most Water
def maxArea(height):
    left, right = 0, len(height) - 1
    max_area = 0

    while left < right:
        # Area = width * min_height
        width = right - left
        curr_area = width * min(height[left], height[right])
        max_area = max(max_area, curr_area)

        # Move pointer with smaller height
        if height[left] < height[right]:
            left += 1
        else:
            right -= 1

    return max_area
```

### 2. Same Direction (slow & fast)

**Use when:** In-place array modification, cycle detection

```python
def two_pointers_same_direction(nums):
    """
    Two pointers moving in same direction
    Common for: remove duplicates, move zeros, linked list cycle

    Time: O(n)
    Space: O(1)
    """
    slow = 0  # Position to write next valid element

    for fast in range(len(nums)):
        # Condition to keep element
        if is_valid(nums[fast]):
            nums[slow] = nums[fast]
            slow += 1

    return slow  # New length

# Example: LeetCode 27 - Remove Element
def removeElement(nums, val):
    slow = 0

    for fast in range(len(nums)):
        if nums[fast] != val:
            nums[slow] = nums[fast]
            slow += 1

    return slow

# Example: LeetCode 283 - Move Zeroes
def moveZeroes(nums):
    slow = 0  # Position for next non-zero

    # Move all non-zeros to front
    for fast in range(len(nums)):
        if nums[fast] != 0:
            nums[slow] = nums[fast]
            slow += 1

    # Fill rest with zeros
    for i in range(slow, len(nums)):
        nums[i] = 0

# Example: LeetCode 26 - Remove Duplicates from Sorted Array
def removeDuplicates(nums):
    if not nums:
        return 0

    slow = 1  # Position for next unique element

    for fast in range(1, len(nums)):
        if nums[fast] != nums[fast - 1]:
            nums[slow] = nums[fast]
            slow += 1

    return slow
```

### 3. Fast & Slow Pointers (Floyd's Cycle Detection)

**Use when:** Cycle detection, finding middle element

```python
def floyd_cycle_detection(head):
    """
    Floyd's Cycle Detection (Tortoise and Hare)
    Common for: linked list cycle, find duplicate number

    Time: O(n)
    Space: O(1)
    """
    if not head or not head.next:
        return None

    slow = fast = head

    # Phase 1: Detect cycle
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next

        if slow == fast:
            # Cycle detected
            break
    else:
        # No cycle
        return None

    # Phase 2: Find cycle start
    slow = head
    while slow != fast:
        slow = slow.next
        fast = fast.next

    return slow  # Cycle start

# Example: LeetCode 141 - Linked List Cycle
def hasCycle(head):
    if not head:
        return False

    slow = fast = head

    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next

        if slow == fast:
            return True

    return False

# Example: LeetCode 142 - Linked List Cycle II
def detectCycle(head):
    if not head or not head.next:
        return None

    slow = fast = head

    # Find meeting point
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
        if slow == fast:
            break
    else:
        return None

    # Find cycle start
    slow = head
    while slow != fast:
        slow = slow.next
        fast = fast.next

    return slow

# Example: LeetCode 287 - Find Duplicate Number
def findDuplicate(nums):
    """
    Treat array as linked list: nums[i] -> nums[nums[i]]
    Duplicate creates a cycle
    """
    slow = fast = nums[0]

    # Find meeting point
    while True:
        slow = nums[slow]
        fast = nums[nums[fast]]
        if slow == fast:
            break

    # Find entrance
    slow = nums[0]
    while slow != fast:
        slow = nums[slow]
        fast = nums[fast]

    return slow
```

---

## Sliding Window

### 1. Fixed-Size Window

**Use when:** Window size is fixed

```python
def fixed_window_template(nums, k):
    """
    Fixed-size sliding window
    Common for: max/min in window, average in window

    Time: O(n)
    Space: O(1)
    """
    if len(nums) < k:
        return []

    # Initialize first window
    window_sum = sum(nums[:k])
    result = [window_sum]

    # Slide window
    for i in range(k, len(nums)):
        # Remove left element, add right element
        window_sum = window_sum - nums[i - k] + nums[i]
        result.append(window_sum)

    return result

# Example: LeetCode 643 - Maximum Average Subarray I
def findMaxAverage(nums, k):
    window_sum = sum(nums[:k])
    max_sum = window_sum

    for i in range(k, len(nums)):
        window_sum = window_sum - nums[i - k] + nums[i]
        max_sum = max(max_sum, window_sum)

    return max_sum / k

# Example: LeetCode 1456 - Maximum Vowels in Substring
def maxVowels(s, k):
    vowels = set('aeiou')

    # Count vowels in first window
    count = sum(1 for c in s[:k] if c in vowels)
    max_count = count

    # Slide window
    for i in range(k, len(s)):
        # Remove left, add right
        if s[i - k] in vowels:
            count -= 1
        if s[i] in vowels:
            count += 1
        max_count = max(max_count, count)

    return max_count
```

### 2. Variable-Size Window

**Use when:** Find minimum/maximum window satisfying condition

```python
def variable_window_template(s, target):
    """
    Variable-size sliding window
    Common for: longest/shortest substring with condition

    Time: O(n)
    Space: O(k) where k is size of character set
    """
    from collections import defaultdict

    left = 0
    window = defaultdict(int)
    result = 0

    for right in range(len(s)):
        # Expand window: add s[right]
        window[s[right]] += 1

        # Shrink window while condition is met
        while window_is_valid(window, target):
            # Update result
            result = max(result, right - left + 1)

            # Shrink from left
            window[s[left]] -= 1
            if window[s[left]] == 0:
                del window[s[left]]
            left += 1

    return result

# Example: LeetCode 3 - Longest Substring Without Repeating Characters
def lengthOfLongestSubstring(s):
    char_set = set()
    left = 0
    max_len = 0

    for right in range(len(s)):
        # Shrink until no duplicates
        while s[right] in char_set:
            char_set.remove(s[left])
            left += 1

        char_set.add(s[right])
        max_len = max(max_len, right - left + 1)

    return max_len

# Example: LeetCode 76 - Minimum Window Substring
def minWindow(s, t):
    from collections import Counter

    if not s or not t:
        return ""

    need = Counter(t)
    window = {}
    left = 0
    valid = 0  # Count of satisfied characters

    # Result: (length, start, end)
    result = (float('inf'), 0, 0)

    for right in range(len(s)):
        c = s[right]
        window[c] = window.get(c, 0) + 1

        # Check if this character satisfies requirement
        if c in need and window[c] == need[c]:
            valid += 1

        # Try to shrink window
        while valid == len(need):
            # Update result
            if right - left + 1 < result[0]:
                result = (right - left + 1, left, right)

            # Shrink from left
            d = s[left]
            if d in need and window[d] == need[d]:
                valid -= 1
            window[d] -= 1
            left += 1

    return "" if result[0] == float('inf') else s[result[1]:result[2] + 1]

# Example: LeetCode 438 - Find All Anagrams
def findAnagrams(s, p):
    from collections import Counter

    if len(s) < len(p):
        return []

    need = Counter(p)
    window = {}
    left = 0
    valid = 0
    result = []

    for right in range(len(s)):
        c = s[right]
        window[c] = window.get(c, 0) + 1

        if c in need and window[c] == need[c]:
            valid += 1

        # Window size equals p length
        if right - left + 1 == len(p):
            if valid == len(need):
                result.append(left)

            # Shrink window
            d = s[left]
            if d in need and window[d] == need[d]:
                valid -= 1
            window[d] -= 1
            left += 1

    return result
```

---

## Binary Search

### 1. Basic Binary Search

**Use when:** Find exact value in sorted array

```python
def binary_search(nums, target):
    """
    Standard binary search
    Returns: index if found, -1 otherwise

    Time: O(log n)
    Space: O(1)
    """
    left, right = 0, len(nums) - 1

    while left <= right:
        mid = left + (right - left) // 2  # Avoid overflow

        if nums[mid] == target:
            return mid
        elif nums[mid] < target:
            left = mid + 1  # Search right half
        else:
            right = mid - 1  # Search left half

    return -1  # Not found

# Example: LeetCode 704 - Binary Search
def search(nums, target):
    left, right = 0, len(nums) - 1

    while left <= right:
        mid = left + (right - left) // 2

        if nums[mid] == target:
            return mid
        elif nums[mid] < target:
            left = mid + 1
        else:
            right = mid - 1

    return -1
```

### 2. Left Boundary Binary Search

**Use when:** Find first position where condition is true

```python
def binary_search_left_boundary(nums, target):
    """
    Find leftmost (first) position of target
    If not found, returns position where it should be inserted

    Time: O(log n)
    Space: O(1)
    """
    left, right = 0, len(nums)  # Note: right = len(nums)

    while left < right:
        mid = left + (right - left) // 2

        if nums[mid] < target:
            left = mid + 1
        else:
            # nums[mid] >= target
            right = mid  # Don't exclude mid

    return left  # Left is the insert position

# Example: LeetCode 35 - Search Insert Position
def searchInsert(nums, target):
    left, right = 0, len(nums)

    while left < right:
        mid = left + (right - left) // 2

        if nums[mid] < target:
            left = mid + 1
        else:
            right = mid

    return left

# Example: LeetCode 34 - Find First and Last Position
def searchRange(nums, target):
    def find_left():
        left, right = 0, len(nums)
        while left < right:
            mid = left + (right - left) // 2
            if nums[mid] < target:
                left = mid + 1
            else:
                right = mid
        return left

    def find_right():
        left, right = 0, len(nums)
        while left < right:
            mid = left + (right - left) // 2
            if nums[mid] <= target:  # Note: <=
                left = mid + 1
            else:
                right = mid
        return left - 1  # Right boundary is one position back

    if not nums:
        return [-1, -1]

    left_idx = find_left()

    # Check if target exists
    if left_idx >= len(nums) or nums[left_idx] != target:
        return [-1, -1]

    right_idx = find_right()

    return [left_idx, right_idx]
```

### 3. Binary Search on Answer

**Use when:** Search for optimal value in range

```python
def binary_search_on_answer(nums, target):
    """
    Binary search on answer space
    Common for: minimize/maximize problems with monotonic property

    Template:
    1. Define search space [left, right]
    2. Define feasibility function
    3. Binary search on answer

    Time: O(n * log(range))
    """
    def is_feasible(mid):
        """Check if 'mid' is a valid answer"""
        # Implementation depends on problem
        pass

    left, right = min_possible_answer, max_possible_answer
    result = left

    while left <= right:
        mid = left + (right - left) // 2

        if is_feasible(mid):
            result = mid  # Mid is feasible, try to optimize
            right = mid - 1  # Search for smaller (if minimizing)
            # left = mid + 1  # Search for larger (if maximizing)
        else:
            left = mid + 1  # Mid not feasible, need larger value

    return result

# Example: LeetCode 875 - Koko Eating Bananas
def minEatingSpeed(piles, h):
    """Find minimum eating speed to finish in h hours"""

    def can_finish(speed):
        """Check if can finish all piles with this speed"""
        hours = 0
        for pile in piles:
            hours += (pile + speed - 1) // speed  # Ceiling division
        return hours <= h

    left, right = 1, max(piles)

    while left <= right:
        mid = left + (right - left) // 2

        if can_finish(mid):
            right = mid - 1  # Try smaller speed
        else:
            left = mid + 1  # Need faster speed

    return left

# Example: LeetCode 1011 - Capacity To Ship Packages
def shipWithinDays(weights, days):
    """Find minimum ship capacity"""

    def can_ship(capacity):
        """Check if can ship all packages in 'days' with this capacity"""
        days_needed = 1
        current_load = 0

        for weight in weights:
            if current_load + weight > capacity:
                days_needed += 1
                current_load = weight
            else:
                current_load += weight

        return days_needed <= days

    left = max(weights)  # Must fit largest package
    right = sum(weights)  # Ship everything in one day

    while left <= right:
        mid = left + (right - left) // 2

        if can_ship(mid):
            right = mid - 1  # Try smaller capacity
        else:
            left = mid + 1

    return left

# Example: LeetCode 410 - Split Array Largest Sum
def splitArray(nums, k):
    """Minimize largest sum among k subarrays"""

    def can_split(max_sum):
        """Check if can split into k parts with max sum <= max_sum"""
        splits = 1
        current_sum = 0

        for num in nums:
            if current_sum + num > max_sum:
                splits += 1
                current_sum = num
            else:
                current_sum += num

        return splits <= k

    left = max(nums)  # Minimum possible max sum
    right = sum(nums)  # Maximum possible max sum

    while left <= right:
        mid = left + (right - left) // 2

        if can_split(mid):
            right = mid - 1  # Try smaller max sum
        else:
            left = mid + 1

    return left
```

---

## Tree Patterns

### 1. Tree DFS (Recursive)

**Use when:** Need to traverse entire tree, bottom-up or top-down

```python
class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right

def dfs_template(root):
    """
    DFS traversal template

    Time: O(n)
    Space: O(h) where h is height (recursion stack)
    """
    if not root:
        return base_case_value

    # Pre-order: process current before children
    # result = process(root.val)

    # Recursive calls
    left_result = dfs_template(root.left)
    right_result = dfs_template(root.right)

    # Post-order: process current after children
    result = combine(left_result, right_result)

    return result

# Example: LeetCode 104 - Maximum Depth of Binary Tree
def maxDepth(root):
    if not root:
        return 0

    left_depth = maxDepth(root.left)
    right_depth = maxDepth(root.right)

    return max(left_depth, right_depth) + 1

# Example: LeetCode 543 - Diameter of Binary Tree
def diameterOfBinaryTree(root):
    max_diameter = [0]  # Use list to modify in nested function

    def height(node):
        if not node:
            return 0

        left_height = height(node.left)
        right_height = height(node.right)

        # Update diameter (path through this node)
        max_diameter[0] = max(max_diameter[0], left_height + right_height)

        return max(left_height, right_height) + 1

    height(root)
    return max_diameter[0]

# Example: LeetCode 112 - Path Sum
def hasPathSum(root, targetSum):
    if not root:
        return False

    # Leaf node
    if not root.left and not root.right:
        return root.val == targetSum

    # Check both subtrees
    remaining = targetSum - root.val
    return hasPathSum(root.left, remaining) or hasPathSum(root.right, remaining)

# Example: LeetCode 226 - Invert Binary Tree
def invertTree(root):
    if not root:
        return None

    # Swap children
    root.left, root.right = root.right, root.left

    # Recursively invert subtrees
    invertTree(root.left)
    invertTree(root.right)

    return root
```

### 2. Tree BFS (Level Order)

**Use when:** Need to process tree level by level

```python
from collections import deque

def bfs_template(root):
    """
    BFS (level-order) traversal template

    Time: O(n)
    Space: O(w) where w is max width
    """
    if not root:
        return []

    result = []
    queue = deque([root])

    while queue:
        level_size = len(queue)
        level = []

        # Process current level
        for _ in range(level_size):
            node = queue.popleft()
            level.append(node.val)

            # Add children for next level
            if node.left:
                queue.append(node.left)
            if node.right:
                queue.append(node.right)

        result.append(level)

    return result

# Example: LeetCode 102 - Binary Tree Level Order Traversal
def levelOrder(root):
    if not root:
        return []

    result = []
    queue = deque([root])

    while queue:
        level_size = len(queue)
        level = []

        for _ in range(level_size):
            node = queue.popleft()
            level.append(node.val)

            if node.left:
                queue.append(node.left)
            if node.right:
                queue.append(node.right)

        result.append(level)

    return result

# Example: LeetCode 103 - Binary Tree Zigzag Level Order
def zigzagLevelOrder(root):
    if not root:
        return []

    result = []
    queue = deque([root])
    left_to_right = True

    while queue:
        level_size = len(queue)
        level = []

        for _ in range(level_size):
            node = queue.popleft()
            level.append(node.val)

            if node.left:
                queue.append(node.left)
            if node.right:
                queue.append(node.right)

        # Reverse if right to left
        if not left_to_right:
            level.reverse()

        result.append(level)
        left_to_right = not left_to_right

    return result

# Example: LeetCode 199 - Binary Tree Right Side View
def rightSideView(root):
    if not root:
        return []

    result = []
    queue = deque([root])

    while queue:
        level_size = len(queue)

        for i in range(level_size):
            node = queue.popleft()

            # Last node in level is rightmost
            if i == level_size - 1:
                result.append(node.val)

            if node.left:
                queue.append(node.left)
            if node.right:
                queue.append(node.right)

    return result
```

### 3. Tree Path Finding

**Use when:** Need to find/track paths in tree

```python
def path_template(root, target):
    """
    Find paths in tree
    Common for: root to leaf paths, path sum, all paths

    Time: O(n)
    Space: O(h) for recursion stack
    """
    def dfs(node, path, result):
        if not node:
            return

        # Add current node to path
        path.append(node.val)

        # Check if leaf and condition met
        if not node.left and not node.right:
            if meets_condition(path):
                result.append(path[:])  # Add copy of path

        # Explore children
        dfs(node.left, path, result)
        dfs(node.right, path, result)

        # Backtrack: remove current node
        path.pop()

    result = []
    dfs(root, [], result)
    return result

# Example: LeetCode 257 - Binary Tree Paths
def binaryTreePaths(root):
    def dfs(node, path, result):
        if not node:
            return

        path.append(str(node.val))

        # Leaf node
        if not node.left and not node.right:
            result.append("->".join(path))
        else:
            dfs(node.left, path, result)
            dfs(node.right, path, result)

        path.pop()

    result = []
    dfs(root, [], result)
    return result

# Example: LeetCode 113 - Path Sum II
def pathSum(root, targetSum):
    def dfs(node, path, current_sum, result):
        if not node:
            return

        path.append(node.val)
        current_sum += node.val

        # Leaf node with target sum
        if not node.left and not node.right and current_sum == targetSum:
            result.append(path[:])

        dfs(node.left, path, current_sum, result)
        dfs(node.right, path, current_sum, result)

        path.pop()

    result = []
    dfs(root, [], 0, result)
    return result
```

---

## Graph Patterns

### 1. Graph DFS

**Use when:** Explore all paths, detect cycles, topological sort

```python
def graph_dfs_template(graph, start):
    """
    Graph DFS template

    graph: adjacency list {node: [neighbors]}

    Time: O(V + E)
    Space: O(V)
    """
    visited = set()
    result = []

    def dfs(node):
        if node in visited:
            return

        visited.add(node)
        result.append(node)

        # Visit neighbors
        for neighbor in graph.get(node, []):
            dfs(neighbor)

    dfs(start)
    return result

# Example: LeetCode 200 - Number of Islands
def numIslands(grid):
    if not grid:
        return 0

    rows, cols = len(grid), len(grid[0])
    visited = set()
    count = 0

    def dfs(r, c):
        # Boundary check
        if (r < 0 or r >= rows or c < 0 or c >= cols or
            (r, c) in visited or grid[r][c] == '0'):
            return

        visited.add((r, c))

        # Visit 4 directions
        dfs(r + 1, c)
        dfs(r - 1, c)
        dfs(r, c + 1)
        dfs(r, c - 1)

    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == '1' and (r, c) not in visited:
                dfs(r, c)
                count += 1

    return count

# Example: LeetCode 207 - Course Schedule (Cycle Detection)
def canFinish(numCourses, prerequisites):
    # Build adjacency list
    graph = {i: [] for i in range(numCourses)}
    for course, prereq in prerequisites:
        graph[prereq].append(course)

    # 0 = unvisited, 1 = visiting, 2 = visited
    state = [0] * numCourses

    def has_cycle(node):
        if state[node] == 1:  # Currently visiting - cycle!
            return True
        if state[node] == 2:  # Already visited
            return False

        state[node] = 1  # Mark as visiting

        # Check neighbors
        for neighbor in graph[node]:
            if has_cycle(neighbor):
                return True

        state[node] = 2  # Mark as visited
        return False

    # Check all courses
    for i in range(numCourses):
        if has_cycle(i):
            return False

    return True
```

### 2. Graph BFS

**Use when:** Shortest path in unweighted graph, level-wise exploration

```python
from collections import deque

def graph_bfs_template(graph, start):
    """
    Graph BFS template

    Time: O(V + E)
    Space: O(V)
    """
    visited = {start}
    queue = deque([start])
    result = []

    while queue:
        node = queue.popleft()
        result.append(node)

        # Visit neighbors
        for neighbor in graph.get(node, []):
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append(neighbor)

    return result

# Example: LeetCode 994 - Rotting Oranges
def orangesRotting(grid):
    rows, cols = len(grid), len(grid[0])
    queue = deque()
    fresh = 0

    # Find all rotten oranges and count fresh
    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == 2:
                queue.append((r, c, 0))  # (row, col, time)
            elif grid[r][c] == 1:
                fresh += 1

    minutes = 0
    directions = [(0, 1), (0, -1), (1, 0), (-1, 0)]

    while queue:
        r, c, minutes = queue.popleft()

        # Try all 4 directions
        for dr, dc in directions:
            nr, nc = r + dr, c + dc

            # If valid and fresh, make it rotten
            if (0 <= nr < rows and 0 <= nc < cols and
                grid[nr][nc] == 1):
                grid[nr][nc] = 2
                fresh -= 1
                queue.append((nr, nc, minutes + 1))

    return minutes if fresh == 0 else -1

# Example: LeetCode 127 - Word Ladder
def ladderLength(beginWord, endWord, wordList):
    if endWord not in wordList:
        return 0

    wordSet = set(wordList)
    queue = deque([(beginWord, 1)])  # (word, level)
    visited = {beginWord}

    while queue:
        word, level = queue.popleft()

        if word == endWord:
            return level

        # Try changing each character
        for i in range(len(word)):
            for c in 'abcdefghijklmnopqrstuvwxyz':
                next_word = word[:i] + c + word[i+1:]

                if next_word in wordSet and next_word not in visited:
                    visited.add(next_word)
                    queue.append((next_word, level + 1))

    return 0
```

---

## Dynamic Programming

### 1. 1D DP

**Use when:** State depends on previous states in sequence

```python
def dp_1d_template(nums):
    """
    1D DP template

    dp[i] = optimal solution for nums[0:i+1]

    Time: O(n)
    Space: O(n), can optimize to O(1)
    """
    n = len(nums)
    if n == 0:
        return 0

    # Initialize DP table
    dp = [0] * n
    dp[0] = base_case

    # Fill DP table
    for i in range(1, n):
        dp[i] = transition_function(dp, i)

    return dp[n - 1]

# Example: LeetCode 70 - Climbing Stairs
def climbStairs(n):
    if n <= 2:
        return n

    # dp[i] = ways to reach step i
    dp = [0] * (n + 1)
    dp[1] = 1
    dp[2] = 2

    for i in range(3, n + 1):
        dp[i] = dp[i - 1] + dp[i - 2]

    return dp[n]

# Space-optimized version
def climbStairs_optimized(n):
    if n <= 2:
        return n

    prev2, prev1 = 1, 2

    for i in range(3, n + 1):
        curr = prev1 + prev2
        prev2 = prev1
        prev1 = curr

    return prev1

# Example: LeetCode 198 - House Robber
def rob(nums):
    if not nums:
        return 0
    if len(nums) == 1:
        return nums[0]

    # dp[i] = max money from nums[0:i+1]
    dp = [0] * len(nums)
    dp[0] = nums[0]
    dp[1] = max(nums[0], nums[1])

    for i in range(2, len(nums)):
        # Rob current + i-2, or skip current
        dp[i] = max(dp[i - 1], dp[i - 2] + nums[i])

    return dp[-1]

# Example: LeetCode 300 - Longest Increasing Subsequence
def lengthOfLIS(nums):
    if not nums:
        return 0

    # dp[i] = length of LIS ending at i
    dp = [1] * len(nums)

    for i in range(1, len(nums)):
        for j in range(i):
            if nums[j] < nums[i]:
                dp[i] = max(dp[i], dp[j] + 1)

    return max(dp)
```

### 2. 2D DP

**Use when:** State depends on two dimensions (i, j)

```python
def dp_2d_template(s1, s2):
    """
    2D DP template

    dp[i][j] = optimal solution for s1[0:i] and s2[0:j]

    Time: O(m * n)
    Space: O(m * n)
    """
    m, n = len(s1), len(s2)

    # Initialize DP table
    dp = [[0] * (n + 1) for _ in range(m + 1)]

    # Base cases
    for i in range(m + 1):
        dp[i][0] = base_case_i
    for j in range(n + 1):
        dp[0][j] = base_case_j

    # Fill DP table
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if condition:
                dp[i][j] = case1
            else:
                dp[i][j] = case2

    return dp[m][n]

# Example: LeetCode 1143 - Longest Common Subsequence
def longestCommonSubsequence(text1, text2):
    m, n = len(text1), len(text2)
    dp = [[0] * (n + 1) for _ in range(m + 1)]

    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if text1[i - 1] == text2[j - 1]:
                # Characters match: extend LCS
                dp[i][j] = dp[i - 1][j - 1] + 1
            else:
                # Take max of excluding one character
                dp[i][j] = max(dp[i - 1][j], dp[i][j - 1])

    return dp[m][n]

# Example: LeetCode 72 - Edit Distance
def minDistance(word1, word2):
    m, n = len(word1), len(word2)
    dp = [[0] * (n + 1) for _ in range(m + 1)]

    # Base cases
    for i in range(m + 1):
        dp[i][0] = i  # Delete all characters
    for j in range(n + 1):
        dp[0][j] = j  # Insert all characters

    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if word1[i - 1] == word2[j - 1]:
                # No operation needed
                dp[i][j] = dp[i - 1][j - 1]
            else:
                # Min of: insert, delete, replace
                dp[i][j] = min(
                    dp[i][j - 1] + 1,     # Insert
                    dp[i - 1][j] + 1,     # Delete
                    dp[i - 1][j - 1] + 1  # Replace
                )

    return dp[m][n]

# Example: LeetCode 62 - Unique Paths
def uniquePaths(m, n):
    dp = [[1] * n for _ in range(m)]

    for i in range(1, m):
        for j in range(1, n):
            # Can come from top or left
            dp[i][j] = dp[i - 1][j] + dp[i][j - 1]

    return dp[m - 1][n - 1]
```

### 3. Knapsack DP

**Use when:** Select items with constraints (capacity, weight)

```python
def knapsack_01_template(weights, values, capacity):
    """
    0/1 Knapsack: each item can be taken at most once

    dp[i][w] = max value using items 0..i with capacity w

    Time: O(n * capacity)
    Space: O(n * capacity), can optimize to O(capacity)
    """
    n = len(weights)
    dp = [[0] * (capacity + 1) for _ in range(n + 1)]

    for i in range(1, n + 1):
        for w in range(capacity + 1):
            # Don't take item i-1
            dp[i][w] = dp[i - 1][w]

            # Take item i-1 if possible
            if weights[i - 1] <= w:
                dp[i][w] = max(
                    dp[i][w],
                    dp[i - 1][w - weights[i - 1]] + values[i - 1]
                )

    return dp[n][capacity]

# Space-optimized version
def knapsack_01_optimized(weights, values, capacity):
    dp = [0] * (capacity + 1)

    for i in range(len(weights)):
        # Iterate backwards to avoid using updated values
        for w in range(capacity, weights[i] - 1, -1):
            dp[w] = max(dp[w], dp[w - weights[i]] + values[i])

    return dp[capacity]

# Example: LeetCode 416 - Partition Equal Subset Sum
def canPartition(nums):
    total = sum(nums)

    # If odd sum, can't partition equally
    if total % 2:
        return False

    target = total // 2

    # Can we make sum = target?
    dp = [False] * (target + 1)
    dp[0] = True  # Empty subset has sum 0

    for num in nums:
        # Iterate backwards
        for s in range(target, num - 1, -1):
            dp[s] = dp[s] or dp[s - num]

    return dp[target]

# Example: LeetCode 322 - Coin Change
def coinChange(coins, amount):
    # dp[i] = min coins to make amount i
    dp = [float('inf')] * (amount + 1)
    dp[0] = 0

    for i in range(1, amount + 1):
        for coin in coins:
            if coin <= i:
                dp[i] = min(dp[i], dp[i - coin] + 1)

    return dp[amount] if dp[amount] != float('inf') else -1
```

---

## Backtracking

### 1. Combinations

**Use when:** Find all ways to select k items from n

```python
def backtrack_combinations(n, k):
    """
    Generate all combinations

    Time: O(C(n,k) * k)
    Space: O(k) for recursion depth
    """
    def backtrack(start, path):
        # Base case: combination complete
        if len(path) == k:
            result.append(path[:])
            return

        # Try all choices from start to n
        for i in range(start, n + 1):
            # Make choice
            path.append(i)

            # Recurse with next start
            backtrack(i + 1, path)

            # Undo choice
            path.pop()

    result = []
    backtrack(1, [])
    return result

# Example: LeetCode 77 - Combinations
def combine(n, k):
    def backtrack(start, path):
        if len(path) == k:
            result.append(path[:])
            return

        for i in range(start, n + 1):
            path.append(i)
            backtrack(i + 1, path)
            path.pop()

    result = []
    backtrack(1, [])
    return result

# Example: LeetCode 39 - Combination Sum (with repetition)
def combinationSum(candidates, target):
    def backtrack(start, path, current_sum):
        if current_sum == target:
            result.append(path[:])
            return
        if current_sum > target:
            return

        for i in range(start, len(candidates)):
            path.append(candidates[i])
            # Can reuse same element: start at i
            backtrack(i, path, current_sum + candidates[i])
            path.pop()

    result = []
    backtrack(0, [], 0)
    return result
```

### 2. Permutations

**Use when:** Find all orderings of elements

```python
def backtrack_permutations(nums):
    """
    Generate all permutations

    Time: O(n! * n)
    Space: O(n)
    """
    def backtrack(path, used):
        # Base case: permutation complete
        if len(path) == len(nums):
            result.append(path[:])
            return

        # Try each number
        for i in range(len(nums)):
            # Skip if already used
            if used[i]:
                continue

            # Make choice
            path.append(nums[i])
            used[i] = True

            # Recurse
            backtrack(path, used)

            # Undo choice
            path.pop()
            used[i] = False

    result = []
    used = [False] * len(nums)
    backtrack([], used)
    return result

# Example: LeetCode 46 - Permutations
def permute(nums):
    def backtrack(path, used):
        if len(path) == len(nums):
            result.append(path[:])
            return

        for i in range(len(nums)):
            if used[i]:
                continue

            path.append(nums[i])
            used[i] = True
            backtrack(path, used)
            path.pop()
            used[i] = False

    result = []
    backtrack([], [False] * len(nums))
    return result

# Example: LeetCode 47 - Permutations II (with duplicates)
def permuteUnique(nums):
    def backtrack(path, used):
        if len(path) == len(nums):
            result.append(path[:])
            return

        for i in range(len(nums)):
            if used[i]:
                continue

            # Skip duplicates: if same as previous and previous not used
            if i > 0 and nums[i] == nums[i - 1] and not used[i - 1]:
                continue

            path.append(nums[i])
            used[i] = True
            backtrack(path, used)
            path.pop()
            used[i] = False

    nums.sort()  # Sort to group duplicates
    result = []
    backtrack([], [False] * len(nums))
    return result
```

### 3. Subsets

**Use when:** Find all possible subsets (power set)

```python
def backtrack_subsets(nums):
    """
    Generate all subsets (power set)

    Time: O(2^n * n)
    Space: O(n)
    """
    def backtrack(start, path):
        # Every path is a valid subset
        result.append(path[:])

        # Try adding each remaining element
        for i in range(start, len(nums)):
            # Make choice
            path.append(nums[i])

            # Recurse with next elements
            backtrack(i + 1, path)

            # Undo choice
            path.pop()

    result = []
    backtrack(0, [])
    return result

# Example: LeetCode 78 - Subsets
def subsets(nums):
    def backtrack(start, path):
        result.append(path[:])

        for i in range(start, len(nums)):
            path.append(nums[i])
            backtrack(i + 1, path)
            path.pop()

    result = []
    backtrack(0, [])
    return result

# Example: LeetCode 90 - Subsets II (with duplicates)
def subsetsWithDup(nums):
    def backtrack(start, path):
        result.append(path[:])

        for i in range(start, len(nums)):
            # Skip duplicates
            if i > start and nums[i] == nums[i - 1]:
                continue

            path.append(nums[i])
            backtrack(i + 1, path)
            path.pop()

    nums.sort()
    result = []
    backtrack(0, [])
    return result
```

### 4. N-Queens

**Use when:** Place items with conflict constraints

```python
# Example: LeetCode 51 - N-Queens
def solveNQueens(n):
    def backtrack(row, path):
        if row == n:
            # Convert to board format
            board = [''.join(r) for r in path]
            result.append(board)
            return

        for col in range(n):
            if col in cols or (row - col) in diag1 or (row + col) in diag2:
                continue

            # Make choice
            path[row][col] = 'Q'
            cols.add(col)
            diag1.add(row - col)
            diag2.add(row + col)

            # Recurse to next row
            backtrack(row + 1, path)

            # Undo choice
            path[row][col] = '.'
            cols.remove(col)
            diag1.remove(row - col)
            diag2.remove(row + col)

    result = []
    cols = set()  # Columns with queens
    diag1 = set()  # Diagonals (row - col)
    diag2 = set()  # Diagonals (row + col)

    path = [['.'] * n for _ in range(n)]
    backtrack(0, path)

    return result
```

---

## LinkedList Patterns

### 1. Dummy Head

**Use when:** Need to modify list head or handle edge cases

```python
class ListNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next

def dummy_head_template(head):
    """
    Use dummy head to simplify edge cases

    Time: O(n)
    Space: O(1)
    """
    dummy = ListNode(0)
    dummy.next = head

    # Process list
    curr = dummy
    while curr.next:
        # Modify list
        curr = curr.next

    return dummy.next

# Example: LeetCode 203 - Remove Linked List Elements
def removeElements(head, val):
    dummy = ListNode(0)
    dummy.next = head

    curr = dummy
    while curr.next:
        if curr.next.val == val:
            curr.next = curr.next.next
        else:
            curr = curr.next

    return dummy.next

# Example: LeetCode 21 - Merge Two Sorted Lists
def mergeTwoLists(l1, l2):
    dummy = ListNode(0)
    curr = dummy

    while l1 and l2:
        if l1.val <= l2.val:
            curr.next = l1
            l1 = l1.next
        else:
            curr.next = l2
            l2 = l2.next
        curr = curr.next

    # Attach remaining
    curr.next = l1 if l1 else l2

    return dummy.next
```

### 2. Reverse LinkedList

**Use when:** Need to reverse list or part of list

```python
def reverse_template(head):
    """
    Reverse linked list iteratively

    Time: O(n)
    Space: O(1)
    """
    prev = None
    curr = head

    while curr:
        # Save next
        next_node = curr.next

        # Reverse pointer
        curr.next = prev

        # Move forward
        prev = curr
        curr = next_node

    return prev  # New head

# Example: LeetCode 206 - Reverse Linked List
def reverseList(head):
    prev = None
    curr = head

    while curr:
        next_node = curr.next
        curr.next = prev
        prev = curr
        curr = next_node

    return prev

# Example: LeetCode 92 - Reverse Linked List II
def reverseBetween(head, left, right):
    if not head or left == right:
        return head

    dummy = ListNode(0)
    dummy.next = head

    # Move to node before left
    prev = dummy
    for _ in range(left - 1):
        prev = prev.next

    # Reverse from left to right
    curr = prev.next
    for _ in range(right - left):
        next_node = curr.next
        curr.next = next_node.next
        next_node.next = prev.next
        prev.next = next_node

    return dummy.next
```

---

## Stack & Queue

### 1. Monotonic Stack

**Use when:** Next greater/smaller element

```python
def monotonic_stack_template(nums):
    """
    Monotonic stack for next greater/smaller element

    Time: O(n)
    Space: O(n)
    """
    n = len(nums)
    result = [-1] * n
    stack = []  # Stores indices

    for i in range(n):
        # Maintain decreasing stack for next greater
        while stack and nums[stack[-1]] < nums[i]:
            idx = stack.pop()
            result[idx] = nums[i]

        stack.append(i)

    return result

# Example: LeetCode 496 - Next Greater Element I
def nextGreaterElement(nums1, nums2):
    # Find next greater for all nums2
    next_greater = {}
    stack = []

    for num in nums2:
        while stack and stack[-1] < num:
            next_greater[stack.pop()] = num
        stack.append(num)

    # Map nums1 to next greater
    return [next_greater.get(num, -1) for num in nums1]

# Example: LeetCode 739 - Daily Temperatures
def dailyTemperatures(temperatures):
    n = len(temperatures)
    answer = [0] * n
    stack = []  # Stores indices

    for i in range(n):
        while stack and temperatures[stack[-1]] < temperatures[i]:
            prev_idx = stack.pop()
            answer[prev_idx] = i - prev_idx
        stack.append(i)

    return answer

# Example: LeetCode 42 - Trapping Rain Water
def trap(height):
    if not height:
        return 0

    water = 0
    stack = []  # Indices of bars

    for i in range(len(height)):
        while stack and height[stack[-1]] < height[i]:
            top = stack.pop()

            if not stack:
                break

            # Distance between bars
            distance = i - stack[-1] - 1
            # Height of water
            bounded_height = min(height[i], height[stack[-1]]) - height[top]
            water += distance * bounded_height

        stack.append(i)

    return water
```

---

## Heap Patterns

### 1. Top K Elements

**Use when:** Find k largest/smallest elements

```python
import heapq

def top_k_template(nums, k):
    """
    Find top k elements using heap

    Time: O(n log k)
    Space: O(k)
    """
    # Min heap of size k for top k largest
    heap = []

    for num in nums:
        heapq.heappush(heap, num)

        # Keep heap size = k
        if len(heap) > k:
            heapq.heappop(heap)

    return heap

# Example: LeetCode 215 - Kth Largest Element
def findKthLargest(nums, k):
    # Min heap of size k
    heap = []

    for num in nums:
        heapq.heappush(heap, num)
        if len(heap) > k:
            heapq.heappop(heap)

    return heap[0]  # Smallest in heap is kth largest

# Example: LeetCode 347 - Top K Frequent Elements
def topKFrequent(nums, k):
    from collections import Counter

    count = Counter(nums)

    # Min heap of (frequency, num)
    heap = []
    for num, freq in count.items():
        heapq.heappush(heap, (freq, num))
        if len(heap) > k:
            heapq.heappop(heap)

    return [num for freq, num in heap]

# Example: LeetCode 973 - K Closest Points
def kClosest(points, k):
    # Max heap of (-distance, point)
    heap = []

    for x, y in points:
        dist = -(x*x + y*y)  # Negative for max heap
        heapq.heappush(heap, (dist, [x, y]))

        if len(heap) > k:
            heapq.heappop(heap)

    return [point for dist, point in heap]
```

### 2. Merge K Sorted

**Use when:** Merge multiple sorted sequences

```python
def merge_k_sorted(lists):
    """
    Merge k sorted lists using heap

    Time: O(N log k) where N = total elements
    Space: O(k)
    """
    import heapq

    heap = []
    result = []

    # Add first element from each list
    for i, lst in enumerate(lists):
        if lst:
            heapq.heappush(heap, (lst[0], i, 0))  # (val, list_idx, elem_idx)

    while heap:
        val, list_idx, elem_idx = heapq.heappop(heap)
        result.append(val)

        # Add next element from same list
        if elem_idx + 1 < len(lists[list_idx]):
            next_val = lists[list_idx][elem_idx + 1]
            heapq.heappush(heap, (next_val, list_idx, elem_idx + 1))

    return result

# Example: LeetCode 23 - Merge k Sorted Lists
def mergeKLists(lists):
    import heapq

    heap = []

    # Add first node from each list
    for i, node in enumerate(lists):
        if node:
            heapq.heappush(heap, (node.val, i, node))

    dummy = ListNode(0)
    curr = dummy

    while heap:
        val, i, node = heapq.heappop(heap)
        curr.next = node
        curr = curr.next

        # Add next node from same list
        if node.next:
            heapq.heappush(heap, (node.next.val, i, node.next))

    return dummy.next
```

---

This template guide covers the most common LeetCode patterns. Practice applying these templates to similar problems to build muscle memory for interviews!
