# Finishing/ polishing experiments
## Finishing current experiments
* correctness experiments - run many times on kron graph, others that were selected.
* ~finding terrace kron17 full size~
* ~redo our speed experiments if we didn't do multithreaded postprocessing properly~
        
## Polishing/Improving/Extra experiments
* ~rerun all swapping speed experiments using NVMe (aspen/terrace done,~ ours is shelved)
* redoing parallel experiments to measure time more accurately
* ~compare us vs. aspen on kron18 with no memory limitation (aspen kron18 DONE, others TODO)~
* testing the illegal version - speed, size, correctness
** we need an explanation for why this seems to be doing ok.  note that it _can't_ always work due to the lower bound.  maybe different graphs will break it?


# Writing
we're going to have per-person, relatively short deadlines for iterating on writing.  When each deadline comes we'll assess the current writing, set goals for the next draft, and set a new deadline.


# Distributed
* prepare and run graphx experiments
* finish optimizing our system and run experiments
* develop distributed memory version and compare to RPC version


# Further optimizations
* making post-processing code more parallel.  union find data structure?
* revisiting our sketch update code with power tools and seeing if there's any improvements
* optimizing our standalone buffers for faster ingestion (necessary for distributed)

# Extras
* cleaning up codebase/ preparing for reproducibility
* identifying future implementation/theory projects
* migrating to rust?