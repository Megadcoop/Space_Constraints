**Task 1: Word Builder Space Complexity**

Explanation: The $wordBuilder$ function takes an input array of size $N$ and initializes an empty collection array. It utilizes two nested loops that both iterate over the length of the input array. For every element $i$, it pairs it with every other element $j$ (skipping when $i == j$) and pushes the concatenated string into the collection array. The total number of items pushed to this new array is $N * (N - 1)$. In Big $O$ notation, we drop the nondominant terms, resulting in a space complexity of $O(N^2)$. The extra memory required scales quadratically with the input size.

**Task 2: Reverse Array Space Complexity**

Explanation: The $reverse$ function initializes an empty $newArray$. It then loops through the input array (of size $N$) backwards, pushing each element into the newArray one by one. Because it creates an entirely new array that will ultimately contain the exact same number of elements as the original input, the extra memory required grows directly in proportion to the input size. Therefore, the space complexity is linear, or $O(N)$.

**Task 3: Reverse Array with $O(1)$ Extra Space**

To achieve an $O(1)$ space complexity, the array must be reversed inplace. This means we cannot create a new array to hold the reversed values. Instead, we can use a two pointer approach to swap elements from the outside moving inwards.

```cpp
#include <vector>

void reverseInPlace(std::vector<int>& array) {
    int left = 0;
    int right = array.size() - 1;

    while (left < right) {
        // Swap the elements at the left and right pointers
        int temp = array[left];
        array[left] = array[right];
        array[right] = temp;

        // Move the pointers towards the center
        left++;
        right--;
    }
}
```

**Task 4: Double Array Implementations**
```
Version      Time complexity   Space complexity

Version #1       O(N)          O(N)

Version #2       O(N)          O(1)

Version #3       O(N)          O(N)
```
Explanations:

**Version #1:** The loop iterates through the input array once, performing a constant time multiplication at each step, giving a time complexity of $O(N)$. It initializes a new array and pushes N elements into it, resulting in an auxiliary space complexity of $O(N)$.

**Version #2:** Like the first version, the loop iterates $N$ times, giving an $O(N)$ time complexity. However, it modifies the values directly within the existing array passed by reference rather than creating a new one. Because no new data structures are created, the space complexity is $O(1)$.

**Version #3:** This is a recursive function. It calls itself $N$ times (once for each index in the array until the base case is met), leading to a time complexity of $O(N)$. While it modifies the array in place, every recursive call adds a new frame to the call stack. For an array of size $N$, the call stack will reach a depth of $N$ before the base case triggers the returns. Therefore, the space complexity required for the call stack is $O(N)$.







