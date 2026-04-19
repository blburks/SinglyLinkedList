# SinglyLinkedList

A JavaScript implementation of a Singly Linked List with a performance benchmark comparing front insert and delete operations against a native JavaScript array.

## Structure

- **Node** — holds a `value` and a `next` pointer
- **SinglyLinkedList** — manages the chain of nodes

## Methods

| Method | Description | Time Complexity |
|---|---|---|
| `prepend(value)` | Insert at the front | O(1) |
| `append(value)` | Insert at the end | O(n) |
| `insertAt(index, value)` | Insert at a specific position | O(n) |
| `removeAt(index)` | Remove at a specific position | O(n) |
| `find(predicate)` | Find a node by value or function | O(n) |

## Running the Benchmark

```
node SinglyLinkedList
```

## Reflection

When measuring 100,000 front insertions and deletions, the singly linked list was significantly faster than the JavaScript array.

The linked list's `prepend` and `removeAt(0)` each ran in single-digit milliseconds because both operations are **O(1)** — they only update the `head` pointer, so the size of the list has no effect on the time.

The array's `unshift` and `shift` were much slower because arrays store elements in contiguous memory. Inserting or removing at index 0 forces every existing element to shift one position, making each call **O(n)**. With 100,000 elements, that overhead adds up quickly.

This experiment shows that the right data structure depends on how you use it. A linked list excels at front operations but has no direct index access — reaching a middle element requires walking the list. An array provides instant access by index (`arr[i]` is O(1)) but pays a heavy cost when elements at the front are frequently added or removed.

The key takeaway is that neither structure is universally better — performance comes down to which operations your program performs most often.
