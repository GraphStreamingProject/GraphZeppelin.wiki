## 1.  Continuous correctness test
Give the algorithm a stream defining a graph.  Every X stream updates, pause the stream and run the post-processing algorithm.  Make sure there are no random failures and then continue.  This will show that our algorithm's failure probability is very low (basically unobservable) in practice.  We compare against an ultra-compact data structure which Kenny will write.

Dataset: Kronecker with 1/4 max density on 100K nodes.  Ahmed will generate this and streamify it.

Algorithm to run: Our core alg using in-memory buffering (there should be more than enough space).

Challenges: Under normal circumstances, running our alg on a stream this size should be fairly fast (prob < 1 hr).  But since we have to keep stopping, flushing all buffers, processing flushed updates which may not be very parallel, and then doing connected components, this could take a long time.

### What needs doing?
- in-memory buffering needs to be completed. is this done?
- we need to generate and streamify the dataset. is this done?
- kenny needs to adjust the current correctness tests for this new plan as per his email.  is this all done?
- half reps needs to be enabled on the branch that is testing this. has that been done?
- it needs to have all of our bells and whistles that make things faster.
- we should test on a small prefix of the stream to see how long this will take.  based on that we can decide how many data points we want for the experiment, if we have to do fewer queries and augment with more tests on smaller graphs, etc.
- Run the actual test!

## 2. Speed Test
Run our algorithm (internal and external) and 1 or 2 in-memory dynamic graph systems and compare their performance as graph sizes grow larger.  Ligra, Aspen, Terrace are likely targets.  No correctness testing required.

### What needs doing?
- in-memory buffering stuff needs to be done, as above.
- buffer tree finishing touches / ~~sketches on disk~~(Probably done, ask victor) needs to be completed.
- we need to finish setting up the comparison systems and making sure they work (and do poorly when they run out of memory)
- ~~input stream generation~~(done? ask kenny).
- buy and set up disk hardware
- set up expectations for how long this takes, crossover points for various systems
Question: can we enforce that sketches stay in memory preferentially and buffer tree stays on disk?  Or are we at the mercy of OS swapping?

## 3.  Memory use test
We need to verify that our algorithm uses the (small) amount of space we expect it to.  Basically we run the algorithm and chart its memory use over time.  This may need to be done on a big graph at least once to make the point that memory usage is not dependent on graph size.  This could be mixed with experiment 2.

### What needs doing?
- I'm not sure, it seems like Ahmed and Victor at various times basically did this experiment at smaller sizes.  Can it just be scaled up easily, once we get the sketches on disk?
- Evan suggests VMstat, writing logs.  somehow we need memory profiling
- also something for swap space usage profiling,
- reading size of buffer tree file
- Ask Kenny if half repetitions was ever pushed in, verify the size of data structure stuff

## 4.  Parallelizability
Show that our stream ingestion goes faster when we're given more cores.  We don't need to do this for a full graph stream, just a significant portion of one so we can see the speedups.  Evan has basically already made this I think.

### What needs doing?
- I think this is basically done, we just need to run it at a larger size.
- Evan will adjust these tests to not include intialization, CC algorithm, teardown, etc.
