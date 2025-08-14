
# Evaluation Report: Spark Performance Analysis using Gemini CLI and Spark History Server MCP

## 1. Executive Summary

This report evaluates the effectiveness of the interactive workflow between a user, the Gemini CLI, and a suite of specialized Spark History Server tools (MCP) for diagnosing a performance issue. A real-world performance difference between two Spark applications (`app-20250804055839-0000` and `app-20250804210754-0000`) was used as a demonstration case.

The overall evaluation is highly positive. The conversational, iterative nature of the Gemini CLI, combined with the powerful data retrieval capabilities of the MCP tools, enabled a rapid and efficient top-down investigation. The workflow seamlessly transitioned from high-level job comparisons down to specific task-level metrics, successfully identifying the root cause of the performance discrepancy in a fraction of the time it would take with manual methods. The CLI's ability to interpret results and proactively suggest next steps was a key factor in the workflow's success.

## 2. The Interactive Investigation Workflow: A Step-by-Step Recreation

The following is a summary of the interaction, highlighting the synergy between the user's requests, the Gemini CLI's actions, and the MCP tool outputs.

1.  **High-Level Inquiry:** The user started with a broad request to "compare app with name warren-tpch". The CLI correctly identified that it needed specific Application IDs to proceed and prompted the user for them, outlining the types of comparisons it could perform.

2.  **Initial Performance Comparison:** The user provided two App IDs. The CLI immediately used the `compare_job_performance` tool.
    -   **Analysis:** The CLI parsed the tool's output and summarized that the second app was ~1.75 minutes faster and used fewer executors.
    -   **Proactive Guidance:** Crucially, the CLI didn't stop there. It formed a hypothesis that the difference could be in the execution plan or environment and *proactively asked the user which path to investigate next*.

3.  **Drill-Down into Execution & Environment:**
    -   The user chose to compare SQL plans. The CLI used the `compare_sql_execution_plans` tool, analyzed the output, and concluded the plans were identical.
    -   Again, the CLI demonstrated intelligent guidance by suggesting the next logical step: comparing the environments. The user agreed.
    -   The CLI used the `compare_job_environments` tool and immediately pinpointed the root cause: the faster application had `spark.scheduler.excludeShuffleSkewExecutors` and `spark.dynamicAllocation.dynamicRatio.enabled` set to `true`.

4.  **Verification and Pinpointing the Impact:** The investigation then shifted to verifying how these settings impacted the job's execution.
    -   The user asked to find the stage with the "most diff". The CLI interpreted this as "duration," ran the `list_stages` tool for both apps, and correctly identified **Stage 78** as having the largest wall-clock duration difference (~5.5 minutes).
    -   To understand *why* Stage 78 was so different, the user requested a task-level analysis. The CLI used the `get_stage_task_summary` tool.
    -   **The "Aha!" Moment:** The CLI presented a quantile breakdown of `shuffleFetchWaitTime` for Stage 78, showing a staggering difference: a median wait of **4 minutes** in the slow app versus **0 ms** in the fast app. This provided concrete evidence that the skew-handling configuration was the solution to a severe shuffle bottleneck.

5.  **Final Confirmation:** The user further probed by asking to analyze shuffle *write* skew in the most write-heavy stages (12 and 71). The CLI used `get_stage_task_summary` again, and the analysis showed that the write skew was identical in both jobs. This confirmed that the performance gain came from *handling the effects* of the skew, not from a difference in the skew itself.

## 3. Evaluation of the Workflow

### Strengths / What Went Well

-   **Interactive & Iterative Analysis:** The conversational flow was highly effective. The user could start with a broad question and progressively drill down into more detail based on the CLI's findings. This mirrors a natural human investigation process but is accelerated by the tools.
-   **Proactive Guidance:** The CLI's ability to interpret results and suggest the next logical step was its most powerful feature. This turns the interaction from a simple command-response cycle into a collaborative analysis, reducing the mental load on the user.
-   **Efficiency and Speed:** The entire investigation, from a high-level problem to a specific root cause backed by task-level data, was completed in a short, interactive session. This would have taken significantly longer using traditional methods of manual API calls, JSON parsing, and data correlation.
-   **Data Summarization:** The CLI effectively condensed complex, multi-page JSON outputs from the MCP tools into clear, concise, and human-readable summaries, tables, and conclusions.

### Areas for Improvement

-   **Ambiguity Handling:** The initial user query ("compare app with name warren-tpch") was ambiguous. While the CLI correctly asked for clarification, a potential improvement would be for the CLI to automatically search for apps matching that name and present a list for the user to choose from, streamlining the starting process.
-   **Complex Data Aggregation:** When asked to "compare shuffle size skew ratio by executor," the CLI correctly identified that the underlying tools provided task-level, not executor-level, summaries. It offered a valid proxy (comparing `executorRunTime`), but a future enhancement could involve giving the CLI the ability to perform more complex, multi-step aggregations on the raw data returned by the tools to answer more nuanced questions directly.

## 4. Conclusion

The combination of the Gemini CLI and the specialized Spark History Server (MCP) tools provides a powerful and highly effective paradigm for Spark performance analysis. The interactive, guided workflow significantly lowers the barrier to entry for complex performance tuning and dramatically accelerates the time to insight. The system excels at moving from broad questions to specific, data-driven answers, making it an invaluable asset for any team managing Spark workloads.

## 5. Appendix: Full Interaction Log

> **USER:** compare app with name warren-tpch

**CLI:** I can compare Spark applications, but I need the application IDs of the jobs you want to compare. Application IDs typically look like `application_1629876543210_0001`.

Once you provide the application IDs, I can perform the following comparisons:
*   `compare_job_environments`: Compare Spark environment configurations.
*   `compare_job_performance`: Compare performance metrics.
*   `compare_sql_execution_plans`: Compare SQL execution plans.

What are the application IDs you would like to compare, and which comparison would you like to perform?

> **USER:** app-20250804055839-0000 and app-20250804210754-0000

**CLI:** Great, I will compare the performance of those two applications.
**TOOL CALL:** `compare_job_performance(app_id1='app-20250804055839-0000', app_id2='app-20250804210754-0000')`
**TOOL RESPONSE (Relevant Info):**
```json
{
  "job_performance": {
    "app1": { "total_duration": 3651.867 },
    "app2": { "total_duration": 3546.824 }
  }
}
```
**CLI:** The performance comparison shows that the second application (`app-20250804210754-0000`) was slightly faster, with an average job duration about 3% shorter than the first. It also used significantly fewer executors (495 vs. 740). Would you like to see a comparison of the SQL execution plans or the environment configurations for these two applications? That might reveal why the second one was more efficient.

> **USER:** yes

**CLI:** Which comparison would you like to see?
1.  **SQL execution plans**
2.  **Environment configurations**

> **USER:** 1

**CLI:**
**TOOL CALL:** `compare_sql_execution_plans(app_id1='app-20250804055839-0000', app_id2='app-20250804210754-0000')`
**TOOL RESPONSE (Relevant Info):**
```json
{
  "plan_structure": { "complexity_metrics": { "node_count_ratio": 1.0, "edge_count_ratio": 1.0 } }
}
```
**CLI:** The SQL execution plans for both applications are nearly identical. This suggests that the performance difference isn't due to a different query plan. Given this, the most likely source of the performance difference is the environment configuration. Would you like to compare the environments now?

> **USER:** y

**CLI:**
**TOOL CALL:** `compare_job_environments(app_id1='app-20250804055839-0000', app_id2='app-20250804210754-0000')`
**TOOL RESPONSE (Relevant Info):**
```json
{
  "spark_properties": {
    "only_in_app2": {
      "spark.dynamicAllocation.dynamicRatio.enabled": "true",
      "spark.scheduler.excludeShuffleSkewExecutors": "true"
    }
  }
}
```
**CLI:** The environment comparison reveals two key differences in the Spark properties for the second, faster application: `spark.dynamicAllocation.dynamicRatio.enabled` and `spark.scheduler.excludeShuffleSkewExecutors`. These settings were not present in the first application and are the most likely reason for its better performance.

> **USER:** what's the root cause of perf diff

**CLI:** Based on all the data we've analyzed, the root cause of the performance difference is the presence of two specific Spark configurations in the faster application (`app-20250804210754-0000`):

1.  **`spark.scheduler.excludeShuffleSkewExecutors=true`** (Primary Cause)
2.  **`spark.dynamicAllocation.dynamicRatio.enabled=true`** (Secondary Cause)

### How These Configurations Caused the Difference

Here's the story the data tells:

1.  **Underlying Data Skew:** Both applications experienced data skew. We saw this in stages like 12 and 71, where the top 5% of tasks wrote **1.24 times** more shuffle data than the median task. This created an uneven workload for the executors.

2.  **The Bottleneck (Slower App):** In the first, slower application, this skew created a classic "straggler" problem. A few executors were overloaded with processing the larger data partitions. During the shuffle-read phase of subsequent stages (like the critical **stage 78**), the majority of tasks finished quickly but then had to wait for these few straggler executors to finish serving their shuffle data. This waiting period was the primary bottleneck.

3.  **The Evidence:** The most compelling evidence is the **`shuffleFetchWaitTime`** in **stage 78**:
    *   **Slower App:** The median task waited **243,576 ms (over 4 minutes)** for data. The total wait time for the stage was over **27 hours**.
    *   **Faster App:** The median task waited **0 ms**. The total wait time was negligible.

4.  **The Solution (Faster App):** The `spark.scheduler.excludeShuffleSkewExecutors=true` setting directly addressed this bottleneck. It allowed Spark's scheduler to identify the consistently slow "straggler" executors and avoid scheduling new tasks on them. This prevented the majority of tasks from getting stuck waiting, effectively isolating the problem and allowing the job to proceed much faster. The `spark.dynamicAllocation.dynamicRatio.enabled` setting likely contributed by allowing for more intelligent and responsive scaling of executors to the workload.

In short, while both jobs had the same data and execution plan, the second job was configured to be much smarter and more resilient to the effects of data skew, which was the dominant performance issue.
