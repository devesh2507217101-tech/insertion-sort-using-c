# Insertion Sort in C

A simple C implementation of the **Insertion Sort** algorithm.

## 📋 Description

This program sorts an array of integers in ascending order using the insertion sort technique. It works by dividing the array into a sorted and an unsorted region, and repeatedly picking the next element from the unsorted region and inserting it into its correct position in the sorted region.

## 🚀 How It Works

1. Start from the second element (index 1), treating the first element as a sorted sub-array.
2. Store the current element as `key`.
3. Compare `key` with elements before it, shifting larger elements one position to the right.
4. Insert `key` into its correct position.
5. Repeat until the entire array is sorted.

## 🧠 Time Complexity

| Case         | Complexity |
|--------------|------------|
| Best Case    | O(n)       |
| Average Case | O(n²)      |
| Worst Case   | O(n²)      |

**Space Complexity:** O(1) — sorts in place.

## 📁 Files

- `insertion_sort.c` — Contains the `insertionSort()` function and a `main()` driver that demonstrates sorting a sample array.

## 🛠️ Compilation & Usage

Compile the program using `gcc`:

```bash
gcc insertion_sort.c -o insertion_sort
```

Run the executable:

```bash
./insertion_sort
```

### Sample Output

```
67 44 82 17 20 
Array after Sorting:17 20 44 67 82 
```

## ✏️ Customization

To sort a different array, modify the `arr` array and update `n` in the `main()` function:

```c
int n = 5;
int arr[5] = {67, 44, 82, 17, 20};
```

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
