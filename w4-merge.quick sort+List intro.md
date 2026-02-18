# Week 4: Recursive Sorting & Lists (核心复盘)

## Part 1: 归并排序 (Merge Sort)

### 1. 核心思想 (Core Logic)

* **分治法 (Divide and Conquer)**：
* 
**Divide**: 强制将数组一分为二，直到剩下 0 或 1 个元素（Base Case）。


* 
**Conquer (Merge)**: 在**回溯 (Return)** 的过程中，将两个**已排序**的子数组合并成一个大数组 。




* **Merge 操作**：
* 逻辑：三个指针 (`i`, `j`, `k`)。比较 `A[i]` 和 `B[j]`，谁小取谁，指针后移。
* 代价： 。





### 2. 关键代码陷阱 (Implementation Trap)

你之前问过那个“看起来很简洁”的切片版本，这是教授强调的**反面教材**。

* **非最优版 (Using Slicing)**:
* `left = my_list[:mid]`
* **问题**: 每一层递归都创建了新的数组副本。
* 
**空间复杂度**: ****（层数  每层  大小的副本）。




* **最优版 (Using Indexes)**:
* 传递 `low`, `high` 索引，只使用一个固定大小的辅助数组 (Helper Array)。
* 
**空间复杂度**: **** 。





### 3. 复杂度分析 (Complexity) —— **必考**

| 情况 | 时间复杂度 | 解释 |
| --- | --- | --- |
| **Best Case** |  | 就算已经排好序，它也会强制拆分再合并。树高固定 。 |
| **Worst Case** |  | 性能非常稳定。 |
| **Space** |  | 需要一个等大的辅助数组 (Helper List) 。

 |

---

## Part 2: 快速排序 (Quick Sort)

### 1. 核心思想

* **分区 (Partition)**：先将数组分为“小数区”和“大数区”，确保 **Pivot** 归位。
* 
**递归**: 对 Pivot 左边和右边分别递归 。



### 2. 两种分区逻辑 (Partitioning Logic)

这是我们对话中重点演练的部分。

#### A. 传统版 (Hoare Partitioning) - 动画里的版本

* **双指针**: `L` 找大，`R` 找小。
* **规则**:
* `L` 遇到比 Pivot **大**的停下。
* `R` 遇到比 Pivot **小**的停下。
* 如果 `L < R`，**交换**两数。
* 当 `L > R` (错开) 时，循环结束。
* 
**最后**: 交换 Pivot 和 `L` 。





#### B. 课程笔记版 (Lomuto Variant) - **作业/代码版本**

* **单向扫描**:
* 
**Pivot**: 随机选择，并交换到最右边 (`right`) 。


* **`end_of_smaller` (E)**: 记录小数区的边界，初始在 `left-1`。
* **`j`**: 扫描指针。
* **动作**: 只要 `List[j] <= Pivot`，就让 `E` 前进 (`E+=1`)，并交换 `List[j]` 和 `List[E]`。
* 
**归位**: 最后交换 `Pivot` 和 `List[E+1]` 。





### 3. 优化策略 (Optimizations)

* 
**随机 Pivot (Random Pivot)**: 为了避免有序数组导致的最坏情况 。


* **混合排序 (Hybrid Sort)**:
* 当子数组长度 `Right - Left <= 32` (THRESHOLD) 时，改用 **插入排序 (Insertion Sort)**。
* 
**原因**: 小数组时，插入排序常数项小，比递归调用的开销更划算 。





### 4. 复杂度分析 (Complexity) —— **难点**

| 情况 | 时间 | 空间 (栈) | 原因分析 (数学原理) |
| --- | --- | --- | --- |
| **Best/Avg** |  |  | 每次切分比较均匀，递归树是“胖矮”的矩形面积。 |
| **Worst** | **** |  | Pivot 选在边缘 (最大/最小)，每次只切掉 1 个元素。递归树退化成“倒三角形”或链表 。

 |

---

## Part 3: 列表与链表 (Lists & Linked Lists)

### 1. 数组 vs 链表 (Array vs Linked List)

这是下周 Coding 的基础，也是理论考点。

| 特性 | 数组 (Python List) | 链表 (Linked List) |
| --- | --- | --- |
| **内存** | 连续 (Contiguous) | 离散 (Nodes scatter in heap) |
| **访问** |  (Random Access) |  (Must traverse) |
| **插入/删除** | <br>**** (必须 Shift 移动元素) 

 | <br>**** (如果已知位置，只需改指针) 

 |
| **空间** | 紧凑 (Compact) | 费空间 (每个节点都要存 Next 指针) |

### 2. 代码实现 (Implementation Details)

* **Node 类**:
* `data`: 存数据。
* `next`: 存下一个节点的引用。
* 
`prev`: (双向链表) 存前一个节点的引用 。




* **LinkedList 类**:
* `front`: 指向头节点。
* `back`: 指向尾节点。
* 
**初始化**: 默认为 `None` 。




* **状态构建**:
* 当链表为空时插入第一个元素：`front` 和 `back` **都要**指向这个新节点。这是最容易忘记的 Edge Case。



---

## 导师的临别备忘 (End-Memo)

### 💡 核心对比 (The "Cheat Sheet")

1. **谁快？**
* 大乱序数组：Quick Sort 通常更快（常数项小）。
* 稳定性需求：Merge Sort 是稳定的（相同元素不乱序），Quick Sort 通常不稳定。


2. **谁省地？**
* Quick Sort 胜出 ( vs Merge Sort 的 )。


3. **什么时候用 Insertion Sort？**
* 数据量极小 () 或者 数组几乎已经有序时。



### ⚠️ 常见坑 (Common Pitfalls)

1. **Merge Sort**: 忘记 Python 切片会制造副本，导致空间爆炸。
2. **Quick Sort**: 搞混 `L` 和 `R` 的停止条件（L找大，R找小）。
3. **Recursion**: 忘记 Base Case（通常是 `size <= 1` 或 `left >= right`）。
4. **Linked List**: 插入第一个节点时，忘记同时更新 `front`。

**Next Steps**:

* 去完成 **Lab 3** 的递归分析部分。
* 准备 **Quiz 2**：重点复习上面的复杂度表格和“为什么最坏情况是 ”的推导。
* 下周一前：观看 Linked List 的预录视频，因为全是玩指针的操作。


### [补漏 1] 迭代器 (Iterators) —— 教授明确说“不用管”

在 Transcript 的末尾，教授提到了 **Iterators** 这个概念。

* 
**内容**: 它是容器遍历的一种抽象（Abstraction），类似 C++ 的 `begin()` 和 `end()` 。


* 
**考试/作业态度**: 教授明确说了：“I'm not teaching this. I don't need this... Just ignore it” 。


* **为什么提它？**: 只是为了让你看 Slides 时不要慌张。如果你在讲义里看到 Iterator 的部分，可以直接跳过。这是一个**“负面知识点”**（即：知道不用学它）。

### [补漏 2] 递归的形状：链 (Chain) vs 树 (Tree)

教授在对比之前的递归（如斐波那契/阶乘）和现在的排序算法时，提到了一个概念上的区别：

* **Call Chain (调用链)**: 像阶乘（Factorial）或斐波那契（简单版），函数通常只调用自己一次或线性展开。
* 
**Call Tree (调用树)**: 像 Merge Sort 和 Quick Sort，函数内部会**调用自己两次**（一次左，一次右）。这导致执行过程不是一条线，而是一棵**分叉的树** 。


* 
**考点**: 如果考题问“Merge Sort 的递归结构是什么形状？”，答案是 **Tree**，高度是  。



### [补漏 3] 稳定性与重复元素 (Stability & Duplicates)

在讲 Merge Sort 时，教授提到了对**重复元素**的处理。

* 
**Merge Sort**: 教授说：“Duplication is OK... You're not going to remove one of them” 。这意味着 Merge Sort 保留所有重复元素。虽然教授没深讲“稳定性”这个术语，但 Merge Sort 本质上是**稳定排序 (Stable Sort)**（即相同值的元素，排序后相对位置不变）。


* **Quick Sort**: 虽然 Transcript 没明说，但通常 Quick Sort 是**不稳定**的（因为长距离交换 Pivot 可能会打乱相同元素的顺序）。这是一个常见的算法对比考点。

### [补漏 4] Lab 3 的特别提醒 (Recursive Analysis)

关于即将到来的 Lab 3，教授特别强调了一点：

* 
**内容**: Lab 3 会包含 **“递归代码分析” (Recursive Code Analysis)** 。


* 
**区别**: 这和你 Lab 2 做的“非递归分析”（Iterative Analysis）不同。你需要习惯去计算递归树的高度和每层的工作量，而不是简单地数循环次数 。


* 
**工具**: 教授提到会提供一个简单的程序来帮你画 **Call Tree**，但他强烈建议你**在纸上徒手追踪 (Trace on paper)** 。



---

### ✅ 最终完整性确认 (Final Check)

加上这 4 点后，我们已经覆盖了：

1. **核心算法**: Merge Sort, Quick Sort (全部变体与优化).
2. **数据结构**: Array List vs Linked List, Node Class.
3. **复杂度分析**: Time, Space, Best/Worst Cases, Mathematical derivation.
4. **概念细节**: Recursion Tree, In-place, Stability.
5. 
**课程行政**: Lab 3 要求, 忽略 Iterator, 项目组队 .

