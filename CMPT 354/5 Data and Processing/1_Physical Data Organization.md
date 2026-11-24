Lecture 14

## Storage Hierarchy
![[chart27.png|500]]

The number input and output (I/O) to disk can be **very important** to database processing.

### HDD
A *hard disk drive* consists of many **rotating disks** on a spindle, with a **disk arm/head** reading data on the disk.

The disk **access time** is the sum of:
- time for disk head to move to the right location (5ms random, 0 sequential)
- time for the block to rotate under the disk head (4.2ms random, 0 sequential)
- time to read and write data in the block

It is important to try to arrange the data based on the use case, so that querying can be as sequential as possible.

### SSD
A *solid state drive* has **no mechanical parts**. It offers little difference between random and sequential read performance. 

SSD is still **much slower** than memory.


---
## Block layout
Sometimes, a record layout can be variable. For example, a `VARCHAR(100)` doesn't always include 100 characters. If we allocate space for all 100 characters for all rows, it can waste space and I/O.

 An **NSM** (*N-ary storage model*) is used in most commercial [[1_Database and DBMS#DBMS|DBMS]]. It stores data in blocks, and at the end, a directory pointing to the locations of these blocks.
 ![[Screenshot 2026-11-24 at 2.50.51 PM.png|450]]

A **PAX** (*Partition attributes across*) model assumes that most queries only access a few columns. It clusters values of the same columns in each block.

![[Screenshot 2026-11-24 at 2.52.04 PM.png|450]]

