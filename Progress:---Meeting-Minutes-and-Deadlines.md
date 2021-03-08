NOTE for next meeting: Sketch of size 1 throws seg fault. Need to debug.

# Current Deadlines
## Thursday 3/4/2021
* Ah: present what currently understand about the EM graph algorithms.
* K: Profile performance when we use David's XOR sketching technique. Check what's causing failure rate on XOR technique.
* E: Handing off to Evan what is needed to benchmark our stuff vs Toku.
* Abi/T: Have a SWIG-wrapped sketch object in Python and have exposed the methods we need to update it to Python. 

## Monday 3/8/2021
* V: Getting out a skeleton of the homebrewed write-optimized data structure. 


# Minutes
Each main meeting, one student will note down the key points from each meeting: a brief summary of each person's progress, keywords or short sentences for topics discussed, etc.  The minute-taker will rotate weekly.
Rotation (x indicates next minute-taker):
| Abi | Evan | x Victor | Kenny | Ahmed |

## 3/1/2021
minutes taken by Abi
* D: Should set deadlines for tasks that people are doing, and either deadline should be met, or we should resolve issues with meeting such deadlines.
* Ah: EM Connected components algorithm simulates a PRAM variant of the algorithm that is internal memory. Refers to list ranking algorithm but doesn't explain why the algorithm is needed. Algorithm achieves the lower bound for EM connected components.
* K: Still working on profiling performance for David's XOR sketching algorithm.
* V: Experiment we want to run: compare our non-write-optimized algorithm works versus Toku, two executables for this benchmark on the github, handing off to Evan. Without any optimization, our algorithm on input 1000 nodes (10^6 updates), taking 16 min. 
* D: Old version or XOR technique?
* V: Old version. 
* D: XOR technique seems to fail sampling more often than it should. Need to fix before we test with graphs. How do you compute the hashes? Kenny should check failure rate of the hashes. 
* V: Still trying to setup homebrewed write-optimized data structure (buffer tree for now).
* Abi/T: Have a Python program that takes a batch of edges, and uses interop to call our C++ sketch update code to return a SWIG-wrapped sketch object. Then parallelize this stuff using Spark. 
* D: To distributed team: We also need to worry about concurrency issues for postprocessing. 
* Alex: Toku code is user space BeTree code and Betrfs is an in-kernel file system implementation of the Toku code. Can potentially get bottlenecked by CPU or concurrency/thread issues. 

## 3/4/2021
* Kenny -- double check profiling numbers. Deadline: Monday.  
    - Additionally: look at failure rates, and evaluate the tests (should they change)
* Abi and Tyler -- First prototype of spark system which interfaces with sketching code. Deadline: Monday
* Evan -- Same tasks as before. Deadline: Monday.  
    - Additionally, look into a Toku to spark interface (via a file?)

## 3/8/2021
* Alex: Most likely can use SplinterDB. Will be able to know for sure by "next week". If we can, we'll have the source code available to us. It's unknown if we can release modifications open-source.
* Victor: Prototype skeleton up. We might have to modify
* Kenny: The profiler is slowing down