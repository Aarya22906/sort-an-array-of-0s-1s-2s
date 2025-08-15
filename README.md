# sort-an-array-of-0s-1s-2s
#Sort an Array of 0s, 1s, and 2s You are given an array arr consisting only of 0s, 1s, and 2s. The task is to sort the array in increasing order in linear time (i.e., O(n)) without using any extra space. This means you need to rearrange the array in-place.

def sortColors(arr):
    low, mid, high = 0, 0, len(arr) - 1
    while mid <= high:
        if arr[mid] == 0:
            arr[low], arr[mid] = arr[mid], arr[low]
            low += 1
            mid += 1
        elif arr[mid] == 1:
            mid += 1
        else:  # arr[mid] == 2
            arr[mid], arr[high] = arr[high], arr[mid]
            high -= 1
    return arr     
arr = [2, 0, 1, 2, 1, 0]   
print(sortColors(arr)) 

# Output:
[0, 0, 1, 1, 2, 2]
