# QuickSelect

## Top K 问题

Top-k 问题是寻找未排序数组中第 k 大/小的元素。有三种标准解决方案：

1. 排序 sort：$O(n\log n)$
2. 使用 heap
3. quick-select

首先排序需要 $O(n^2)$ 或 $O(n\log n)$ 的时间复杂度，取决于采用的排序算法。使用 heap 或 quick-select 可以得到更好的时间复杂度。

以 LeetCode 215 为例：

Given an integer array `nums` and an integer `k`, return *the* `kth` *largest element in the array*.

Note that it is the `kth` largest element in the sorted order, not the `kth` distinct element.

Can you solve it without sorting?

**Example 1:**

```
Input: nums = [3,2,1,5,6,4], k = 2
Output: 5
```

**Example 2:**

```
Input: nums = [3,2,3,1,2,4,5,5,6], k = 4
Output: 4
```

### 基于 Heap

初始化一个大小为 `K` 的 min-heap，迭代完所有元素后，`heap[0]` 就是答案。具体而言：

- 初始化一个空 heap，先 `push` 进去 `K` 个元素
- 对余下元素
  - 忽略小于 `heap[0]` 的元素
  - 当新的元素大于 `heap[0]`，则添加进去，同时移除 `heap[0]`

大小为 $K$ 的 heap 的高度为 $O(\log k)$，因此总的时间复杂度为 $O(n\log k)$，因为需要 `push` n 此。

## Quick select 方案

除了排序，数据结构中另一个重要任务是选择（selection）。例如，从大小为 $n$ 的未排序数组中选择第 $k$ 个最小的元素。显然，我们可以先对数组排序，但这需要花费 $O(n\log n)$ 时间。那么，我们可以在不排序的情况下更快地完成吗？直观上是可以的，因为选择不一定需要完整排序。事实上，如果 $k=1$（最小值）或 $k=n$（最大值），我们可以只使用 $O(n)$ 时间的简单扫描。那么对任意 $k$ 呢？

quick-select 使用类似 quick-sort 的思路，假设数组包含不同元素：

- 输入大小为 `n` 的数组 `a`，索引 `k`
- 使用一个随机 pivot 将数组分为 `left` 和 `right`
- 分区后，pivot 在左侧的 rank 为 `|left|+1`，其中 `|..|` 表示数组长度，对比 $k$ 与 `|left|+1`
  - 如果 `k=|left|+1`，那么就完成了，直接返回 pivot，因为 `left` 中正好有 `k-1` 个数小于 pivot，因此在该数组中 pivot 排序为 `k`
  - 如果 `k<|left|+1`，那么该数组第 k 小元素必然在 `left`
  - 如果 `k>|left|+1`，那么第 k 小元素必然在 `right`

注意，仅在第三种情况需要 `right`，这样可以提高性能：

```java
def qselect(a, k):
    pivot = a[0] # you can add two lines to enable randomized pivot
    left = [x for x in a if x < pivot]
    remaining = k - len(left) - 1 # 1 is for pivot
    if remaining <= 0: # cases 1-2: no need to do right!
        return pivot if remaining == 0 else qselect(left, k)
    right = [x for x in a[1:] if x >= pivot]
    return qselect(right, remaining) # case 3
```

示例：

```
qselect [4,  1,  5,  3,  2]  k=3
        [1,  3,  2]  4  [5]  # pivot rank: |left|+1=4 > k; in left

qselect [1,  3,  2]          k=3
        [] 1 [3, 2]          # pivot rank: |left|+1=1 < k; in right

qselect      [3, 2]          k=3-1=2: find 2nd smallest
             [2] 3 []        # pivot rank: |left|+1=2 == k: voila!           
return           3
```



## 参考

- https://web.engr.oregonstate.edu/~huanlian/algorithms_course/1-datastructures/quickselect.html
- https://leetcode.com/discuss/post/1088565/top-k-problems-sort-heap-and-quickselect-vtcm/
- [quick sort](https://leetcode.com/discuss/post/1083445/how-quick-sort-works-and-the-problems-th-1h5f/)
