According to [API Code Recommendation Using Statistical Learning from Fine-Grained Changes](http://dig.cs.illinois.edu/papers/APIRec_fse16.pdf), in the change and code context the c_i should come before the c in the score calculation. Hence, in the BuildModel.scala class we would need to keep track of the position of c and c_i. Hence originally (before [this commit](https://github.com/tuzhucheng/finesand-rec/commit/5fc40e67ce924b1b6aba56ab73d8295cc7a4f690)) in the inverted index mapping an atomic change or code token to a collection of transactions we also include the line locations.

```scala
// a map from a transaction keyed by (commit, transactionIndex) to
// list of (line loc, parent method loc) for this particular change or code token in this transaction
type IndexMutableMap = collection.mutable.Map[(String, Int), List[(Int, Int)]]
// a map from an atomic change (change type, AST node type, label) to
// transaction with list of lines containing change
type ChangeContextMap = collection.Map[(String, String, String),IndexMutableMap]
// a map from code token to transaction with list of lines containing change
type CodeContextMap = collection.Map[String,IndexMutableMap]
```

However, we found this to be very slow: see [flamegraph](https://github.com/tuzhucheng/finesand-rec/raw/master/flamegraph/log4j.svg).

`getCodeContextScore` was taking up 85% of the run time and if we zoom in we can see that `HashSet.contains()` is a huge bottleneck, taking up 35% of the run time. In addition, creating tuples (`scala.Tuple2.<init>`) of objects is very expensive, taking up 17% of the time.

We made a simplifying assumption and count a co-occurrence as long as two changes or code tokens appear in the same transaction (can be in any order). We can thus discard the location information and just keep the transactions.

```scala
type ChangeContextMap = collection.Map[(String, String, String),collection.mutable.Set[(String,Int)]]
type CodeContextMap = collection.Map[String,collection.mutable.Set[(String,Int)]]
```

This improved performance dramatically. For example, the time it takes to run log4j under the community setting was reduced from 26 minutes to 6 minutes on my Azure VM with 32 GB of memory. But finding elements in hash table is still expensive: see [flamegraph](https://github.com/tuzhucheng/finesand-rec/raw/master/flamegraph/log4j_after_no_pos.svg).

We can further improve this by using an integer to represent a transaction rather than a tuple of commit hash + index. This further improved performance from 6 minutes to 4 minutes on the log4j repository.

```scala
type ChangeContextMap = collection.Map[(String, String, String),collection.mutable.Set[Int]]
type CodeContextMap = collection.Map[String,collection.mutable.Set[Int]]
```

Finally, we can add a cache for looking up occurrence and co-occurrence of atomic changes and code tokens. This is simply a map from a single or pair of change context or code token to an integer indicating the count. After this [change](https://github.com/tuzhucheng/finesand-rec/commit/08160466c206f89343b452f34c61646a979fa38a) the performance on the log4j repository was improved from 4 minutes to 2 minutes.