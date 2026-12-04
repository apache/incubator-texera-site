---
title: "Pipelined Computation in Apache Texera: Cost-Based Scheduling and Flow Control"
linkTitle: "Pipelined Computation in Texera"
slug: "pipelined-computation"
date: 2026-12-04
author: Xiaozhen Liu, advised by Chen Li
description: "How Apache Texera runs AI and data science workflows in pipelined mode by default, combining the Pasta cost-based scheduler with byte-level credit-based flow control."
images:
  - /images/blog_hero/pipelined-computation-card.svg
tags: ["pipelined-execution", "scheduling", "pasta", "flow-control", "amber"]
---

<div style="max-width: 100%; width: 100%; margin: 0 0 24px;">
  <img src="/images/blog_hero/pipelined-computation-hero.svg" alt="Side-by-side workflow and timeline comparison of materialized execution with sequential staircase execution versus pipelined execution with concurrent operator execution and early first output" style="width: 96%; height: auto; display: block; margin: 0 auto;">
</div>

<div style="max-width: 100%; width: 100%; margin: 0; font-family: 'Helvetica Neue',Arial,sans-serif; color: #14110f; background: #ffffff; line-height: 1.65;">

<div style="padding: 44px 44px 8px; background: #ffffff;">

<p style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 14px; font-weight: 800; letter-spacing: .08em; text-transform: uppercase; color: #c8451f; margin: 0 0 28px;">
Architecture Overview &middot; Apache Texera
</p>

<p style="font-family: Georgia,'Times New Roman',serif; font-size: 21px; line-height: 1.5; margin: 0 0 20px;">
When a data workflow chains multiple steps over a large bounded (batch) dataset, such as reading 50 GB of logs, generating embeddings, and scoring rows with an LLM, an engine faces a basic choice in how one step hands data to the next. It can <b>materialize</b> intermediate data, running an upstream step to completion and saving its full output to storage before the next step starts, or it can <b>pipeline</b> the steps, running connected operators concurrently and passing tuples (rows) or small batches directly between them like an assembly line.
</p>

<p style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 17px; margin: 0 0 16px;">
Different systems use the word <b>"pipelining"</b> to stop at very different boundaries, and the key dividing line is <b>many-to-many network shuffling</b> (redistributing rows across workers by key, such as hash-partitioning the probe input of a join). Engines like <a href="https://github.com/apache/spark/blob/master/core/src/main/scala/org/apache/spark/scheduler/DAGScheduler.scala#L62-L70" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">Apache Spark</a> (and single-node databases such as <a href="https://github.com/duckdb/duckdb/blob/main/src/include/duckdb/parallel/pipeline.hpp" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">DuckDB</a>) fuse 1-to-1 operators (<code>Filter</code>, <code>Map</code>) inside a single task thread, and <a href="https://docs.ray.io/en/latest/data/data-internals.html" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">Ray Data</a> passes 1-to-1 blocks concurrently across worker pools, yet <a href="https://github.com/ray-project/ray/blob/master/python/ray/data/_internal/execution/operators/hash_shuffle.py#L875-L877" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">all of them stop and materialize a full barrier at every many-to-many shuffle</a>. Cross-shuffle pipelined engines go further: they run upstream and downstream operators concurrently <b>across many-to-many network shuffles</b> over bounded network queues.
</p>

<p style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 17px; margin: 0 0 16px;">
On bounded (batch) datasets, distributed engines fall into three execution models depending on what pipelines without a storage write and where intermediate outputs materialize:
</p>

<div style="overflow-x: auto; margin: 20px 0 10px;">
<table style="width: 100%; border-collapse: collapse; border: 2px solid #14110f; font-size: 15px;">
  <thead>
    <tr style="background: #2a241d; color: #fbf7ef;">
      <th style="text-align: left; padding: 12px 14px; background: #2a241d; color: #fbf7ef; border-bottom: 2px solid #14110f; width: 20%;">Execution Model</th>
      <th style="text-align: left; padding: 12px 14px; background: #2a241d; color: #fbf7ef; border-bottom: 2px solid #14110f; border-left: 1px solid #4a4137; width: 25%;">What Pipelines (No Storage Write)</th>
      <th style="text-align: left; padding: 12px 14px; background: #2a241d; color: #fbf7ef; border-bottom: 2px solid #14110f; border-left: 1px solid #4a4137; width: 30%;">What Materializes to Storage</th>
      <th style="text-align: left; padding: 12px 14px; background: #2a241d; color: #fbf7ef; border-bottom: 2px solid #14110f; border-left: 1px solid #4a4137; width: 25%;">Examples</th>
    </tr>
  </thead>
  <tbody>
    <tr style="background: #ffffff;">
      <td style="padding: 12px 14px; border-bottom: 1.5px solid #d8cfbf; font-weight: 800; color: #a92d18; background: #fff8f5;">Operator-materialized</td>
      <td style="padding: 12px 14px; border-bottom: 1.5px solid #d8cfbf; border-left: 1px solid #d8cfbf;">Nothing (one operator finishes at a time)</td>
      <td style="padding: 12px 14px; border-bottom: 1.5px solid #d8cfbf; border-left: 1px solid #d8cfbf;">Every operator's full output</td>
      <td style="padding: 12px 14px; border-bottom: 1.5px solid #d8cfbf; border-left: 1px solid #d8cfbf;"><a href="https://docs.knime.com/latest/analytics_platform_user_guide/index.html#table-storage" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">KNIME</a> (<a href="https://www.knime.com/blog/streaming-data-in-knime" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">default</a>), <b>Texera</b> <code>Materialized</code></td>
    </tr>
    <tr style="background: #fbf7ef;">
      <td style="padding: 12px 14px; border-bottom: 2px solid #14110f; font-weight: 800; color: #8c5a00; background: #fdf6e4;">Staged (shuffle-materialized)</td>
      <td style="padding: 12px 14px; border-bottom: 2px solid #14110f; border-left: 1px solid #d8cfbf;">1-to-1 chains only (fused inside one task thread, or 1-to-1 worker pools)</td>
      <td style="padding: 12px 14px; border-bottom: 2px solid #14110f; border-left: 1px solid #d8cfbf;">Every many-to-many network shuffle</td>
      <td style="padding: 12px 14px; border-bottom: 2px solid #14110f; border-left: 1px solid #d8cfbf;"><a href="https://spark.apache.org/docs/latest/rdd-programming-guide.html#shuffle-operations" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">Apache Spark</a>, <a href="https://datafusion.apache.org/ballista/contributors-guide/shuffle.html" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">DataFusion Ballista</a> (default), <a href="https://docs.ray.io/en/latest/data/data-internals.html" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">Ray Data</a>, <a href="https://nightlies.apache.org/flink/flink-docs-stable/docs/ops/batch/batch_shuffle/" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">Apache Flink</a> (default)</td>
    </tr>
    <tr style="background: #ffffff;">
      <td style="padding: 12px 14px; border-bottom: 1px solid #d8cfbf; font-weight: 800; color: #146938; background: #f3faf6;">Cross-shuffle pipelined<br><span style="font-weight: 600; font-size: 13.5px; color: #2d5a40;">(within regions)</span></td>
      <td style="padding: 12px 14px; border-bottom: 1px solid #d8cfbf; border-left: 1px solid #d8cfbf;">Operators within each region, <b>across network shuffles</b></td>
      <td style="padding: 12px 14px; border-bottom: 1px solid #d8cfbf; border-left: 1px solid #d8cfbf;">Region boundaries (such as <b>blocking</b> steps like sort or aggregation that need all input rows first, or cycle-breaking cuts)</td>
      <td style="padding: 12px 14px; border-bottom: 1px solid #d8cfbf; border-left: 1px solid #d8cfbf;"><b>Texera</b> <code>Pipelined</code> (default), <a href="https://flink.apache.org/2020/12/02/improvements-in-task-scheduling-for-batch-workloads-in-apache-flink-1.12/" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">Apache Flink</a> (<a href="https://github.com/apache/flink/blob/master/flink-core/src/main/java/org/apache/flink/api/common/BatchShuffleMode.java" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;"><code>ALL_EXCHANGES_PIPELINED</code></a>)<sup>1</sup>, <a href="https://doi.org/10.1109/ICDE.2011.5767921" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">AsterixDB / Hyracks</a><sup>2</sup></td>
    </tr>
    <tr style="background: #fbf7ef;">
      <td style="padding: 12px 14px; font-weight: 800; color: #146938; background: #f3faf6;">Cross-shuffle pipelined<br><span style="font-weight: 600; font-size: 13.5px; color: #2d5a40;">(all stages)</span></td>
      <td style="padding: 12px 14px; border-left: 1px solid #d8cfbf;">All stages concurrently, <b>across network shuffles</b></td>
      <td style="padding: 12px 14px; border-left: 1px solid #d8cfbf;">Nothing by default; blocking steps buffer state in worker RAM (targeting query trees)</td>
      <td style="padding: 12px 14px; border-left: 1px solid #d8cfbf;"><a href="https://trino.io/docs/current/overview/concepts.html#task" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">Trino</a> (<a href="https://trino.io/docs/current/admin/fault-tolerant-execution.html" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">default</a>), Ballista <a href="https://github.com/apache/datafusion-ballista/pull/2657" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;"><code>pipelined</code></a></td>
    </tr>
  </tbody>
</table>
</div>

<p style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 13.5px; line-height: 1.5; color: #5b5347; margin: 0 0 24px;">
<i><sup>1</sup> Under <a href="https://github.com/apache/flink/blob/master/flink-core/src/main/java/org/apache/flink/api/common/BatchShuffleMode.java" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;"><code>ALL_EXCHANGES_PIPELINED</code></a>, Flink keeps <a href="https://github.com/apache/flink/blob/master/flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/batch/BatchExecSort.java" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">unary blocking operators</a> on pipelined exchanges and resolves branching-DAG priority deadlocks by <a href="https://github.com/apache/flink/blob/master/flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/processor/utils/InputPriorityConflictResolver.java" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">inserting an internal <code>BATCH</code> edge before the join</a> while <a href="https://github.com/apache/flink/blob/master/flink-runtime/src/main/java/org/apache/flink/runtime/executiongraph/failover/SchedulingPipelinedRegionComputeUtil.java" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">merging cyclic regions into one region</a> (<a href="https://issues.apache.org/jira/browse/FLINK-17330" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;"><code>FLINK-17330</code></a>). Flink's <a href="https://nightlies.apache.org/flink/flink-docs-stable/docs/ops/batch/batch_shuffle/" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">default <code>ALL_EXCHANGES_BLOCKING</code> batch mode</a> chains eligible 1-to-1 operators and materializes every remaining unchained edge.<br>
<sup>2</sup> <a href="https://doi.org/10.1109/ICDE.2011.5767921" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">Hyracks</a> <a href="https://github.com/apache/asterixdb/blob/master/hyracks-fullstack/hyracks/hyracks-control/hyracks-control-cc/src/main/java/org/apache/hyracks/control/cc/executor/ActivityClusterPlanner.java" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">splits blocking operators across sequential stages</a> so upstream workers free up, holding fitting build state in worker RAM and writing files on <a href="https://github.com/apache/asterixdb/blob/master/hyracks-fullstack/hyracks/hyracks-dataflow-std/src/main/java/org/apache/hyracks/dataflow/std/sort/ExternalSortOperatorDescriptor.java" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">external sorts</a> and <a href="https://github.com/apache/asterixdb/blob/master/hyracks-fullstack/algebricks/algebricks-rewriter/src/main/java/org/apache/hyracks/algebricks/rewriter/rules/ExtractCommonOperatorsRule.java#L571-L623" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">fixed split-node branching cuts</a>.</i>
</p>

<p style="font-family: Georgia,'Times New Roman',serif; font-size: 20px; line-height: 1.5; margin: 0 0 20px;">
<a href="https://github.com/apache/texera" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;"><b>Apache Texera</b></a> is a collaborative visual platform for building AI and data science workflows out of connected operators, powered by its distributed <a href="https://doi.org/10.14778/3377369.3377381" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;"><b>Amber</b></a> execution engine. Texera offers both <code>Pipelined</code> (enabled by default) and <code>Materialized</code> modes in <b>Settings</b> (<code>Execution Mode</code>), combining the <a href="https://doi.org/10.1145/3698832" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;"><b>Pasta</b></a> cost-based scheduler with Amber's credit-based flow control.
</p>

<h2 style="font-family: Georgia,'Times New Roman',serif; font-weight: 900; font-size: 32px; letter-spacing: -.01em; margin: 48px 0 6px; line-height: 1.1; color: #14110f;">
<span style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 14px; font-weight: 800; color: #c8451f; letter-spacing: .1em; border: 2px solid #c8451f; border-radius: 999px; padding: 3px 11px; margin-right: 10px;">01</span>
Materialized vs. Pipelined Execution: Benefits and Trade-offs
</h2>

<div style="height: 3px; width: 60px; background: #14110f; margin: 0 0 22px;"></div>

<p style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 17px; margin: 0 0 18px;">
Consider evaluating 50 GB of production AI agent logs across a cluster: <code>Read Agent Logs</code> sends records to <code>Unpack &amp; Embed</code> (unpacking tool payloads and generating embedding vectors across workers, expanding 50 GB to 500 GB), which hash-partitions (shuffles) those vectors by task ID to <code>LLM Judge</code> across GPU workers and finally to <code>Inspect Failures</code>. Materializing every step writes both the 50 GB logs and the 500 GB vectors to storage before downstream steps start, and materializing at every network shuffle still stops and writes all 500 GB of redistributed vectors to storage before <code>LLM Judge</code> begins. Cross-shuffle pipelined execution removes that wait in three ways:
</p>

<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(230px, 1fr)); border: 2px solid #14110f; margin: 28px 0 24px;">
  <div style="padding: 22px 24px; background: #fbf7ef; border-right: 2px solid #14110f;">
    <h3 style="font-family: Georgia,'Times New Roman',serif; font-size: 21px; color: #c8451f; margin: 0 0 10px;">Lower Storage I/O</h3>
    <p style="margin: 0; font-size: 15.5px;">On a <b>pipelined edge</b> (including a non-blocking network shuffle), an operator sends tuples or small batches directly to downstream workers instead of writing intermediate tables to storage.</p>
  </div>
  <div style="padding: 22px 24px; background: #fbf7ef; border-right: 2px solid #14110f;">
    <h3 style="font-family: Georgia,'Times New Roman',serif; font-size: 21px; color: #c8451f; margin: 0 0 10px;">Concurrent Execution</h3>
    <p style="margin: 0; font-size: 15.5px;">Connected operators run simultaneously across CPU and GPU workers, overlapping log reads, embedding generation, network redistribution, and LLM scoring.</p>
  </div>
  <div style="padding: 22px 24px; background: #fbf7ef;">
    <h3 style="font-family: Georgia,'Times New Roman',serif; font-size: 21px; color: #c8451f; margin: 0 0 10px;">Early Partial Results</h3>
    <p style="margin: 0; font-size: 15.5px;">Amber flushes produced tuples in small batches (400 rows by default, or sooner on a 500 ms flush timer, and configurable down to single tuples), letting users inspect flagged failures within seconds and refine their judge prompt early.</p>
  </div>
</div>

<p style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 17px; margin: 0 0 18px;">
Choosing between materialized and pipelined handoffs involves system-level trade-offs across I/O, latency, memory, cluster scheduling, and fault recovery:
</p>

<div style="overflow-x: auto; margin: 24px 0 24px;">
<table style="width: 100%; border-collapse: collapse; border: 2px solid #14110f; font-size: 15.5px;">
  <thead>
    <tr style="background: #2a241d; color: #fbf7ef;">
      <th style="text-align: left; padding: 12px 16px; background: #2a241d; color: #fbf7ef; border-bottom: 2px solid #14110f; width: 23%;">Dimension</th>
      <th style="text-align: left; padding: 12px 16px; background: #2a241d; color: #fbf7ef; border-bottom: 2px solid #14110f; border-left: 1px solid #4a4137; width: 41%;">Materialized Handoffs (Every Operator or Shuffle)</th>
      <th style="text-align: left; padding: 12px 16px; background: #2a241d; color: #fbf7ef; border-bottom: 2px solid #14110f; border-left: 1px solid #4a4137; width: 36%;">Pipelined Handoffs (Cross-Shuffle)</th>
    </tr>
  </thead>
  <tbody>
    <tr style="background: #ffffff;">
      <td style="padding: 12px 16px; border-bottom: 1px solid #d8cfbf; font-weight: 700;">Intermediate data</td>
      <td style="padding: 12px 16px; border-bottom: 1px solid #d8cfbf; border-left: 1px solid #d8cfbf;">Saved to storage at every operator boundary or network shuffle</td>
      <td style="padding: 12px 16px; border-bottom: 1px solid #d8cfbf; border-left: 1px solid #d8cfbf;">Passed directly between concurrent workers via bounded queues</td>
    </tr>
    <tr style="background: #fbf7ef;">
      <td style="padding: 12px 16px; border-bottom: 1px solid #d8cfbf; font-weight: 700;">Time to first output</td>
      <td style="padding: 12px 16px; border-bottom: 1px solid #d8cfbf; border-left: 1px solid #d8cfbf;">After upstream operators or shuffle stages finish completely</td>
      <td style="padding: 12px 16px; border-bottom: 1px solid #d8cfbf; border-left: 1px solid #d8cfbf;">Seconds along non-blocking paths, as soon as the first tuples or batches arrive</td>
    </tr>
    <tr style="background: #ffffff;">
      <td style="padding: 12px 16px; border-bottom: 1px solid #d8cfbf; font-weight: 700;">Resources &amp; memory</td>
      <td style="padding: 12px 16px; border-bottom: 1px solid #d8cfbf; border-left: 1px solid #d8cfbf;">One operator or stage holds workers and working memory at a time; runs workflows wider than the cluster</td>
      <td style="padding: 12px 16px; border-bottom: 1px solid #d8cfbf; border-left: 1px solid #d8cfbf;">Connected operators hold workers and working memory concurrently</td>
    </tr>
    <tr style="background: #fbf7ef;">
      <td style="padding: 12px 16px; border-bottom: 1px solid #d8cfbf; font-weight: 700;">Worker failure recovery</td>
      <td style="padding: 12px 16px; border-bottom: 1px solid #d8cfbf; border-left: 1px solid #d8cfbf;">Re-runs only the failed operator or stage because saved outputs outlive workers</td>
      <td style="padding: 12px 16px; border-bottom: 1px solid #d8cfbf; border-left: 1px solid #d8cfbf;">Restarts the active pipeline (from the last region boundary, or the whole job if nothing was saved)</td>
    </tr>
    <tr style="background: #ffffff;">
      <td style="padding: 12px 16px; font-weight: 700;">Planning &amp; inspection</td>
      <td style="padding: 12px 16px; border-left: 1px solid #d8cfbf;">Exact output sizes enable downstream re-planning; saved outputs remain inspectable on storage</td>
      <td style="padding: 12px 16px; border-left: 1px solid #d8cfbf;">Downstream operators start before upstream output sizes are known</td>
    </tr>
  </tbody>
</table>
</div>

<p style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 17px; margin: 0 0 18px;">
Interactive workflow authoring, prompt iteration, and exploratory analysis benefit directly from fast partial outputs and avoiding multi-hundred-gigabyte shuffle writes, so Texera defaults to <code>Pipelined</code> while keeping every-operator <code>Materialized</code> execution selectable per workflow when operator-level fault isolation, full intermediate snapshots, or loop operators are needed.
</p>

<h2 style="font-family: Georgia,'Times New Roman',serif; font-weight: 900; font-size: 32px; letter-spacing: -.01em; margin: 48px 0 6px; line-height: 1.1; color: #14110f;">
<span style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 14px; font-weight: 800; color: #c8451f; letter-spacing: .1em; border: 2px solid #c8451f; border-radius: 999px; padding: 3px 11px; margin-right: 10px;">02</span>
Challenges in General Workflows
</h2>

<div style="height: 3px; width: 60px; background: #14110f; margin: 0 0 22px;"></div>

<p style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 17px; margin: 0 0 18px;">
Even when a user runs a workflow in <code>Pipelined</code> mode, an engine cannot simply pipeline every edge. Suppose the evaluation workflow adds a second branch from <code>Read Agent Logs</code>: <code>Aggregate Baselines</code> computes a 1 GB per-task latency and cost percentile summary and joins back into <code>LLM Judge</code> so each trajectory is scored against task baselines. Two challenges arise:
</p>

<p style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 17px; margin: 0 0 18px;">
<b>Blocking outputs in branching-and-rejoining DAGs.</b> <code>Aggregate Baselines</code> has a <b>blocking output port</b> that must scan all 50 GB of logs before emitting its 1 GB summary. Launching every operator in the DAG together leaves <code>LLM Judge</code> holding idle GPUs while <code>Aggregate Baselines</code> scans, and 500 GB of vectors from <code>Unpack &amp; Embed</code> fill bounded queues, pause <code>Read Agent Logs</code>, and starve <code>Aggregate Baselines</code> into a deadlock. Waiting to start <code>LLM Judge</code> until <code>Aggregate Baselines</code> finishes works cleanly on a tree-shaped plan. On a branching-and-rejoining DAG (<a href="https://doi.org/10.1145/3698832" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">over half of real-world workflows</a>), however, <code>Read Agent Logs</code> also connects to <code>LLM Judge</code> through the non-blocking <code>Unpack &amp; Embed</code> branch: <code>Read Agent Logs</code> must finish before <code>LLM Judge</code> can start, so <code>Read Agent Logs</code>, <code>Unpack &amp; Embed</code>, and <code>LLM Judge</code> cannot run together as one concurrent pipeline. <a href="https://doi.org/10.1145/3698832" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">Nearly two in five branching workflows</a> hit this cyclic dependency.
</p>

<p style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 17px; margin: 0 0 18px;">
<b>Costly fixed materialization cuts and speed mismatches.</b> Breaking that cycle requires <b>selectively materializing at least one additional non-blocking edge</b>, and placement changes storage I/O tenfold. Fixed heuristics pick one end regardless of data sizes: <a href="https://github.com/apache/flink/blob/master/flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/processor/utils/InputPriorityConflictResolver.java" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">Flink SQL's deadlock resolver</a> always materializes right before the join (<code>Unpack &amp; Embed -&gt; LLM Judge</code>, writing 500 GB of expanded vectors), whereas <a href="https://github.com/apache/asterixdb/blob/master/hyracks-fullstack/algebricks/algebricks-rewriter/src/main/java/org/apache/hyracks/algebricks/rewriter/rules/ExtractCommonOperatorsRule.java#L571-L623" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">AsterixDB / Algebricks</a> always materializes at the <a href="https://github.com/apache/asterixdb/blob/master/hyracks-fullstack/hyracks/hyracks-dataflow-std/src/main/java/org/apache/hyracks/dataflow/std/base/AbstractReplicateOperatorDescriptor.java" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">split node</a> (<code>Read Agent Logs -&gt; Unpack &amp; Embed</code>, which writes 50 GB here but writes 500 GB instead of 5 GB when a selective filter shrinks data downstream). Meanwhile, inside each running pipeline, <code>Unpack &amp; Embed</code> can produce multi-megabyte vector batches faster than <code>LLM Judge</code> scores them, risking out-of-memory failures.
</p>

<h2 style="font-family: Georgia,'Times New Roman',serif; font-weight: 900; font-size: 32px; letter-spacing: -.01em; margin: 48px 0 6px; line-height: 1.1; color: #14110f;">
<span style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 14px; font-weight: 800; color: #c8451f; letter-spacing: .1em; border: 2px solid #c8451f; border-radius: 999px; padding: 3px 11px; margin-right: 10px;">03</span>
Cost-Based Scheduling with Pasta
</h2>

<div style="height: 3px; width: 60px; background: #14110f; margin: 0 0 22px;"></div>

<p style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 17px; margin: 0 0 18px;">
To execute general workflow DAGs in <code>Pipelined</code> mode without deadlocks or wasteful storage writes, Texera uses the <a href="https://doi.org/10.1145/3698832" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;"><b>Pasta</b> optimizer (ACM SIGMOD 2025)</a>. Pasta partitions a workflow into <b>pipelined regions</b>: connected groups of operators linked by pipelined edges that run together, separated by materialized edges (<a href="https://iceberg.apache.org/" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">Apache Iceberg</a> tables) where an upstream region finishes, writes its output, and frees its workers before the downstream region starts.
</p>

<div style="margin: 28px 0;">
  <img src="/images/blog/pasta-region-scheduling.svg" alt="Three-panel comparison of region plans and region graphs: (a) blocking cut only producing an unschedulable R1 cycle, (b) fixed cut before v4 materializing 501 GB across R1 to R2, and (c) Pasta cost-based cut materializing 51 GB across R1 to R2 while keeping 500 GB pipelined" style="width: 98%; height: auto; display: block; margin: 0 auto;">
</div>

<p style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 17px; margin: 0 0 18px;">
Rather than applying fixed cut rules, Pasta runs a fast cost-based search (guided by workflow structure and historical operator statistics) to pipeline as much of the DAG as possible, materializing <b>only</b> blocking outputs and the minimum-cost non-blocking cuts needed for an acyclic region schedule. On the agent evaluation workflow, Pasta runs <code>Read Agent Logs</code> and <code>Aggregate Baselines</code> in <i>R</i><sub>1</sub> while saving 50 GB of raw logs and 1 GB of baselines (51 GB total instead of 501 GB under a fixed cut before <code>LLM Judge</code>, or 551 GB when materializing every operator), then frees <i>R</i><sub>1</sub>'s workers and pipelines all 500 GB of vectors directly across the hash shuffle through <code>Unpack &amp; Embed</code>, <code>LLM Judge</code>, and <code>Inspect Failures</code> in <i>R</i><sub>2</sub>, cutting storage I/O tenfold in milliseconds of planning time.
</p>

<h3 style="font-family: Georgia,'Times New Roman',serif; font-weight: 800; font-size: 22px; margin: 28px 0 12px; color: #14110f;">
See Pasta's regions live in Texera
</h3>

<div style="margin: 16px 0 18px;">
  <img src="/images/blog/texera-regions-ui.png" alt="Apache Texera workflow editor showing pipelined region overlays on a branching-and-rejoining workflow with Layers -> Regions enabled and Settings -> Execution Mode set to Pipelined" style="width: 100%; height: auto; display: block; margin: 0 auto; border: 1px solid #d8cfbf; border-radius: 10px;">
</div>

<div style="background: #fbf7ef; border-left: 4px solid #c8451f; padding: 16px 20px; margin: 0 0 24px; font-size: 16px; border-radius: 0 8px 8px 0;">
<b>Try it yourself:</b> Launch Apache Texera with the <a href="https://texera.apache.org/docs/v1.3.0/getting-started/" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">Quick Start guide</a> (or open an existing deployment), build a branching workflow where a blocking operator (such as <code>Aggregate</code> or <code>Sort</code>) rejoins a non-blocking branch at a <code>Hash Join</code>, enable <b>Layers &rarr; Regions</b> in the editor toolbar, and click <b>Run</b>. Each pipelined region appears shaded on the canvas and shifts color as execution moves from one region to the next (gray while waiting, blue while loading dependee inputs, yellow while running, and green when complete). Then switch <b>Settings &rarr; Execution Mode</b> from <code>Pipelined</code> to <code>Materialized</code> and run again to watch the workflow split into single-operator regions.
</div>

<h3 style="font-family: Georgia,'Times New Roman',serif; font-weight: 800; font-size: 22px; margin: 28px 0 10px; color: #14110f;">
How Pasta compares to Apache Flink's pipelined regions
</h3>

<p style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 17px; margin: 0 0 18px;">
Among peer engines, <a href="https://flink.apache.org/2020/12/02/improvements-in-task-scheduling-for-batch-workloads-in-apache-flink-1.12/" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">Apache Flink's pipelined-region scheduler</a> shares the closest core abstraction with Pasta, yet resolves region cycles in the opposite direction. Under <code>ALL_EXCHANGES_PIPELINED</code>, Flink decouples edge typing from region scheduling: its SQL deadlock resolver (<a href="https://github.com/apache/flink/blob/master/flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/processor/utils/InputPriorityConflictResolver.java" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;"><code>InputPriorityConflictResolver</code></a>) patches priority deadlocks by forcing the lower-priority join input (500 GB) to a local <code>BATCH</code> file, and its runtime scheduler (<a href="https://github.com/apache/flink/blob/master/flink-runtime/src/main/java/org/apache/flink/runtime/executiongraph/failover/SchedulingPipelinedRegionComputeUtil.java" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;"><code>SchedulingPipelinedRegionComputeUtil</code></a>, <a href="https://issues.apache.org/jira/browse/FLINK-17330" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;"><code>FLINK-17330</code></a>) <b>merges</b> cyclic regions into one larger region containing that internal <code>BATCH</code> edge. That keeps planning polynomial and avoids writing unary blocking outputs (<code>Sort</code>, <code>Aggregate</code>) to disk, at the cost of holding downstream workers idle during upstream blocking phases, wider failure restarts, and SQL-only fixed cut placement. Pasta instead <b>splits</b> cycles at the minimum-cost edge into strict acyclic Iceberg regions across any physical DAG (SQL, Python/R UDFs, and ML models), trading Iceberg writes on blocking outputs and reliance on cost estimates for lower branching I/O, freed upstream CPU/GPU workers, isolated region failover, and durable inspectable boundaries.
</p>

<h2 style="font-family: Georgia,'Times New Roman',serif; font-weight: 900; font-size: 32px; letter-spacing: -.01em; margin: 48px 0 6px; line-height: 1.1; color: #14110f;">
<span style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 14px; font-weight: 800; color: #c8451f; letter-spacing: .1em; border: 2px solid #c8451f; border-radius: 999px; padding: 3px 11px; margin-right: 10px;">04</span>
Memory Safety with Credit-Based Flow Control
</h2>

<div style="height: 3px; width: 60px; background: #14110f; margin: 0 0 22px;"></div>

<p style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 17px; margin: 0 0 18px;">
Region scheduling eliminates cross-region deadlocks and excess storage I/O; during execution, <b>Amber</b> bounds worker memory inside each running region when fast producers (<code>Unpack &amp; Embed</code>) outpace slower consumers (<code>LLM Judge</code>) across JVM and Python/R UDF workers.
</p>

<div style="margin: 28px 0;">
  <img src="/images/blog/credit-flow-control.svg" alt="Byte-level credit flow control diagram showing producer credit budget (inflight, queued, credit) and stash, variable-byte data batches, queued-byte ACKs, consumer input buffer, and separate control channel" style="width: 96%; height: auto; display: block; margin: 0 auto;">
</div>

<p style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 17px; margin: 0 0 18px;">
Because tuples range from narrow scalars to multi-megabyte unpacked payloads and dense embeddings, capping queues by batch count (as in <a href="https://github.com/apache/datafusion-ballista/blob/main/ballista/core/src/execution_plans/pipelined/registry.rs#L193-L217" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">Ballista <code>pipelined</code></a>) or sizing fixed network segments (such as <a href="https://github.com/apache/flink/blob/master/flink-core/src/main/java/org/apache/flink/configuration/TaskManagerOptions.java" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">Flink's 32 KB <code>MemorySegment</code> credits</a> or <a href="https://github.com/apache/asterixdb/blob/master/hyracks-fullstack/hyracks/hyracks-comm/src/main/java/org/apache/hyracks/comm/channels/NetworkInputChannel.java#L101-L102" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">Hyracks' fixed-frame credit pool</a>) is not enough on its own for variable-width Python UDF tuples. Amber instead assigns each data channel an <b>exact byte-level credit budget</b> (1.6 GB by default) and tracks queued bytes on every receiver acknowledgment.
</p>

<div style="background: #eef2f0; border-left: 4px solid #1f6b5c; padding: 18px 22px; margin: 24px 0; font-size: 16px; border-radius: 0 8px 8px 0;">
When a slow consumer's buffer fills and credit runs low, the upstream worker holds the next batch and pauses its processing loop across JVM threads and Python/R UDF workers, cascading <b>backpressure</b> upstream until buffer space reopens.
</div>

<p style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 17px; margin: 0 0 18px;">
Separate <b>control channels</b> bypass data flow control, keeping pause, resume, and interactive operator inspection responsive even during heavy backpressure.
</p>

<div style="background: #2a241d; color: #f4efe6; border-radius: 16px; padding: 38px 40px; margin: 48px 0 0; text-align: center;">
<h2 style="font-family: Georgia,'Times New Roman',serif; font-weight: 900; font-size: 28px; margin: 0 0 12px; color: #fbf7ef;">
Learn More
</h2>

<p style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 16px; color: #cbc1b1; margin: 0 auto 24px; max-width: 720px;">
Readers interested in the formal scheduling model, search pruning rules, and experimental benchmarks can explore the SIGMOD 2025 Pasta paper, the VLDB 2020 Amber paper, and the implementation on GitHub.
</p>

<div style="display: flex; flex-wrap: wrap; gap: 12px; justify-content: center;">
  <a style="display: inline-block; background: #c8451f; color: #fff; font-weight: 800; text-decoration: none; padding: 12px 22px; border-radius: 999px; font-size: 14px;" href="https://texera.apache.org/docs/v1.3.0/getting-started/" target="_blank" rel="noopener">Try Texera (Quick Start)</a>
  <a style="display: inline-block; background: #f4efe6; color: #2a241d; font-weight: 800; text-decoration: none; padding: 12px 22px; border-radius: 999px; font-size: 14px;" href="https://doi.org/10.1145/3698832" target="_blank" rel="noopener">Pasta Paper (SIGMOD 2025)</a>
  <a style="display: inline-block; background: #f4efe6; color: #2a241d; font-weight: 800; text-decoration: none; padding: 12px 22px; border-radius: 999px; font-size: 14px;" href="https://doi.org/10.14778/3377369.3377381" target="_blank" rel="noopener">Amber Paper (VLDB 2020)</a>
  <a style="display: inline-block; background: #f4efe6; color: #2a241d; font-weight: 800; text-decoration: none; padding: 12px 22px; border-radius: 999px; font-size: 14px;" href="https://github.com/apache/texera/blob/main/amber/src/main/scala/org/apache/texera/amber/engine/architecture/scheduling/CostBasedScheduleGenerator.scala" target="_blank" rel="noopener">CostBasedScheduleGenerator</a>
  <a style="display: inline-block; background: #f4efe6; color: #2a241d; font-weight: 800; text-decoration: none; padding: 12px 22px; border-radius: 999px; font-size: 14px;" href="https://github.com/apache/texera/blob/main/amber/src/main/scala/org/apache/texera/amber/engine/architecture/messaginglayer/FlowControl.scala" target="_blank" rel="noopener">FlowControl</a>
</div>
</div>

</div>

<p style="text-align: center; font-family: Georgia,'Times New Roman',serif; font-style: italic; font-size: 19px; padding: 40px 44px 52px; margin: 0; background: #ffffff; color: #5b5347;">
Cost-based region scheduling and byte-level credit flow control let Apache Texera run complex AI and data science workflows in pipelined mode by default.
</p>

</div>
