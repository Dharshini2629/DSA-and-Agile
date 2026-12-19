\# Algorithm Basics – Capstone \& Lab Questions

&#x20;

\## Capstone: Training Management System (TMS)

&#x20;

\*\*Objective:\*\* Solve real-world Training Management System problems using algorithms and pseudocode.

&#x20;

\*\*Instructions:\*\*

\- Write the algorithm step by step.

\- Convert the algorithm into pseudocode.

\- Perform a manual dry run.

\- Identify time and space complexity.

\- Do not write C# code for these exercises.

&#x20;

\---

&#x20;

\# 1. Capstone Problems

&#x20;

\## Problem 1: Learner Search

&#x20;

&#x20;

&#x20;

\### Problem Statement

&#x20;

The training coordinator wants to search for a learner using their Learner ID.

&#x20;

Write an algorithm to search for a learner from an unsorted list

&#x20;

Next, assume the learner IDs are sorted and write an algorithm using Binary Search.

&#x20;

\### Sample Input

&#x20;

```text

Learner IDs:

105, 102, 108, 101, 104, 103

&#x20;

Search ID:

104

```

&#x20;

\### Expected Output

&#x20;

```text

Learner Found!

&#x20;

Learner ID: 104

Name: Kiran

Course: Java

```

&#x20;

\### Additional Question

&#x20;

What should happen if the search ID is 110?

&#x20;

\*\*Expected Output:\*\*

&#x20;

```text

Learner Not Found

```

&#x20;

\---

&#x20;

\## Problem 2: Learner Roster Sorting

&#x20;

&#x20;

&#x20;

\### Problem Statement

&#x20;

The training coordinator wants to display the learner roster in ascending order of Learner ID.

&#x20;

Write an algorithm to sort the learner IDs using Merge Sort.

&#x20;

\### Sample Input

&#x20;

```text

Learner IDs:

105, 102, 108, 101, 104, 103

```

&#x20;

\### Expected Output

&#x20;

```text

Sorted Learner IDs:

&#x20;

101, 102, 103, 104, 105, 108

```

&#x20;

\### Additional Question

&#x20;

Write an algorithm using Bubble Sort and compare its performance with Merge Sort.

&#x20;

\---

&#x20;

\## Problem 3: Duplicate Enrollment Detection

&#x20;

\*\*Algorithm Technique:\*\* Brute Force / Hash-Based Approach

&#x20;

\### Problem Statement

&#x20;

The training institute should not allow the same learner to enroll in the same course more than once.

&#x20;

Write an algorithm to identify duplicate enrollment records.

&#x20;

Try solving the problem using:

1\. Nested comparisons.

2\. HashSet-based approach.

&#x20;

\### Sample Input

&#x20;

```text

Enrollment Details:

&#x20;

101 - Python

102 - Java

103 - C#

102 - Java

104 - Java

103 - C#

```

&#x20;

\### Expected Output

&#x20;

```text

Duplicate Enrollments Found:

&#x20;

Learner ID: 102

Course: Java

&#x20;

Learner ID: 103

Course: C#

```

&#x20;

\### Additional Question

&#x20;

Can a learner enroll in two different courses?

&#x20;

Explain why duplicate detection should consider both Learner ID and Course.

&#x20;

\---

&#x20;

\## Problem 4: Training Batch Allocation

&#x20;

&#x20;

&#x20;

\### Problem Statement

&#x20;

A training institute has limited seats in each training batch.

&#x20;

The coordinator wants to allocate learners to batches based on their selected course without exceeding the maximum batch capacity.

&#x20;

Write an algorithm to allocate learners and maintain a waiting list when a batch is full.

&#x20;

\### Sample Input

&#x20;

```text

Batch Details:

&#x20;

DotNet-A - C# - Capacity: 3

Java-A - Java - Capacity: 2

Python-A - Python - Capacity: 2

&#x20;

Learner Details:

&#x20;

Rahul - C#

Priya - Java

Arun - C#

Sneha - Python

Kiran - Java

Divya - C#

Vijay - Java

```

&#x20;

\### Expected Output

&#x20;

```text

Batch Allocation:

&#x20;

DotNet-A:

Rahul

Arun

Divya

&#x20;

Java-A:

Priya

Kiran

&#x20;

Python-A:

Sneha

&#x20;

Waiting List:

&#x20;

Vijay - Java

&#x20;

Allocation Completed

```

&#x20;

\### Additional Question

&#x20;

What should happen when a batch has no available seats?

&#x20;

\---

&#x20;

\## Problem 5: Scholarship Allocation

&#x20;

&#x20;

&#x20;

\### Problem Statement

&#x20;

A training institute has a limited scholarship budget of ₹9,000.

&#x20;

The institute wants to select learners for scholarships without exceeding the available budget while maximizing the total scholarship amount allocated.

&#x20;

&#x20;

&#x20;

Each learner can either receive the requested scholarship amount or not receive it.

&#x20;

\### Sample Input

&#x20;

```text

Available Scholarship Budget: 9000

&#x20;

Learner Scholarship Requests:

&#x20;

Rahul - 5000

Priya - 4000

Arun - 6000

Sneha - 3000

```

&#x20;

\### Expected Output

&#x20;

```text

Selected Learners:

&#x20;

Rahul - 5000

Priya - 4000

&#x20;

Total Scholarship Allocated: 9000

&#x20;

Remaining Budget: 0

```

&#x20;

