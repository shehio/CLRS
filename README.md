# CLRS

Java implementations of algorithms and data structures, mostly from
*Introduction to Algorithms* (Cormen, Leiserson, Rivest, Stein — "CLRS").

> **Note:** This is an archival repository of old study code (last active 2016).
> It is preserved as-is for reference and is not maintained. Each class is
> standalone with its own `main` demonstrating usage — there is no build system
> or test suite.

## Contents

Chapter numbers refer to CLRS, 3rd edition.

### Sorting

| File | Algorithm | CLRS reference |
|---|---|---|
| `sorts/comparison/InsertionSort.java` | Insertion sort | Ch. 2 |
| `sorts/comparison/MergeSort.java` | Merge sort | Ch. 2 |
| `sorts/comparison/BubbleSort.java` | Bubble sort | Problem 2-2 |
| `sorts/comparison/SelectionSort.java` | Selection sort | Exercise 2.2-2 |
| `sorts/comparison/QuickSort.java` | Quicksort (Lomuto partition) | Ch. 7 |
| `sorts/non-comparison/CountingSort.java` | Counting sort | Ch. 8 |
| `sorts/non-comparison/RadixSort.java` | Radix sort (LSD, base 10) | Ch. 8 |
| `sorts/non-comparison/BucketSort.java` | Bucket sort | Ch. 8 |

### Data structures

| File | Structure | CLRS reference |
|---|---|---|
| `data structures/StackArray.java` | Stack (resizing array) | Ch. 10 |
| `data structures/StackList.java` | Stack (linked list) | Ch. 10 |
| `data structures/QueueArray.java` | Queue (resizing circular array) | Ch. 10 |
| `data structures/QueueList.java` | Queue (linked list) | Ch. 10 |
| `data structures/HashMap.java` | Hash table with chaining | Ch. 11 |
| `data structures/AnotherHashMap.java` | Hash table with open addressing (linear probing) | Ch. 11 |
| `data structures/PrefixTree.java` | Trie (prefix tree) | — |
| `data structures/SuffixTree.java` | Suffix trie (naive, O(n²) construction) | — |

### Dynamic programming

| File | Problem | CLRS reference |
|---|---|---|
| `dynamic programming/RodCutting.java` | Rod cutting | Ch. 15 |
| `dynamic programming/LongestCommonSubsequence.java` | Longest common subsequence | Ch. 15 |

### Greedy algorithms

| File | Problem | CLRS reference |
|---|---|---|
| `greedy/ActivitySelection.java` | Activity selection (assumes input sorted by finish time) | Ch. 16 |
| `greedy/FractionalKnapSack.java` | Fractional knapsack | Ch. 16 |

### Miscellaneous

| File | Algorithm |
|---|---|
| `miscellaneous/Zellar.java` | Zeller's congruence (day of week from a date) |
| `miscellaneous/SearchNLogN.java` | Substring search via sorted suffix array + binary search |

## Running

Each file is a standalone class with a `main` demonstrating usage:

```sh
cd sorts/comparison
javac QuickSort.java
java QuickSort
```
