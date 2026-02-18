## 一、 基础概念 (Fundamental Concepts)

| 术语 (Term) | 定义与特性 (Definition & Characteristics) |
| --- | --- |
| **Table ADT** | 一种无序的记录集合，存储键值对 (Key-Value pairs) 。要求键 (Key) 必须唯一 。

 |
| **Dictionary / Map** | 哈希表在不同编程语言中的称呼，如 Python 称字典，Java 称映射 。

 |
| **Set** | 如果哈希表只存储键而不存储值，则演变为集合 。

 |
| **1D Array Logic** | 尽管逻辑上像表格，但底层物理实现通常是一维数组 。

 |
| **Find / Search** | 最核心的操作。由于 Insert, Update, Delete 通常需要先找到 Key，因此 Find 的效率决定了整体性能 。

 |

---

## 二、 性能与数学原理 (Performance & Mathematical Principles)

* **排序数组的局限性 (Sorted Array Limitations)**:
* 
**查找 (Search)**: 使用二分查找效率为  。


* 
**插入/删除 (Insert/Delete)**: 需要移动大量元素（Shifting），效率为  。




* **哈希函数 (Hash Functions)**:
* 
**目标 (Goal)**: 将 Key 映射为数组索引（Hashed Index） 。


* 
**理想特性 (Ideal Features)**: 均匀分布 (Uniform)、随机性 (Random)、计算快速 (Quick) 。




* **负载因子 (Load Factor - )**:
* 
**公式**:  （记录数 / 数组空间） 。


* 
**阈值 (Threshold)**: 工业界通常在  时进行 2 倍扩容 (Resizing) 。




* **鸽巢原理 (Pigeonhole Principle)**:
* 当记录数超过槽位数时，冲突 (Collision) 必然发生 。





---

## 三、 冲突解决策略 (Collision Resolution Strategies)

### 1. 链地址法 (Chaining / Closed Addressing)

* 
**物理结构**: 数组的每个槽位存储一个指向链表的指针 。


* 
**性能**: 成功查找的平均探测次数为  。


* 
**特点**:  可以大于 1 。



### 2. 开放定址法 (Open Addressing)

所有数据都直接存在数组中，不使用链表 。

| 方法 (Method) | 探测序列公式 (Probing Sequence) | 特点 (Features) |
| --- | --- | --- |
| **线性探测 (Linear Probing)** |  | 简单但易产生大集群 (Primary Clustering) 。

 |
| **二次探测 (Quadratic Probing)** |  | 步长随冲突次数平方增长，打散一级集群 。

 |
| **双重哈希 (Double Hashing)** |  | 使用第二个哈希函数决定步长，提供最均匀的分布 。

 |

### 3. 墓碑机制 (Tombstoning)

* 
**状态标记**: 每个单元格有 `Empty` (空), `Used` (占用), `Deleted` (删除/墓碑) 三种状态 。


* 
**必要性**: 防止开放定址法中因物理删除导致的“路径断裂”，确保搜索不会提前停止 。


* 
**逻辑**: 搜索时跳过墓碑，插入时可覆盖墓碑 。



---

## 四、 深度追问点总结 (Deep-Dive Insights)

* **内存与缓存友好性 (Memory & Cache)**:
* **开放定址法**使用连续数组，符合**空间局部性**，CPU 缓存命中率更高。
* **链地址法**节点分散在堆内存中，容易导致 **Cache Miss**。


* **术语理解 (Terminology)**:
* **“开放” (Open)**: 指 Key 的存储位置不固定，对数组内所有空位开放。
* **“封闭” (Closed)**: 指 Key 被限制在哈希值对应的特定“桶” (Bucket/Slot) 中。


* **二次探测计算细节**:
* 探测位置  的平方是基于**初始哈希位置**计算的，而不是在上一个探测位置上叠加。


* **墓碑机制的局限**:
* 如果表中存在大量墓碑，虽然节省了数据移动时间，但查找“不存在”的键时仍需跳过所有墓碑，导致性能下降。


## [Review] 隐蔽技术点与管理细节补充 (Supplemental Insights & Admin)

### 1. 经典重排逻辑 vs. 墓碑机制 (Classical Readjustment vs. Tombstoning)

这是线性探测（Linear Probing）处理删除操作时的两种哲学：

* 
**机制 (Mechanism)**：如果不使用墓碑，删除  后产生的空位（Hole）必须被填补，否则查找链会断裂 。


* 
**回移判定条件 (Relocation Criteria)**：遍历集群中空位之后的每个元素  。判定条件为：**如果该元素的初始哈希位置（Home Index）由于这个空位的存在而变得“可达”，则将其回移** 。


* **第一性原理 - 为什么不能全量前移？**：
* 在哈希表中，位置是有“意义”的。
* 盲目全量前移会导致元素脱离其哈希函数定义的探测路径 。


* **后果**：查找算法从  开始向后探测时，会因为元素被移到了  之前而永远无法找到它。


* 
**适用性**：这种回移逻辑仅适用于**线性探测**。对于二次探测和双重哈希，维护这种逻辑的成本极高，因此强制使用**墓碑机制** 。



### 2. 摊还复杂度与“查找”依赖 (Amortized Complexity & Find Dependency)

* 
**摊还  (Amortized Constant Time)**：哈希表的性能并不是严格的物理常数，而是基于良好哈希函数和低负载因子（）下的**平均表现** 。


* 
**底层依赖 (Dependency)**：所有的写操作（Update, Delete）在底层都依赖于 **Find** 操作 。


* 
**逻辑链路**：必须先 Locate（定位）Key 的物理索引，才能执行修改或标记删除 。


* 
**性能推论**：Find 的性能衰减（由于集群过大）会直接拖慢整个哈希表的所有操作 。





### 3. 操作边界与维度理解 (Boundary & Dimension)

* 
**枚举操作 (Enumerate)**：虽然哈希表擅长点对点查找，但有时需要执行 `enumerate` 来遍历所有键值对 。这通常需要  的时间复杂度（ 为数组长度） 。


* 
**物理维度 (1D Array)**：尽管逻辑上称之为 Table（让人联想到二维），但在内存中它始终是一个**一维数组** 。所谓的“列”在哈希表中并不存在，每条记录（Record）作为一个整体存放在数组单元中 。


