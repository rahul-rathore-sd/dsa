# 📚 Data Structures and Algorithms (DSA) with C++

Welcome to the **Data Structures and Algorithms (DSA)** repository, implemented using **C++**! This repository contains various data structures and algorithm solutions, along with explanations, all coded in C++ to help you master DSA concepts and improve your problem-solving skills.

Whether you're preparing for interviews, competitive programming, or just learning the basics, this repo has you covered with simple yet efficient code and detailed explanations.

---

## 🚀 Features

- A variety of **data structures** implemented in **C++**, such as Arrays, Linked Lists, Stacks, Queues, Trees, Graphs, Hash Tables, and more.
- **Algorithms** for Sorting, Searching, Dynamic Programming, Backtracking, Greedy techniques, and Graph algorithms.
- Optimized code focusing on **time** and **space** efficiency.
- Detailed **comments** explaining each function and algorithm for better understanding.
- A clean, modular structure for easy navigation and contribution.

---

## 🧑‍💻 DSA Topics Covered

### **1. Arrays**
- Sorting Algorithms (Bubble Sort, Insertion Sort, Merge Sort, Quick Sort)
- Searching Algorithms (Linear Search, Binary Search)
- Array Manipulation Techniques

### **2. Linked Lists**
- Singly Linked List
- Doubly Linked List
- Circular Linked List
- Operations: Insert, Delete, Reverse, Traverse

### **3. Stacks & Queues**
- Stack Implementation (Array-based, Linked List-based)
- Queue Implementation (Array-based, Linked List-based, Circular Queue)
- Applications: Expression Evaluation, Parenthesis Matching, etc.

### **4. Trees**
- Binary Trees, Binary Search Trees (BST)
- AVL Trees (Self-balancing Binary Search Tree)
- Trie Data Structure
- Tree Traversal Techniques: Preorder, Inorder, Postorder

### **5. Graphs**
- Graph Representations: Adjacency Matrix, Adjacency List
- Graph Traversal: BFS (Breadth-First Search), DFS (Depth-First Search)
- Shortest Path Algorithms: Dijkstra's, Bellman-Ford
- Minimum Spanning Tree: Prim's, Kruskal's
- Topological Sorting

### **6. Hashing**
- Hash Table Implementation
- Collision Handling Techniques (Linear Probing, Chaining)

### **7. Dynamic Programming**
- Classic DP Problems: Fibonacci, Knapsack, Longest Common Subsequence (LCS), Matrix Chain Multiplication

### **8. Greedy Algorithms**
- Activity Selection Problem
- Huffman Coding
- Fractional Knapsack

### **9. Backtracking**
- N-Queens Problem
- Rat in a Maze
- Subset Sum Problem

---

## 📑 Example Code: Bubble Sort

Here’s an example of how to implement **Bubble Sort** in C++:

```cpp
#include <iostream>
using namespace std;

void bubbleSort(int arr[], int n) {
    for (int i = 0; i < n-1; i++) {
        for (int j = 0; j < n-i-1; j++) {
            if (arr[j] > arr[j+1]) {
                swap(arr[j], arr[j+1]);
            }
        }
    }
}

int main() {
    int arr[] = {64, 34, 25, 12, 22, 11, 90};
    int n = sizeof(arr)/sizeof(arr[0]);
    
    bubbleSort(arr, n);

    cout << "Sorted array: ";
    for (int i = 0; i < n; i++) {
        cout << arr[i] << " ";
    }
    cout << endl;

    return 0;
}

//Also adding code everyday 