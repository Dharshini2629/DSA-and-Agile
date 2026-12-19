# Problem Statement
Assume that a Hash Table has 10 buckets and uses the following hash function:

Hash Function:
Index = Student ID % 10

## Calculate the bucket index for the given Student IDs.
1. Completed Table
Student ID	Calculation	Bucket Index
101	101 % 10	1
112	112 % 10	2
123	123 % 10	3
134	134 % 10	4
145	145 % 10	5
155	155 % 10	5
165	165 % 10	5

## 2. Identify Collisions
A collision occurs when two or more Student IDs generate the same bucket index.

Identified collisions:
- Student ID 145 → Bucket 5
- Student ID 155 → Bucket 5
- Student ID 165 → Bucket 5
Therefore, 145, 155, and 165 cause collisions because all three Student IDs are assigned to Bucket 5.

## 3. Separate Chaining
Separate Chaining is a collision-handling technique in which each bucket maintains a linked list of elements.

When multiple Student IDs generate the same bucket index, they are stored in the same bucket using a linked list.


## 4. Algorithm for Separate Chaining
1. Start.
2. Create a hash table with 10 buckets.
3. Read the Student ID.
4. Calculate the bucket index using the hash function:
   
   Index = Student ID % 10
5. Check whether the calculated bucket is empty.
6. If the bucket is empty, insert the Student ID into that bucket.
7. If the bucket already contains an element, add the new Student ID to the linked list in that bucket.
8. Repeat the process for all Student IDs.
9. Stop.

## 5. Advantages of Separate Chaining
1. Handles collisions efficiently.
2. Multiple elements can be stored in the same bucket.
3. Prevents existing data from being overwritten.
4. Makes insertion and searching easier.
