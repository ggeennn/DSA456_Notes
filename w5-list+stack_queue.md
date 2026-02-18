## 📚 Week 5 知识点全盘总结

### 1. List ADT & Linked List (列表与链表)

* 
**列表定义**：一种线性顺序结构，强调“第一、第二”的**顺序（Ordering）**，而非大小排序（Sorted） 。


* **双向链表 (DLL) 构造**：
* 
**Node (节点)**：包含 `data`、`next` 指针和 `prev` 指针 。


* 
**LinkedList 类**：包含 `front` 和 `back` 指针 。




* 
**点号法则 (The Dot Rule)**：在调用 `node.next` 或 `node.prev` 前，必须进行 **Null Check**（判断该节点是否为 `None`），否则会触发程序崩溃 。


* 
**哨兵节点 (Sentinels)**：通过在头尾各增加一个虚拟节点（Dummy Nodes），可以将所有插入/删除逻辑统一，消除处理空链表的 `if-else` 。



### 2. Stack ADT (栈)

* 
**核心逻辑**：**FILO** (First In, Last Out) 。


* **数组实现 (Array Implementation)**：
* 
**最佳实践**：将数组**末尾**设为栈顶（Top），`Push` 和 `Pop` 均为  。




* **链表实现 (LL Implementation)**：
* 
**最佳实践**：将链表**头部**设为栈顶，`Push` 和 `Pop` 均为  。





### 3. Queue ADT (队列)

* 
**核心逻辑**：**FIFO** (First In, First Out) 。


* **链表实现 (LL Implementation)**：
* 
**双指针法**：维护 `front` 和 `back` 指针，在 `back` 入队，在 `front` 出队，均为  。


* 
**循环单向链表 (CSLL)**：仅需一个 `last` 指针，通过 `last.next` 访问头部，入队出队均为  。




* **数组实现 (Array Implementation)**：
* 
**循环数组 (Circular Array)**：利用取模运算 `%` 让索引在数组中“跑圈”，避免  的数据平移 。


* 
**公式**：`new_index = (old_index + 1) % capacity` 。


* **空位法**：故意空出一格，通过 `(back + 1) % capacity == front` 判断队列是否已满。



### 4. 实际应用 (Applications)

* 
**栈**：括号匹配（Bracket Checking）、中缀转后缀、后缀表达式计算 。


* 
**队列**：层序遍历（Layer-order Traversal）、打印任务、广度优先搜索 。



---

## 🎯 核心考点预警 (Exam Points)

针对 **Quiz 3** 和 **Midterm**，请重点关注以下“原子级”考点：

* **[编码] 链表边界处理**：
* 在 `Push Front` 时，若链表为空，必须记得更新 `self.back` 。


* 在 `Pop Front` 时，若移除后链表变空，必须记得将 `self.back` 设为 `None` 。




* **[简答] 时间复杂度 (Big O) 分析**：
* 为什么单向链表不适合在末尾执行 `Pop` 操作？（答：因为无法在  内找到倒数第二个节点，必须从头遍历，） 。


* 循环数组如何消除 Dequeue 的  开销？（答：通过逻辑上的环形跳转，将平移操作变为索引移动，） 。




* **[逻辑] 循环数组的索引位置**：
* `back` 索引完全可以小于 `front` 索引（当发生回绕时）。
* 如何区分队列空与满（`size` 计数器法或空位法）。


* **[应用] 结构选择**：
* 给出一个具体场景（如“撤销”操作或“排队”系统），判断应该使用 Stack 还是 Queue 。



## 最后的细节补充 (The Final Details)

### 1. 复杂度对比总结表 (Big O Performance Summary)

教材中多次强调了不同实现的效率对比，这常出现在简答题中：

| 操作 (Operation) | 数组实现 (Array) | 单向链表 (Singly LL) | 双向链表 (Doubly LL) |
| --- | --- | --- | --- |
| **Stack: Push/Pop** | <br> 

 | <br> (在头部操作) 

 | <br> 

 |
| **Queue: Enqueue/Dequeue** | <br> (循环数组) 

 | <br> (需头尾双指针) 

 |  |
| **List: 随机访问 (Access by Index)** |  | <br> 

 |  |
| **List: 尾部删除 (Remove Back)** |  | <br>**** (必须遍历找倒数第二个) 

 |  |

### 2. 栈的辅助操作：`isEmpty` 与 `isFull`

教材中列出了栈的完整接口，其中有两个状态检查函数 ：

* **`isEmpty`**: 检查栈是否为空。在 `pop` 操作前必须调用，防止 **Underflow**（下溢/空弹）。
* **`isFull`**: 检查栈是否已满。主要用于**数组实现**的栈。在 `push` 前调用，防止 **Overflow**（上溢）。
* 
**注意**：在链表实现中，由于内存是动态分配的，通常不需要 `isFull` 。



### 3. 表达式转换逻辑 (Infix to Postfix)

教材提到了栈可以用于 **Infix to Postfix**（中缀转后缀） ：

* **机制 (Mechanism)**：中缀表达式（如 `3 + 4`）对人类友好，但后缀表达式（如 `3 4 +`）对计算机更友好，因为计算机不需要考虑括号优先级。
* **栈的作用**：在转换过程中，栈专门用来**临时存放操作符**（如 `+`, `*`），直到遇到优先级更高或匹配的符号。

---

## 🎯 期中考试 (Midterm) 特别提醒点

根据脚本，老师给出了几个非常直接的“考前透题”：

1. 
**Iterators（迭代器）**: 教材中有 C++ 的实现，但老师明确说 **Python 实现不同且不考**，可以安全跳过 。


2. 
**Sentinel（哨兵）**: 虽然很有用，但 **Quiz 3 和期中考试不会考哨兵版代码**，重点考非哨兵版的边界处理 。


3. 
**队列位置**: 老师强调，“前、后、顶”的概念与数据在内存中的物理位置无关，完全取决于程序员如何维护索引或指针 。



---

## 🏁 学习结束复盘 (Full Review)

我们已经完成了所有材料的拆解：

* **什么是 Plain**: 像排队、像叠盘子、像环形跑道。
* 
**什么是 Term**: FIFO , FILO , Modulo `%` , Dereference 。


* **关键 Snippets**:
* 链表插入的 `if-else` 边界判断 。


* 循环数组的 `(i + 1) % capacity` 公式 。





**Job Alignment (求职对齐)**:
如果在面试中被问到：“为什么 Python 的 `list.pop(0)` 很慢？”


**你的回答应该是**：“因为 Python 的 `list` 底层是动态数组。在索引 0 处删除会导致  的元素平移 。为了优化，应该使用 `collections.deque`，它的底层更像我们学过的循环数组或双向链表 。”

