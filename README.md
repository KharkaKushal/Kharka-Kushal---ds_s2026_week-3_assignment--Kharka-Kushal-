# Week 3: The Royal Rail Ledger

## Summary
This assignment focuses on linked-list operations in a railway story setting. I implemented functions for building and reading a singly linked list, finding the first repeated cargo code, removing banned cargo from a doubly linked list, and checking whether a train is a palindrome. The assignment uses both singly linked lists (SLL) and doubly linked lists (DLL). The hardest part was correctly updating all `prev` and `next` pointers in `remove_all_from_dll` when removing head or tail nodes.

---

## Approach

### `build_sll_from_list(values)`
- I started with an empty `SinglyLinkedList`.
- I built the list by iterating through the input values and creating a new `SinglyLinkedListNode` for each value.
- I made sure the values stayed in the correct order by appending each new node to the `next` pointer of the previous node.

### `sll_to_list(sll)`
- I started at `sll.head`.
- I traversed the list by following `current.next` until reaching `None`.
- I collected values in a Python list by appending `current.value` at each step.

### `find_first_repeat_sll(sll)`
- I tracked values I had already seen using a `set`.
- When I found a repeated value, I returned it immediately.
- If I reached the end with no repeat, I returned `None`.

### `remove_all_from_dll(dll, target)`
- I traversed the list using a `current` pointer, saving `next_node` before any modifications.
- When I found the target value, I updated the `prev` and `next` pointers of surrounding nodes, and updated `dll.head` / `dll.tail` when removing the head or tail.
- I checked special cases such as removing the head node, removing the tail node, removing consecutive target nodes, and handling the case where all nodes are removed.

### `is_train_palindrome(dll)`
- I compared values from both ends using `left` (starting at head) and `right` (starting at tail).
- I stopped when the pointers crossed or met (`left == right` or `left.next == right`).
- I returned `True` if all pairs matched, otherwise `False`.

---

## Complexity

### `build_sll_from_list(values)`
- **Time complexity:** O(n)
- **Space complexity:** O(n)
- **Why:** We visit each element once to create nodes. The list itself stores n nodes.

### `sll_to_list(sll)`
- **Time complexity:** O(n)
- **Space complexity:** O(n)
- **Why:** We traverse all n nodes and store n values in a new Python list.

### `find_first_repeat_sll(sll)`
- **Time complexity:** O(n)
- **Space complexity:** O(n)
- **Why:** In the worst case we traverse all n nodes, and the set stores up to n distinct values.

### `remove_all_from_dll(dll, target)`
- **Time complexity:** O(n)
- **Space complexity:** O(1)
- **Why:** We traverse all n nodes once, modifying pointers in-place with no additional data structures.

### `is_train_palindrome(dll)` *(stretch)*
- **Time complexity:** O(n)
- **Space complexity:** O(1)
- **Why:** We compare from both ends moving inward, visiting each node at most once with constant extra space.

---

## Edge-Case Checklist

- [x] empty SLL
- [x] empty DLL
- [x] single-node SLL
- [x] single-node DLL
- [x] no repeated values in SLL
- [x] repeated value appears later in SLL
- [x] repeated value includes the head value
- [x] removing from DLL when target is at head
- [x] removing from DLL when target is at tail
- [x] removing consecutive target values in DLL
- [x] removing all nodes from DLL
- [x] palindrome with odd length
- [x] palindrome with even length
- [x] non-palindrome DLL

---

## Assistance & Sources

### AI use
- I used AI: Yes
- It helped with: understanding doubly linked list pointer updates and debugging edge cases for `remove_all_from_dll`.

### Other sources
- Class notes: linked-list traversal and pointer manipulation techniques
- Websites: Python typing documentation

---

## Debugging Notes
- I first got stuck on `remove_all_from_dll` when removing the tail node — I forgot to update `dll.tail` to `current.prev`.
- The failing test that helped me most was the one testing removal of consecutive target values, which revealed I wasn't properly linking nodes after removal.
- I fixed the issue by saving `next_node` before modifying pointers and adding explicit head/tail checks.
- One mistake I will avoid next time is forgetting to handle the case where all nodes are removed from a DLL.

---

## Final Reflection
This assignment taught me how careful pointer manipulation is required for doubly linked lists — every pointer update must be paired with its reverse. The DLL removal was harder than SLL operations because forgetting even one link update breaks the entire structure. Testing edge cases like removing from head/tail was essential to getting the implementation correct.
