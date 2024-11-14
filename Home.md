# A Lightweight Lock-free Concurrent Binary Search Tree (BST)
Apurva Patel (apurvapa), Harvey Ko (hungyuk)

URL: https://github.com/a-patel1996/15618-project/wiki

## Summary:
We are going to implement a lightweight lock-free concurrent BST for asynchronous shared memory systems and compare its performance to a lock based version.

## Background:
With the growing prevalence of multi-core, multi-processor systems, concurrent data structures are becoming increasingly important. In such a data structure, multiple processes may need to operate on overlapping regions of the data structure at the same time. Contention between different processes must be managed in such a way that all operations complete correctly and leave the data structure in a valid state.

Concurrency is most often managed through locks. However, locks are blocking; while a process is holding a lock, no other process can access the portion of the data structure protected by the lock. If a process stalls while it is holding a lock, then the lock may not be released for a long time. This may cause other processes to wait on the stalled process for extended periods of time. As a result, lock-based implementations of concurrent data structures are vulnerable to problems such as deadlock, priority inversion, and convoying.

Non-blocking algorithms avoid the pitfalls of locks by using special (hardware-supported) read-modify-write instructions such as load-link/store-conditional (LL/SC) and compare-and-swap (CAS). They provide stronger progress guarantees than blocking algorithms because a stalled process cannot cause other processes to stall. 
The varying degrees of progress guarantees are:
1. Obstruction-free: An algorithm is obstruction-free if any process that executes in isolation will finish its operation in a finite number of steps.
2. Lock-free: An algorithm is lock-free if, whenever processes execute steps, at least one of the operations eventually completes.
3. Wait-free: An algorithm is wait-free if every operation executed by every process will complete in a finite number of steps.

A BST is a data structure that is used to organize and store ordered data. It supports search, insert, and delete operations. BST algorithms can be categorized as using external or internal representation of a search tree.
1. In external representation, data (key-value pair) are stored in leaf nodes only; internal nodes are used for routing purposes only. The main advantage of external representation is that it greatly simplifies search, insert, and delete operations on the tree in a concurrent environment. Both insert and delete operations use a constant-size window and do not cause keys to move from one location in the tree to another. As a result, when looking for a key, the traversal does not need to restart if the key is not found.
2. In internal representation, data are stored in both internal and leaf nodes. The main advantage of internal representation is that it has a smaller memory footprint, since it contains about half the number of nodes than those in external representation. As a result, algorithms using internal representation have typically better cache performance.

The paper proposes a non-blocking and lock-free implementation. Additionally, the algorithm is based on external representation of a search tree.

## The Challenge:
For our baseline approach, we first want to explore and implement an existing edge based concurrent algorithm for binary search trees. However, research has shown that with a multi-processor system, the contention can be very high for data structures like binary search trees that use the node based synchronization. 

The first challenging part of this algorithm is to maintain the properties of binary search trees. Concurrent insertions and deletions can lead to race conditions, which might violate the properties of binary search trees.

The second challenging part of parallelizing the supporting operations of binary search is due to the nature of a tree. For example, a delete operation on a node that has both right and left children nodes requires rearranging parts of the tree. 

This makes blocking based locking very expensive. Deadlock can occur if parent and child nodes are waiting for each other to release them. In addition, a node in a binary search tree is mostly dependent on its parent and child node. Different processors will compete for locks on nodes, especially the nodes closer to the root where multiple search paths converge.
In order to address this problem, we will need to look into non-blocking algorithms which require understanding of the hardware-supported instructions such as Read-Modify-Write instructions (Load-Link/Store-Conditional LL/SC), Bit-test-and-set, and Compare-and-Swap from lecture. We also will take inspiration from a research paper to look into solving this problem by using an edge-based algorithm (synchronizes on edges) that potentially can use fewer dynamically allocated objects.

The workload is also another potential challenge for this algorithm. Due to the nature of binary search trees, operations can have divergent execution paths. The structure of the trees also causes some parts of the tree to have high contention.

## Resources:
GHC and PSC machine: (Intel 64 and AMD 64) processors supporting Compare-and-swap, Bit-test-and-set, and read-modify-write instructions
Research Paper References:
* https://dl.acm.org/doi/abs/10.1145/3391438
* https://dl.acm.org/doi/abs/10.1145/2555243.2555256?casa_token=tHOeAek3EeMAAAAA:AJGLjvg01uf0__BGllRU7cl_qDXGiTltI2iCPFAcAhUPmOiqAszUocxh_MNqNZC-fr6C_kGUX8uf4g
* https://dl.acm.org/doi/abs/10.1145/2611462.2611500?casa_token=TSNxY3_BeZoAAAAA:imrbF34ASOUCLxU_TSC1d0qVs04vddIm-0cUPnUFdGYYfxXUvqHpQ5G3iy1OTJkRvcMfoG5yLQ9KWA
* https://dl.acm.org/doi/abs/10.1145/2684464.2684472?casa_token=IoSDHPzbKmoAAAAA:GTv_FRKUgaYM0qzCWQP2PVc5qa-80rY9SzGTnfuR-l1dawqdfdzuVu8hKHVdGgXesxRvcRDEtuPt6A

## Goals & Deliverables:
* 80%: Implement lock free algorithm
Implemented a lock free concurrent BST algorithm (search, insert, and delete) that significantly improve the speedup from usual BST algorithms
* 100%: Implement lock based algorithm and different approaches to compare performance
* 120%: Implementing local recovery from paper

## Platform Choice:
We will be implementing the algorithm in C++ and test it on the GHC machine. We will run more experiments on the PSC machine if time permits. 

## Schedule (Tentative):
* 11/13 - Submitted Proposal
* 11/13 ~ 11/20 - Review paper & start on implementation of lock free algorithm
* 11/20 ~ 11/27 - Continue implementation of lock free algorithm
* 11/27 ~ 12/4 - Finish implementation of lock free algorithm. Implement lock based algorithms and compare performance
* 12/4 ~ 12/11 - Work on stretch goal, complete final report, and prepare for presentation
* 12/13 - Date of Presentation
