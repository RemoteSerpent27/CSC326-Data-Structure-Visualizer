# CSC 326: Console Data-Structure Visualizer

**Course:** CSC 326 – Data Structures (Prof. Dr. Tianxiao Zhang)  
**Authors:** Angel Ponce & Miguel Gaytan

## Overview
A menu-driven C++ console visualizer that displays step-by-step structural states (indexes, `head`/`tail` pointers, `top`, `front`/`rear`, `nullptr`, and empty/full conditions) before and after every operation.

## Project Structure
- `main.cpp` – Main menu hub and program navigation loop
- `need.h` – Input sanitization (`std::cin` validation, trailing character rejection, bounds checking)
- `ArrayVisualizer.h/.cpp` – Contiguous `std::vector<int>` visualizer with index labels and shift tracking
- `LinkedListVisualizer.h/.cpp` – Singly linked list using custom `Node` structs and manual `new`/`delete` memory management
- `StackVisualizer.h/.cpp` – LIFO stack visualizer with Balanced Delimiters (`()`, `[]`, `{}`) checker
- `CircularQueueVisualizer.h/.cpp` – Fixed-capacity (`capacity = 5`) manual circular buffer using `(index + 1) % capacity`

## Build & Run
Compile using `g++` (C++17 or newer):
```bash
g++ -std=c++17 main.cpp ArrayVisualizer.cpp LinkedListVisualizer.cpp StackVisualizer.cpp CircularQueueVisualizer.cpp -o visualizer
./visualizer
```

## Supported Operations & Complexity

| Module | Operations | Key Time Complexities |
| :--- | :--- | :--- |
| **Array / Vector** | Display, Linear Search, Insert at Index, Remove at Index | Access: `O(1)`, Insert/Remove (mid): `O(n)` |
| **Singly Linked List** | Display, Search, Insert (Front/End/After), Delete (Front/Value), Clear | Front Insert/Delete: `O(1)`, Search/Mid/End: `O(n)` |
| **Stack (LIFO)** | Push, Pop, Top, Empty, Size, Balanced Delimiters Check | Push/Pop/Top: `O(1)`, Delimiter Check: `O(n)` |
| **Circular Queue (FIFO)** | Enqueue, Dequeue, Front, Back, Empty, Size | Enqueue/Dequeue/Front: `O(1)` |

## Sample Console Output
```text
List: head -> [10 | next] -> [20 | next] -> nullptr
Queue (size 3/5): front(1) -> <- rear(3)
```
