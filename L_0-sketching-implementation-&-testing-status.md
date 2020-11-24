### Progress table: type of test by vector size
|       | Sketch sampling | Sketch addition | Sketch scalar multiplication | Sketch uniform |
| -----:|:---------------:|:---------------:|:----------------------------:|:--------------:|
| 100   | ✔️              | ✔️             | ❌                           | ❌             |
| 1000  | ✔️              | ✔️             | ❌                           | ❌             |
| 10000 | ✔️              | ✔️             | ❌                           | ❌             |

(✔️= implemented and successful, ❌= not yet implemented)

### Test exceptions:
* We first create an empty sketch.
* We then query this sketch. Since the sketch is empty, this should throw `AllBucketZeroException`.
* We then query this sketch again. Since the sketch was already queried, this should throw `MultipleQueryException`.
* Next we create a sketch with a fixed seed, so that the buckets are fixed.
* At the time of writing, the buckets for this test were:

|0|1|2|3|4|5|6|7|8|9|
|-|-|-|-|-|-|-|-|-|-|
|1|1|1|1|1|1|1|1|1|1|
|1|0|0|1|0|1|0|0|1|1|
|0|1|0|0|0|0|0|1|0|0|
|0|0|0|0|0|0|0|0|0|0|
|1|1|1|1|1|1|1|1|1|1|
|0|0|1|0|1|0|0|1|1|1|
|0|1|1|1|1|0|0|0|0|0|
|0|0|0|0|1|1|0|1|0|1|
|1|1|1|1|1|1|1|1|1|1|
|0|1|0|1|0|1|1|0|1|0|
|0|0|0|0|0|0|0|0|1|0|
|0|0|0|0|0|0|0|0|0|0|
|1|1|1|1|1|1|1|1|1|1|
|0|0|0|0|0|0|0|0|1|0|
|0|0|0|0|0|1|1|0|0|0|
|0|0|0|0|0|0|0|0|0|0|
|0|1|0|0|0|0|0|0|0|0|

* We'll find a vector with no good buckets by repeatedly eliminating the indices of good buckets.

|0|1|2|3|4|5|6|7|8|9|
|-|-|-|-|-|-|-|-|-|-|
|1|1|1|1|1|1|1|1|1|1|
|1|0|0|1|0|1|0|0|1|1|
|0|1|0|0|0|0|0|1|0|0|
|0|0|0|0|0|0|0|0|0|0|
|1|1|1|1|1|1|1|1|1|1|
|0|0|1|0|1|0|0|1|1|1|
|0|1|1|1|1|0|0|0|0|0|
|0|0|0|0|1|1|0|1|0|1|
|1|1|1|1|1|1|1|1|1|1|
|0|1|0|1|0|1|1|0|1|0|
|0|0|0|0|0|0|0|0|1|0|
|0|0|0|0|0|0|0|0|0|0|
|1|1|1|1|1|1|1|1|1|1|
|0|0|0|0|0|0|0|0|1|0|
|0|0|0|0|0|1|1|0|0|0|
|0|0|0|0|0|0|0|0|0|0|
|0|1|0|0|0|0|0|0|0|0|
| |^| | | | | | |^| |

|0|2|3|4|5|6|7|9|
|-|-|-|-|-|-|-|-|
|1|1|1|1|1|1|1|1|
|1|0|1|0|1|0|0|1|
|0|0|0|0|0|0|1|0|
|0|0|0|0|0|0|0|0|
|1|1|1|1|1|1|1|1|
|0|1|0|1|0|0|1|1|
|0|1|1|1|0|0|0|0|
|0|0|0|1|1|0|1|1|
|1|1|1|1|1|1|1|1|
|0|0|1|0|1|1|0|0|
|0|0|0|0|0|0|0|0|
|0|0|0|0|0|0|0|0|
|1|1|1|1|1|1|1|1|
|0|0|0|0|0|0|0|0|
|0|0|0|0|1|1|0|0|
|0|0|0|0|0|0|0|0|
|0|0|0|0|0|0|0|0|
| | | | | | |^| |

* In this case, our vector has zeros at indices {1, 7, 8}, and nonzero values at indices {0, 2, 3, 4, 5, 6, 9}.
* Since we have created a vector with no good buckets, as long as we don't get a false positive from one of the buckets, this should throw `NoGoodBucketException`.

### Test give only one index
If we give a sketch a vector with only one nonzero index, then the sketch should always return the correct value.

### Test sketch sampling:
We want to make sure the failure modes of sketch sampling are below a certain probability (TODO figure out what the theoretical probability is).
The two ways a sample could fail are either there are no good buckets, or the sample is incorrect.
* For each vector size n, we randomly generate n updates using `Testing_Vector`, and use them to update a sketch.
* We then query the sketch.
  * If the query does not throw an exception, and the returned index/value does not match with the vector, increment the counter for sample incorrect failures.
  * If the query throws `AllBucketsZeroException`, and the vector is nonzero, increment the counter for sample incorrect failures.
  * If the query throws `NoGoodBucketException`, increment the counter for no good bucket failures.
  * The query should never throw `MultipleQueryException`.

At the end, make sure the the failure rate is less than or equal to the expected probability.

### Test sketch addition:
Very similar to sketch sampling.
* For each vector size n, we randomly generate 2 separate `Testing_Vector`s, each with n updates, and use them to update two separate sketches.
* We then add the sketches, and query them.
  * If the query does not throw an exception, and the returned index/value does not match with the sum of the two vectors, increment the counter for sample incorrect failures.
  * If the query throws `AllBucketsZeroException`, and the sum of the two vectors is nonzero, increment the counter for sample incorrect failures.
  * If the query throws `NoGoodBucketException`, increment the counter for no good bucket failures.
  * The query should never throw `MultipleQueryException`.

At the end, make sure the the failure rate is less than or equal to the expected probability.
