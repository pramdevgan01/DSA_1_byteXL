# Arrays, Searching & Sorting

## Basic of Array and String

### 1.Sum of All Elements

```cpp
#include <iostream>
#include <vector>
using namespace std;

int sumArray(const vector<int>& arr) {
    int sum = 0;
    for (int num : arr) {
        sum += num;
    }
    return sum;
}

int main() {
    int size;
    cin >> size;

    if (size <= 0) {
        cout << "Invalid size, the number of elements should be greater than zero." << endl;
        return 1;
    }

    vector<int> arr(size);
    for (int i = 0; i < size; i++) {
        cin >> arr[i];
    }

    int sum = sumArray(arr);
    cout << sum << endl;

    return 0;
}
```

```python
def sum_array(arr):
    return sum(arr)

size = int(input())
if size <= 0:
    print("Invalid size, the number of elements should be greater than zero.")
else:
    arr = [int(input()) for _ in range(size)]
    total = sum_array(arr)
    print(total)

```

### 2. Count the occurrence

```cpp
#include <iostream>
#include <vector>

int main() {
    int size, x, count = 0;
    std::cin >> size;
  
    std::vector<int> arr(size);
    for (int i = 0; i < size; i++) {
        std::cin >> arr[i];
    }
  
    std::cin >> x;
  
    for (int i = 0; i < size; i++) {
        if (arr[i] == x) {
            count++;
        }
    }
  
    std::cout << "Element " << x << " occurs " << count << " times\n";
    return 0;
}
```


```python
size = int(input())
arr = list(map(int, input().split()))
x = int(input())
count = arr.count(x)
print(f"Element {x} occurs {count} times")
```


### 3. Average of elements

```cpp
#include <iostream>
#include <vector>
#include <iomanip>

int main() {
    int size;
    std::cin >> size;

    if (size <= 0) {
        std::cout << "Invalid size. The number of elements should be greater than zero.\n";
        return 1;
    }

    std::vector<int> arr(size);
    int sum = 0;
    float average;
  
    for (int i = 0; i < size; i++) {
        std::cin >> arr[i];
        sum += arr[i];
    }
  
    average = static_cast<float>(sum) / size;

    std::cout << std::fixed << std::setprecision(2) << average << "\n";
    return 0;
}
```

```python
import sys

size = int(input())

if size <= 0:
    print("Invalid size. The number of elements should be greater than zero.")
    sys.exit(1)

arr = list(map(int, input().split()))
total_sum = sum(arr)
average = total_sum / size

print(f"{average:.2f}")
```


### 4. Remove All Vowels from a String

```cpp
#include <iostream>
#include <string>
#include <algorithm>

int main() {
    std::string s;
    std::getline(std::cin, s);
  
    s.erase(std::remove_if(s.begin(), s.end(), [](char c) {
        return c == 'a' || c == 'e' || c == 'i' || c == 'o' || c == 'u';
    }), s.end());
  
    std::cout << s << "\n";
  
    return 0;
}
```


```python
s = input()

for vowel in "aeiou":
    s = s.replace(vowel, "")

print(s)
```

### 5. Print All Elements

```cpp
#include <iostream>
#include <vector>

int main() {
    int n;
    std::cin >> n;
    
    if (n <= 0) {
        std::cout << "Invalid size. The number of elements should be greater than zero.\n";
        return 0;
    }
    
    std::vector<int> arr(n);
    for (int i = 0; i < n; i++) {
        std::cin >> arr[i];
    }
    
    for (int i = 0; i < n; i++) {
        if (i > 0) std::cout << " ";
        std::cout << arr[i];
    }
    std::cout << "\n";
    
    return 0;
}
```


```python
import sys

n = int(input())

if n <= 0:
    print("Invalid size. The number of elements should be greater than zero.")
    sys.exit(0)

arr = list(map(int, input().split()))

print(*arr)
```


### 6. Reverse an Array
```cpp
#include <iostream>
#include <vector>

void reverseArray(std::vector<int>& arr) {
    int start = 0;
    int end = arr.size() - 1;
    while (start < end) {
        int temp = arr[start];
        arr[start] = arr[end];
        arr[end] = temp;
        start++;
        end--;
    }
}

int main() {
    int size;
    std::cin >> size;
    
    if (size <= 0) {
        std::cout << "Invalid size. The number of elements should be greater than zero.\n";
        return 1;
    }
    
    std::vector<int> arr(size);
    for (int i = 0; i < size; i++) {
        std::cin >> arr[i];
    }
    
    reverseArray(arr);
    
    for (int i = 0; i < size; i++) {
        std::cout << arr[i] << " ";
    }
    std::cout << "\n";

    return 0;
}
```

```python
import sys

def reverse_array(arr):
    start = 0
    end = len(arr) - 1
    while start < end:
        arr[start], arr[end] = arr[end], arr[start]
        start += 1
        end -= 1

size = int(input())

if size <= 0:
    print("Invalid size. The number of elements should be greater than zero.")
    sys.exit(1)

arr = list(map(int, input().split()))

reverse_array(arr)

print(*arr)

```

### 7. Maximum Element in an Array
```cpp
#include <iostream>
#include <vector>

int findMax(const std::vector<int>& arr) {
    int max = arr[0];
    for (size_t i = 1; i < arr.size(); i++) {
        if (arr[i] > max) {
            max = arr[i];
        }
    }
    return max;
}

int main() {
    int size;
    std::cin >> size;

    if (size <= 0) {
        std::cout << "Invalid size. The number of elements should be greater than zero.\n";
        return 1;
    }

    std::vector<int> arr(size);
    for (int i = 0; i < size; i++) {
        std::cin >> arr[i];
    }

    int max = findMax(arr);
    std::cout << max << "\n";

    return 0;
}
```

```python
import sys

def find_max(arr):
    max_val = arr[0]
    for i in range(1, len(arr)):
        if arr[i] > max_val:
            max_val = arr[i]
    return max_val

size = int(input())

if size <= 0:
    print("Invalid size. The number of elements should be greater than zero.")
    sys.exit(1)

arr = list(map(int, input().split()))

max_val = find_max(arr)
print(max_val)
```

### 8. Minimum Palindromic Substrings Partition
```cpp
#include <iostream>
#include <string>
#include <vector>
#include <algorithm>

bool isPalindrome(const std::string& s, int start, int end) {
    while (start < end) {
        if (s[start] != s[end]) {
            return false;
        }
        start++;
        end--;
    }
    return true;
}

int minCuts(const std::string& s) {
    int n = s.length();
    if (n == 0) return 0;
    
    std::vector<int> dp(n);
    
    for (int i = 0; i < n; i++) {
        dp[i] = i; 
        for (int j = 0; j <= i; j++) {
            if (isPalindrome(s, j, i)) {
                if (j == 0) {
                    dp[i] = 0; 
                } else {
                    dp[i] = std::min(dp[i], dp[j - 1] + 1); 
                }
            }
        }
    }
    
    return dp[n - 1];
}

int main() {
    std::string s;
    if (std::getline(std::cin, s)) {
        std::cout << minCuts(s) << "\n";
    }
    return 0;
}
```

```python
def is_palindrome(s, start, end):
    while start < end:
        if s[start] != s[end]:
            return False
        start += 1
        end -= 1
    return True

def min_cuts(s):
    n = len(s)
    if n == 0:
        return 0
        
    dp = [0] * n
    
    for i in range(n):
        dp[i] = i
        for j in range(i + 1):
            if is_palindrome(s, j, i):
                if j == 0:
                    dp[i] = 0
                else:
                    dp[i] = min(dp[i], dp[j - 1] + 1)
                    
    return dp[-1]

try:
    s = input()
    print(min_cuts(s))
except EOFError:
    pass
```

### 9. Reverse a String using StringBuilder
```cpp
#include <iostream>
#include <string>
#include <algorithm>

int main() {
    std::string input;
    std::getline(std::cin, input);

    std::reverse(input.begin(), input.end());

    std::cout << input << "\n";

    return 0;
}
```

```python
input_string = input()
reversed_string = input_string[::-1]

print(reversed_string)
```


### 10. Insert a Substring at a Specific Position in a String

```cpp
#include <iostream>
#include <string>

int main() {
    std::string s, sub;
    int pos;

    std::getline(std::cin, s);
    std::getline(std::cin, sub);
    std::cin >> pos;

    if (pos >= 0 && pos <= s.length()) {
        s.insert(pos, sub);
        std::cout << s << "\n";
    } else {
        std::cout << "Position is invalid. Returning original string:\n";
        std::cout << s << "\n";
    }

    return 0;
}
```

```python
s = input()
sub = input()
pos = int(input())

if 0 <= pos <= len(s):
    result = s[:pos] + sub + s[pos:]
    print(result)
else:
    print("Position is invalid. Returning original string:")
    print(s)
```

## Array Operations

### 1. Sum of All Elements
```cpp
#include <iostream>
#include <vector>

int sumArray(const std::vector<int>& arr) {
    int sum = 0;
    for (size_t i = 0; i < arr.size(); i++) {
        sum += arr[i];
    }
    return sum;
}

int main() {
    int size;
    std::cin >> size;

    if (size <= 0) {
        std::cout << "Invalid size, the number of elements should be greater than zero.\n";
        return 1;
    }

    std::vector<int> arr(size);
    for (int i = 0; i < size; i++) {
        std::cin >> arr[i];
    }

    int sum = sumArray(arr);
    std::cout << sum << "\n";

    return 0;
}
```

```python
import sys

def sum_array(arr):
    total = 0
    for num in arr:
        total += num
    return total

size = int(input())

if size <= 0:
    print("Invalid size, the number of elements should be greater than zero.")
    sys.exit(1)

arr = list(map(int, input().split()))

total_sum = sum_array(arr)
print(total_sum)
```


### 2. Reverse an Array
```cpp
#include <iostream>
#include <vector>

void reverseArray(std::vector<int>& arr) {
    int start = 0;
    int end = arr.size() - 1;
    while (start < end) {
        int temp = arr[start];
        arr[start] = arr[end];
        arr[end] = temp;
        start++;
        end--;
    }
}

int main() {
    int size;
    std::cin >> size;
    
    if (size <= 0) {
        std::cout << "Invalid size. The number of elements should be greater than zero.\n";
        return 1;
    }
    
    std::vector<int> arr(size);
    for (int i = 0; i < size; i++) {
        std::cin >> arr[i];
    }
    
    reverseArray(arr);
    
    for (int i = 0; i < size; i++) {
        std::cout << arr[i] << " ";
    }
    std::cout << "\n";

    return 0;
}
```

```python
import sys

def reverse_array(arr):
    start = 0
    end = len(arr) - 1
    while start < end:
        arr[start], arr[end] = arr[end], arr[start]
        start += 1
        end -= 1

size = int(input())

if size <= 0:
    print("Invalid size. The number of elements should be greater than zero.")
    sys.exit(1)

arr = list(map(int, input().split()))

reverse_array(arr)

print(*arr)
```

### 3. Inserting Multiple Elements
```cpp
#include <iostream>
#include <vector>

int main() {
    int arr[100];
    int size;
    int num_elements;
    int elements[100];

    std::cin >> size;
    if (size < 0 || size > 100) {
        std::cout << "Invalid size. Please enter a size between 0 and 100.\n";
        return 1;
    }

    for (int i = 0; i < size; i++) {
        std::cin >> arr[i];
    }

    std::cin >> num_elements;
    if (size + num_elements > 100) {
        std::cout << "Cannot insert more than 100 elements in total.\n";
        return 1;
    }

    for (int i = 0; i < num_elements; i++) {
        std::cin >> elements[i];
    }

    for (int i = 0; i < num_elements; i++) {
        arr[size] = elements[i];
        size++;
    }

    for (int i = 0; i < size; i++) {
        std::cout << arr[i] << " ";
    }
    std::cout << "\n";

    return 0;
}
```

```python
import sys

size = int(input())

if size < 0 or size > 100:
    print("Invalid size. Please enter a size between 0 and 100.")
    sys.exit(1)

arr = list(map(int, input().split()))

num_elements = int(input())

if size + num_elements > 100:
    print("Cannot insert more than 100 elements in total.")
    sys.exit(1)

elements = list(map(int, input().split()))

for elem in elements:
    arr.append(elem)

print(*arr)
```

### 4. Delete All Occurrences of a Specific Element
```cpp
#include <iostream>
#include <vector>
#include <algorithm>

int main() {
    int size;
    std::cin >> size;

    std::vector<int> arr(size);
    for (int i = 0; i < size; i++) {
        std::cin >> arr[i];
    }

    int element;
    std::cin >> element;

    arr.erase(std::remove(arr.begin(), arr.end(), element), arr.end());

    for (size_t i = 0; i < arr.size(); i++) {
        std::cout << arr[i] << " ";
    }
    std::cout << "\n";

    return 0;
}
```

```python
size = int(input())
arr = list(map(int, input().split()))
element = int(input())

arr = [x for x in arr if x != element]

print(*arr)
```

### 5. Print a 2D Array
```cpp
#include <iostream>
#include <vector>

void print2DArray(const std::vector<std::vector<int>>& arr) {
    for (size_t i = 0; i < arr.size(); i++) {
        for (size_t j = 0; j < arr[i].size(); j++) {
            std::cout << arr[i][j];
            if (j < arr[i].size() - 1) {
                std::cout << " ";
            }
        }
        std::cout << "\n";
    }
}

int main() {
    int rows, cols;
    if (!(std::cin >> rows >> cols)) return 0;

    std::vector<std::vector<int>> arr(rows, std::vector<int>(cols));
    for (int i = 0; i < rows; i++) {
        for (int j = 0; j < cols; j++) {
            std::cin >> arr[i][j];
        }
    }

    print2DArray(arr);

    return 0;
}
```

```python
import sys

input_data = sys.stdin.read().split()
if not input_data:
    sys.exit()

rows = int(input_data[0])
cols = int(input_data[1])

arr = []
idx = 2
for _ in range(rows):
    row = []
    for _ in range(cols):
        row.append(int(input_data[idx]))
        idx += 1
    arr.append(row)

for row in arr:
    print(*row)
```

### 6. Transpose a 2D Array
```cpp
#include <iostream>
#include <vector>

void transpose2DArray(const std::vector<std::vector<int>>& arr, int m, int n) {
    std::vector<std::vector<int>> transposed(n, std::vector<int>(m));
    
    for (int i = 0; i < m; i++) {
        for (int j = 0; j < n; j++) {
            transposed[j][i] = arr[i][j];
        }
    }
    
    for (int i = 0; i < n; i++) {
        for (int j = 0; j < m; j++) {
            std::cout << transposed[i][j];
            if (j < m - 1) {
                std::cout << " ";
            }
        }
        std::cout << "\n";
    }
}

int main() {
    int m, n;
    
    if (!(std::cin >> m >> n)) return 0;
    
    std::vector<std::vector<int>> arr(m, std::vector<int>(n));
    
    for (int i = 0; i < m; i++) {
        for (int j = 0; j < n; j++) {
            std::cin >> arr[i][j];
        }
    }

    transpose2DArray(arr, m, n);
    
    return 0;
}
```

```python
import sys

input_data = sys.stdin.read().split()
if not input_data:
    sys.exit()

m = int(input_data[0])
n = int(input_data[1])

arr = []
idx = 2
for _ in range(m):
    row = []
    for _ in range(n):
        row.append(int(input_data[idx]))
        idx += 1
    arr.append(row)

transposed = [[arr[i][j] for i in range(m)] for j in range(n)]

for row in transposed:
    print(*row)
```

### 7. Find Maximum and Minimum in an Array
```cpp
#include <iostream>
#include <vector>
#include <utility>

std::pair<int, int> findMaxMin(const std::vector<int>& arr, int n) {
    int max, min;
    int i;

    if (n == 0) return {0, 0};
    if (n == 1) return {arr[0], arr[0]};

    if (n % 2 == 0) {
        if (arr[0] > arr[1]) {
            max = arr[0];
            min = arr[1];
        } else {
            max = arr[1];
            min = arr[0];
        }
        i = 2;
    } else {
        max = arr[0];
        min = arr[0];
        i = 1;
    }

    while (i < n - 1) {
        int localMax, localMin;
        if (arr[i] > arr[i + 1]) {
            localMax = arr[i];
            localMin = arr[i + 1];
        } else {
            localMax = arr[i + 1];
            localMin = arr[i];
        }

        if (localMax > max) {
            max = localMax;
        }

        if (localMin < min) {
            min = localMin;
        }

        i += 2;
    }

    return {max, min};
}

int main() {
    int n;
    if (!(std::cin >> n)) return 0;

    std::vector<int> arr(n);
    for (int i = 0; i < n; i++) {
        std::cin >> arr[i];
    }

    std::pair<int, int> result = findMaxMin(arr, n);
    std::cout << result.first << " " << result.second << "\n";

    return 0;
}
```

```python
import sys

def find_max_min(arr, n):
    if n == 0:
        return 0, 0
    if n == 1:
        return arr[0], arr[0]

    if n % 2 == 0:
        if arr[0] > arr[1]:
            max_val = arr[0]
            min_val = arr[1]
        else:
            max_val = arr[1]
            min_val = arr[0]
        i = 2
    else:
        max_val = arr[0]
        min_val = arr[0]
        i = 1

    while i < n - 1:
        if arr[i] > arr[i + 1]:
            local_max = arr[i]
            local_min = arr[i + 1]
        else:
            local_max = arr[i + 1]
            local_min = arr[i]

        if local_max > max_val:
            max_val = local_max

        if local_min < min_val:
            min_val = local_min

        i += 2

    return max_val, min_val

input_data = sys.stdin.read().split()
if input_data:
    n = int(input_data[0])
    arr = [int(x) for x in input_data[1:n+1]]

    max_result, min_result = find_max_min(arr, n)
    print(f"{max_result} {min_result}")
```

### 8. Maintain Order and Find Extremes
```cpp
#include <iostream>
#include <vector>
#include <utility>

std::pair<int, int> insertAndFindExtremes(const std::vector<int>& arr, int n, int x) {
    std::vector<int> newArr(n + 1);
    int i = 0, j = 0;
    bool inserted = false;

    while (i < n) {
        if (!inserted && arr[i] >= x) {
            newArr[j++] = x;
            inserted = true;
        }
        newArr[j++] = arr[i++];
    }

    if (!inserted) {
        newArr[j] = x;
    }

    int min = newArr[0];
    int max = newArr[0];
    for (size_t k = 1; k < newArr.size(); k++) {
        if (newArr[k] < min) min = newArr[k];
        if (newArr[k] > max) max = newArr[k];
    }

    return {max, min};
}

int main() {
    int n;
    if (!(std::cin >> n)) return 0;

    std::vector<int> arr(n);
    for (int i = 0; i < n; i++) {
        std::cin >> arr[i];
    }

    int x;
    std::cin >> x;

    std::pair<int, int> result = insertAndFindExtremes(arr, n, x);
    std::cout << result.first << " " << result.second << "\n";

    return 0;
}
```

```python
import sys

def insert_and_find_extremes(arr, n, x):
    new_arr = [0] * (n + 1)
    i = 0
    j = 0
    inserted = False

    while i < n:
        if not inserted and arr[i] >= x:
            new_arr[j] = x
            j += 1
            inserted = True
        new_arr[j] = arr[i]
        j += 1
        i += 1

    if not inserted:
        new_arr[j] = x

    min_val = new_arr[0]
    max_val = new_arr[0]
    for k in range(1, len(new_arr)):
        if new_arr[k] < min_val:
            min_val = new_arr[k]
        if new_arr[k] > max_val:
            max_val = new_arr[k]

    return max_val, min_val

input_data = sys.stdin.read().split()
if input_data:
    n = int(input_data[0])
    arr = [int(val) for val in input_data[1:n+1]]
    x = int(input_data[n+1])

    max_result, min_result = insert_and_find_extremes(arr, n, x)
    print(f"{max_result} {min_result}")
```

### 9. Maximum Element in a 2D Array
```cpp
#include <iostream>
#include <vector>

int findMaxElement(const std::vector<std::vector<int>>& matrix, int n, int m) {
    return matrix[n - 1][m - 1];
}

int main() {
    int n, m;
    if (!(std::cin >> n >> m)) return 0;

    std::vector<std::vector<int>> matrix(n, std::vector<int>(m));
    for (int i = 0; i < n; i++) {
        for (int j = 0; j < m; j++) {
            std::cin >> matrix[i][j];
        }
    }

    std::cout << findMaxElement(matrix, n, m) << "\n";

    return 0;
}
```

```python
import sys

def find_max_element(matrix, n, m):
    return matrix[n - 1][m - 1]

input_data = sys.stdin.read().split()
if input_data:
    n = int(input_data[0])
    m = int(input_data[1])

    matrix = []
    idx = 2
    for _ in range(n):
        row = []
        for _ in range(m):
            row.append(int(input_data[idx]))
            idx += 1
        matrix.append(row)

    print(find_max_element(matrix, n, m))
```

### 10. 2D Array with Specific Value
```cpp
#include <iostream>
#include <vector>

void findCoordinates(const std::vector<std::vector<int>>& matrix, int n, int m, int k) {
    bool found = false;

    for (int i = 0; i < n; i++) {
        for (int j = 0; j < m; j++) {
            if (matrix[i][j] == k) {
                std::cout << "(" << i << "," << j << ")\n";
                found = true;
            }
        }
    }

    if (!found) {
        std::cout << "-1\n";
    }
}

int main() {
    int n, m, k;
    if (!(std::cin >> n >> m >> k)) return 0;

    std::vector<std::vector<int>> matrix(n, std::vector<int>(m));
    for (int i = 0; i < n; i++) {
        for (int j = 0; j < m; j++) {
            std::cin >> matrix[i][j];
        }
    }

    findCoordinates(matrix, n, m, k);

    return 0;
}
```

```python
import sys

def find_coordinates(matrix, n, m, k):
    found = False

    for i in range(n):
        for j in range(m):
            if matrix[i][j] == k:
                print(f"({i},{j})")
                found = True

    if not found:
        print("-1")

input_data = sys.stdin.read().split()
if input_data:
    n = int(input_data[0])
    m = int(input_data[1])
    k = int(input_data[2])

    matrix = []
    idx = 3
    for _ in range(n):
        row = []
        for _ in range(m):
            row.append(int(input_data[idx]))
            idx += 1
        matrix.append(row)

    find_coordinates(matrix, n, m, k)
```

