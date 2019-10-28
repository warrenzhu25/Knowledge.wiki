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
