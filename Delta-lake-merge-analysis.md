DeletionVectors enabled, prefer sortMerge false, shuffle read/write 25MB

```
== Physical Plan ==
AdaptiveSparkPlan (31)
+- == Final Plan ==
   AQEShuffleRead (20)
   +- ShuffleQueryStage (19), Statistics(sizeInBytes=19.5 KiB, rowCount=500)
      +- Exchange (18)
         +- * Project (17)
            +- * Filter (16)
               +- * Project (15)
                  +- * Filter (14)
                     +- * ShuffledHashJoin LeftOuter BuildLeft (13)
                        :- ShuffleQueryStage (6), Statistics(sizeInBytes=19.5 KiB, rowCount=500)
                        :  +- Exchange (5)
                        :     +- * Project (4)
                        :        +- * Filter (3)
                        :           +- * Project (2)
                        :              +- * Scan ExistingRDD mergeMaterializedSource (1)
                        +- ShuffleQueryStage (12), Statistics(sizeInBytes=152.6 MiB, rowCount=5.00E+6)
                           +- Exchange (11)
                              +- * Project (10)
                                 +- * Filter (9)
                                    +- * ColumnarToRow (8)
                                       +- Scan parquet  (7)
```

DeletionVectors disabled, prefer sortMerge false, shuffle read/write 50MB

```
== Physical Plan ==
AdaptiveSparkPlan (26)
+- == Final Plan ==
   AQEShuffleRead (17)
   +- ShuffleQueryStage (16), Statistics(sizeInBytes=190.7 MiB, rowCount=5.00E+6)
      +- Exchange (15)
         +- * Project (14)
            +- * Filter (13)
               +- * Project (12)
                  +- * ShuffledHashJoin FullOuter BuildLeft (11)
                     :- ShuffleQueryStage (5), Statistics(sizeInBytes=23.4 KiB, rowCount=500)
                     :  +- Exchange (4)
                     :     +- * Filter (3)
                     :        +- * Project (2)
                     :           +- * Scan ExistingRDD mergeMaterializedSource (1)
                     +- ShuffleQueryStage (10), Statistics(sizeInBytes=228.9 MiB, rowCount=5.00E+6)
                        +- Exchange (9)
                           +- * Project (8)
                              +- * ColumnarToRow (7)
                                 +- Scan parquet  (6)
```

DeletionVectors disabled, prefer sortMerge true, shuffle read/write 50MB
```
== Physical Plan ==
AdaptiveSparkPlan (30)
+- == Final Plan ==
   AQEShuffleRead (19)
   +- ShuffleQueryStage (18), Statistics(sizeInBytes=190.7 MiB, rowCount=5.00E+6)
      +- Exchange (17)
         +- * Project (16)
            +- * Filter (15)
               +- * Project (14)
                  +- * SortMergeJoin FullOuter (13)
                     :- * Sort (6)
                     :  +- ShuffleQueryStage (5), Statistics(sizeInBytes=23.4 KiB, rowCount=500)
                     :     +- Exchange (4)
                     :        +- * Filter (3)
                     :           +- * Project (2)
                     :              +- * Scan ExistingRDD mergeMaterializedSource (1)
                     +- * Sort (12)
                        +- ShuffleQueryStage (11), Statistics(sizeInBytes=228.9 MiB, rowCount=5.00E+6)
                           +- Exchange (10)
                              +- * Project (9)
                                 +- * ColumnarToRow (8)
                                    +- Scan parquet  (7)
```