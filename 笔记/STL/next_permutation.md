---
tags:
  - STL
  - 全排列
  - 枚举
  - 易错点
---
# next_permutation

> **一句话**：`next_permutation` 求的是“当前排列的字典序下一个排列”，不是“从最小排列开始枚举”。想枚举全部排列，调用前必须先 `sort` 升序。

## 函数原型与语义

```cpp
template <class BidirIt>
bool next_permutation(BidirIt first, BidirIt last);
```

- 处理区间 $[first, last)$，需要 `#include <algorithm>`；
- 若存在字典序下一个排列：原地改成下一个，返回 `true`；
- 若当前已是最大排列：返回 `false`，**并把区间重置为最小排列（升序）**。

最后一点很重要：`while (next_permutation(...))` 退出时数组已经被打回升序，但循环体不会再执行了。

## 正确写法

```cpp
sort(a, a + n);                    // 0-indexed：先变成最小排列
do {
    // 处理当前排列
} while (next_permutation(a, a + n));
```

1-indexed 数组：

```cpp
sort(a + 1, a + n + 1);
do {
    // 处理 a[1..n]
} while (next_permutation(a + 1, a + n + 1));
```

`vector` 同理：`next_permutation(v.begin(), v.end())`；`string` 也能用（按字符字典序）。

## 为什么必须先排序（今天的死因）

`next_permutation` 只管“往后走一步”，它不知道你想枚举全集。**未排序时，起点就是数组当前的顺序**，所有字典序比它小的排列都不会出现。

例：数组为 `[2, 1, 3]` 时直接进 `do-while`，得到的是

```
213 → 231 → 312 → 321
```

而完整集合里的 `123`、`132` 永远轮不到。题目若要求“在所有排列中找最优”，就会漏解；小样例未必看得出来。

连带后果：

- 循环次数不对，“全排列总数”统计会偏少；
- 若一开始就是降序，第一次调用直接返回 `false`，循环体一次都不执行。

## 常见坑

- **忘记 `sort`**：最典型，见上。
- **用 `while` 而非 `do-while`**：会漏掉初始排列本身。
- **区间端点**：`a + n` 是左闭右开，表示 `a[0..n-1]`；1-indexed 要写 `a + 1, a + n + 1`。
- **降序起始**：一次都不执行，容易误判成“没有排列”。
- **重复元素**：会按“不同排列”去重，每个排列只出现一次，不必再用 `set`；但起点仍要排好序。
- **规模**：全排列是 $n!$，$n=10$ 约 $3.6\times10^6$，$n=11$ 约 $4.0\times10^7$，再大基本跑不动。
- **循环体里改数组**：`next_permutation` 依赖当前顺序，中途改动会让“下一个排列”不可预期。

## prev_permutation

对称版本：从最大排列开始，每次取字典序前一个。枚举全集时先降序排序：

```cpp
sort(a, a + n, greater<int>());
do {
    // ...
} while (prev_permutation(a, a + n));
```

## 复杂度

单次调用 $O(n)$（至多约 $n/2$ 次交换）；枚举全部排列共 $O(n \cdot n!)$。

## 今日错因复盘

用 `next_permutation` 枚举排列时**没有先排序**，直接进入 `do-while`。起点不是最小排列，所有比它小的排列被跳过；如果最优解恰好落在这些排列里，就会 WA 或漏解。

- **教训**：把「`sort` + `do-while`」当成一个整体模板记，不要只记函数名。
- **自查**：用之前先问自己“当前数组是最小排列吗？”不是就先 `sort`。
