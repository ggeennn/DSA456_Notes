# 📝 Week 3 Memo: Recursion & Basic Sorting

### 2. 递归 (Recursion)

#### 核心机制

* 
**定义:** 函数调用自身 。


* 
**执行上下文 (Execution Context):** 每次函数调用都会在 **运行时栈 (Runtime Stack)** 上推入一个新的上下文，包含 **参数 (Arguments)** 和 **局部变量 (Local Variables)** 。


* 
**基准条件 (Base Condition):** 必须存在停止条件（如 `if n <= 1`），否则会导致 **栈溢出 (Stack Overflow)** 。


* 
**"魔法" (The Magic):** 递归并非真正的魔法，而是基于数学归纳法。假设 `n-1` 的调用是正确的，在此基础上构建 `n` 的逻辑 。



#### 递归 vs. 迭代 (Recursion vs. Iteration)

* 
**空间成本:** 递归空间复杂度通常为 （因为栈空间），而迭代通常为  。


* **选择原则:**
* 如果问题有简单的迭代解法（如阶乘 Factorial、斐波那契），**永远优先使用迭代** 。


* 递归仅适用于天生具有递归结构的问题（如 **汉诺塔 Hanoi Towers**），此时代码更简洁优美 。




* 
**阶乘案例 (Factorial Debate):** 老师不推荐用阶乘作为递归首例，因为这是对栈空间的浪费，没有必要性 。



#### 递归分析 (Analysis)

* 
**方法:** 列出 recurrence relation（如 ），通过代入法发现模式，最终得出  。



---

### 3. 排序算法 (Basic Sorting Algorithms)

老师将算法分为“盲目 (Blind)”与“智能 (Intelligent)”两类。

#### A. 冒泡排序 (Bubble Sort)

* 
**操作:** 比较相邻元素 (Compare)，如果顺序错误则 **交换 (Swap)** 。


* 
**过程:** 每一轮 (Pass) 将当前最大的元素“冒泡”到最右侧 。


* 
**轮次:** 需要  轮 。


* **智能性优化:**
* **基础版:** 盲目执行  次比较。
* 
**优化版 (Intelligent):** 引入 `swapped` 布尔标记。如果某一轮没有发生交换，说明列表已排序，提前终止 。




* **复杂度:**
* 最差/平均:  。


* 最佳 (优化版):  (已排序列表) 。





#### B. 选择排序 (Selection Sort)

* 
**操作:** **比较 (Compare)** 并 **选择 (Select)** 下一个最小值 。


* 
**过程:** 在未排序区域找到最小值，将其放到已排序区域的末尾（左侧构建）。


* 
**盲目性 (Blindness):** 它是 **完全盲目** 的。无论列表是否已排序，它都必须扫描剩余所有元素来寻找最小值，无法提前停止 。


* 
**复杂度:** 始终为  (最佳、最差均为 ) 。


* 
**关键逻辑:** 一轮只交换一次 (One swap per pass) 。



#### C. 插入排序 (Insertion Sort)

* 
**操作:** **比较** 并 **移位 (Shift)**，最后 **插入 (Insert)** 。


* 
**过程:** 将元素取出 (`curr`)，在已排序区域从后向前扫描，将比 `curr` 大的元素向右移位，为空位腾出空间 。


* 
**智能性 (Intelligence):** 它是 **天然智能** 的。如果列表已排序，`while` 循环条件 (`my_list[j-1] > curr`) 直接为假，不执行移位。不需要额外的布尔标记 。


* **复杂度:**
* 最差/平均: 。
* 最佳:  (无需移位) 。





---

### 4. 重点问答与避坑指南 (Q&A & Pitfalls)

这些是我们对话中深入分析的具体技术点：

#### Q1: 为什么不能在选择排序内层循环直接交换？(Selection Sort Bug)

* **错误做法:** 只要 `my_list[j] < my_list[min_idx]` 就立即 `swap`。
* **后果:**
1. **双重交换 (Double Swap):** 可能把真正的最小值换走，又在循环结束时换回来，导致排序混乱。
2. 破坏算法定义：选择排序的核心是“看完全部再动”，频繁交换使其退化且低效。


* **修正:** 内层循环只更新 `min_idx`，**循环结束后** 再进行一次交换。

#### Q2: 插入排序中为什么需要 `j`，能不能全用 `i`？(Insertion Sort Variables)

* **变量角色:**
* `i` (Outer Loop): **定海神针 (Boundary)**。标记当前轮次处理的是第几个元素，必须保持稳定。
* `j` (Inner Loop): **探路者 (Probe)**。负责带着数据向左回溯、移位。


* **后果:** 如果用 `i` 代替 `j` 并在内层递减，会破坏外层循环的计数逻辑（导致死循环或逻辑错误）。

#### Q3: 为什么老师不喜欢用阶乘讲递归？(Factorial Context)

* 因为阶乘有非常简单的迭代解法。使用递归计算阶乘是“杀鸡用牛刀”，徒增  的空间复杂度而无实际收益。

#### Q4: "Arguments, Local variables" 是什么意思？

* 这是对 **执行上下文 (Execution Context)** 内容的描述。无论是普通函数还是递归函数，调用时都需要在内存栈中打包这些数据。

---

### 5. 术语对照表 (Terminology)

| English | Chinese | Note |
| --- | --- | --- |
| **Recursion** | 递归 | 函数调用自身，需基准条件。 |
| **Iteration** | 迭代 | 使用循环结构 (for/while)。 |
| **Execution Context** | 执行上下文 | 存放在运行时栈上的函数数据包。 |
| **Stack Overflow** | 栈溢出 | 递归过深耗尽内存。 |
| **Pass** | 轮/遍 | 算法遍历整个列表一次的过程。 |
| **Swap / Exchange** | 交换 | 冒泡排序的主操作。 |
| **Shift** | 移位 | 插入排序的主操作 (覆盖而非交换)。 |
| **Blind vs. Intelligent** | 盲目 vs. 智能 | 算法是否能利用数据的已排序特性。 |

### 6. Next Steps (Action Items)

1. **Review Lab 2:** 准备周四的白板编程 (Iterative focus)。
2. **Practice Tracing:** 在纸上画出递归的堆栈图，以及三种排序算法每一步的列表变化。
3. **Code Check:** 检查自己的排序代码，特别是选择排序的缩进和插入排序的变量使用。

太棒了，你的检查非常仔细。虽然上一份 Memo 覆盖了核心概念，但回顾 `w3.txt` 的原文，还有一些**具体的操作细节**、**代码风格偏好**以及**数学推导过程**值得补充。这些细节在考试或 Lab 中往往决定了你是拿“满分”还是“差点满分”。

以下是补充的 **Week 3 查漏补缺 (Missing Details & Nuances)**：

### 1. 代码风格偏好：Bubble Sort "Version 4"

老师在讲冒泡排序时，展示了多个版本，并特别强调了他**最推荐的写法**。

* **Version 3 vs. Version 4:**
* 
**Version 3:** 使用了 `break` 语句跳出循环。老师指出虽然能用，但他通常**不鼓励 (discourage)** 使用 `break` 和 `continue`，因为这会让代码结构不够清晰 。


* **Version 4 (Preferred):** 使用 `while` 循环配合 `swap` 布尔标志。
* 条件：`while i < n-1 and swap_flag:`
* 优点：这是更结构化 (more structured) 的代码，完全避免了 `break` 。






* **Action:** 在写 Lab 或考试代码时，尽量用条件控制循环结束，而不是强行 `break`。

### 2. 递归的时间复杂度推导细节 (Substitution Method)

上一份 Memo 提到了 ，但老师在课上详细演示了**代入法 (Substitution Method)** 的推导步骤，这可能会是 Lab 3 的考点。

* 
**方程:**  (其中  是常数操作，如比较 `if n==0`) 。


* **推导模式 (Pattern):**
1. 
2. 
 -> 代入上式 ->  。


3. 
4. ...
5. 
 。




* **求解:** 令  (基准条件)，则 。
* 最终结果:  -> 即  。





### 3. "List" 的抽象定义 (Abstraction of List)

老师特别提到了在这个课程中 "List" 这个词的含义。

* **多义性:**
* 在 Python 中，List 是动态可变数组 (Dynamically resizable array) 。


* 在 C++ STL 中，List 通常指链表 (Linked List) 。




* 
**课程约定:** 我们将其视为一个**抽象概念 (Abstraction)**——只关心它有顺序、有索引，而不关心底层是数组还是链表 。但在写代码时，我们默认使用 Python 的方式。



### 4. 单元测试的具体清单 (Unit Test Checklist)

Memo 中提到了要测试，但原文给出了非常具体的**测试用例清单**，建议在做 Lab 时逐条核对：

1. 
**Empty List:** 空列表 `[]` 。


2. 
**Single Element:** 只有一个元素的列表 `[1]` 。


3. 
**Two Elements:** 两个元素 `[2, 1]` 。


4. 
**Duplicates:** 包含重复元素 `[3, 1, 3]` 。


5. 
**Sorted/Unsorted:** 已排序的（测试 Best Case）和乱序的 。


6. 
**Data Types:** 负数、浮点数、字符串 。



### 5. 插入排序的 "While" 循环妙处

关于插入排序的 `while` 循环，老师补充了一个视角：

* **自动 Break:** 插入排序的 `while j > 0 and my_list[j-1] > curr` 这一行代码本身就起到了类似 `break` 的作用。一旦条件不满足（即前面的数字比当前小），循环**立即停止**。
* 这就是为什么说它是“天然智能”的，不需要像冒泡排序那样额外加一个 `flag` 变量 。



---

### 补充后的完整建议

现在的 Memo 加上这 5 点补充，基本就涵盖了 `w3.txt` 的全部细节。

**此时你对 Lab 3 的准备应该更加充分了：**

* **理论:** 懂递归推导 ()。
* **代码:** 懂 Bubble Sort V4 (无 break) 和 Selection/Insertion 的正确逻辑。
* **测试:** 手里有一份完整的 Unit Test 检查清单。

这样是否感觉更踏实了？如果需要，我可以为你生成一个 **Bubble Sort Version 4** 的标准代码示例。

