DeletionVectors enabled, prefer sortMerge false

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