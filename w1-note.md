# DSA456_Week1_Basics.md (Data Structures and Algorithms | Python Basics) 📚

## 标题和概述 (Title and Overview)

这份学习笔记旨在总结Python编程基础知识，涵盖从解释型与编译型语言的区别到类和函数的定义。

This study note summarizes Python programming basics, from the distinction between interpreted and compiled languages to defining classes and functions.

## 学习路径图 (Learning Path)

- **Part 1: Python Basics**
  - Interpreted vs Compiled
  - The Python Shell
  - Comments
  - Basic Types and Variables (Naming rules, Strings, Numbers, Operators, Expressions)
- **Part 2: Control Flow & Data Structures**
  - Selection (If/else, Boolean expressions, Lazy Evaluation)
  - Lists
  - Dictionaries
  - Iteration (For Loops, While Loops)
- **Part 3: Advanced Data Structures & Functions**
  - Tuple
  - Set
  - Functions
  - Classes (Inheritance)

## 目录 (Table of Contents)

1. **解释型 vs 编译型 (Interpreted vs Compiled)**
2. **Python Shell (The Python Shell)**
3. **注释 (Comments)**
4. **基本类型与变量 (Basic Types and Variables)**
   * 命名规则 (Naming rules)
   * 字符串 (Strings)
   * 数字 (Numbers)
   * 算术运算符 (Numeric Operators)
   * 数学表达式 (Mathematical expressions)
5. **选择结构 (Selection)**
   * 布尔表达式 (Boolean expressions)
   * 零与非零 (Zero vs Non-zero)
   * 惰性求值 (Lazy Evaluation)
   * 语法 (Syntax)
6. **列表 (Lists)**
   * 列表赋值 (List assignments)
7. **字典 (Dictionaries)**
8. **迭代 (Iteration)**
   * For 循环 (For Loops)
   * While 循环 (While Loops)
9. **元组 (Tuple)**
10. **集合 (Set)**
11. **函数 (Functions)**
12. **类 (Classes)**

## 知识点详解 (Detailed Content)

### Interpreted vs Compiled (解释型 vs 编译型) 🟡 中级概念

- 定义 | Definition
  - 中文解释：Python是一种既解释又编译的语言，但与C/C++等编译型语言不同，Python编译后生成的是字节码，而非直接的机器码可执行文件。在运行时，字节码会被翻译成机器语言。
  - 英文解释：Python is both interpreted and compiled. Unlike compiled languages such as C/C++, Python compiles into bytecode rather than machine-executable files. This bytecode is then translated into machine language during execution.
- 示例 | Example
  - 实际应用场景：理解Python的执行机制有助于优化代码性能和调试。
- 💡实践提示 | Practice Tips

### The Python Shell (Python Shell) 🟢 基础概念

- 定义 | Definition
  - 中文解释：Python Shell允许您在不保存代码到文件的情况下直接运行Python代码，是快速测试代码片段的便捷方式。
  - 英文解释：The Python shell allows you to run Python code without saving it to a file, providing a quick way to test code snippets.
- 示例 | Example
  - 实际应用场景：在命令行中输入`python`即可启动Python Shell进行即时代码测试。
- 💡实践提示 | Practice Tips

### Comments (注释) 🟢 基础概念

- 定义 | Definition
  - 中文解释：在Python中，使用`#`符号作为行首来创建单行注释。
  - 英文解释：In Python, use the `#` symbol at the start of a line to create a single-line comment.
- 示例 | Example
  - 代码示例：
    ```python
    # this is a comment
    # 这是一个注释
    ```
- 💡实践提示 | Practice Tips

### Basic Types and Variables (基本类型与变量) 🟢 基础概念

- 定义 | Definition
  - 中文解释：在Python中，变量更像是标签，而不是C语言中声明的内存区域。所有变量都有一个关联的值，无需像C语言那样声明存储空间。
  - 英文解释：In Python, variables are better thought of as labels rather than declared memory areas as in C. All variables have a value associated with them, and you don't declare storage like in C.

#### Naming rules (命名规则) 🟢 基础概念

- 定义 | Definition
  - 中文解释：
    - 名称中可使用字母、数字和下划线。
    - 变量名必须以字母或下划线开头，不能以数字开头。
    - 变量名中不允许有空格。
    - 避免使用Python关键字作为变量名。
  - 英文解释：
    - You can use letters, numbers, and underscores in names.
    - Variable names begin with letters and underscores, never numbers.
    - Spacing is not allowed in variable names.
    - Avoid Python keywords for variable names.
- 💡实践提示 | Practice Tips
  - 命名规范 (Naming Conventions):
    - 使用蛇形命名法 (snake_case) `this_is_a_variable_name`。
    - 变量名使用小写字母。
    - 常量使用全大写 (ALLCAPS)。
    - 类名首字母大写，不使用下划线 (ThisIsAClassName)。

#### Strings (字符串) 🟢 基础概念

- 定义 | Definition
  - 中文解释：字符串可以使用双引号或单引号创建。如果字符串中包含撇号，建议使用双引号；如果包含双引号，则使用单引号。如果两者都需要，可以使用`\`进行转义。
  - 英文解释：Strings are created using either double quotes or single quotes. If your string contains an apostrophe, use double quotes; if it contains double quotes, use single quotes. If both are needed, use the `\` escape character.
- 示例 | Example
  - 代码示例：
    ```python
    "this is a string"  # 这是一个字符串
    'this is also a string'  # 这也是一个字符串
    "Python's string declarations are neato!"  # Python的字符串声明很酷！
    '"Coffee is a way of stealing time that should by rights belong to your older self" - Terry Pratchett'  # "咖啡是一种窃取本应属于你年老时的光阴的方式"——特里·普拉切特
    "\"It's still magic even if you know how it's done\" - Terry Pratchett"  # "即使你知道它是如何做到的，它仍然是魔法"——特里·普拉切特
    ```
- 💡实践提示 | Practice Tips

#### Numbers (数字) 🟢 基础概念

- 定义 | Definition
  - 中文解释：Python支持整数和浮点数，与C/C++不同，无需指定数字的位数。整数通过不带小数点的数字创建，浮点数通过带小数点的数字创建。
  - 英文解释：Python supports integers and floating-point values. Unlike C/C++, you don't specify the number of bits used to represent numbers. Integers are created by writing a number without decimal points, and floating-points by adding a decimal point.
- 示例 | Example
  - 代码示例：
    ```python
    x = 5    # x 是一个整数 | x is an integer
    y = 5.0  # y 是一个浮点数 | y is a floating point
    ```

##### Numeric Operators (算术运算符) 🟢 基础概念

- 定义 | Definition
  - 中文解释：Python提供常见的算术运算符，包括加`+`、减`-`、乘`*`、除`/`、整除`//`、取模`%`和幂`**`。
  - 英文解释：The following mathematical operators are available: add `+`, subtraction `-`, multiplication `*`, division `/`, integer division `//`, modulus `%`, and exponent `**`.
- 💡实践提示 | Practice Tips

##### Mathematical expressions (数学表达式) 🟢 基础概念

- 定义 | Definition
  - 中文解释：Python的数学表达式遵循大多数C/C++规则，但有差异：整数除法`/`结果为浮点数；取模`%`遵循数学模规则，负数结果与除数同号；可以使用下划线`_`提高数字的可读性，如`x = 1_000_000_000`。
  - 英文解释：Mathematical expressions in Python follow most C/C++ rules, but with differences: integer division `/` results in a floating-point; modulus `%` follows proper mathematical mod rules, with negative results matching the divisor's sign; underscores `_` can be used to improve number readability, e.g., `x = 1_000_000_000`.
- 示例 | Example
  - 实际应用场景：
    - `14 / 5` 在Python中结果是 `2.8`，在C/C++中是 `2`。
    - `-9 % 5` 在Python中结果是 `1`，在C/C++中是 `-4`。
- 💡实践提示 | Practice Tips

### Modulo Operator Difference (取模运算符差异) 🟡 中级概念

- 定义 | Definition
  - 中文解释：Python和C/C++对取模运算符（`%`）的处理方式不同。Python遵循数学上的"模"定义，`a % b = a - b * floor(a/b)`，确保结果与除数`b`同号。C/C++则采用向零截断的整数除法，余数与被除数`a`同号。
  - 英文解释：Python and C/C++ handle the modulo operator (`%`) differently. Python follows the mathematical definition of modulo, `a % b = a - b * floor(a/b)`, ensuring the result has the same sign as the divisor `b`. C/C++ uses truncation towards zero for integer division, and the remainder has the same sign as the dividend `a`.
- 示例 | Example
  - 对 `-9 % 5`：
    - Python: `-9 / 5 = -1.8`，`floor(-1.8) = -2`。所以 `-9 - 5 * (-2) = -9 + 10 = 1`。
    - C/C++: `-9 / 5 = -1`（向零截断）。所以余数满足 `-9 = (-1) * 5 + r => r = -4`。
  - 实际应用场景：在编写跨语言算法（如哈希、环形下标）时，需要特别注意这种差异，建议手动规范负数时的模运算，或强制将结果调整到非负区间。
- 💡实践提示 | Practice Tips

### Selection (选择结构) 🟢 基础概念

- 定义 | Definition
  - 中文解释：Python的选择结构主要通过`if/else`语句实现，没有像C++那样的`switch`语句。Python中缩进非常重要，它定义了代码块，而不是使用括号。
  - 英文解释：Python selection is generally done using `if/else` statements, without a `switch` statement equivalent like in C++. In Python, indentation is crucial as it defines code blocks, replacing the need for brackets.

#### Boolean expressions (布尔表达式) 🟢 基础概念

- 定义 | Definition
  - 中文解释：布尔表达式求值为`True`或`False`。基本类型的值可以使用与C/C++相同的比较运算符进行比较。字符串比较是按字母顺序进行的。布尔运算符`&&`、`||`、`!`分别被`and`、`or`、`not`取代。
  - 英文解释：Boolean expressions evaluate to `True` or `False`. Values of basic types can be compared using the same comparison operators as C/C++. String comparisons are alphabetical. Boolean operators `&&`, `||`, `!` are replaced by `and`, `or`, `not`.

##### Zero vs Non-zero (零与非零) 🟢 基础概念

- 定义 | Definition
  - 中文解释：零被视为`False`，其他任何值都被视为`True`，这与C/C++相同。
  - 英文解释：Zero is `false`, everything else is `true`, which is the same as C/C++.
- 💡实践提示 | Practice Tips

##### Lazy Evaluation (惰性求值) 🟢 基础概念

- 定义 | Definition
  - 中文解释：与C/C++类似，布尔运算符支持惰性求值。对于`and`表达式，如果左操作数为`False`，则右操作数不会被评估。对于`or`表达式，如果左操作数为`True`，则右操作数不会被评估。
  - 英文解释：Similar to C/C++, boolean operators are lazily tested. For an `and` expression, if the left operand is `false`, the right operand will not be evaluated. Similarly, for an `or` expression, if the left operand is `true`, the right operand will not be evaluated.
- 示例 | Example
  - 代码示例：
    ```python
    def truthy():
        print("it's true!")  # 它是真的！
        return True

    def falsey():
        print("it's false!")  # 它是假的！
        return False

    print ("true or false result: ")  # 真或假的结果：
    truthy() or falsey()

    print("\nfalse or true result: ")  # 假或真的结果：
    falsey() or truthy()

    print ("\ntrue and false result: ")  # 真与假的结果：
    truthy() and falsey()

    print("\nfalse and true result: ")  # 假与真的结果：
    falsey() and truthy()
    ```
  - 预期输出：
    ```text
    true or false result: 
    it's true!

    false or true result: 
    it's false!
    it's true!

    true and false result: 
    it's true!
    it's false!

    false and true result: 
    it's false!
    ```
- 💡实践提示 | Practice Tips

#### Syntax (语法) 🟢 基础概念

- 定义 | Definition
  - 中文解释：Python的`if`、`if/else`和`if/elif/else`语句依赖于严格的缩进来定义代码块。
  - 英文解释：Python's `if`, `if/else`, and `if/elif/else` statements rely on strict indentation to define code blocks.
- 示例 | Example
  - 代码示例：
    ```python
    # if 语句 | if statement
    if <boolean expression>:
        statement1
        statement2
        ...

    # if/else 语句 | if/else statement
    if <boolean expression>:
        statement1
        statement2
        ...
    else:
        statement3
        statement4
        ...

    # if/else if/else if/...else 语句 | if/else if/else if/...else statement
    if <boolean expression>:
        statement1
        statement2
        ...
    elif <boolean expression>:
        statement3
        statement4
        ...
    elif <boolean expression>:
        statement5
        statement6
        ...
    ...
    else:
        statement7
        statement8
        ...
    ```
- 💡实践提示 | Practice Tips

### Lists (列表) 🟢 基础概念

- 定义 | Definition
  - 中文解释：Python列表类似于C++数组，但无需指定容量，并且可以存储不同类型的元素。通过索引访问元素，索引从0开始。
  - 英文解释：Python lists are similar to C++ arrays but do not require specifying capacity and can store elements of different types. Elements are accessed by index, starting from 0.
- 示例 | Example
  - 代码示例：
    ```python
    my_list = [0, 2 , 3]
    my_list = [1 , 2 , "hello", "world", 1.5]
    print(my_list[3])  # 输出: world | output: world
    ```
- 💡实践提示 | Practice Tips

#### List assignments (列表赋值) 🟢 基础概念

- 定义 | Definition
  - 中文解释：将一个列表变量赋值给另一个列表变量时，并不会创建副本，而是两个变量引用同一个列表对象。因此，通过其中一个变量进行的修改会反映在另一个变量上。
  - 英文解释：When a list variable is assigned to another list variable, no duplicate is made; instead, both variables refer to the same list. Thus, changes made through one variable are reflected in the other.
- 示例 | Example
  - 代码示例：
    ```python
    list1 = [1,2,3,4]
    list2 = list1
    list2[1] = 50
    print(list1)  # 输出: [1, 50, 3, 4] | output: [1, 50, 3, 4]
    ```
- 💡实践提示 | Practice Tips

### Dictionaries (字典) 🟢 基础概念

- 定义 | Definition
  - 中文解释：字典是键值对的集合，键可以是字符串或数字等基本类型。字典允许通过键快速查找值，并且可以通过赋值添加新的键值对。
  - 英文解释：A dictionary is a set of key-value pairs, where keys can be basic types like strings or numbers. Dictionaries allow quick retrieval of values based on keys, and new key-value pairs can be added via assignment.
- 示例 | Example
  - 代码示例：
    ```python
    my_dictionary = {"key1": 5, "key2":6, 7:15}
    print(my_dictionary["key1"])  # 输出: 5 | output: 5
    my_dictionary["key3"] = 7
    print(my_dictionary["key3"])  # 输出: 7 | output: 7
    ```
- 💡实践提示 | Practice Tips

### Iteration (迭代) 🟢 基础概念

- 定义 | Definition
  - 中文解释：Python中的迭代主要通过`for`循环和`while`循环实现。
  - 英文解释：Iteration in Python is primarily achieved through `for` loops and `while` loops.

#### For Loops (For 循环) 🟢 基础概念

- 定义 | Definition
  - 中文解释：`for`循环在Python中是一个计数循环，可以结合`range()`函数使用，也可以直接迭代列表等可迭代对象。
  - 英文解释：A `for` loop in Python is a counting loop that can be used with the `range()` function or to iterate directly over iterables like lists.
- 示例 | Example
  - 代码示例：
    ```python
    # 使用 range | Using range
    for variable in range(start,end):
        ...

    # 迭代列表 | Iterating through a list
    my_list=[5, 4, 3, 2, 1]
    for number in my_list:
        print(number)
    ```
- 💡实践提示 | Practice Tips

#### While Loops (While 循环) 🟢 基础概念

- 定义 | Definition
  - 中文解释：`while`循环在没有明确结束条件时非常有用，例如处理交互式输入直到满足某个条件。
  - 英文解释：A `while` loop is very useful when there is no clear end, such as when trying to do interactive input until some criteria are met.
- 示例 | Example
  - 代码示例：
    ```python
    i = 1
    while i < 10:
        print(i)
        i += 1
    ```
- 💡实践提示 | Practice Tips

### Looping (循环) 🟢 基础概念

- 定义 | Definition
  - 中文解释：Python提供了多种循环结构来遍历数据集合或执行重复任务。常见的循环类型包括 `while` 循环、`for` 循环（直接遍历、使用 `zip`、使用 `reversed`、使用 `range`、使用 `enumerate`）。
  - 英文解释：Python offers various looping constructs to iterate through data collections or perform repetitive tasks. Common loop types include `while` loops, and `for` loops (direct iteration, using `zip`, using `reversed`, using `range`, using `enumerate`).
- 示例 | Example
  - 代码示例：
    ```python
    NAMES= ["Reza", "Ryan"]
    AGES= [47, 2]

    # while loop | while 循环
    i=0
    while i < len(NAMES):
        print(NAMES[i], AGES[i])
        i+=1

    # Output:
    # Reza 47
    # Ryan 2

    # for loop | for 循环
    for name in NAMES:
        print(name)

    # Output:
    # Reza
    # Ryan

    # for loop using zip | 使用 zip 的 for 循环
    for name, age in zip(NAMES, AGES):
        print(f"{name} {age}")

    # Output:
    # Reza 47
    # Ryan 2

    # for loop using reversed | 使用 reversed 的 for 循环
    for name in reversed(NAMES):
        print(name)

    # Output:
    # Ryan
    # Reza

    # for loop using range | 使用 range 的 for 循环
    for i in range(2):
        print(NAMES[i])

    # Output:
    # Reza
    # Ryan

    # for loop using enumerate | 使用 enumerate 的 for 循环
    for i, name in enumerate(NAMES):
        print(f"{i} {name}")

    # Output:
    # 0 Reza
    # 1 Ryan
    ```
- 💡实践提示 | Practice Tips
  - 实际应用场景：根据具体需求选择最合适的循环方式，例如使用 `enumerate` 同时获取索引和值，使用 `zip` 同时遍历多个列表。

### Functions (函数) 🟢 基础概念

- 定义 | Definition
  - 中文解释：在Python中，使用`def`关键字定义函数，后跟函数名和参数列表。函数通过其名称和提供的参数进行调用。
  - 英文解释：To declare a function in Python, use the `def` keyword followed by the function name and argument list. Functions are called by their name and supplied arguments.
- 示例 | Example
  - 代码示例：
    ```python
    def function_name(argument_list):
        ...
    ```
- 💡实践提示 | Practice Tips

#### Keyword Arguments and Default Values (关键字参数和默认值) 🟡 中级概念

- 定义 | Definition
  - 中文解释：Python支持关键字参数和默认参数值。关键字参数使用"参数名=值"的形式传参，函数定义中的默认值在调用时可以被覆盖，但要注意可变对象默认值的陷阱。
  - 英文解释：Python supports keyword arguments and default parameter values. Keyword arguments use the "parameter_name=value" form, and default values in function definitions can be overridden during calls, but be aware of the pitfalls of mutable object defaults.
- 示例 | Example
  - 关键字参数示例：
    ```python
    def foo(a, b=10):
        return a + b
    
    # 调用方式
    foo(1, 2)      # 位置参数
    foo(a=1, b=2)  # 关键字参数
    foo(1, b=2)    # 混合使用
    ```
  - 默认参数值陷阱示例：
    ```python
    # 错误示例 - 可变默认值被复用
    def add_item(item, lst=[]):
        lst.append(item)
        return lst
    
    print(add_item(1))  # [1]
    print(add_item(2))  # [1, 2] - 意外的结果！
    
    # 正确示例 - 使用None作为默认值
    def add_item_safe(item, lst=None):
        if lst is None:
            lst = []
        lst.append(item)
        return lst
    
    print(add_item_safe(1))  # [1]
    print(add_item_safe(2))  # [2] - 正确的结果！
    ```
- 💡实践提示 | Practice Tips
  - 使用关键字参数可以让代码更清晰，特别是参数多且含义不直观时
  - 对于可变对象（如列表、字典），使用`None`作为默认值，然后在函数内部创建新对象
  - 默认值在函数定义时只计算一次，因此可变默认值会在多次调用间共享

### Tuple (元组) 🟢 基础概念

- 定义 | Definition
  - 中文解释：元组是类似于列表的数据结构，但其元素不可更改（不可变）。
  - 英文解释：A tuple is a list-like data structure where its elements cannot be changed (immutable).
- 示例 | Example
  - 实际应用场景：常用于存储异构数据集合，或作为字典的键使用。
- 💡实践提示 | Practice Tips

### Set (集合) 🟢 基础概念

- 定义 | Definition
  - 中文解释：集合是无序的元素集合，其中每个元素都是唯一的，不允许重复。
  - 英文解释：A set is an unordered collection of unique elements, where no duplicates are allowed.
- 示例 | Example
  - 实际应用场景：常用于快速去重、成员测试和数学集合操作（如并集、交集）。
- 💡实践提示 | Practice Tips

### Classes (类) 🟢 基础概念

- 定义 | Definition
  - 中文解释：Python中的类允许创建对象。`__init__`是一个特殊函数，用于初始化和定义类中的数据成员。`self`是第一个参数，后跟参数列表。成员函数也以`self`作为第一个参数定义。
  - 英文解释：Classes in Python allow you to create objects. `__init__` is a special function used to initialize and define data members within the class. `self` is the first argument, followed by an argument list. Member functions are also defined with `self` as the first argument.
- 示例 | Example
  - 代码示例：
    ```python
    class ClassName:
        def __init__(self, argument_list):
            self.attribute1 = ...  # This is the equivalent of data members in C++
                                    # 这是C++中数据成员的等价物
            self.attribute2 = ...

        def function1(self, arguments):
            # This is the way we define member functions
            # 这是我们定义成员函数的方式
            ...

    # 继承 | Inheritance
    class BaseClass:
        def __init__(self, argument_list):
            self.attribute1 = ...
            self.attribute2 = ...

        def function1(self, arguments):
            ...

    class DerivedClass(BaseClass):
        def __init__(self, argument_list):
            super().__init__(arguments_for_attribute1_and_attribute2)
            # Notice you don't use self in this call
            # 注意此调用中不使用self
            self.attribute3 = ...

        def function1(self, arguments):
            ...  # Overrides base class function
                 # 覆盖基类函数

        def function2(self, arguments):
            ...  # New function exclusive to derived class
                 # 派生类独有的新函数
    ```
- 💡实践提示 | Practice Tips

#### Static and Class Methods (静态方法和类方法) 🟡 中级概念

- 定义 | Definition
  - 中文解释：Python支持实例方法、类方法和静态方法。实例方法通过`self`访问实例属性，类方法使用`@classmethod`装饰器和`cls`参数访问类属性，静态方法使用`@staticmethod`装饰器不接收自动参数。
  - 英文解释：Python supports instance methods, class methods, and static methods. Instance methods access instance attributes through `self`, class methods use the `@classmethod` decorator and `cls` parameter to access class attributes, and static methods use the `@staticmethod` decorator and receive no automatic arguments.
- 示例 | Example
  - 三种方法类型示例：
    ```python
    class MyClass:
        class_variable = "I'm a class variable"
        
        def __init__(self, value):
            self.instance_variable = value
        
        # 实例方法 - 访问实例属性
        def instance_method(self):
            return f"Instance method: {self.instance_variable}"
        
        # 类方法 - 访问类属性
        @classmethod
        def class_method(cls):
            return f"Class method: {cls.class_variable}"
        
        # 静态方法 - 独立的工具函数
        @staticmethod
        def static_method(x, y):
            return x + y
    
    # 使用示例
    obj = MyClass("test")
    print(obj.instance_method())     # Instance method: test
    print(MyClass.class_method())    # Class method: I'm a class variable
    print(MyClass.static_method(5, 3))  # 8
    ```
  - 静态方法实际应用示例：
    ```python
    class MathUtil:
        @staticmethod
        def add(a, b):
            return a + b
        
        @staticmethod
        def multiply(a, b):
            return a * b
    
    # 可以通过类名或实例调用
    print(MathUtil.add(1, 2))  # 3
    util = MathUtil()
    print(util.add(3, 4))      # 7
    ```
- 💡实践提示 | Practice Tips
  - **实例方法**：需要访问或修改实例属性时使用，第一个参数是`self`
  - **类方法**：需要访问或修改类属性时使用，第一个参数是`cls`，用`@classmethod`装饰
  - **静态方法**：不需要访问实例或类属性的工具函数，用`@staticmethod`装饰，类似C++的静态成员函数

### 常见容器类型特性概览

| 类型 | 字面量写法示例 | 是否有序 | 是否可变 | 是否允许重复 | 是否元素必须唯一 | 是否支持下标访问 |
|------------|-----------------------|----------|----------|--------------|------------------|------------------|
| `list` | `[1, 2, 3]` | 是，按插入顺序[2] | 是，可以增删改[2] | 是，可以有重复[2] | 否[2] | 是，例如 `lst[0]`[2] |
| `tuple` | `(1, 2, 3)` | 是，按定义顺序[2] | 否，不可增删改（内容不可变）[2] | 是，可以有重复[2] | 否[2] | 是，例如 `tpl[0]`[2] |
| `set` | `{1, 2, 3}` | 否，无序[2] | 是，可以增删改元素[2] | 否，自动去重[2] | 是，元素必须唯一[2] | 否，不能用下标，只能遍历[2] |
| `frozenset`| `frozenset({1, 2, 3})`| 否，无序[2] | 否，整体不可变[2] | 否，自动去重[2] | 是，元素必须唯一[2] | 否[2] |
| `dict` | `{'name': 'John'}` | 键是有插入顺序的（3.7+）[2] | 是，可以增删改键值对[2] | 键不能重复，值可重复[2] | 键必须唯一[2] | 按键访问，如 `d['name']`[2] |
| `range` | `range(5)` | 是，按数值顺序[2] | 否，本身不可变[2] | N/A（是一个数列视图）[2] | N/A（每个索引对应确定值）[2] | 是，例如 `range(5)[0]`[2] |

## FAQ (常见问题)

## 实践示例 (Practice Examples)

## 学习建议 (Study Tips)

## 快速复习指南 (Quick Review Guide) 📝

- Day 1: [Python Basics]
- Day 2: [Control Flow & Data Structures]
- Day 3: [Functions & Classes]

## 重点概念框架 (Key Concepts Framework)

核心概念
├── 基础知识
│   ├── Interpreted vs Compiled
│   └── Basic Types and Variables
└── 进阶内容
    ├── Selection
    └── Classes

## 文档维护规范 (Document Maintenance Standards) 🔄

更新日期：2026-01-13
版本号：v1.1
更新内容：
- 添加了Python基础知识的初步整理。
- 遵循`note_prompt.md`格式规范。
- 去除了重复的"Looping (循环)"部分内容。
- 增量添加了w2-memo.md中的知识点：
  * 函数的关键字参数和默认值
  * 类的静态方法(@staticmethod)和类方法(@classmethod)
  * 更详细的取模运算符差异说明
