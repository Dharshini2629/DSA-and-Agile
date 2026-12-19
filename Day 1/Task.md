# A. LINEAR SEARCH 

Purpose:
Search for a learner ID in an unsorted list.

## Algorithm
1. Start.
2. Read the list of learner IDs and the search ID.
3. Set the position to the first element.
4. Compare the current learner ID with the search ID.
5. If both are equal, display "Learner Found" and the learner details.
6. Otherwise, move to the next element.
7. Repeat until the ID is found or the list ends.
8. If the list ends without a match, display "Learner Not Found".
9. Stop.

# Pseudocode:

LINEAR_SEARCH(learnerIDs, searchID)
    FOR i = 0 TO LENGTH(learnerIDs) - 1
        IF learnerIDs[i] = searchID THEN
            RETURN i
        END IF
    END FOR

    RETURN -1
END


### Complexity:

Worst Time Complexity: O(n) 
Space Complexity: O(1) 


# B. BINARY SEARCH (SORTED LIST)

Purpose:
Search for a learner ID efficiently when the IDs are sorted in ascending order.

## Algorithm 
1. Start.
2. Read the sorted learner ID list and the search ID.
3. Set low to the first index and high to the last index.
4. Find the middle index.
5. If the middle element equals the search ID, return its position.
6. If the search ID is smaller, continue in the left half.
7. If the search ID is larger, continue in the right half.
8. Repeat while low is less than or equal to high.
9. If no match is found, display "Learner Not Found".
10. Stop.

## Pseudocode:

BINARY_SEARCH(learnerIDs, searchID)
    low = 0
    high = LENGTH(learnerIDs) - 1

    WHILE low <= high
        mid = FLOOR((low + high) / 2)

        IF learnerIDs[mid] = searchID THEN
            RETURN mid
        ELSE IF searchID < learnerIDs[mid] THEN
            high = mid - 1
        ELSE
            low = mid + 1
        END IF
    END WHILE

    RETURN -1
END


### Complexity:
Worst Time Complexity: O(log n).
Space Complexity: O(1)


# A. MERGE SORT

## Algorithm - Step by Step:
1. Start.
2. If the list contains zero or one element, return the list.
3. Divide the list into two halves.
4. Apply Merge Sort recursively to the left half.
5. Apply Merge Sort recursively to the right half.
6. Merge the two sorted halves by comparing their elements.
7. Copy any remaining elements into the merged list.
8. Return the sorted list.
9. Stop.

# Pseudocode:

MERGE_SORT(array)
    IF LENGTH(array) <= 1 THEN
        RETURN array
    END IF

    middle = FLOOR(LENGTH(array) / 2)

    left = MERGE_SORT(array[0 to middle - 1])
    right = MERGE_SORT(array[middle to end])

    RETURN MERGE(left, right)
END

MERGE(left, right)
    result = empty list
    i = 0
    j = 0

    WHILE i < LENGTH(left) AND j < LENGTH(right)
        IF left[i] <= right[j] THEN
            APPEND left[i] TO result
            i = i + 1
        ELSE
            APPEND right[j] TO result
            j = j + 1
        END IF
    END WHILE

    APPEND all remaining elements of left TO result
    APPEND all remaining elements of right TO result

    RETURN result
END


Complexity:

Worst Time Complexity: O(n log n).
Space Complexity: O(n) 


# B. BUBBLE SORT



Algorithm - Step by Step:
1. Start.
2. Read the learner ID list.
3. Compare the first two adjacent elements.
4. If the first element is greater than the second, swap them.
5. Continue comparing adjacent elements until the end of the list.
6. Repeat the passes until the list is sorted or no swaps occur.
7. Display the sorted list.
8. Stop.

Pseudocode:

BUBBLE_SORT(array)
    n = LENGTH(array)

    FOR i = 0 TO n - 2
        swapped = FALSE

        FOR j = 0 TO n - i - 2
            IF array[j] > array[j + 1] THEN
                SWAP array[j] AND array[j + 1]
                swapped = TRUE
            END IF
        END FOR

        IF swapped = FALSE THEN
            BREAK
        END IF
    END FOR

    RETURN array
END


