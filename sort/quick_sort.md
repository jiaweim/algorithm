# 快速排序

2025-11-04⭐
@author Jiawei Mao
***
## 简介

快速排序（quick sort）是一种基于分治策略的排序算法，运行高效，应用广泛。快速排序是由东尼.霍尔发明的一种排序算法，该算法相较于其他排序算法，应用更广泛，因为其实现不是很难，可以处理各种输入数据，并且在常规应用中比其他排序算法更快。

快速排序使用分治法 (Divide and conquer)策略来把一个串行 (list) 分为两个子串行 (sub-lists)，然后分别对两个子串行进行排序。快速排序是合并排序(Merge sort)的补充：对合并排序，我们将数组分为两个子数组，分别排序后，然后合并，使整个数组排序；对快速排序，我们对数组重排，当两个子数组排序后，整个数组就排序好。

快速排序的核心操作是分区（partition）：选择数组中的某个元素作为基准（pivot），将所有小于 pivot 的元素移到其左侧，而大于 pivot 的元素移到右侧（相同的数可以放在任意一侧）。具体而言：

1. 选取数组最左侧元素作为 pivot，初始化两个指针 `i` 和 `j` 分别指向数组的两端
2. 设置一个循环，在每轮中使用 `i` (`j`) 分别找到第一个比 pivot 大（小）的元素，然后交换这两个元素
3. 循环执行步骤 2，直到 `i` 和 `j` 相遇为止，最后 pivot 交换至两个子数组的分界线

图示：

![image](./images/28aa325d-d315-4a6f-b36c-c8b4042a3be6_1614325410.031191.png)

quick-sort 基于分治策略：

![image](./images/a76a27d5-5773-4e15-8179-e8c1528e1063_1614384002.5261338.png)

代码示例：

```java
void partition(int[] arr, int left, int right) {
    int pivot = arr[right];
    int i = left-1;
    for (int j = left; j < right; j++) {
      if (arr[j] <= pivot) {
        i++;
        swap(arr[i],arr[j]);
      }
	}
	swap(arr[i+1],pivot);
}
```

1. 设置 `pivot = arr[right]`
2. 此时有两个指针 `i`, `j`，`i` 用于记录小于 pivot 的元素的终点，`j` 用于扫描数组
3. 找到任何小于 pivot 的数，将其移动到 `i` 内部
4. 将所有小于 pivot 移到一边，剩下的就是大于 pivot 的数，最后将 pivot 移到正确位置

以 pivot=10 为例：

```
	55	15	23	117	87	6	10	# pivot=10, a[j]=55
i	j						pivot
	55	15	23	117	87	6	10	# a[j]=55, 55>10, j 移到 15
i		j
	55	15	23	117	87	6	10	# a[j]=15, 15>10, j 移到 23
i			j
	55	15	23	117	87	6	10	# a[j]=23, 23>10, j 移到 117
i				j
	55	15	23	117	87	6	10	# a[j]=117, 117>10, j 移到 87
i					j
	55	15	23	117	87	6	10	# a[j]=87, 87>10, j 移到 6
i						j
	6	15	23	117	87	55	10	# a[j]=6, 6<10, i++，并 swap
								# swap后 i 指向小于 10 的终点，因此从i+1所有数大于 10
	6	10	23	117	87	55	15	# 最后 10 的位置为 i+1，因此将其与 a[i+1] 交换
								# 对应 pivot 的最终位置
```

在第一轮迭代到，10 移动到其正确位置。

代码实现：

```java
/* 元素交换 */
void swap(int[] nums, int i, int j) {
    int tmp = nums[i];
    nums[i] = nums[j];
    nums[j] = tmp;
}

/* pivot 划分 */
int partition(int[] nums, int left, int right) {
    // 以 nums[left] 为基准数
    int i = left, j = right;
    while (i < j) {
        while (i < j && nums[j] >= nums[left])
            j--;          // 从右向左找首个小于基准数的元素
        while (i < j && nums[i] <= nums[left])
            i++;          // 从左向右找首个大于基准数的元素
        swap(nums, i, j); // 交换这两个元素
    }
    swap(nums, i, left);  // 将基准数交换至两子数组的分界线
    return i;             // 返回基准数的索引
}
```

## 算法流程

quick-sort 的整体流程如下：

1. 首先，对原数组执行一次哨兵划分，得到未排序的左子数组和右子数组
2. 对左子数组和右子数组分别递归执行哨兵划分
3. 持续递归，知道子数组长度为 1 时终止，完成整个数组排序

![快速排序流程](https://www.hello-algo.com/chapter_sorting/quick_sort.assets/quick_sort_overview.png)

```java
/* 快速排序 */
void quickSort(int[] nums, int left, int right) {
    // 子数组长度为 1 时终止递归
    if (left >= right)
        return;
    // 哨兵划分
    int pivot = partition(nums, left, right);
    // 递归左子数组、右子数组
    quickSort(nums, left, pivot - 1);
    quickSort(nums, pivot + 1, right);
}
```

## 算法特性

**时间复杂度**

在平均情况下，哨兵划分的递归层数为 $\log n$，每层的总循环数为 $n$，总体使用 $O(n\log n)$ 时间。

在最差情况下，每轮哨兵划分操作都将长度为 $n$ 的数组划分为长度为 0 和 $n-1$ 两个子数组，此时递归层数达到 $n$，每层中的循环数为 $n$，总体使用 $O(n^2)$ 时间。

快速排序通常比其他 $O(n\log n)$ 算法更快，因为它的内部循环比其它排序算法更快，即它在理论和实际中都更快，可以在大部分的架构上很有效率地实现。

**空间复杂度**

在输入数组完成倒序的情况下，达到最差递归深度 $n$，使用 $O(n)$ 栈空间。排序操作在原数组上进行，未借助额外数组。

## pivot 数优化

快速排序在某些输入下的时间效率可能很低。例如，当输入数组完全倒序，由于每次选择最左端元素作为 pivot，那么在数据分区后，pivot 被交换至数组左右端，导致左子数组长度为 $n-1$，右子数组长度为 0.如果递归下去，每轮哨兵划分后都有一个子数组的长度为 0，分治策略失效，快速排序退化为近似“冒泡排序”。

为了尽量避免该情况，可以优化 pivot 的选取策略。例如，可以随机选择一个元素作为 pivot。然而，如果 运气不佳，每次都选不到理想的 pivot 数，效率可能依然不好。

可以在数组中选取三个候选值（通常为数组开头，中间和结尾），并将这三个元素的中位数作为 pivot。这样一来，pivot 不大不小的概率将提升。采用这种方法后，时间复杂度下降至 $O(n^2)$ 的概率大大降低。

```java
/* 选取三个候选元素的中位数 */
int medianThree(int[] nums, int left, int mid, int right) {
    int l = nums[left], m = nums[mid], r = nums[right];
    if ((l <= m && m <= r) || (r <= m && m <= l))
        return mid; // m 在 l 和 r 之间
    if ((m <= l && l <= r) || (r <= l && l <= m))
        return left; // l 在 m 和 r 之间
    return right;
}

/* 哨兵划分（三数取中值） */
int partition(int[] nums, int left, int right) {
    // 选取三个候选元素的中位数
    int med = medianThree(nums, left, (left + right) / 2, right);
    // 将中位数交换至数组最左端
    swap(nums, left, med);
    // 以 nums[left] 为基准数
    int i = left, j = right;
    while (i < j) {
        while (i < j && nums[j] >= nums[left])
            j--;          // 从右向左找首个小于基准数的元素
        while (i < j && nums[i] <= nums[left])
            i++;          // 从左向右找首个大于基准数的元素
        swap(nums, i, j); // 交换这两个元素
    }
    swap(nums, i, left);  // 将基准数交换至两子数组的分界线
    return i;             // 返回基准数的索引
}
```

## 递归深度优化

在某些输入下，quick-sort 可能占用空间较多。以完全有序的输入数组为例，设递归中的子数组长度为 $m$，每轮哨兵划分操作都将产生长度为 0 的左子数组和长度为 $m-1$ 的右子数组，这意味着每一层递归调用减少的问题规模非常小（只减少一个元素），递归树的高度会达到 $n-1$，此时需要占用 $O(n)$ 大小的栈帧空间。

为了防止栈帧空间的累积，我们可以在每轮哨兵排序完成后，比较两个子数组的长度，**仅对较短的子数组进行递归**。由于较短子数组的长度不会超过 $n/2$，因此这种方法能确保递归深度不超过 $\log n$，从而将最差空间复杂度优化至 $O(\log n)$。代码如下所示：

```java
/* 快速排序（递归深度优化） */
void quickSort(int[] nums, int left, int right) {
    // 子数组长度为 1 时终止
    while (left < right) {
        // 哨兵划分操作
        int pivot = partition(nums, left, right);
        // 对两个子数组中较短的那个执行快速排序
        if (pivot - left < right - pivot) {
            quickSort(nums, left, pivot - 1); // 递归排序左子数组
            left = pivot + 1; // 剩余未排序区间为 [pivot + 1, right]
        } else {
            quickSort(nums, pivot + 1, right); // 递归排序右子数组
            right = pivot - 1; // 剩余未排序区间为 [left, pivot - 1]
        }
    }
}
```

## 参考

- https://www.hello-algo.com/chapter_sorting/quick_sort/
