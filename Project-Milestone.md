## Previous Schedule:

11/13 - Submitted Proposal

11/13 ~ 11/20 - Review paper & start on implementation of lock free algorithm

11/20 ~ 11/27 - Continue implementation of lock free algorithm

11/27 ~ 12/4 - Finish implementation of lock free algorithm. Implement lock based algorithms and compare performance

## Updated Schedule:

12/1 ~ 12/7 Create more test cases.

12/1 ~ 12/2 : Varying the number of keys (Harvey)

12/3 ~ 12/5 : Operation distribution (Apurva)

12/6 ~ 12/7 : Number of threads (Harvey)

12/8 ~ 12/11 - Complete final report and prepare for presentation (Harvey & Apurva)

12/12 ~ 12/13 - Work on stretch goal of implementing local recovery from research paper (Harvey & Apurva)

12/13 - Date of Presentation (Harvey & Apurva)

## Current Progress Summary:

Our group was able to finish implementing the lock-free version of the binary search tree after reading through the research papers that we found. In order to analyze the performance, we also implemented two versions of the lock-based approach: coarse-grained and fine-grained. The implementation of coarse-grained locking uses a global lock that will lock the entire tree before each operation. The implementation of fine-grained locking uses a hand-over-hand locking approach where it allows other threads to work on different parts of the tree. In order to test the correctness of our implementations, we were able to run both single threaded and multi threaded tests that we wrote to do an initial testing. We verified that the implementations are correct and the results are described below in the preliminary results section.

Overall, we think we are making good progress towards the goals that we plan to achieve in the project proposal. We will be able to produce all our 100% goals and deliverables. 

## Preliminary Results:

The **single threaded** tests randomly insert and delete 1000000 keys in the range [0,100000). The key values are less than the number of keys so that keys can appear more than once and be inserted and deleted multiple times. These tests are primarily for checking the correctness of our implementation.
* Coarse Grained: 317ms
* Fine Grained: 470ms
* Lock Free: 339ms

The **multi threaded** tests create 10 threads that insert, search, delete & search 100000 keys each. Each thread operates on unique keys based on its thread index. These tests exercise the concurrency aspect of our implementation.
* Coarse Grained: 660ms
* Fine Grained: 761ms
* Lock Free: 352ms

As we can observe, the lock free BST outperforms the coarse grained and fine grained BSTs, which is in line with the observations from the paper.

## Goals and Deliverables:

### Plan to achieve:

Coarse-grained BST (Completed)
Fine-grained BST (Completed)
Lock-free BST (Completed)
Detailed Analysis on different parameters (Number of keys, Operation distribution, Number of threads)

### Hope to achieve:

Minimize effect of initial caching and try to compare the performance by first populating the tree to 50% before recording any data
Implement the local recovery method from paper to reduce the cost of failed modify operation
Analyze the local recovery method and compare its performance with original implementation

### Deliverables during poster session:

Plots on comparing the three implementations of the BST
Analysis on the effects of different parameters

## Concerns & Challenges: 
One of the challenges that we faced initially was the implementation of a fine-grained BST. Since the lock-free version that we implemented from the paper uses external representation for BST, we tried to maintain this structure for all three implementations for a fair comparison. However, we encounter several issues with deadlock and segmentation fault for the fine-grained version. We decided not to spend too much time trying to debug the implementation since our main focus is to analyze the performance of lock-free implementation. Therefore, we fell back on implementing the typically used internal representation of a BST. We kept our attempts at the external representation version commented out in our code.