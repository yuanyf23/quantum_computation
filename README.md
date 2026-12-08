# quantum_computation

2019 年数据结构课上的分治练习，Visual Studio 工程，C++。名字是当年随手起的，和量子计算无关，留着只为留个痕迹。

## 里面有什么

| 文件 | 内容 |
| --- | --- |
| `FindPrimaryNumber/源.cpp` | 主元素查找 `find_the_primary_element`（分治：成对比较后递归到 `n/2`），以及注释掉的最小连续子序列和 `Find_min_subsequence` |
| `FindPrimaryNumber.sln` / `.vcxproj` | VS 2017 工程，直接打开就能编译 |

## 编译

用 Visual Studio 2017 及以上打开 `FindPrimaryNumber.sln`，F5 运行。程序在 `main` 里写死了两组测试数据，运行后打印主元素。

## 已知问题

这段代码是练习稿，**保留原样没有修**，免得看不出当年写错在哪：

1. `find_the_primary_element` 的成对比较循环里少了 `else` 分支与 `j++`，循环体里就直接 `return 0` 了，所以除了长度 1/2 的情况基本不会走到递归
2. `Max3` 的名字是最大值，实现返回的是最小值（注释也写错了），当年是为最小子序列和准备的
3. 没有对 `a[i + 1]` 做越界保护，奇数长度数组会读越界

正确的主元素算法（Boyer–Moore 投票法）是 O(n)、O(1) 空间的，比这里的分治更简单。想改的话欢迎开 Issue 或 PR——这个仓库接受修正，但会把原稿留在 `legacy/` 下做对照。

## 许可

[MIT](LICENSE)
