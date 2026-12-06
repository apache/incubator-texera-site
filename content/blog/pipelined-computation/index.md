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
  <img src="/images/blog_hero/pipelined-computation-hero.svg" alt="Side-by-side workflow and timeline comparison of materialized execution with sequential staircase execution versus pipelined execution with concurrent operator execution and early first output" style="width: 98%; height: auto; display: block; margin: 0 auto;">
  <p style="text-align: center; font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 13.5px; line-height: 1.45; color: #5b5347; margin: 10px auto 0; padding: 0 24px; max-width: 920px;"><b>Figure&nbsp;1.</b> Materialized execution (a) versus pipelined execution (b) on the AI agent log evaluation workflow.</p>
</div>

<div style="max-width: 100%; width: 100%; margin: 0; font-family: 'Helvetica Neue',Arial,sans-serif; color: #14110f; background: #ffffff; line-height: 1.65;">

<div style="padding: clamp(20px, 4vw, 44px) clamp(14px, 4vw, 44px) 8px; background: #ffffff;">

<p style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 14px; font-weight: 800; letter-spacing: .08em; text-transform: uppercase; color: #c8451f; margin: 0 0 28px;">
Architecture Overview &middot; Apache Texera
</p>

<p style="font-family: Georgia,'Times New Roman',serif; font-size: 21px; line-height: 1.5; margin: 0 0 20px;">
When a workflow chains multiple steps over a large bounded (batch) dataset, such as reading 50 GB of AI agent logs, generating vector embeddings, and scoring failures with an LLM, an engine faces a basic choice. As Figure&nbsp;1 shows, it can <b>materialize</b> each step (Figure&nbsp;1a), running it to completion and saving its full output to storage before the next step starts, or it can <b>pipeline</b> connected steps (Figure&nbsp;1b), running them concurrently and passing rows (or small batches) directly between them like an assembly line.
</p>

<p style="font-family: Georgia,'Times New Roman',serif; font-size: 19.5px; line-height: 1.55; margin: 0 0 24px;">
<a href="https://github.com/apache/texera" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;"><b>Apache Texera</b></a> is a collaborative visual platform for AI and data science workflows, powered by its distributed <a href="https://doi.org/10.14778/3377369.3377381" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;"><b>Amber</b></a> engine. Texera runs in <code>Pipelined</code> mode by default (with <code>Materialized</code> selectable in <b>Settings &rarr; Execution Mode</b>). Below, we cover why pipelining matters and how peer engines differ, why branching workflows deadlock under bounded memory, how Texera's <a href="https://doi.org/10.1145/3698832" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;"><b>Pasta</b></a> scheduler chooses low-cost materialization points, and how Amber's byte-level credit flow control keeps worker memory bounded.
</p>

<h2 style="font-family: Georgia,'Times New Roman',serif; font-weight: 900; font-size: 32px; letter-spacing: -.01em; margin: 44px 0 6px; line-height: 1.1; color: #14110f;">
<span style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 14px; font-weight: 800; color: #c8451f; letter-spacing: .1em; border: 2px solid #c8451f; border-radius: 999px; padding: 3px 11px; margin-right: 10px;">01</span>
Why Pipelining Matters, and What Engines Mean by It
</h2>

<div style="height: 3px; width: 60px; background: #14110f; margin: 0 0 22px;"></div>

<p style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 17px; margin: 0 0 18px;">
In our log evaluation workflow (Figure&nbsp;1), <code>Read Agent Logs</code> reads 50 GB into <code>Unpack &amp; Embed</code>, expanding payloads and embeddings to 500 GB. Those vectors are redistributed across the network (shuffled) by <code>task ID</code> so all rows for a task reach one GPU worker in <code>LLM Judge</code>, which scores failures for <code>Inspect Failures</code>. Materializing every step (Figure&nbsp;1a) writes 550 GB to storage before <code>LLM Judge</code> even starts; even materializing only at the shuffle still writes 500 GB. Pipelined execution (Figure&nbsp;1b) removes that wait in three ways:
</p>

<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 2px; background: #14110f; border: 2px solid #14110f; margin: 24px 0 22px;">
  <div style="padding: 20px 22px; background: #fbf7ef;">
    <h3 style="font-family: Georgia,'Times New Roman',serif; font-size: 20px; color: #c8451f; margin: 0 0 8px;">Lower Storage I/O</h3>
    <p style="margin: 0; font-size: 15px;">On a <b>pipelined edge</b> (even when redistributing rows across workers), rows or small batches move directly between workers instead of to storage.</p>
  </div>
  <div style="padding: 20px 22px; background: #fbf7ef;">
    <h3 style="font-family: Georgia,'Times New Roman',serif; font-size: 20px; color: #c8451f; margin: 0 0 8px;">Concurrent Execution</h3>
    <p style="margin: 0; font-size: 15px;">Connected CPU and GPU workers run together, overlapping log reads, embeddings, data redistribution, and LLM scoring.</p>
  </div>
  <div style="padding: 20px 22px; background: #fbf7ef;">
    <h3 style="font-family: Georgia,'Times New Roman',serif; font-size: 20px; color: #c8451f; margin: 0 0 8px;">Early Partial Results</h3>
    <p style="margin: 0; font-size: 15px;">Amber flushes small batches (400 rows by default, configurable down to single rows), surfacing early failures in seconds.</p>
  </div>
</div>

<p style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 17px; margin: 0 0 14px;">
Materialized and pipelined handoffs trade off across storage I/O, latency, cluster capacity, and recovery:
</p>

<div style="overflow-x: auto; margin: 18px 0 20px;">
<table style="width: 100%; border-collapse: collapse; border: 2px solid #14110f; font-size: 15px;">
  <thead>
    <tr style="background: #2a241d; color: #fbf7ef;">
      <th style="text-align: left; padding: 11px 14px; background: #2a241d; color: #fbf7ef; border-bottom: 2px solid #14110f; width: 22%;">Dimension</th>
      <th style="text-align: left; padding: 11px 14px; background: #2a241d; color: #fbf7ef; border-bottom: 2px solid #14110f; border-left: 1px solid #4a4137; width: 41%;">Materialized Handoffs (Every Operator or Shuffle)</th>
      <th style="text-align: left; padding: 11px 14px; background: #2a241d; color: #fbf7ef; border-bottom: 2px solid #14110f; border-left: 1px solid #4a4137; width: 37%;">Pipelined Handoffs (Direct)</th>
    </tr>
  </thead>
  <tbody>
    <tr style="background: #ffffff;">
      <td style="padding: 10px 14px; border-bottom: 1px solid #d8cfbf; font-weight: 700;">Intermediate data</td>
      <td style="padding: 10px 14px; border-bottom: 1px solid #d8cfbf; border-left: 1px solid #d8cfbf;">Written to storage at each operator or shuffle</td>
      <td style="padding: 10px 14px; border-bottom: 1px solid #d8cfbf; border-left: 1px solid #d8cfbf;">Passed live through bounded memory buffers</td>
    </tr>
    <tr style="background: #fbf7ef;">
      <td style="padding: 10px 14px; border-bottom: 1px solid #d8cfbf; font-weight: 700;">Time to first output</td>
      <td style="padding: 10px 14px; border-bottom: 1px solid #d8cfbf; border-left: 1px solid #d8cfbf;">After upstream operators or shuffle phases finish</td>
      <td style="padding: 10px 14px; border-bottom: 1px solid #d8cfbf; border-left: 1px solid #d8cfbf;">Fast (often seconds) when steps emit rows as they arrive</td>
    </tr>
    <tr style="background: #ffffff;">
      <td style="padding: 10px 14px; border-bottom: 1px solid #d8cfbf; font-weight: 700;">Cluster capacity</td>
      <td style="padding: 10px 14px; border-bottom: 1px solid #d8cfbf; border-left: 1px solid #d8cfbf;">Only one operator or phase needs workers at a time; fits workflows larger than the cluster</td>
      <td style="padding: 10px 14px; border-bottom: 1px solid #d8cfbf; border-left: 1px solid #d8cfbf;">Connected operators hold workers and memory at the same time</td>
    </tr>
    <tr style="background: #fbf7ef;">
      <td style="padding: 10px 14px; border-bottom: 1px solid #d8cfbf; font-weight: 700;">Failure recovery</td>
      <td style="padding: 10px 14px; border-bottom: 1px solid #d8cfbf; border-left: 1px solid #d8cfbf;">Re-runs only the failed operator or phase (when stored durably)</td>
      <td style="padding: 10px 14px; border-bottom: 1px solid #d8cfbf; border-left: 1px solid #d8cfbf;">Restarts from the last saved boundary (or job start)</td>
    </tr>
    <tr style="background: #ffffff;">
      <td style="padding: 10px 14px; font-weight: 700;">Planning &amp; inspection</td>
      <td style="padding: 10px 14px; border-left: 1px solid #d8cfbf;">Exact sizes enable plan adjustments; durable outputs stay inspectable</td>
      <td style="padding: 10px 14px; border-left: 1px solid #d8cfbf;">Downstream operators start before upstream sizes are known</td>
    </tr>
  </tbody>
</table>
</div>

<p style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 17px; margin: 0 0 22px;">
Because interactive authoring and prompt iteration benefit from fast partial results and lower I/O, Texera defaults to <code>Pipelined</code> while keeping <code>Materialized</code> selectable when full per-operator intermediate snapshots are needed for inspection or debugging.
</p>

<h3 style="font-family: Georgia,'Times New Roman',serif; font-weight: 800; font-size: 22px; margin: 28px 0 12px; color: #14110f;">
What different engines mean by "pipelining"
</h3>

<p style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 17px; margin: 0 0 12px;">
Readers familiar with Spark or DuckDB might ask: doesn't Spark already pipeline operators? Systems use <b>"pipelining"</b> for very different physical handoffs between two connected operators <code style="white-space: nowrap;">A &rarr; B</code>. Two separate properties determine what an edge requires:
</p>

<ul style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 16.5px; margin: 0 0 14px; padding-left: 24px;">
  <li style="margin-bottom: 8px;"><b>Operator semantics (non-blocking vs. blocking):</b> When an operator can start emitting output. A <b>non-blocking</b> operator (<code>Filter</code>, <code>Unpack &amp; Embed</code>, or a hash join's probe side matching rows against a loaded lookup table) can emit output as input arrives. A <b>blocking</b> operator (<code>Sort</code>, <code>Aggregate</code>, or a hash join's build side loading that lookup table) must read all input before emitting any output.</li>
  <li style="margin-bottom: 0;"><b>Routing topology (1-to-1 vs. cross-worker shuffles):</b> Where each row is sent across workers. On a <b>1-to-1</b> link (<code style="white-space: nowrap;">Filter &rarr; Map</code>), each worker of <code>A</code> sends rows to one matching worker of <code>B</code>. When parallelism or partitioning changes, workers redistribute rows across the network in a <b>cross-worker shuffle</b> by <b>hash</b> (grouping by <code>task ID</code>), <b>round-robin</b> (balancing load), <b>gather</b> (<code style="white-space: nowrap;">N &rarr; 1</code>, such as global <code>Limit</code>), <b>broadcast</b> (copying every row to all workers of <code>B</code>), or <b>range</b> (ordered key buckets for sorting).</li>
</ul>

<p style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 17px; margin: 0 0 12px;">
<b>Why blocking and shuffling are different.</b> These two properties are easy to confuse because engines like Spark stop at a full materialization barrier on cross-worker shuffles. In reality, <b>blocking</b> is about <i>when</i> an operator can start emitting output, whereas <b>shuffling</b> is only about <i>where</i> each row goes. Of the shuffles above, only <b>range</b> partitioning with unknown bucket boundaries needs an upfront sampling pass; the rest route each row as it arrives without waiting for the rest of the input.
</p>

<p style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 17px; margin: 0 0 14px;">
Combining these two properties gives <b>five physical handoff patterns</b> for a single logical edge <code style="white-space: nowrap;">A &rarr; B</code> (Figure&nbsp;2):
</p>

<div style="margin: 18px 0 22px;">
  <img src="/images/blog/handoff-patterns-comparison.svg" alt="Five physical handoff patterns for a logical edge A to B with numbered color-coded badges: (1) 1-to-1 in-thread operator fusion or iterators, (2) 1-to-1 across separate workers via a bounded queue, (3) materialized full barrier, (4) cross-shuffle pipelined for non-blocking operators across hash, round-robin, gather, broadcast, or range with known bounds, and (5) cross-shuffle pipelined across blocking outputs such as Sort or Aggregate in RAM" style="width: 100%; height: auto; display: block; margin: 0 auto;">
  <p style="text-align: center; font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 13.5px; line-height: 1.45; color: #5b5347; margin: 10px auto 0; max-width: 920px;"><b>Figure&nbsp;2.</b> Five physical handoff patterns (1 through 5) for a single logical edge <code style="white-space: nowrap;">A &rarr; B</code>.</p>
</div>

<p style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 17px; margin: 0 0 14px;">
Every engine and configuration discussed in this post combines patterns <span style="display: inline-block; width: 20px; height: 20px; line-height: 17px; text-align: center; border-radius: 50%; font-size: 12px; font-weight: 800; background: #edf4fc; color: #1f70c1; border: 1.5px solid #1f70c1; box-sizing: border-box; vertical-align: 1px;">1</span> through <span style="display: inline-block; width: 20px; height: 20px; line-height: 17px; text-align: center; border-radius: 50%; font-size: 12px; font-weight: 800; background: #f3edf7; color: #6d4c82; border: 1.5px solid #9673a6; box-sizing: border-box; vertical-align: 1px;">5</span> from Figure&nbsp;2 in a distinct way. Grouping them by execution family maps each engine's 1-to-1 links, cross-worker shuffles, and blocking outputs directly to the numbered badges in Figure&nbsp;2:
</p>

<div style="overflow-x: auto; max-width: 100%; margin: 16px 0 18px;">
<table style="display: table; width: 100%; min-width: 680px; border-collapse: collapse; border: 2px solid #14110f; font-size: 14px; line-height: 1.48;">
  <thead>
    <tr style="background: #2a241d; color: #fbf7ef;">
      <th style="text-align: left; padding: 11px 12px; background: #2a241d; color: #fbf7ef; border-bottom: 2px solid #14110f; width: 27%;">Engine / Mode</th>
      <th style="text-align: left; padding: 11px 12px; background: #2a241d; color: #fbf7ef; border-bottom: 2px solid #14110f; border-left: 1px solid #4a4137; width: 22%;">1-to-1 Links</th>
      <th style="text-align: left; padding: 11px 12px; background: #2a241d; color: #fbf7ef; border-bottom: 2px solid #14110f; border-left: 1px solid #4a4137; width: 23%;">Cross-Worker Shuffles<br><span style="font-weight: 500; font-size: 12px; color: #d8cfbf;">(non-blocking)</span></th>
      <th style="text-align: left; padding: 11px 12px; background: #2a241d; color: #fbf7ef; border-bottom: 2px solid #14110f; border-left: 1px solid #4a4137; width: 28%;">Blocking Outputs</th>
    </tr>
  </thead>
  <tbody>
    <tr style="background: #fff4f0;">
      <td colspan="4" style="padding: 7px 12px; border-bottom: 1.5px solid #e6c6bc; font-weight: 800; font-size: 12.8px; letter-spacing: .04em; text-transform: uppercase; color: #a92d18;">Operator-Materialized <span style="font-weight: 500; text-transform: none; letter-spacing: 0; color: #7a3e30;">(full barrier after every step)</span></td>
    </tr>
    <tr style="background: #ffffff;">
      <td style="padding: 9px 12px; border-bottom: 1px solid #d8cfbf;"><b><a href="https://docs.knime.com/ap/latest/analytics_platform_user_guide/index.html#table-storage" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">KNIME</a></b> (<a href="https://www.knime.com/blog/streaming-data-in-knime" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">default</a>, single-node)</td>
      <td style="padding: 9px 12px; border-bottom: 1px solid #d8cfbf; border-left: 1px solid #d8cfbf;"><span style="white-space: nowrap;"><span style="display: inline-block; width: 19px; height: 19px; line-height: 16px; text-align: center; border-radius: 50%; font-size: 11.5px; font-weight: 800; background: #fff7e2; color: #9a6700; border: 1.5px solid #c8961e; box-sizing: border-box; vertical-align: 1px; margin-right: 2px;">3</span>&nbsp;Materialized</span> table</td>
      <td style="padding: 9px 12px; border-bottom: 1px solid #d8cfbf; border-left: 1px solid #d8cfbf; color: #6e6559;">N/A (single-node)</td>
      <td style="padding: 9px 12px; border-bottom: 1px solid #d8cfbf; border-left: 1px solid #d8cfbf;"><span style="white-space: nowrap;"><span style="display: inline-block; width: 19px; height: 19px; line-height: 16px; text-align: center; border-radius: 50%; font-size: 11.5px; font-weight: 800; background: #fff7e2; color: #9a6700; border: 1.5px solid #c8961e; box-sizing: border-box; vertical-align: 1px; margin-right: 2px;">3</span>&nbsp;Materialized</span> table (RAM-cached / disk)</td>
    </tr>
    <tr style="background: #fbf7ef;">
      <td style="padding: 9px 12px; border-bottom: 2px solid #14110f;"><b>Apache Texera</b> (<code>Materialized</code>)</td>
      <td style="padding: 9px 12px; border-bottom: 2px solid #14110f; border-left: 1px solid #d8cfbf;"><span style="white-space: nowrap;"><span style="display: inline-block; width: 19px; height: 19px; line-height: 16px; text-align: center; border-radius: 50%; font-size: 11.5px; font-weight: 800; background: #fff7e2; color: #9a6700; border: 1.5px solid #c8961e; box-sizing: border-box; vertical-align: 1px; margin-right: 2px;">3</span>&nbsp;<a href="https://iceberg.apache.org/" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">Apache Iceberg</a></span> table (storage)</td>
      <td style="padding: 9px 12px; border-bottom: 2px solid #14110f; border-left: 1px solid #d8cfbf;"><span style="white-space: nowrap;"><span style="display: inline-block; width: 19px; height: 19px; line-height: 16px; text-align: center; border-radius: 50%; font-size: 11.5px; font-weight: 800; background: #fff7e2; color: #9a6700; border: 1.5px solid #c8961e; box-sizing: border-box; vertical-align: 1px; margin-right: 2px;">3</span>&nbsp;Iceberg</span> table</td>
      <td style="padding: 9px 12px; border-bottom: 2px solid #14110f; border-left: 1px solid #d8cfbf;"><span style="white-space: nowrap;"><span style="display: inline-block; width: 19px; height: 19px; line-height: 16px; text-align: center; border-radius: 50%; font-size: 11.5px; font-weight: 800; background: #fff7e2; color: #9a6700; border: 1.5px solid #c8961e; box-sizing: border-box; vertical-align: 1px; margin-right: 2px;">3</span>&nbsp;Iceberg</span> table</td>
    </tr>
    <tr style="background: #edf4fc;">
      <td colspan="4" style="padding: 7px 12px; border-bottom: 1.5px solid #bfd6ee; font-weight: 800; font-size: 12.8px; letter-spacing: .04em; text-transform: uppercase; color: #185494;">In-Thread Pipelined (Single-Node) <span style="font-weight: 500; text-transform: none; letter-spacing: 0; color: #2d5a8a;">(pipelines 1-to-1 on one machine; no cross-machine shuffles)</span></td>
    </tr>
    <tr style="background: #ffffff;">
      <td style="padding: 9px 12px; border-bottom: 1px solid #d8cfbf;"><b><a href="https://github.com/duckdb/duckdb/blob/main/src/include/duckdb/parallel/pipeline.hpp" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">DuckDB</a></b></td>
      <td style="padding: 9px 12px; border-bottom: 1px solid #d8cfbf; border-left: 1px solid #d8cfbf;"><span style="white-space: nowrap;"><span style="display: inline-block; width: 19px; height: 19px; line-height: 16px; text-align: center; border-radius: 50%; font-size: 11.5px; font-weight: 800; background: #edf4fc; color: #1f70c1; border: 1.5px solid #1f70c1; box-sizing: border-box; vertical-align: 1px; margin-right: 2px;">1</span>&nbsp;In-thread</span> pipelines</td>
      <td style="padding: 9px 12px; border-bottom: 1px solid #d8cfbf; border-left: 1px solid #d8cfbf; color: #6e6559;">N/A (single-node)</td>
      <td style="padding: 9px 12px; border-bottom: 1px solid #d8cfbf; border-left: 1px solid #d8cfbf;">Local RAM buffer (spills to disk; single-node)</td>
    </tr>
    <tr style="background: #fbf7ef;">
      <td style="padding: 9px 12px; border-bottom: 2px solid #14110f;"><b><a href="https://www.postgresql.org/docs/current/executor.html" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">PostgreSQL</a></b></td>
      <td style="padding: 9px 12px; border-bottom: 2px solid #14110f; border-left: 1px solid #d8cfbf;"><span style="white-space: nowrap;"><span style="display: inline-block; width: 19px; height: 19px; line-height: 16px; text-align: center; border-radius: 50%; font-size: 11.5px; font-weight: 800; background: #edf4fc; color: #1f70c1; border: 1.5px solid #1f70c1; box-sizing: border-box; vertical-align: 1px; margin-right: 2px;">1</span>&nbsp;In-thread</span> pull iterators<br><span style="color: #5b5347; font-size: 12.3px;">(parallel workers via shared RAM)</span></td>
      <td style="padding: 9px 12px; border-bottom: 2px solid #14110f; border-left: 1px solid #d8cfbf; color: #6e6559;">N/A (single-node)</td>
      <td style="padding: 9px 12px; border-bottom: 2px solid #14110f; border-left: 1px solid #d8cfbf;">Local RAM buffer (spills to disk; single-node)</td>
    </tr>
    <tr style="background: #fdf6e4;">
      <td colspan="4" style="padding: 7px 12px; border-bottom: 1.5px solid #dfd0a6; font-weight: 800; font-size: 12.8px; letter-spacing: .04em; text-transform: uppercase; color: #8c5a00;">Staged / Shuffle-Materialized <span style="font-weight: 500; text-transform: none; letter-spacing: 0; color: #7a5200;">(pipelines 1-to-1 inside a stage; stops at cross-worker shuffles)</span></td>
    </tr>
    <tr style="background: #ffffff;">
      <td style="padding: 9px 12px; border-bottom: 1px solid #d8cfbf;"><b><a href="https://github.com/apache/spark/blob/master/core/src/main/scala/org/apache/spark/scheduler/DAGScheduler.scala#L66-L72" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">Apache Spark</a></b></td>
      <td style="padding: 9px 12px; border-bottom: 1px solid #d8cfbf; border-left: 1px solid #d8cfbf;"><span style="white-space: nowrap;"><span style="display: inline-block; width: 19px; height: 19px; line-height: 16px; text-align: center; border-radius: 50%; font-size: 11.5px; font-weight: 800; background: #edf4fc; color: #1f70c1; border: 1.5px solid #1f70c1; box-sizing: border-box; vertical-align: 1px; margin-right: 2px;">1</span>&nbsp;In-thread</span> fusion</td>
      <td style="padding: 9px 12px; border-bottom: 1px solid #d8cfbf; border-left: 1px solid #d8cfbf;"><span style="white-space: nowrap;"><span style="display: inline-block; width: 19px; height: 19px; line-height: 16px; text-align: center; border-radius: 50%; font-size: 11.5px; font-weight: 800; background: #fff7e2; color: #9a6700; border: 1.5px solid #c8961e; box-sizing: border-box; vertical-align: 1px; margin-right: 2px;">3</span>&nbsp;<a href="https://spark.apache.org/docs/latest/rdd-programming-guide.html#shuffle-operations" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">Stage shuffle files</a></span></td>
      <td style="padding: 9px 12px; border-bottom: 1px solid #d8cfbf; border-left: 1px solid #d8cfbf;"><span style="white-space: nowrap;"><span style="display: inline-block; width: 19px; height: 19px; line-height: 16px; text-align: center; border-radius: 50%; font-size: 11.5px; font-weight: 800; background: #fff7e2; color: #9a6700; border: 1.5px solid #c8961e; box-sizing: border-box; vertical-align: 1px; margin-right: 2px;">3</span>&nbsp;At</span> shuffles<br><span style="color: #5b5347; font-size: 12.3px;">(local blocking steps spill if needed, pass via <span style="white-space: nowrap;"><span style="display: inline-block; width: 16px; height: 16px; line-height: 13px; text-align: center; border-radius: 50%; font-size: 10px; font-weight: 800; background: #edf4fc; color: #1f70c1; border: 1.4px solid #1f70c1; box-sizing: border-box; vertical-align: 1px;">1</span>)</span></span></td>
    </tr>
    <tr style="background: #fbf7ef;">
      <td style="padding: 9px 12px; border-bottom: 1px solid #d8cfbf;"><b><a href="https://docs.ray.io/en/latest/data/internals.html" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">Ray Data</a></b></td>
      <td style="padding: 9px 12px; border-bottom: 1px solid #d8cfbf; border-left: 1px solid #d8cfbf;"><span style="white-space: nowrap;"><span style="display: inline-block; width: 19px; height: 19px; line-height: 16px; text-align: center; border-radius: 50%; font-size: 11.5px; font-weight: 800; background: #edf4fc; color: #1f70c1; border: 1.5px solid #1f70c1; box-sizing: border-box; vertical-align: 1px; margin-right: 2px;">1</span>&nbsp;Fused</span> tasks;<br><span style="color: #5b5347; font-size: 12.3px;">passes blocks across worker pools (CPU to GPU, like <span style="white-space: nowrap;"><span style="display: inline-block; width: 16px; height: 16px; line-height: 13px; text-align: center; border-radius: 50%; font-size: 10px; font-weight: 800; background: #edf4fc; color: #1f70c1; border: 1.4px solid #1f70c1; box-sizing: border-box; vertical-align: 1px;">2</span>)</span></span></td>
      <td style="padding: 9px 12px; border-bottom: 1px solid #d8cfbf; border-left: 1px solid #d8cfbf;"><span style="white-space: nowrap;"><span style="display: inline-block; width: 19px; height: 19px; line-height: 16px; text-align: center; border-radius: 50%; font-size: 11.5px; font-weight: 800; background: #fff7e2; color: #9a6700; border: 1.5px solid #c8961e; box-sizing: border-box; vertical-align: 1px; margin-right: 2px;">3</span>&nbsp;In-memory</span> <a href="https://github.com/ray-project/ray/blob/master/python/ray/data/_internal/execution/operators/shuffle_operators/shuffle_map_operator.py#L379-L381" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">object-store barrier</a><br><span style="color: #5b5347; font-size: 12.3px;">(spills to disk under pressure)</span></td>
      <td style="padding: 9px 12px; border-bottom: 1px solid #d8cfbf; border-left: 1px solid #d8cfbf;"><span style="white-space: nowrap;"><span style="display: inline-block; width: 19px; height: 19px; line-height: 16px; text-align: center; border-radius: 50%; font-size: 11.5px; font-weight: 800; background: #fff7e2; color: #9a6700; border: 1.5px solid #c8961e; box-sizing: border-box; vertical-align: 1px; margin-right: 2px;">3</span>&nbsp;In-memory</span> object-store barrier<br><span style="color: #5b5347; font-size: 12.3px;">(spills to disk under pressure)</span></td>
    </tr>
    <tr style="background: #ffffff;">
      <td style="padding: 9px 12px; border-bottom: 1px solid #d8cfbf;"><b><a href="https://datafusion.apache.org/ballista/contributors-guide/shuffle.html" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">DataFusion Ballista</a></b> (default)</td>
      <td style="padding: 9px 12px; border-bottom: 1px solid #d8cfbf; border-left: 1px solid #d8cfbf;"><span style="white-space: nowrap;"><span style="display: inline-block; width: 19px; height: 19px; line-height: 16px; text-align: center; border-radius: 50%; font-size: 11.5px; font-weight: 800; background: #edf4fc; color: #1f70c1; border: 1.5px solid #1f70c1; box-sizing: border-box; vertical-align: 1px; margin-right: 2px;">1</span>&nbsp;Inside</span> a stage</td>
      <td style="padding: 9px 12px; border-bottom: 1px solid #d8cfbf; border-left: 1px solid #d8cfbf;"><span style="white-space: nowrap;"><span style="display: inline-block; width: 19px; height: 19px; line-height: 16px; text-align: center; border-radius: 50%; font-size: 11.5px; font-weight: 800; background: #fff7e2; color: #9a6700; border: 1.5px solid #c8961e; box-sizing: border-box; vertical-align: 1px; margin-right: 2px;">3</span>&nbsp;Stage</span> shuffle files</td>
      <td style="padding: 9px 12px; border-bottom: 1px solid #d8cfbf; border-left: 1px solid #d8cfbf;"><span style="white-space: nowrap;"><span style="display: inline-block; width: 19px; height: 19px; line-height: 16px; text-align: center; border-radius: 50%; font-size: 11.5px; font-weight: 800; background: #fff7e2; color: #9a6700; border: 1.5px solid #c8961e; box-sizing: border-box; vertical-align: 1px; margin-right: 2px;">3</span>&nbsp;At</span> shuffles<br><span style="color: #5b5347; font-size: 12.3px;">(local blocking steps stay in stage, pass via <span style="white-space: nowrap;"><span style="display: inline-block; width: 16px; height: 16px; line-height: 13px; text-align: center; border-radius: 50%; font-size: 10px; font-weight: 800; background: #edf4fc; color: #1f70c1; border: 1.4px solid #1f70c1; box-sizing: border-box; vertical-align: 1px;">1</span>)</span></span></td>
    </tr>
    <tr style="background: #fbf7ef;">
      <td style="padding: 9px 12px; border-bottom: 1px solid #d8cfbf;"><b><a href="https://nightlies.apache.org/flink/flink-docs-stable/docs/ops/batch/batch_shuffle/" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">Apache Flink</a></b> (default batch)</td>
      <td style="padding: 9px 12px; border-bottom: 1px solid #d8cfbf; border-left: 1px solid #d8cfbf;"><span style="white-space: nowrap;"><span style="display: inline-block; width: 19px; height: 19px; line-height: 16px; text-align: center; border-radius: 50%; font-size: 11.5px; font-weight: 800; background: #edf4fc; color: #1f70c1; border: 1.5px solid #1f70c1; box-sizing: border-box; vertical-align: 1px; margin-right: 2px;">1</span>&nbsp;Chained</span> (fused) tasks;<br><span style="white-space: nowrap;"><span style="display: inline-block; width: 19px; height: 19px; line-height: 16px; text-align: center; border-radius: 50%; font-size: 11.5px; font-weight: 800; background: #fff7e2; color: #9a6700; border: 1.5px solid #c8961e; box-sizing: border-box; vertical-align: 1px; margin-right: 2px;">3</span>&nbsp;unchained</span> to storage</td>
      <td style="padding: 9px 12px; border-bottom: 1px solid #d8cfbf; border-left: 1px solid #d8cfbf;"><span style="white-space: nowrap;"><span style="display: inline-block; width: 19px; height: 19px; line-height: 16px; text-align: center; border-radius: 50%; font-size: 11.5px; font-weight: 800; background: #fff7e2; color: #9a6700; border: 1.5px solid #c8961e; box-sizing: border-box; vertical-align: 1px; margin-right: 2px;">3</span>&nbsp;Materialized</span> shuffle files</td>
      <td style="padding: 9px 12px; border-bottom: 1px solid #d8cfbf; border-left: 1px solid #d8cfbf;"><span style="white-space: nowrap;"><span style="display: inline-block; width: 19px; height: 19px; line-height: 16px; text-align: center; border-radius: 50%; font-size: 11.5px; font-weight: 800; background: #fff7e2; color: #9a6700; border: 1.5px solid #c8961e; box-sizing: border-box; vertical-align: 1px; margin-right: 2px;">3</span>&nbsp;Every</span> unchained output to storage</td>
    </tr>
    <tr style="background: #ffffff;">
      <td style="padding: 9px 12px; border-bottom: 2px solid #14110f;"><b>Trino</b> (<a href="https://trino.io/docs/current/admin/fault-tolerant-execution.html" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">fault-tolerant</a>, task retries)</td>
      <td style="padding: 9px 12px; border-bottom: 2px solid #14110f; border-left: 1px solid #d8cfbf;"><span style="white-space: nowrap;"><span style="display: inline-block; width: 19px; height: 19px; line-height: 16px; text-align: center; border-radius: 50%; font-size: 11.5px; font-weight: 800; background: #edf4fc; color: #1f70c1; border: 1.5px solid #1f70c1; box-sizing: border-box; vertical-align: 1px; margin-right: 2px;">1</span>&nbsp;Inside</span> a stage</td>
      <td style="padding: 9px 12px; border-bottom: 2px solid #14110f; border-left: 1px solid #d8cfbf;"><span style="white-space: nowrap;"><span style="display: inline-block; width: 19px; height: 19px; line-height: 16px; text-align: center; border-radius: 50%; font-size: 11.5px; font-weight: 800; background: #fff7e2; color: #9a6700; border: 1.5px solid #c8961e; box-sizing: border-box; vertical-align: 1px; margin-right: 2px;">3</span>&nbsp;Written</span> (spooled) to storage</td>
      <td style="padding: 9px 12px; border-bottom: 2px solid #14110f; border-left: 1px solid #d8cfbf;"><span style="white-space: nowrap;"><span style="display: inline-block; width: 19px; height: 19px; line-height: 16px; text-align: center; border-radius: 50%; font-size: 11.5px; font-weight: 800; background: #fff7e2; color: #9a6700; border: 1.5px solid #c8961e; box-sizing: border-box; vertical-align: 1px; margin-right: 2px;">3</span>&nbsp;Written</span> to storage between stages</td>
    </tr>
    <tr style="background: #edf7ee;">
      <td colspan="4" style="padding: 7px 12px; border-bottom: 1.5px solid #b9dec0; font-weight: 800; font-size: 12.8px; letter-spacing: .04em; text-transform: uppercase; color: #146938;">Cross-Shuffle Pipelined: Regions <span style="font-weight: 500; text-transform: none; letter-spacing: 0; color: #2d5a40;">(live across shuffles; handles branching workflows with region scheduling)</span></td>
    </tr>
    <tr style="background: #ffffff;">
      <td style="padding: 9px 12px; border-bottom: 1px solid #d8cfbf;"><b>Apache Texera</b> (<code>Pipelined</code>, default)</td>
      <td style="padding: 9px 12px; border-bottom: 1px solid #d8cfbf; border-left: 1px solid #d8cfbf;"><span style="white-space: nowrap;"><span style="display: inline-block; width: 19px; height: 19px; line-height: 16px; text-align: center; border-radius: 50%; font-size: 11.5px; font-weight: 800; background: #edf4fc; color: #1f70c1; border: 1.5px solid #1f70c1; box-sizing: border-box; vertical-align: 1px; margin-right: 2px;">2</span>&nbsp;Separate</span> workers</td>
      <td style="padding: 9px 12px; border-bottom: 1px solid #d8cfbf; border-left: 1px solid #d8cfbf; background: #f3faf6;"><span style="white-space: nowrap;"><span style="display: inline-block; width: 19px; height: 19px; line-height: 16px; text-align: center; border-radius: 50%; font-size: 11.5px; font-weight: 800; background: #edf7ee; color: #146938; border: 1.5px solid #2e7d32; box-sizing: border-box; vertical-align: 1px; margin-right: 2px;">4</span>&nbsp;<b>Live</b></span> <b>across workers</b></td>
      <td style="padding: 9px 12px; border-bottom: 1px solid #d8cfbf; border-left: 1px solid #d8cfbf;"><span style="white-space: nowrap;"><span style="display: inline-block; width: 19px; height: 19px; line-height: 16px; text-align: center; border-radius: 50%; font-size: 11.5px; font-weight: 800; background: #fff7e2; color: #9a6700; border: 1.5px solid #c8961e; box-sizing: border-box; vertical-align: 1px; margin-right: 2px;">3</span>&nbsp;Region</span> boundary (Iceberg; frees workers)</td>
    </tr>
    <tr style="background: #fbf7ef;">
      <td style="padding: 9px 12px; border-bottom: 1px solid #d8cfbf;"><b><a href="https://doi.org/10.1109/ICDE.2011.5767921" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">AsterixDB / Hyracks</a></b></td>
      <td style="padding: 9px 12px; border-bottom: 1px solid #d8cfbf; border-left: 1px solid #d8cfbf;"><span style="white-space: nowrap;"><span style="display: inline-block; width: 19px; height: 19px; line-height: 16px; text-align: center; border-radius: 50%; font-size: 11.5px; font-weight: 800; background: #edf4fc; color: #1f70c1; border: 1.5px solid #1f70c1; box-sizing: border-box; vertical-align: 1px; margin-right: 2px;">1</span>&nbsp;In-thread</span><br><span style="color: #5b5347; font-size: 12.3px;">(fused in <a href="https://github.com/apache/asterixdb/blob/master/hyracks-fullstack/hyracks/hyracks-api/src/main/java/org/apache/hyracks/api/rewriter/ActivityClusterGraphRewriter.java#L42-L52" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">Hyracks</a> &amp; <a href="https://github.com/apache/asterixdb/blob/master/hyracks-fullstack/algebricks/algebricks-runtime/src/main/java/org/apache/hyracks/algebricks/runtime/operators/meta/AlgebricksMetaOperatorDescriptor.java" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">AsterixDB</a>)</span></td>
      <td style="padding: 9px 12px; border-bottom: 1px solid #d8cfbf; border-left: 1px solid #d8cfbf; background: #f3faf6;"><span style="white-space: nowrap;"><span style="display: inline-block; width: 19px; height: 19px; line-height: 16px; text-align: center; border-radius: 50%; font-size: 11.5px; font-weight: 800; background: #edf7ee; color: #146938; border: 1.5px solid #2e7d32; box-sizing: border-box; vertical-align: 1px; margin-right: 2px;">4</span>&nbsp;<b>Live</b></span> <b>across workers</b></td>
      <td style="padding: 9px 12px; border-bottom: 1px solid #d8cfbf; border-left: 1px solid #d8cfbf;"><span style="white-space: nowrap;"><span style="display: inline-block; width: 19px; height: 19px; line-height: 16px; text-align: center; border-radius: 50%; font-size: 11.5px; font-weight: 800; background: #fff7e2; color: #9a6700; border: 1.5px solid #c8961e; box-sizing: border-box; vertical-align: 1px; margin-right: 2px;">3</span>&nbsp;Sequential</span> region barrier<br><span style="color: #5b5347; font-size: 12.3px;">(upstream tasks finish first; keeps state in RAM when it fits)</span></td>
    </tr>
    <tr style="background: #ffffff;">
      <td style="padding: 9px 12px; border-bottom: 2px solid #14110f;"><b><a href="https://flink.apache.org/2020/12/02/improvements-in-task-scheduling-for-batch-workloads-in-apache-flink-1.12/" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">Apache Flink SQL</a></b> (<a href="https://github.com/apache/flink/blob/master/flink-core/src/main/java/org/apache/flink/api/common/BatchShuffleMode.java" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">opt-in pipelined batch</a>, <code>Default</code> scheduler)</td>
      <td style="padding: 9px 12px; border-bottom: 2px solid #14110f; border-left: 1px solid #d8cfbf;"><span style="white-space: nowrap;"><span style="display: inline-block; width: 19px; height: 19px; line-height: 16px; text-align: center; border-radius: 50%; font-size: 11.5px; font-weight: 800; background: #edf4fc; color: #1f70c1; border: 1.5px solid #1f70c1; box-sizing: border-box; vertical-align: 1px; margin-right: 2px;">1</span>&nbsp;Chained;</span> <span style="white-space: nowrap;"><span style="display: inline-block; width: 19px; height: 19px; line-height: 16px; text-align: center; border-radius: 50%; font-size: 11.5px; font-weight: 800; background: #edf4fc; color: #1f70c1; border: 1.5px solid #1f70c1; box-sizing: border-box; vertical-align: 1px; margin-right: 2px;">2</span>&nbsp;unchained</span></td>
      <td style="padding: 9px 12px; border-bottom: 2px solid #14110f; border-left: 1px solid #d8cfbf; background: #f3faf6;"><span style="white-space: nowrap;"><span style="display: inline-block; width: 19px; height: 19px; line-height: 16px; text-align: center; border-radius: 50%; font-size: 11.5px; font-weight: 800; background: #edf7ee; color: #146938; border: 1.5px solid #2e7d32; box-sizing: border-box; vertical-align: 1px; margin-right: 2px;">4</span>&nbsp;<b>Live</b></span> <b>across workers</b></td>
      <td style="padding: 9px 12px; border-bottom: 2px solid #14110f; border-left: 1px solid #d8cfbf;"><span style="white-space: nowrap;"><span style="display: inline-block; width: 19px; height: 19px; line-height: 16px; text-align: center; border-radius: 50%; font-size: 11.5px; font-weight: 800; background: #f3edf7; color: #6d4c82; border: 1.5px solid #9673a6; box-sizing: border-box; vertical-align: 1px; margin-right: 2px;">5</span>&nbsp;Single-input</span> blocking steps (<code>Sort</code>, <code>Aggregate</code>) in RAM;<br><span style="white-space: nowrap;"><span style="display: inline-block; width: 19px; height: 19px; line-height: 16px; text-align: center; border-radius: 50%; font-size: 11.5px; font-weight: 800; background: #fff7e2; color: #9a6700; border: 1.5px solid #c8961e; box-sizing: border-box; vertical-align: 1px; margin-right: 2px;">3</span>&nbsp;probe-side</span> cut on branching deadlocks (Section 03)</td>
    </tr>
    <tr style="background: #f5f0f9;">
      <td colspan="4" style="padding: 7px 12px; border-bottom: 1.5px solid #d6c5e3; font-weight: 800; font-size: 12.8px; letter-spacing: .04em; text-transform: uppercase; color: #6d4c82;">Cross-Shuffle Pipelined: In-Memory Across Blocking <span style="font-weight: 500; text-transform: none; letter-spacing: 0; color: #6d4c82;">(tree-shaped queries; keeps blocking handoffs in memory)</span></td>
    </tr>
    <tr style="background: #ffffff;">
      <td style="padding: 9px 12px; border-bottom: 1px solid #d8cfbf;"><b><a href="https://trino.io/docs/current/overview/concepts.html#task" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">Trino</a></b> (default <a href="https://trino.io/docs/current/admin/properties-query-management.html" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;"><code>phased</code></a>, or <code>all-at-once</code>)</td>
      <td style="padding: 9px 12px; border-bottom: 1px solid #d8cfbf; border-left: 1px solid #d8cfbf;"><span style="white-space: nowrap;"><span style="display: inline-block; width: 19px; height: 19px; line-height: 16px; text-align: center; border-radius: 50%; font-size: 11.5px; font-weight: 800; background: #edf4fc; color: #1f70c1; border: 1.5px solid #1f70c1; box-sizing: border-box; vertical-align: 1px; margin-right: 2px;">1</span>&nbsp;Inside</span> a stage</td>
      <td style="padding: 9px 12px; border-bottom: 1px solid #d8cfbf; border-left: 1px solid #d8cfbf; background: #f3faf6;"><span style="white-space: nowrap;"><span style="display: inline-block; width: 19px; height: 19px; line-height: 16px; text-align: center; border-radius: 50%; font-size: 11.5px; font-weight: 800; background: #edf7ee; color: #146938; border: 1.5px solid #2e7d32; box-sizing: border-box; vertical-align: 1px; margin-right: 2px;">4</span>&nbsp;<b>Live</b></span> <b>across workers</b></td>
      <td style="padding: 9px 12px; border-bottom: 1px solid #d8cfbf; border-left: 1px solid #d8cfbf; background: #f7f3fa;"><span style="white-space: nowrap;"><span style="display: inline-block; width: 19px; height: 19px; line-height: 16px; text-align: center; border-radius: 50%; font-size: 11.5px; font-weight: 800; background: #f3edf7; color: #6d4c82; border: 1.5px solid #9673a6; box-sizing: border-box; vertical-align: 1px; margin-right: 2px;">5</span>&nbsp;<b>Handed</b></span> <b>off in RAM</b></td>
    </tr>
    <tr style="background: #fbf7ef;">
      <td style="padding: 9px 12px;"><b>DataFusion Ballista</b> (<a href="https://datafusion.apache.org/ballista/user-guide/pipelined-execution.html" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;"><code>pipelined</code></a>, experimental)</td>
      <td style="padding: 9px 12px; border-left: 1px solid #d8cfbf;"><span style="white-space: nowrap;"><span style="display: inline-block; width: 19px; height: 19px; line-height: 16px; text-align: center; border-radius: 50%; font-size: 11.5px; font-weight: 800; background: #edf4fc; color: #1f70c1; border: 1.5px solid #1f70c1; box-sizing: border-box; vertical-align: 1px; margin-right: 2px;">1</span>&nbsp;Inside</span> a stage</td>
      <td style="padding: 9px 12px; border-left: 1px solid #d8cfbf; background: #f3faf6;"><span style="white-space: nowrap;"><span style="display: inline-block; width: 19px; height: 19px; line-height: 16px; text-align: center; border-radius: 50%; font-size: 11.5px; font-weight: 800; background: #edf7ee; color: #146938; border: 1.5px solid #2e7d32; box-sizing: border-box; vertical-align: 1px; margin-right: 2px;">4</span>&nbsp;<b>Live</b></span> <b>across workers</b></td>
      <td style="padding: 9px 12px; border-left: 1px solid #d8cfbf; background: #f7f3fa;"><span style="white-space: nowrap;"><span style="display: inline-block; width: 19px; height: 19px; line-height: 16px; text-align: center; border-radius: 50%; font-size: 11.5px; font-weight: 800; background: #f3edf7; color: #6d4c82; border: 1.5px solid #9673a6; box-sizing: border-box; vertical-align: 1px; margin-right: 2px;">5</span>&nbsp;<b>Handed</b></span> <b>off in RAM</b></td>
    </tr>
  </tbody>
</table>
</div>

<p style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 16.5px; margin: 0 0 14px;">
Notice that several engines (Texera, DataFusion Ballista, Apache Flink, and Trino) move between families depending on configuration. Among cross-shuffle engines, Texera and Hyracks split workflows into sequential concurrent groups called <b>regions</b> (freeing upstream workers at blocking boundaries), whereas Trino, Ballista <code>pipelined</code>, and Flink SQL keep blocking handoffs live in memory (compared in Sections 02 and 03).
</p>

<p style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 16.5px; margin: 0 0 10px;">
<b>How each shuffle strategy affects pipelining.</b> Because most cross-worker topologies make per-row routing decisions, they follow the same divide between staged barriers <span style="white-space: nowrap;">(<span style="display: inline-block; width: 19px; height: 19px; line-height: 16px; text-align: center; border-radius: 50%; font-size: 11.5px; font-weight: 800; background: #fff7e2; color: #9a6700; border: 1.5px solid #c8961e; box-sizing: border-box; vertical-align: 1px;">3</span>)</span> and live pipelining <span style="white-space: nowrap;">(<span style="display: inline-block; width: 19px; height: 19px; line-height: 16px; text-align: center; border-radius: 50%; font-size: 11.5px; font-weight: 800; background: #edf7ee; color: #146938; border: 1.5px solid #2e7d32; box-sizing: border-box; vertical-align: 1px;">4</span>).</span> Here is how each strategy behaves:
</p>

<ul style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 16px; margin: 0 0 12px; padding-left: 24px;">
  <li style="margin-bottom: 6px;"><b>Hash and round-robin (<code style="white-space: nowrap;">N &rarr; M</code>):</b> Both decide each row's target worker on the fly. Staged engines materialize a <span style="display: inline-block; width: 19px; height: 19px; line-height: 16px; text-align: center; border-radius: 50%; font-size: 11.5px; font-weight: 800; background: #fff7e2; color: #9a6700; border: 1.5px solid #c8961e; box-sizing: border-box; vertical-align: 1px;">3</span> shuffle barrier; cross-shuffle engines pipeline rows live via <span style="white-space: nowrap;"><span style="display: inline-block; width: 19px; height: 19px; line-height: 16px; text-align: center; border-radius: 50%; font-size: 11.5px; font-weight: 800; background: #edf7ee; color: #146938; border: 1.5px solid #2e7d32; box-sizing: border-box; vertical-align: 1px;">4</span>.</span></li>
  <li style="margin-bottom: 6px;"><b>Gather (<code style="white-space: nowrap;">N &rarr; 1</code>):</b> All rows route to one worker immediately. Staged engines materialize a <span style="display: inline-block; width: 19px; height: 19px; line-height: 16px; text-align: center; border-radius: 50%; font-size: 11.5px; font-weight: 800; background: #fff7e2; color: #9a6700; border: 1.5px solid #c8961e; box-sizing: border-box; vertical-align: 1px;">3</span> barrier on a full shuffle (such as Spark's <code>repartition(1)</code>), or avoid a shuffle via Spark's <a href="https://github.com/apache/spark/blob/master/core/src/main/scala/org/apache/spark/rdd/RDD.scala#L550-L566" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;"><code>coalesce(1)</code></a> by collapsing upstream stage parallelism into one task. In Texera <code>Pipelined</code> (<a href="https://github.com/apache/texera/blob/main/amber/src/main/scala/org/apache/texera/amber/engine/architecture/scheduling/config/LinkConfig.scala" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">Texera's routing policies</a>), an <code style="white-space: nowrap;">N &rarr; 1</code> gather runs live via <span style="white-space: nowrap;"><span style="display: inline-block; width: 19px; height: 19px; line-height: 16px; text-align: center; border-radius: 50%; font-size: 11.5px; font-weight: 800; background: #edf7ee; color: #146938; border: 1.5px solid #2e7d32; box-sizing: border-box; vertical-align: 1px;">4</span>,</span> so a non-blocking <code>Limit</code> emits the first rows right away.</li>
  <li style="margin-bottom: 6px;"><b>Broadcast (<code style="white-space: nowrap;">N &rarr; all M</code>):</b> Every row copies to all <code>M</code> downstream workers. <a href="https://github.com/apache/spark/blob/master/sql/core/src/main/scala/org/apache/spark/sql/execution/exchange/BroadcastExchangeExec.scala#L184-L228" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">Spark's broadcast exchange</a> collects the small table to the driver (a barrier on the small side) so the large probe side stays 1-to-1 <span style="white-space: nowrap;">(<span style="display: inline-block; width: 19px; height: 19px; line-height: 16px; text-align: center; border-radius: 50%; font-size: 11.5px; font-weight: 800; background: #edf4fc; color: #1f70c1; border: 1.5px solid #1f70c1; box-sizing: border-box; vertical-align: 1px;">1</span>)</span> with no shuffle barrier. Cross-shuffle engines pass broadcast rows live to all <code>M</code> workers <span style="white-space: nowrap;">(<span style="display: inline-block; width: 19px; height: 19px; line-height: 16px; text-align: center; border-radius: 50%; font-size: 11.5px; font-weight: 800; background: #edf7ee; color: #146938; border: 1.5px solid #2e7d32; box-sizing: border-box; vertical-align: 1px;">4</span>),</span> or buffer them in RAM as in Ballista. If the consumer is a hash join's build phase, the rows still arrive live; the blocking handoff to the probe phase happens only after the build table finishes (via <span style="display: inline-block; width: 19px; height: 19px; line-height: 16px; text-align: center; border-radius: 50%; font-size: 11.5px; font-weight: 800; background: #fff7e2; color: #9a6700; border: 1.5px solid #c8961e; box-sizing: border-box; vertical-align: 1px;">3</span> at a region boundary or <span style="display: inline-block; width: 19px; height: 19px; line-height: 16px; text-align: center; border-radius: 50%; font-size: 11.5px; font-weight: 800; background: #f3edf7; color: #6d4c82; border: 1.5px solid #9673a6; box-sizing: border-box; vertical-align: 1px;">5</span> in RAM).</li>
  <li style="margin-bottom: 0;"><b>Range (<code style="white-space: nowrap;">N &rarr; M</code> ordered buckets):</b> This is the one strategy whose routing can itself require a blocking step. When key bounds are known beforehand, as in <a href="https://github.com/apache/texera/blob/main/amber/src/main/scala/org/apache/texera/amber/engine/architecture/sendsemantics/partitioners/RangeBasedShufflePartitioner.scala" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">Texera's range partitioner</a>, routing is per-row <span style="white-space: nowrap;">(<span style="display: inline-block; width: 19px; height: 19px; line-height: 16px; text-align: center; border-radius: 50%; font-size: 11.5px; font-weight: 800; background: #edf7ee; color: #146938; border: 1.5px solid #2e7d32; box-sizing: border-box; vertical-align: 1px;">4</span>)</span> and rows flow straight into parallel sort workers. When bucket boundaries are unknown beforehand, as in <a href="https://github.com/apache/spark/blob/master/core/src/main/scala/org/apache/spark/Partitioner.scala#L175-L238" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">Spark's range partitioner</a>, the engine must first sample the input to pick balanced split points before routing begins.</li>
</ul>

<p style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 16.5px; margin: 0 0 18px;">
In short, routing topology alone never closes a region in Texera <code>Pipelined</code>. In pipelined execution, regions end only at blocking boundaries (such as <code>Aggregate</code>, <code>Sort</code>, or a hash join's build-to-probe handoff) or at deadlock-breaking cuts on branching workflows, which we turn to next.
</p>

<h2 style="font-family: Georgia,'Times New Roman',serif; font-weight: 900; font-size: 32px; letter-spacing: -.01em; margin: 46px 0 6px; line-height: 1.1; color: #14110f;">
<span style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 14px; font-weight: 800; color: #c8451f; letter-spacing: .1em; border: 2px solid #c8451f; border-radius: 999px; padding: 3px 11px; margin-right: 10px;">02</span>
From Query Trees to General DAGs: Why Region Scheduling Is Needed
</h2>

<div style="height: 3px; width: 60px; background: #14110f; margin: 0 0 22px;"></div>

<p style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 17px; margin: 0 0 15px;">
<b>Why <code>LLM Judge</code> must wait for <code>Aggregate Baselines</code>.</b> Suppose <code>LLM Judge</code> compares each task against baseline latency and cost percentiles. We add <code>Aggregate Baselines</code>, a <b>blocking</b> operator that scans all 50 GB of logs before emitting a 1 GB baseline table. <code>LLM Judge</code> acts as a hash join between two inputs: that 1 GB baseline (the <b>build input</b>) and the 500 GB of embeddings from <code>Unpack &amp; Embed</code> (the <b>probe input</b>). Before scoring any probe row, <code>LLM Judge</code> must finish loading the entire 1 GB build input into memory.
</p>

<p style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 17px; margin: 0 0 15px;">
<b>Bounded buffers and backpressure.</b> Because workers have finite RAM, every pipelined edge uses a <b>bounded memory buffer</b>. When a downstream operator cannot keep up (or waits for another input), its buffer fills and <b>backpressure</b> pauses the upstream operator until space frees up.
</p>

<p style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 17px; margin: 0 0 18px;">
<b>Tree plans never deadlock.</b> In a <b>tree</b> workflow, each branch reads an independent input; in a <b>general DAG</b> (directed acyclic graph), one operator splits its output across branches that later rejoin. With separate scans <code>Read A</code> and <code>Read B</code> (Figure&nbsp;3a), one pipelined region with bounded buffers <b>never deadlocks</b>, given enough worker slots and memory to run the region: while <code>LLM Judge</code> waits for <code>Aggregate Baselines</code>, backpressure through <code>Unpack &amp; Embed</code> pauses only <code>Read B</code>, letting <code>Read A</code> finish. SQL tree engines use this property to skip disk writes across blocking steps: <a href="https://datafusion.apache.org/ballista/user-guide/pipelined-execution.html" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">Ballista's experimental <code>pipelined</code> mode</a> (and Trino's <code>all-at-once</code> policy) launch all stages upfront while downstream tasks wait in memory, whereas <a href="https://trino.io/docs/current/admin/properties-query-management.html" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">Trino's default <code>phased</code> policy</a> delays join probe scans behind build scans. On trees, cutting at blocking boundaries is therefore a resource trade-off rather than a deadlock requirement: Trino and Ballista <code>pipelined</code> keep stages live in memory for lower startup latency, whereas Texera always cuts at blocking boundaries so upstream workers are freed as soon as they finish.
</p>

<div style="margin: 22px 0 22px;">
  <img src="/images/blog/tree-vs-dag-deadlock.svg" alt="Side-by-side comparison of a tree query with two independent scans that never deadlocks under bounded buffers versus a general branching-and-rejoining DAG with a shared scan that deadlocks under bounded-buffer backpressure unless a branch is materialized" style="width: 100%; height: auto; display: block; margin: 0 auto;">
  <p style="text-align: center; font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 13.5px; line-height: 1.45; color: #5b5347; margin: 10px auto 0; max-width: 920px;"><b>Figure&nbsp;3.</b> Tree query with independent scans (a) versus general DAG with a shared scan (b) under bounded memory buffers.</p>
</div>

<p style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 17px; margin: 0 0 15px;">
<b>General DAGs deadlock under bounded buffers.</b> In Pasta's <a href="https://doi.org/10.1145/3698832" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">study of 6,148 KNIME Community Hub workflows</a>, over half (52.2%) are non-tree DAGs that branch and rejoin. Sharing one <code>Read Agent Logs</code> across both branches (Figure&nbsp;3b) makes all-pipelined execution impossible under bounded memory: (1) <code>Unpack &amp; Embed</code> fills its buffer into <code>LLM Judge</code>, (2) backpressure pauses the shared <code>Read Agent Logs</code>, and (3) pausing <code>Read Agent Logs</code> starves <code>Aggregate Baselines</code> so it never finishes. Even though the workflow graph is acyclic, blocking plus backpressure through a shared source creates a circular wait at runtime. In that same study, <a href="https://doi.org/10.1145/3698832" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">nearly two in five of those non-tree workflows (39.2%)</a> still hit a circular region dependency when only blocking edges are materialized (because a remaining pipelined branch still links the shared source to the join, as in Figure&nbsp;4a), making extra materialization or re-scanning the shared source mandatory to break the cycle.
</p>

<p style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 17px; margin: 0 0 18px;">
<b>Why cut placement changes I/O nearly tenfold.</b> Breaking the cycle requires materializing at least one edge on the non-blocking branch (in addition to any blocking cut), and placement matters. <a href="https://github.com/apache/flink/blob/master/flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/processor/utils/InputPriorityConflictResolver.java" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">Flink SQL's deadlock resolver</a> always cuts before the join (<code>Unpack &amp; Embed &rarr; LLM Judge</code>, writing 500 GB). When <a href="https://github.com/apache/asterixdb/blob/master/hyracks-fullstack/algebricks/algebricks-rewriter/src/main/java/org/apache/hyracks/algebricks/rewriter/rules/ExtractCommonOperatorsRule.java#L571-L623" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">AsterixDB's query compiler</a> keeps a shared source (via a <a href="https://github.com/apache/asterixdb/blob/master/hyracks-fullstack/hyracks/hyracks-dataflow-std/src/main/java/org/apache/hyracks/dataflow/std/base/AbstractReplicateOperatorDescriptor.java" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">split operator</a>) instead of re-scanning the input, it always places the cut right at the split. That writes 50 GB in our example, yet it would still write all 50 GB even if a selective filter downstream shrank the logs tenfold to 5 GB.
</p>

<h2 style="font-family: Georgia,'Times New Roman',serif; font-weight: 900; font-size: 32px; letter-spacing: -.01em; margin: 46px 0 6px; line-height: 1.1; color: #14110f;">
<span style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 14px; font-weight: 800; color: #c8451f; letter-spacing: .1em; border: 2px solid #c8451f; border-radius: 999px; padding: 3px 11px; margin-right: 10px;">03</span>
Cost-Based Scheduling with Pasta
</h2>

<div style="height: 3px; width: 60px; background: #14110f; margin: 0 0 22px;"></div>

<p style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 17px; margin: 0 0 15px;">
Texera schedules general DAGs in <code>Pipelined</code> mode using <a href="https://doi.org/10.1145/3698832" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;"><b>Pasta</b> (ACM SIGMOD 2025)</a>. Pasta groups operators connected by pipelined edges into <b>pipelined regions</b> separated by materialized <a href="https://iceberg.apache.org/" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">Apache Iceberg</a> tables written at output <b>ports</b> (an operator's output endpoints). Because a region cannot wait on its own output, the dependencies between regions (the <b>region graph</b>) must be acyclic. In Figure&nbsp;4a, cutting only the blocking edge <code>Agg &rarr; Judge</code> (1 GB) leaves a pipelined path around it, collapsing all five operators into one region <code>R1</code> waiting on itself (<code>R1 &rarr; R1</code>).
</p>

<div style="margin: 24px 0;">
  <img src="/images/blog/pasta-region-scheduling.svg" alt="Three-panel comparison of region plans and region graphs using readable names Read, Agg, Embed, Judge, and Inspect: (a) blocking cut only collapsing into an unschedulable R1 self-loop, (b) fixed cut before Judge materializing 501 GB, and (c) Pasta cost-based cut materializing 51 GB while pipelining 500 GB" style="width: 98%; height: auto; display: block; margin: 0 auto;">
  <p style="text-align: center; font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 13.5px; line-height: 1.45; color: #5b5347; margin: 10px auto 0; max-width: 920px;"><b>Figure&nbsp;4.</b> Region plans on the branching workflow: blocking cut only (a), fixed cut before <code>LLM Judge</code> (b), and Pasta's cost-based cut (c).</p>
</div>

<p style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 17px; margin: 0 0 15px;">
Pasta runs a fast cost-based search (typically in milliseconds, with a 1-second default search timeout) to materialize <b>only</b> blocking boundaries plus the lowest-cost non-blocking cuts needed for an acyclic region graph. In Figure&nbsp;4c, Pasta runs <code>Read</code> and <code>Agg</code> in <code>R1</code>, frees <code>R1</code>'s workers, and pipelines all 500 GB of vectors through <code>R2</code>. That writes <b>51 GB</b> to storage, compared to <b>501 GB</b> for the fixed cut before <code>Judge</code> (Figure&nbsp;4b) or <b>551 GB</b> if all three upstream steps before <code>Judge</code> materialize (<code>50 + 1 + 500 GB</code>), cutting storage I/O nearly tenfold.
</p>

<p style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 17px; margin: 0 0 18px;">
Pasta's design supports pluggable <a href="https://github.com/apache/texera/blob/main/amber/src/main/scala/org/apache/texera/amber/engine/architecture/scheduling/CostEstimator.scala" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">cost models</a> (such as data volume above, or runtime). Texera's built-in default estimator scores each region by its slowest operator's past runtime (since operators in a region run concurrently), and on a first run without past runtimes falls back to counting materialized ports.
</p>

<h3 style="font-family: Georgia,'Times New Roman',serif; font-weight: 800; font-size: 22px; margin: 26px 0 12px; color: #14110f;">
See Pasta's regions live in Texera
</h3>

<div style="margin: 14px 0 16px;">
  <img src="/images/blog/texera-regions-ui.png" alt="Apache Texera workflow editor showing pipelined region overlays on a completed branching-and-rejoining workflow: Text Input, Aggregate, and Projection in Region 1 on the left, Hash Join's internal build phase in Region 2 (darker overlapping green shade around Hash Join), and Hash Join's probe phase with Limit in Region 3 on the right, with Layers -> Regions enabled and Settings -> Execution Mode set to Pipelined" style="width: 100%; height: auto; display: block; margin: 0 auto; border: 1px solid #d8cfbf; border-radius: 10px;">
  <p style="text-align: center; font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 13.5px; line-height: 1.45; color: #5b5347; margin: 10px auto 0; max-width: 920px;"><b>Figure&nbsp;5.</b> Apache Texera workflow editor showing live pipelined region overlays on a completed branching-and-rejoining workflow.</p>
</div>

<p style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 16.5px; margin: 0 0 16px;">
Because Texera compiles <code>Hash Join</code> internally into a blocking build phase and a pipelined probe phase (placed in separate regions), Figure&nbsp;5 runs in three regions: <code>Text Input</code>, <code>Aggregate</code>, and <code>Projection</code> in <b>Region 1</b> (left), <code>Hash Join</code>'s build phase in <b>Region 2</b> (visible as the darker overlapping green shade around <code>Hash Join</code>), and its probe phase pipelined into <code>Limit</code> in <b>Region 3</b> (right). On a first run without past runtimes, cutting before or after <code>Projection</code> ties on materialized port count (here leaving <code>Projection</code> in Region 1); once past runtimes exist (or under a data-volume model), Pasta breaks the tie by cost.
</p>

<div style="background: #fbf7ef; border-left: 4px solid #c8451f; padding: 15px 19px; margin: 0 0 24px; font-size: 15.5px; border-radius: 0 8px 8px 0;">
<b>Try it yourself:</b> Start Texera via the <a href="https://texera.apache.org/docs/v1.3.0/getting-started/" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">Quick Start guide</a>, split one source into a blocking branch (<code>Aggregate</code> or <code>Sort</code>) and a non-blocking branch that rejoin at a <code>Hash Join</code>, click the overlapping-squares <b>Layers</b> icon, enable <b>Regions</b>, and click <b>Run</b>. Regions turn gray (waiting), blue (loading prerequisite inputs such as a join's build table), yellow (running), and green (complete, as in Figure&nbsp;5). Switch <b>Settings &rarr; Execution Mode</b> to <code>Materialized</code> to see single-operator regions.
</div>

<h3 style="font-family: Georgia,'Times New Roman',serif; font-weight: 800; font-size: 22px; margin: 28px 0 12px; color: #14110f;">
How Pasta compares to Apache Flink and AsterixDB / Hyracks
</h3>

<p style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 17px; margin: 0 0 14px;">
Apache Flink offers multiple batch shuffle modes: its <a href="https://nightlies.apache.org/flink/flink-docs-stable/docs/ops/batch/batch_shuffle/" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">default batch mode</a> writes every unchained (non-fused) handoff to storage, and its <a href="https://nightlies.apache.org/flink/flink-docs-stable/docs/ops/batch/batch_shuffle/" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">hybrid shuffle mode</a> spills data to disk (fully or selectively) while letting downstream tasks start early. Only Flink SQL's <a href="https://github.com/apache/flink/blob/master/flink-core/src/main/java/org/apache/flink/api/common/BatchShuffleMode.java" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">opt-in pipelined batch mode</a> (with its <code>Default</code> scheduler) schedules <a href="https://flink.apache.org/2020/12/02/improvements-in-task-scheduling-for-batch-workloads-in-apache-flink-1.12/" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">pipelined regions</a> like Pasta, yet resolves branching cycles in the opposite way:
</p>

<div style="overflow-x: auto; margin: 16px 0 18px;">
<table style="width: 100%; border-collapse: collapse; border: 2px solid #14110f; font-size: 14.8px;">
  <thead>
    <tr style="background: #2a241d; color: #fbf7ef;">
      <th style="text-align: left; padding: 11px 13px; background: #2a241d; color: #fbf7ef; border-bottom: 2px solid #14110f; width: 20%;">Design Choice</th>
      <th style="text-align: left; padding: 11px 13px; background: #2a241d; color: #fbf7ef; border-bottom: 2px solid #14110f; border-left: 1px solid #4a4137; width: 40%;">Apache Flink SQL (opt-in pipelined batch)</th>
      <th style="text-align: left; padding: 11px 13px; background: #2a241d; color: #fbf7ef; border-bottom: 2px solid #14110f; border-left: 1px solid #4a4137; width: 40%;">Apache Texera (Pasta, default)</th>
    </tr>
  </thead>
  <tbody>
    <tr style="background: #ffffff;">
      <td style="padding: 10px 13px; border-bottom: 1px solid #d8cfbf; font-weight: 700;">Cycle resolution</td>
      <td style="padding: 10px 13px; border-bottom: 1px solid #d8cfbf; border-left: 1px solid #d8cfbf;">The SQL planner <a href="https://github.com/apache/flink/blob/master/flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/processor/utils/InputPriorityConflictResolver.java" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">inserts a local storage cut</a> before the input that must wait (such as a join's probe side) to break the deadlock; whenever cyclic region dependencies remain at runtime, Flink's scheduler <a href="https://github.com/apache/flink/blob/master/flink-runtime/src/main/java/org/apache/flink/runtime/executiongraph/failover/SchedulingPipelinedRegionComputeUtil.java" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">merges them into one concurrent region</a> instead of running regions sequentially</td>
      <td style="padding: 10px 13px; border-bottom: 1px solid #d8cfbf; border-left: 1px solid #d8cfbf; background: #f3faf6;"><b>Splits</b> the DAG into sequential acyclic regions at the lowest-cost non-blocking edge</td>
    </tr>
    <tr style="background: #fbf7ef;">
      <td style="padding: 10px 13px; border-bottom: 1px solid #d8cfbf; font-weight: 700;">Cut placement</td>
      <td style="padding: 10px 13px; border-bottom: 1px solid #d8cfbf; border-left: 1px solid #d8cfbf;">Fixed before the join in SQL plans (500 GB non-blocking cut here)</td>
      <td style="padding: 10px 13px; border-bottom: 1px solid #d8cfbf; border-left: 1px solid #d8cfbf; background: #f3faf6;">Cost-based across built-in operators, Python/R user-defined functions (UDFs), and ML models (50 GB non-blocking cut here)</td>
    </tr>
    <tr style="background: #ffffff;">
      <td style="padding: 10px 13px; border-bottom: 1px solid #d8cfbf; font-weight: 700;">Blocking steps</td>
      <td style="padding: 10px 13px; border-bottom: 1px solid #d8cfbf; border-left: 1px solid #d8cfbf;">Keeps <a href="https://github.com/apache/flink/blob/master/flink-table/flink-table-planner/src/main/java/org/apache/flink/table/planner/plan/nodes/exec/batch/BatchExecSort.java" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">single-input SQL blocking outputs</a> (such as <code>Sort</code> or <code>Aggregate</code>) pipelined in memory (spilling only if memory fills), holding downstream tasks live</td>
      <td style="padding: 10px 13px; border-bottom: 1px solid #d8cfbf; border-left: 1px solid #d8cfbf; background: #f3faf6;">Writes blocking outputs to <a href="https://iceberg.apache.org/" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">Iceberg</a>, freeing upstream CPU/GPU workers before downstream regions start</td>
    </tr>
    <tr style="background: #fbf7ef;">
      <td style="padding: 10px 13px; font-weight: 700;">Recovery &amp; inspection</td>
      <td style="padding: 10px 13px; border-left: 1px solid #d8cfbf;">Wider restarts in a merged region; temporary shuffle files</td>
      <td style="padding: 10px 13px; border-left: 1px solid #d8cfbf; background: #f3faf6;">Durable, inspectable Iceberg tables at region boundaries (clean boundaries for future region-scoped recovery)</td>
    </tr>
  </tbody>
</table>
</div>

<p style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 16.5px; margin: 0 0 18px;">
<a href="https://doi.org/10.1109/ICDE.2011.5767921" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">AsterixDB / Hyracks</a> sits in between: its runtime <a href="https://github.com/apache/asterixdb/blob/master/hyracks-fullstack/hyracks/hyracks-api/src/main/java/org/apache/hyracks/api/client/impl/ActivityClusterGraphBuilder.java#L71-L153" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">splits blocking operators across sequential stages</a> (keeping hash-join build tables in RAM when they fit), while fixing shared-branch cuts at the split operator rather than searching downstream edges.
</p>

<h2 style="font-family: Georgia,'Times New Roman',serif; font-weight: 900; font-size: 32px; letter-spacing: -.01em; margin: 46px 0 6px; line-height: 1.1; color: #14110f;">
<span style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 14px; font-weight: 800; color: #c8451f; letter-spacing: .1em; border: 2px solid #c8451f; border-radius: 999px; padding: 3px 11px; margin-right: 10px;">04</span>
Memory Safety with Credit-Based Flow Control
</h2>

<div style="height: 3px; width: 60px; background: #14110f; margin: 0 0 22px;"></div>

<p style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 17px; margin: 0 0 15px;">
Region scheduling prevents cross-region deadlocks. Inside a running region, however, a fast producer (<code>Unpack &amp; Embed</code>) can still outpace a slower consumer (<code>LLM Judge</code>) across JVM and Python/R UDF workers. Compare two 400-row batches: 400 scalar rows take a few kilobytes, whereas 400 rows of unpacked tool payloads and dense embeddings can take tens or hundreds of megabytes. Capping a queue by batch count (say, 100 batches) works for narrow rows, yet risks out-of-memory failures when rows are wide. To keep memory safe regardless of row width, Amber regulates each channel with byte-level credits (Figure&nbsp;6).
</p>

<div style="margin: 24px 0;">
  <img src="/images/blog/credit-flow-control.svg" alt="Byte-level credit flow control diagram showing a 1.6 GB per-channel credit budget split proportionally into in-flight bytes, consumer-queued bytes, and available credit, variable-byte batches on the data channel, queued-byte ACKs, and a separate Controller / UI control channel" style="width: 96%; height: auto; display: block; margin: 0 auto;">
  <p style="text-align: center; font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 13.5px; line-height: 1.45; color: #5b5347; margin: 10px auto 0; max-width: 920px;"><b>Figure&nbsp;6.</b> Byte-level credit flow control between <code>Unpack &amp; Embed</code> (producer) and <code>LLM Judge</code> (consumer), with a separate control channel.</p>
</div>

<p style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 17px; margin: 0 0 15px;">
Engines bound in-flight memory in different ways: <a href="https://github.com/apache/datafusion-ballista/blob/main/ballista/core/src/execution_plans/pipelined/registry.rs#L193-L217" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">Ballista <code>pipelined</code></a> caps local queues by batch count (with a network byte window for remote transfers), while <a href="https://github.com/apache/flink/blob/master/flink-core/src/main/java/org/apache/flink/configuration/TaskManagerOptions.java" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">Flink</a> and <a href="https://github.com/apache/asterixdb/blob/master/hyracks-fullstack/hyracks/hyracks-comm/src/main/java/org/apache/hyracks/comm/channels/NetworkInputChannel.java#L103-L104" target="_blank" rel="noopener" style="color: #1f4e8c; text-decoration: underline; text-underline-offset: 2px;">Hyracks</a> serialize rows into fixed-size memory buffers. Because Amber passes variable-size batches directly between workers rather than splitting rows into fixed-size buffers, it assigns each data channel a <b>byte-level credit budget</b> (<code>1.6 GB</code> per channel by default). Amber tracks each batch's estimated byte size on the JVM side, including the JVM proxy queues that feed external Python and R workers.
</p>

<p style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 17px; margin: 0 0 16px;">
In Figure&nbsp;6, the producer tracks <code>available credit = 1.6 GB - in-flight bytes - consumer-queued bytes</code> (leaving 480 MB available when 400 MB is in flight and 720 MB is queued at the consumer). The consumer reports its queued bytes in arrival acknowledgments (<code>ACK</code>s) and in replies to periodic credit polls (every 200 ms) while the producer is paused, refilling credit as batches drain.
</p>

<div style="background: #eef2f0; border-left: 4px solid #1f6b5c; padding: 16px 20px; margin: 20px 0; font-size: 16px; border-radius: 0 8px 8px 0;">
When available credit drops below the next batch's size, the producer holds that batch and pauses execution across JVM and Python/R workers, cascading <b>backpressure</b> upstream until space reopens.
</div>

<p style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 17px; margin: 0 0 18px;">
Separate <b>control channels</b> (bottom of Figure&nbsp;6) bypass data flow control, keeping pause, resume, and live operator inspection responsive even during heavy backpressure.
</p>

<div style="background: #2a241d; color: #f4efe6; border-radius: 16px; padding: clamp(24px, 5vw, 38px) clamp(16px, 5vw, 40px); margin: 46px 0 0; text-align: center;">
<h2 style="font-family: Georgia,'Times New Roman',serif; font-weight: 900; font-size: 28px; margin: 0 0 12px; color: #fbf7ef;">
Learn More
</h2>

<p style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 16px; color: #cbc1b1; margin: 0 auto 24px; max-width: 720px;">
Readers interested in the formal scheduling model, search pruning rules, and experimental benchmarks can explore the SIGMOD 2025 Pasta paper, the VLDB 2020 Amber paper, and the implementation on GitHub.
</p>

<div style="display: flex; flex-wrap: wrap; gap: 12px; justify-content: center;">
  <a style="display: inline-block; max-width: 100%; box-sizing: border-box; overflow-wrap: anywhere; background: #c8451f; color: #fff; font-weight: 800; text-decoration: none; padding: 12px 22px; border-radius: 999px; font-size: 14px;" href="https://texera.apache.org/docs/v1.3.0/getting-started/" target="_blank" rel="noopener">Try Texera (Quick Start)</a>
  <a style="display: inline-block; max-width: 100%; box-sizing: border-box; overflow-wrap: anywhere; background: #f4efe6; color: #2a241d; font-weight: 800; text-decoration: none; padding: 12px 22px; border-radius: 999px; font-size: 14px;" href="https://doi.org/10.1145/3698832" target="_blank" rel="noopener">Pasta Paper (SIGMOD 2025)</a>
  <a style="display: inline-block; max-width: 100%; box-sizing: border-box; overflow-wrap: anywhere; background: #f4efe6; color: #2a241d; font-weight: 800; text-decoration: none; padding: 12px 22px; border-radius: 999px; font-size: 14px;" href="https://doi.org/10.14778/3377369.3377381" target="_blank" rel="noopener">Amber Paper (VLDB 2020)</a>
  <a style="display: inline-block; max-width: 100%; box-sizing: border-box; overflow-wrap: anywhere; background: #f4efe6; color: #2a241d; font-weight: 800; text-decoration: none; padding: 12px 22px; border-radius: 999px; font-size: 14px;" href="https://github.com/apache/texera/blob/main/amber/src/main/scala/org/apache/texera/amber/engine/architecture/scheduling/CostBasedScheduleGenerator.scala" target="_blank" rel="noopener">CostBasedScheduleGenerator</a>
  <a style="display: inline-block; max-width: 100%; box-sizing: border-box; overflow-wrap: anywhere; background: #f4efe6; color: #2a241d; font-weight: 800; text-decoration: none; padding: 12px 22px; border-radius: 999px; font-size: 14px;" href="https://github.com/apache/texera/blob/main/amber/src/main/scala/org/apache/texera/amber/engine/architecture/messaginglayer/FlowControl.scala" target="_blank" rel="noopener">FlowControl</a>
</div>
</div>

</div>

<p style="text-align: center; font-family: Georgia,'Times New Roman',serif; font-style: italic; font-size: 19px; padding: clamp(28px, 4vw, 40px) clamp(16px, 4vw, 44px) clamp(32px, 5vw, 52px); margin: 0; background: #ffffff; color: #5b5347;">
Cost-based region scheduling and byte-level credit flow control let Apache Texera run complex AI and data science workflows in pipelined mode by default.
</p>

</div>
