# Goal
1. One time clean up old branch to smooth following upgrade process.
2. Setup commit guidelines on new branch in the future.

# Issues about old branch-2.3-mt

1. One atomic change spread across several commits. 
```
72c0ddc090 - Build fixes. # The below three should be squashed together 
1caff5c8df - Build fix.
9a5c7b8903 - Build fix. 
de4cbf1986 - add scala style config to more projects 
ed908b4da2 - add scala style config file to all needed projects
55096a6afb - add scala style config to tool
7be6974829 - use absolute path to the scala style ocnfig file.
```

2. Unclear commit message
```
c15c1eec26 - change version # No idea about changed what into which version from which version
dbc4847798 - revert d0f3ab40a829dbfc1d99258e84cb1a6eb0c4150b # Should contain reverted commit message here 
28f6d3f4bc - [Nao-Private] Remove the limitation that start port has to be greater than 1024 <U-FAREAST\tl> # Wrong author
```

3. Hard to identify MT internal changes and official spark issue fix
4. Hard to identify our fix vs official fix on same spark issue. Caused many conflicts to be resovled
4. Complex branch graph caused by merge
```
* f70fd5c28b - Merge remote-tracking branch 'github/branch-2.3' into artr/branch-2.3-mt (1 year, 5 months ago) <Artem Rudoy>
* c8e499312f - Merge remote-tracking branch 'github/branch-2.3' into artr/branch-2.3-mt (1 year, 5 months ago) <Artem Rudoy>
* 063177824f - Merge remote-tracking branch 'github/branch-2.3' into artr/branch-2.3-mt (1 year, 5 months ago) <Artem Rudoy>
* 5a5968e985 - Merge remote-tracking branch 'github/branch-2.3' into artr/branch-2.3-mt (1 year, 5 months ago) <Artem Rudoy>
* 696ca08ed1 - Merge remote-tracking branch 'github/branch-2.3' into artr/branch-2.3-mt (1 year, 5 months ago) <Artem Rudoy>
```

# Guidelines
1. For changes only applied for MT, prefix with `[MT]`, better with subcategory prefix such as `[SQL]`. Subcategory should be matched with official repo.
2. For official fixes to be patched in our repo, please cherry pick the original fix.
3. For official spark issues haven't been fixed yet, please prefix with `[MT][SPARK-xxxxx]`. And suggest to send PR to official repo.
4. For revert, if you revert an official fix or other's fix, please state why this need to be reverted. If you revert your unpushed change, consider using `rebase` to clean the commit history.
5. [Optional] Periodically review and rebase branch to clean up commit history. Track MT-specific change in one central place.

# Benefits
1. In the future upgrade, we only need to rebase MT-specific change.
2. Clear understanding and documentation of difference between our branch and official branch.

# Official new branch rebase steps
1. `rebase -i v2.4.4`. Apply all our own commits on v2.4.4 branch one by one.
2. For MT change, just merge conflicts and commit, then `rebase --continue`
3. For official fixes, if it shows up in the rebase list, it means official fix has been updated. Usually, we can just skip this by `rebase --skip`.
4. For official issue fixed by our own, check whether this is already fixed officially by 'log v2.4.4 --grep SPARK-xxxxx'. If not, should apply our commit.
5. For revert, first check revert reason, if make sense, just drop the reverted commit.

# TODO in 2.4 upgrade
- [ ] Review each commit showed in rebase list.
- [ ] Verify whether build success after rebase.
- [ ] Review official migration guide. https://spark.apache.org/docs/latest/sql-migration-guide-upgrade.html#upgrading-from-spark-sql-23-to-24
- [ ] Verify PySpark
- [ ] Review spark configuration need to be changed
- [ ] Run integration test 

# 2.3 to 2.4.4 merge list

```
git log branch-2.3-mt ^branch-2.3 | wc -l
89
```

| Commit id | Commit message | Action |
| ---- | ---- | ----- |
| 2b07452cac | [SPARK-23301][SQL] data source column pruning should work for arbitrary expressions | | 
| 44933033e9 | [SPARK-23290][SQL][PYTHON][BACKPORT-2.3] Use datetime.date for date type when converting Spark DataFrame to Pandas DataFrame. | | 
| 77cccc5e15 | [MINOR][TEST] Fix class name for Pandas UDF tests | | 
| 2ba07d5b10 | [SPARK-23300][TESTS][BRANCH-2.3] Prints out if Pandas and PyArrow are installed or not in PySpark SQL tests | | 
| 0538302561 | [SPARK-23319][TESTS][BRANCH-2.3] Explicitly specify Pandas and PyArrow versions in PySpark tests (to skip or test) | | 
| 9fa7b0e107 | [SPARK-23314][PYTHON] Add ambiguous=False when localizing tz-naive timestamps in Arrow codepath to deal with dst | | 
| 8875e47cec | [SPARK-23387][SQL][PYTHON][TEST][BRANCH-2.3] Backport assertPandasEqual to branch-2.3. | | 
| 43f5e40679 | [SPARK-23352][PYTHON][BRANCH-2.3] Explicitly specify supported types in Pandas UDFs | | 
| bb26bdb55f | [SPARK-23399][SQL] Register a task completion listener first for OrcColumnarBatchReader | | 
| f2c0585652 | [SPARK-23419][SPARK-23416][SS] data source v2 write path should re-throw interruption exceptions directly | | 
| 578607b30a | [SPARK-23475][UI][BACKPORT-2.3] Show also skipped stages | | 
| c8aa6fbb04 | [SPARK-23569][PYTHON] Allow pandas_udf to work with python3 style type-annotated functions | | 
| 911b83da42 | [SPARK-23457][SQL][BRANCH-2.3] Register task completion listeners first in ParquetFileFormat | | 
| ee6e79737c | [SPARK-23020][CORE][BRANCH-2.3] Fix another race in the in-process launcher test. | | 
| 3ec25d5a80 | [SPARK-23628][SQL][BACKPORT-2.3] calculateParamLength should not return 1 + num of expressions | | 
| 265e61ee96 | [PYTHON] Changes input variable to not conflict with built-in function | | 
| 33ba8db8d8 | [SPARK-23523][SQL][BACKPORT-2.3] Fix the incorrect result caused by the rule OptimizeMetadataOnlyQuery | | 
| 6937571ab8 | [SPARK-23623][SS] Avoid concurrent use of cached consumers in CachedKafkaConsumer (branch-2.3) | | 
| 80e79430ff | [SPARK-23706][PYTHON] spark.conf.get(value, default=None) should produce None in PySpark | | 
| 920493949e | [SPARK-23728][BRANCH-2.3] Fix ML tests with expected exceptions running streaming tests | | 
| 2f82c037d9 | [SPARK-23644][CORE][UI][BACKPORT-2.3] Use absolute path for REST call in SHS | | 
| c854b6ca7b | [SPARK-23691][PYTHON][BRANCH-2.3] Use sql_conf util in PySpark tests where possible | | 
| 4da8c22f77 | [SPARK-23760][SQL] CodegenContext.withSubExprEliminationExprs should save/restore CSE state correctly | | 
| 1c39dfaef0 | [SPARK-23599][SQL][BACKPORT-2.3] Use RandomUUIDGenerator in Uuid expression | | 
| 3f5955aa0a | Revert "[SPARK-23785][LAUNCHER] LauncherBackend doesn't check state of connection before setting state" | | 
| 507cff246c | [SPARK-23827][SS] StreamingJoinExec should ensure that input data is partitioned into specific number of partitions | | 
| f1f10da2b4 | [SPARK-23040][BACKPORT][CORE] Returns interruptible iterator for shuffle reader | | 
| 6ca6483c12 | [SPARK-19964][CORE] Avoid reading from remote repos in SparkSubmitSuite. | | 
| 1a537a2ad5 | [SPARK-23809][SQL][BACKPORT] Active SparkSession should be set by getOrCreate | | 
| d4f204c532 | [SPARK-23942][PYTHON][SQL][BRANCH-2.3] Makes collect in PySpark as action for a query executor listener | | 
| 1c3e8205d0 | Revert "[SPARK-23799][SQL] FilterEstimation.evaluateInSet produces devision by zero in a case of empty table with analyzed statistics" | | 
| bfe50b6843 | [SPARK-24133][SQL][Backport] Check for integer overflows when resizing WritableColumnVectors | | 
| 3a22feab4d | [SPARK-23291][SQL][R][BRANCH-2.3] R's substr should not reduce starting position by 1 when calling Scala API | | 
| eab10f9945 | [SPARK-24068][BACKPORT-2.3] Propagating DataFrameReader's options to Text datasource on schema inferring | | 
| 323dc3ad02 | [PYSPARK] Update py4j to version 0.10.7. | | 
| 28f6d3f4bc | [Nao-Private] Remove the limitation that start port has to be greater than 1024 | | 
| 172bb747c7 | Merge from "Enable MdmSink" by luechen, Tue Jun 21 | | 
| 0ce8e044b0 | Allow customizable PythonWorkerFactory connection time. | | 
| 07f36257a2 | Support WAL recover in windows When driver failedover | | 
| 410fabbcc6 | [SPARK-17523] Support to generate build info file when building Spark in Windows | | 
| 583305a047 | [FIX] make IP-based driver/executor's stderr/stdout file could be viewed in corpnet | | 
| 93aade8248 | fix scalastye code error of MDMsink part | | 
| a323ad7ab7 | exclude tomcat servlet-api-6.0.45.jar as it conflicts with javax. Disable kafka assembly since DLLs are treated incorrectly as zip files | Verify whether conflict still exsits | 
| d4af42c255 | Add SizeAware object support to Spark's SizeEstimator Merge 36523b8] commit from MT | | 
| ac15ae3735 | Log time required to read remote block | | 
| be5bb5d27f | Allow to run custom commands before/after starting executor. Used for profiling | | 
| 2af94f328b | Spark configuration changes | | 
| 35bd07869e | Add config to allow runing RackResolver on/off | | 
| 44e0bb0a07 | Add support to Spark for log links that utilize NodeManager proxy | | 
| 25de305bcd | JobHistory only loads reduced histories: | | 
| 513e1083aa | compute max number of executor failures | | 
| 524d1a3699 | spark.yarn.launchContainer.count.simultaneously to cap # of executors to launch | Rewrite and document this config | 
| fdaa92a620 | increase max event file size to 1GB | | 
| 90f5a7feb6 | Add scala style config | | 
| 4a4bc32295 | fix a bug; increase history file size to 64GB and time length to 3d | | 
| bab3a290e1 | Merged PR 364703: change max consecutive fetch failures of a stage from 4 -> 1000. | | 
| 377175cbe0 | Support spark.executor.coresOverhead in spark-submit and YarnAllocator | | 
| d70f0a3b33 | close inactive connection explicitly and add more debug logs | | 
| a7f2899834 | fix unit test error | | 
| 6f6a601a13 | Merged PR 383537: [Spark-13369] Number of consecutive fetch failures for a stage before the job is aborted should be configurable | | 
| 8db36b66e9 | Change zookeeper version from 3.4.5 to 3.4.8 | | 
| 3f439a352d | Add internal Maven repository | | 
| 1185bea1fd | disable rack resolver by default | | 
| 643a009807 | add debug logs about block locations | | 
| 1f772699ed | Add scripts for Spark separation from YarnForAP | | 
| c609ed3386 | Adding Hadoop log dir to the default logging properties | | 
| 0865020bd6 | exclude KILLED_BY_RESOURCEMANAGER from executor/task failures | | 
| 59dd359bca | only ask RM for the required number of containers | | 
| 1df3d319cc | increase executor idle time from 60s to 600s | | 
| 222b01671b | cap spark.dynamicAllocation.maxExecutors to 2000 | | 
| 56105f3999 | Merged PR 477967: Removing unnecesary line | | 
| d69932344d | Enable rack resolver by default. | | 
| 2b857d6b7b | introduce spark.override.yarn.maxAppAttempts | | 
| cbeabdecec | PR 522351: Move random number generation to a powershell script | | 
| 39463a2149 | PR 524965: Fix passing RUNNER to run_spark_launcher.ps1 | | 
| decb5cc86d | PR 525592: Run Spark Launcher with cmd.exe | | 
| 2dd0d01d2b | PR 529790: Run run_spark_launcher.ps1 from the current directory | | 
| 2c1f2075f6 | PR 530080: Fix spark-submit for feature tags with | | | 
| 4deb558581 | MDM account for MT Spark | | 
| 1388dc8ee6 | PR 620839: Add spark.executor.bindAddress config | | 
| b4da9bd893 | Build fix. | | 
| e005946e8c | [SPARK-23852][SQL] Upgrade Parquet to 1.8.3 to avoid PARQUET-1217 | | 
| 21584ef7df | [SPARK-23780][R] Failed to use googleVis library with new SparkR | | 
| 5d4f463d48 | [SPARK-24259][SQL] ArrayWriter for Arrow produces wrong output | | 
| 7012303b46 | [SPARK-24002][SQL][BACKPORT-2.3] Task not serializable caused by org.apache.parquet.io.api.Binary$ByteBufferBackedBinary.getBytes | | 
| 166c92a391 | [SPARK-24309][CORE] AsyncEventQueue should stop on interrupt. | | 
| 3e250bde46 | [SPARK-24313][SQL][BACKPORT-2.3] Fix collection operations' interpreted evaluation for complex types | | 
| 62334a635f | [SPARK-24322][BUILD] Upgrade Apache ORC to 1.4.4 | | 
| b017a0996c | [SPARK-24392][PYTHON] Label pandas_udf as Experimental | | 
| d2fa516888 | [SPARK-24373][SQL] Add AnalysisBarrier to RelationalGroupedDataset's and KeyValueGroupedDataset's child | | 
| d275c9c937 | [SPARK-23754][BRANCH-2.3][PYTHON] Re-raising StopIteration in client code | | 
| 15405e5dac | [SPARK-24444][DOCS][PYTHON][BRANCH-2.3] Improve Pandas UDF docs to explain column assignment | | 
| dc26a22f62 | [SPARK-23754][PYTHON][FOLLOWUP][BACKPORT-2.3] Move UDF stop iteration wrapping from driver to executor | | 
| da94787778 | [SPARK-24495][SQL] EnsureRequirement returns wrong plan when reordering equal keys | | 
| dd44c293e5 | revert [SPARK-21743][SQL] top-most limit should not cause memory leak | | 
| 0a96ded70c | [SPARK-24452][SQL][CORE] Avoid possible overflow in int add or multiple | | 
| 64754d0214 | [SPARK-24216][SQL] Spark TypedAggregateExpression uses getSimpleName that is not safe in scala | | 
| 28983cf4b5 | [SPARK-24589][CORE] Correctly identify tasks in output commit coordinator. | | 
| 96797dfd89 | [SPARK-24588][SS] streaming join should require HashClusteredPartitioning from children | | 
| 57c7cb2ebe | add scala style config to the new project kvstore | Skipped | 
| 2d684a76ba | Merged PR 723656: Update Jackson for Spark 2.3 | | 
| 78ed5214ff | [SPARK-6951][CORE] Speed up parsing of event logs during listing. | | 
| 88bcf7ae80 | Merged PR 783003: [SPARK-25509][CORE] Windows doesn't support POSIX permissions | | 
| 75ca7176d2 | Merged PR 824272: Fix the issue executors page loads forever. | | 
| 1c50d2f8ed | Merged PR 819412: Refine Spark Metrics | | 
| 240a884c90 | Merged PR 877491: Update VSTS feed |  | 
| 93ea661578 | Merged PR 886051: [SPARK-24677][CORE] Avoid NoSuchElementException from MedianHeap | | 
| 3b44e33cda | PR 951774: SPARK-24948: SHS filters wrongly some applications due to permission check | | 
| 1ece9197e7 | Merged PR 1129431: [SPARK-10879]Spark on Yarn support priority option | | 
| 35bf34d2fb | Merged PR 1256319: Add allTasks api for spark | | 

### Polished rebase list

```
git lg v2.4.4-mt ^v2.4.4

* d21de7b4db - (HEAD -> v2.4.4-mt, mt/v2.4.4-mt) [MT][BUILD] Skip deploy phase of streaming since failed (6 minutes ago) <Warren Zhu>
* 26f5afe91c - Preparing Spark MT 2.4.4-mt-SNAPSHOT (6 minutes ago) <Warren Zhu>
* a84a17d6c1 - [MT][BUILD] Add MT private maven repository to publish jar (6 minutes ago) <Warren Zhu>
* 624dcff657 - [MT][BUILD] Add mvn settings.xml reading repo password from env_var (6 minutes ago) <Warren Zhu>
* e6f77c31ae - Merged PR 1256319: [MT] Add allTasks api for spark (6 minutes ago) <Yiran Peng>
* 97a8389abd - Merged PR 1129431: [SPARK-10879][MT] Spark on Yarn support priority option (6 minutes ago) <Yiran Peng>
* d400d29318 - [MT] Refine metrics to support mdm sink (6 minutes ago) <Rong Tang>
* 30d0cceced - [SPARK-24588][SS] streaming join should require HashClusteredPartitioning from children (6 minutes ago) <Wenchen Fan>
* acd8f8e266 - revert [SPARK-21743][SQL] top-most limit should not cause memory leak (6 minutes ago) <Wenchen Fan>
* a6fe6ac683 - [SPARK-24259][SQL] ArrayWriter for Arrow produces wrong output (6 minutes ago) <Liang-Chi Hsieh>
* f2416ca9b2 - [MT][CONFIG] Add spark.executor.bindAddress (6 minutes ago) <Lukas Majercak>
* a45e95e751 - [MT][CONFIG] Add MDM account properties (6 minutes ago) <Anbang Hu>
* a70f1fa452 - PR 529790: [MT][SUBMIT] Run run_spark_launcher.ps1 in current dir (6 minutes ago) <Lukas Majercak>
* 7211b95000 - [MT][CONFIG] Add spark.override.yarn.maxAppAttempts (6 minutes ago) <hualiu>
* 055483e313 - [MT][CONFIG] Enable rack resolver by default. (6 minutes ago) <hualiu>
* aaf4748507 - [MT][CONFIG] Set spark.dynamicAllocation.maxExecutors default as 2000 (6 minutes ago) <hualiu>
* d494405871 - [MT][CONFIG] Change executor idle time from 60s to 600s (6 minutes ago) <hualiu>
* b29dc09d36 - [MT][YARN] Only ask RM for required number of containers (6 minutes ago) <hualiu>
* bccd61c441 - [MT][YARN] Exclude KILLED_BY_RM from executor failures (6 minutes ago) <hualiu>
* f9d7093ed2 - [MT][LOG] Add hadoop.log.dir to default log property (6 minutes ago) <Inigo>
* bd1fd53dbb - [MT][BUILD] Add scripts to separate spark from YarnForAP (6 minutes ago) <Anbang Hu>
* c592f10623 - [MT][LOG] Add debug logs about block locations (6 minutes ago) <hualiu>
* 28519e51f9 - [MT][CONFIG] Disable rack resolver by default (6 minutes ago) <hualiu>
* a18e65c17f - [MT] Add MT internal maven repository (6 minutes ago) <Anbang Hu>
* 69bd70daab - [MT][NETWORK] Close inactive connection explicitly in TransportClientFactory (7 minutes ago) <hualiu>
* ea8961282b - [MT] Support spark.executor.coresOverhead in spark-submit and YarnAllocator (10 minutes ago) <Lukas Majercak>
* 1d4edf301c - [MT] Change max consecutive fetch failures of a stage from 4 -> 1000. (14 minutes ago) <Tao Zhang (tazhan)>
* 5f9a8a170e - [MT][YARN] Add config spark.yarn.launchContainer.count.simultaneously (17 minutes ago) <hualiu>
* 44ab638bc4 - [MT][LOG] Add log links that utilize NodeManager proxy (27 minutes ago) <Adelin Miloslavov>
* 6a9443deda - [MT][CONFIG] Add spark.locality.useResolver to control RackResolver on/off (31 minutes ago) <Adelin Miloslavov>
* a5b2b01520 - [MT][CONFIG] Allow pass JavaOption start with spark.hadoop (31 minutes ago) <Adelin Miloslavov>
* 3f0d9393ac - [MT] Allow to run custom commands before/after starting executor (33 minutes ago) <gennadiit>
* a10b04fb3c - [MT][LOG] Log time needed to read local and remote block (34 minutes ago) <gennadiit>
* 047c50e93f - [MT][CORE] Add SizeAware support to Spark's SizeEstimator (35 minutes ago) <Adelin Miloslavov>
* e12b5c8276 - [MT] Exclude tomcat servlet-api as it conflicts with javax (45 minutes ago) <hualiu>
* d143f7ee8f - [MT][YARN] Make IP-based container output accessible in corpnet (45 minutes ago) <Yun Tang>
* 3c847f38bf - [SPARK-17523][MT] Support to generate build info in Windows (47 minutes ago) <Yun Tang>
* 59c9711d24 - [MT] Support WAL recover in windows When driver failedover (48 minutes ago) <Yun Tang>
* aaf2765c8c - [MT] Allow customizable PythonWorkerFactory connection time. (48 minutes ago) <Fuzhou Chen>
* 6be44dc0a0 - [MT] Enable MdmSink (49 minutes ago) <luechen>
* f58db8e976 - [MT][UI] Make spark ui port could be smaller than 1024 (50 minutes ago) <Warren Zhu>
* c5c6b3f3af - Revert "[SPARK-23785][LAUNCHER] LauncherBackend doesn't check state of connection before setting state" (10 days ago) <M rcelo Vanzin>
* c90cd3125f - [SPARK-23599][SQL][BACKPORT-2.3] Use RandomUUIDGenerator in Uuid expression (10 days ago) <Liang-Chi Hsieh>
* 2f95caab0c - [SPARK-23728][BRANCH-2.3] Fix ML tests with expected exceptions running streaming tests (10 days ago) <“attilapiros”>
* e87c6f4291 - [SPARK-23020][CORE][BRANCH-2.3] Fix another race in the in-process launcher test. (11 days ago) <Marcelo Vanzin>
* 8fdc6b7057 - [SPARK-23020] Ignore Flaky Test: SparkLauncherSuite.testInProcessLauncher in Spark 2.3 (11 days ago) <Sameer Agarwal>
```
