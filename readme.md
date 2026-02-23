# Topics To Read

# 1. [Priority Queue](##pq)

# 📚 Priority Queue in C++ — Cheatsheet

> Complete syntax and usage guide for `priority_queue` in C++.

---

## 📌 Table of Contents
- [Include](#include)
- [Declaration](#declaration)
- [Operations](#operations)
- [Max Heap Example](#max-heap-example)
- [Min Heap Example](#min-heap-example)
- [With Pairs](#with-pairs)
- [Custom Comparator](#custom-comparator)
- [Quick Reference](#quick-reference)
- [Common Interview Problems](#common-interview-problems)

---

## Include

```cpp
#include <queue>
using namespace std;
```

---

## Declaration

**Max Heap (default):**
```cpp
priority_queue<int> pq;
```

**Min Heap:**
```cpp
priority_queue<int, vector<int>, greater<int>> pq;
```

---

## Operations

```cpp
pq.push(5);      // insert element
pq.top();        // get top element (does NOT remove)
pq.pop();        // remove top element
pq.size();       // number of elements
pq.empty();      // true if empty
```

---

## Max Heap Example

```cpp
priority_queue<int> pq;   // max heap

pq.push(3);
pq.push(1);
pq.push(5);
pq.push(2);

cout << pq.top();   // 5  → always largest on top

pq.pop();
cout << pq.top();   // 3
```

---

## Min Heap Example

```cpp
priority_queue<int, vector<int>, greater<int>> pq;   // min heap

pq.push(3);
pq.push(1);
pq.push(5);
pq.push(2);

cout << pq.top();   // 1  → always smallest on top

pq.pop();
cout << pq.top();   // 2
```

---

## With Pairs

**Max heap by first element:**
```cpp
priority_queue<pair<int,int>> pq;

pq.push({3, 1});
pq.push({5, 2});
pq.push({1, 3});

cout << pq.top().first;    // 5
cout << pq.top().second;   // 2
```

**Min heap by first element:**
```cpp
priority_queue<pair<int,int>, vector<pair<int,int>>, greater<pair<int,int>>> pq;

pq.push({3, 1});
pq.push({5, 2});
pq.push({1, 3});

cout << pq.top().first;    // 1
cout << pq.top().second;   // 3
```

---

## Custom Comparator

**Using lambda:**
```cpp
auto cmp = [](int a, int b) { return a > b; };   // behaves as min heap
priority_queue<int, vector<int>, decltype(cmp)> pq(cmp);

pq.push(3);
pq.push(1);
pq.push(5);

cout << pq.top();   // 1
```

**Using struct:**
```cpp
struct Compare {
    bool operator()(int a, int b) {
        return a > b;   // min heap
    }
};

priority_queue<int, vector<int>, Compare> pq;
```

---

## Quick Reference

| | Max Heap | Min Heap |
|--|---------|---------|
| **Declaration** | `priority_queue<int>` | `priority_queue<int, vector<int>, greater<int>>` |
| **Top returns** | Largest element | Smallest element |
| **Use case** | K largest elements | K smallest elements |
| **Example** | `top() → 5` from {1,3,5} | `top() → 1` from {1,3,5} |

---

## Common Interview Problems

| # | Problem | Type | Link |
|---|---------|------|------|
| 1 | Kth Largest Element | Max/Min Heap | [LeetCode 215](https://leetcode.com/problems/kth-largest-element-in-an-array/) |
| 2 | Top K Frequent Elements | Max Heap | [LeetCode 347](https://leetcode.com/problems/top-k-frequent-elements/) |
| 3 | K Closest Points to Origin | Min Heap | [LeetCode 973](https://leetcode.com/problems/k-closest-points-to-origin/) |
| 4 | Find Median from Data Stream | Both | [LeetCode 295](https://leetcode.com/problems/find-median-from-data-stream/) |
| 5 | Merge K Sorted Lists | Min Heap | [LeetCode 23](https://leetcode.com/problems/merge-k-sorted-lists/) |

---

> 💡 **Tip:** `priority_queue` does **not** support iteration or random access — only `top()`, `push()`, and `pop()`.
