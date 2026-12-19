---
title: "Taking a Workflow Out of Texera as a Python Script"
linkTitle: "Workflow to Python Script"
slug: "export-workflow-as-python"
date: 2026-12-18
author: Kary Zheng, advised by Chen Li
description: "Texera can now hand a user the workflow they built as a standalone Python script, and the operators that export are checked by running them both ways and comparing the results."
images:
  - /images/blog_hero/workflow-to-python-export.jpg
tags: ["python", "export", "pandas", "verification", "workflows"]
---

<div style="max-width: 100%; width: 100%; margin: 0; font-family: 'Helvetica Neue',Arial,sans-serif; color: #14110f; background: #ffffff; line-height: 1.65;">

<div style="padding: 44px 44px 8px; background: #ffffff;">

<p style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 14px; font-weight: 800; letter-spacing: .08em; text-transform: uppercase; color: #c8451f; margin: 0 0 28px;">
Feature Introduction &middot; Apache Texera
</p>

<p style="font-family: Georgia,'Times New Roman',serif; font-size: 21px; line-height: 1.5; margin: 0 0 20px;">
A workflow built on the Texera canvas can be run, shared and read, but only inside Texera. A user who wants to keep a pipeline after the fact, hand it to a colleague who does not run Texera, or step through it in a notebook has had nothing to take away. Texera now has an export that closes that gap. Given a workflow, it produces a Python script that reads the same sources, applies the same operators in the same order, and prints its tables or writes its charts to files.
</p>

<p style="font-family: Georgia,'Times New Roman',serif; font-size: 21px; line-height: 1.5; margin: 0 0 20px;">
The harder half of the work is not the export. It is the question that follows it. A script that looks like the workflow is worth very little if it quietly computes something else, so the operators that know how to export themselves are run twice, once through the Texera engine and once as the generated Python, and the two answers are compared.
</p>

<p style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 16px; color: #5b5347; margin: 0 0 8px; padding: 14px 18px; background: #fbf7ef; border-radius: 10px;">
This post has two halves. The first shows what the export does, with no assumptions about Texera's internals. The second covers how it works and how it is kept honest, for readers who want that. The work landed one operator family at a time under <a style="color: #c8451f; font-weight: bold;" href="https://github.com/apache/texera/issues/8325">issue #8325</a>.
</p>

<h2 style="font-family: Georgia,'Times New Roman',serif; font-weight: 900; font-size: 32px; letter-spacing: -.01em; margin: 48px 0 6px; line-height: 1.1; color: #14110f;">
<span style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 14px; font-weight: 800; color: #c8451f; letter-spacing: .1em; border: 2px solid #c8451f; border-radius: 999px; padding: 3px 11px; margin-right: 10px;">01</span>
The Problem
</h2>

<div style="height: 3px; width: 60px; background: #14110f; margin: 0 0 22px;"></div>

<p style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 17px; margin: 0 0 18px;">
Many Texera operators already describe their work as Python. That is how the engine runs many of them: an operator hands the Python worker a block of code, and the worker executes it against the tuples it receives. The pieces of a script are therefore already in the system. What has been missing is a form of that description that stands on its own, without the runtime around it, and something to stitch the pieces into one file.
</p>

<h3 style="font-family: Georgia,'Times New Roman',serif; font-weight: 900; font-size: 22px; margin: 30px 0 10px;">Two descriptions of the same work</h3>

<p style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 17px; margin: 0 0 18px;">
The two forms are not the same code. The engine's version receives tuples and yields tuples, and it can rely on the worker for its inputs, its schema and its output ports. A standalone version gets none of that. It has to name its own inputs and outputs, read its own file, and produce a data frame that the next block can read. Most operators can express both, but only if each one is asked to write the second form deliberately rather than having it inferred from the first.
</p>

<div style="background: #eef2f0; border-left: 4px solid #1f6b5c; padding: 18px 22px; margin: 24px 0; font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 16px; border-radius: 0 8px 8px 0;">
An export that is almost right is worse than no export. The user cannot tell by reading it, and a script that runs to completion with the wrong numbers will be believed.
</div>

<h2 style="font-family: Georgia,'Times New Roman',serif; font-weight: 900; font-size: 32px; letter-spacing: -.01em; margin: 48px 0 6px; line-height: 1.1; color: #14110f;">
<span style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 14px; font-weight: 800; color: #c8451f; letter-spacing: .1em; border: 2px solid #c8451f; border-radius: 999px; padding: 3px 11px; margin-right: 10px;">02</span>
Exporting a Workflow
</h2>

<div style="height: 3px; width: 60px; background: #14110f; margin: 0 0 22px;"></div>

<p style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 17px; margin: 0 0 18px;">
In the workspace toolbar there is a button marked with a code icon, titled <b>export as Python script</b>. It sends the workflow the user currently has open to the compiling service and shows the script that comes back. In the dialog, one button downloads a zip and another copies the script. A copied script that imports from <code>texera_helpers</code> still needs the <code>texera_helpers.py</code> from the zip beside it to run. Nothing about the workflow changes, and nothing has to be running first. A <a style="color: #c8451f; font-weight: bold;" href="https://www.youtube.com/watch?v=Y4CjftuzfRQ">short video</a> walks through exporting a five-operator Iris workflow and running it locally.
</p>

<div style="margin: 34px 0;">
  <img src="/images/blog_hero/workflow-to-python-toolbar.png" alt="The workflow toolbar, with the export control sixth from the left" style="width: 60%; height: auto; display: block; margin: 0 auto; border-radius: 6px;">
  <p style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 14px; color: #5b5347; margin: 12px 0 0; text-align: center;">
    The sixth control, between the download and the info buttons.
  </p>
</div>

<h3 style="font-family: Georgia,'Times New Roman',serif; font-weight: 900; font-size: 22px; margin: 30px 0 10px;">What comes back</h3>

<p style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 17px; margin: 0 0 18px;">
A small workflow makes the result concrete. Take a CSV file scan of the Iris dataset, a filter on petal length, a sort on the same column, a limit, and a bar chart. This is what the button hands back:
</p>

<div style="margin: 40px 0; text-align: center;">
  <img src="/images/blog_hero/workflow-to-python-export.jpg" alt="The Texera workspace with the export modal open, showing the Python script generated from a five-operator workflow" style="width: 100%; height: auto; display: block; margin: 0 auto; border-radius: 12px;">
  <p style="font-size: 14px; color: #666; margin-top: 10px;">
    The script the workflow on the canvas produced, ready to download or copy. A comment names the operator behind every block.
  </p>
</div>


<p style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 17px; margin: 0 0 18px;">
It is pandas, with Plotly for the chart. Each operator appears as a comment naming the operator that produced the block below it, which is what makes the script readable next to the canvas it came from. Only pandas is imported for every script. Everything beyond it is asked of the operators actually in the plan, so a workflow that draws no chart never imports a plotting library.
</p>

<p style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 17px; margin: 0 0 18px;">
The one import from Texera is <code>texera_helpers</code>, a small module that ships in the zip beside the script. The script names the three helpers it calls, and each is there because the engine does something pandas does not. The scan reads each decimal column the way Java reads a number from text. The filter drops a row whose field is null and compares the rest the way the engine compares doubles. The sort first hands its input over as the engine hands a table to a Python operator. The scan also renames its columns to the names the schema gave them, which is what every downstream operator was configured against.
</p>

<h3 style="font-family: Georgia,'Times New Roman',serif; font-weight: 900; font-size: 22px; margin: 30px 0 10px;">What the export guarantees</h3>

<table class="td-initial" style="border: 2px solid #14110f; border-collapse: collapse; margin: 6px 0 26px; width: 100%;" role="presentation" cellspacing="0" cellpadding="0">
<tbody>
<tr>
<td style="padding: 16px 18px; background: #fbf7ef; border-bottom: 1px solid #e3dccd; font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 15.5px; vertical-align: top;"><b>One script, in run order.</b> The script reads top to bottom in the order the workflow executes, with a comment naming the operator behind every block.</td>
</tr>
<tr>
<td style="padding: 16px 18px; background: #fbf7ef; border-bottom: 1px solid #e3dccd; font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 15.5px; vertical-align: top;"><b>Nothing to install from Texera.</b> The zip holds <code>script.py</code> and the <code>texera_helpers.py</code> it imports from, so the unzipped folder runs with <code>python script.py</code>. Beyond that it needs pandas, with Plotly for a chart and scikit-learn or transformers for a model.</td>
</tr>
<tr>
<td style="padding: 16px 18px; background: #fbf7ef; border-bottom: 1px solid #e3dccd; font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 15.5px; vertical-align: top;"><b>Every branch ends in a result.</b> A table at the end of a branch is printed, labeled with the operator it came from. A chart is written to an HTML file beside the script.</td>
</tr>
<tr>
<td style="padding: 16px 18px; background: #fbf7ef; font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 15.5px; vertical-align: top;"><b>A gap is marked, not guessed.</b> An operator with no standalone form yet leaves a comment where its line would be. An operator downstream that reads its output fails at that point instead of running on quietly.</td>
</tr>
</tbody>
</table>

<h2 style="font-family: Georgia,'Times New Roman',serif; font-weight: 900; font-size: 32px; letter-spacing: -.01em; margin: 48px 0 6px; line-height: 1.1; color: #14110f;">
<span style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 14px; font-weight: 800; color: #c8451f; letter-spacing: .1em; border: 2px solid #c8451f; border-radius: 999px; padding: 3px 11px; margin-right: 10px;">03</span>
How the Translation Works
</h2>

<div style="height: 3px; width: 60px; background: #14110f; margin: 0 0 22px;"></div>

<p style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 17px; margin: 0 0 18px;">
An operator says how it reads outside the engine by implementing one trait, <code>StandaloneCodeGenerator</code>. Its central method returns a block of pandas, and beside it an operator can name the imports it needs, the shared helpers it calls, and, for a source, the file it reads. The block does not know the names of any variables. It refers to its inputs and outputs by position, as <code>in1df</code> and <code>out1df</code>, and the translator substitutes real names later. Sort's whole implementation builds a column list and an ascending list and emits one <code>sort_values</code> call.
</p>

<div style="margin: 40px 0; text-align: center;">
  <img src="/images/blog_hero/workflow-to-python-translation.png" alt="The export path from the editor through the compiling service to a standalone script" style="width: 90%; height: auto; display: block; margin: 0 auto; border-radius: 12px;">
  <p style="font-size: 14px; color: #666; margin-top: 10px;">
    The editor posts the plan, the translator walks it and asks each operator for its block, and the script comes back to the UI with the helpers module it imports.
  </p>
</div>

<h3 style="font-family: Georgia,'Times New Roman',serif; font-weight: 900; font-size: 22px; margin: 30px 0 10px;">One variable per output port</h3>

<p style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 17px; margin: 0 0 18px;">
The translator walks the plan in topological order, gives every output port of every operator its own variable, and replaces each block's placeholders with the variables its upstream neighbors were given. Working at the level of ports rather than operators is what makes an operator with two outputs, such as Split, come out right: each of its ports carries a different data frame to a different consumer. Inputs are resolved in the consuming operator's port order rather than the order the links happen to appear in the plan, so the build side and the probe side of a join cannot be swapped by how the user drew the edges.
</p>

<p style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 17px; margin: 0 0 18px;">
At the end the translator finds every port that no link consumes. A table there is printed, labeled with the operator it came from, so a workflow that branches prints each branch. A chart has already written its HTML file under a name taken from the operator, such as <code>bar_chart_1.html</code>.
</p>

<h3 style="font-family: Georgia,'Times New Roman',serif; font-weight: 900; font-size: 22px; margin: 30px 0 10px;">Helpers in a module of their own</h3>

<p style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 17px; margin: 0 0 18px;">
Some operators cannot be written as one pandas call and still match the engine. Java reads a number from text, trims whitespace and compares a NaN its own way, and an operator that does any of these needs a few lines of Python that do it Java's way. Those lines live in one module, <code>texera_helpers</code>, generated from the helper blocks the operators declare. The script imports only the names it calls, so the workflow's own code stays at the top of the file where a reader looks for it. The module comes from the same Texera that wrote the script, so the two always match. A test fails when the checked-in module falls behind the operators, and the translator refuses an operator whose helper the module does not hold.
</p>

<h3 style="font-family: Georgia,'Times New Roman',serif; font-weight: 900; font-size: 22px; margin: 30px 0 10px;">An operator with no standalone form</h3>

<p style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 17px; margin: 0 0 18px;">
This is the case worth being careful about. The translator writes a comment saying that the operator is not supported and names the variables that would have held its outputs. An operator downstream that reads one of those variables then fails where the gap is, loudly, instead of running to completion on a silently different pipeline. An unsupported operator at the end of a branch has nothing downstream to fail, so it leaves only the comment, and that branch prints nothing. That is what makes the export useful before every operator implements the trait.
</p>

<h2 style="font-family: Georgia,'Times New Roman',serif; font-weight: 900; font-size: 32px; letter-spacing: -.01em; margin: 48px 0 6px; line-height: 1.1; color: #14110f;">
<span style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 14px; font-weight: 800; color: #c8451f; letter-spacing: .1em; border: 2px solid #c8451f; border-radius: 999px; padding: 3px 11px; margin-right: 10px;">04</span>
Checking That the Script Agrees
</h2>

<div style="height: 3px; width: 60px; background: #14110f; margin: 0 0 22px;"></div>

<p style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 17px; margin: 0 0 18px;">
Every operator that implements the trait now has two descriptions of its own behavior, and nothing forces them to agree. Reviewing the two side by side does not scale, and it does not catch the cases that only appear on real data: how a null sorts, what an empty group produces, whether a column of integers survives a round trip with its type intact.
</p>

<div style="margin: 40px 0; text-align: center;">
  <img src="/images/blog_hero/workflow-to-python-verification.png" alt="The verification harness: one operator is run through the engine and as generated Python from the same input, and comparators check the two outputs port by port" style="width: 100%; height: auto; display: block; margin: 0 auto; border-radius: 12px;">
  <p style="font-size: 14px; color: #666; margin-top: 10px;">
    The same operator, the same input, two paths. The engine's answer is the reference the generated script is measured against.
  </p>
</div>

<h3 style="font-family: Georgia,'Times New Roman',serif; font-weight: 900; font-size: 22px; margin: 30px 0 10px;">Run it two ways, compare the outputs</h3>

<p style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 17px; margin: 0 0 18px;">
One path drives the operator through the engine's own execution, the way a running workflow would. The other takes the generated block, wraps it in a script, and runs it in a Python subprocess. The comparison is per output port and by kind of data: tables column by column with their types, a model by unpickling both sides and checking that they predict the same thing, and a chart by the Plotly figure each path built, falling back to the HTML when a path drew a reason page instead of a figure. An image, a word cloud and a nested table have no figure to read, so they are always compared as HTML. The suite reports one result per operator, named after the operator and how it was verified, or marked as flagged with the reason.
</p>

<p style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 17px; margin: 0 0 18px;">
On the most recent full run the suite covered <b>151 operators</b>, and <b>149 agreed on both paths</b>. The other two are withheld, and each states its reason in the report rather than being quietly absent.
</p>

<table class="td-initial" style="border: 2px solid #14110f; border-collapse: collapse; margin: 6px 0 26px; width: 100%;" role="presentation" cellspacing="0" cellpadding="0">
<tbody>
<tr>
<td style="padding: 16px 18px; background: #fbf7ef; border-bottom: 1px solid #e3dccd; font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 15.5px; vertical-align: top;"><b>One fetches a live URL</b> over the network, so it has no fixed answer to compare against.</td>
</tr>
<tr>
<td style="padding: 16px 18px; background: #fbf7ef; font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 15.5px; vertical-align: top;"><b>One is a placeholder operator</b> with no physical execution at all.</td>
</tr>
</tbody>
</table>

<div style="background: #eef2f0; border-left: 4px solid #1f6b5c; padding: 18px 22px; margin: 24px 0; font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 16px; border-radius: 0 8px 8px 0;">
It is worth being precise about what this proves. The comparison shows that the two paths agree, not that the operator is correct. Correctness of the operator belongs in its own tests. What the harness rules out is the failure the export itself introduces, which is a script that departs from the workflow it was made from.
</div>

<h3 style="font-family: Georgia,'Times New Roman',serif; font-weight: 900; font-size: 22px; margin: 30px 0 10px;">What it is for, day to day</h3>

<p style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 17px; margin: 0 0 18px;">
The harness has a second use, which turned out to matter more than the first. It is the step that tells a contributor their standalone code is finished. The suite finds a new operator the moment it is registered, builds a configuration from the operator's own schema, runs it both ways, and turns a disagreement into a failing test on the pull request rather than a bug a user finds in an exported script months later. Because these runs launch Python subprocesses, they run in continuous integration only on a pull request that could change their result.
</p>

<h2 style="font-family: Georgia,'Times New Roman',serif; font-weight: 900; font-size: 32px; letter-spacing: -.01em; margin: 48px 0 6px; line-height: 1.1; color: #14110f;">
<span style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 14px; font-weight: 800; color: #c8451f; letter-spacing: .1em; border: 2px solid #c8451f; border-radius: 999px; padding: 3px 11px; margin-right: 10px;">05</span>
What It Covers, and What It Does Not
</h2>

<div style="height: 3px; width: 60px; background: #14110f; margin: 0 0 22px;"></div>

<h3 style="font-family: Georgia,'Times New Roman',serif; font-weight: 900; font-size: 22px; margin: 30px 0 10px;">The families that export today</h3>

<p style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 17px; margin: 0 0 18px;">
They are the ones a typical workflow is made of: the relational and text operators, sampling, the file and table sources, the visualizations, and the machine learning operators, including the scikit-learn families and the Hugging Face models. Ninety-six operator classes write their own standalone code, and a further 55 scikit-learn descriptors inherit theirs from shared base classes.
</p>

<h3 style="font-family: Georgia,'Times New Roman',serif; font-weight: 900; font-size: 22px; margin: 30px 0 10px;">The operators that leave a gap</h3>

<p style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 17px; margin: 0 0 18px;">
Some operators are outside what a single file can reasonably do. A user-defined function does not export in any of its languages: the Java and R ones have no pandas form at all, and a Python one is written against the engine's own operator API, a class with a <code>process_tuple</code> method, rather than against a data frame. The Twitter and Reddit sources need credentials and a live service. The database sources need a connection the script has no way to reproduce. A few more have no standalone form yet: the loop operators, the file lister, the table reducer, the Python lambda and the Hugging Face inference operator. In each case a comment in the script says so at the point where the line would have been.
</p>

<h3 style="font-family: Georgia,'Times New Roman',serif; font-weight: 900; font-size: 22px; margin: 30px 0 10px;">Two limits worth stating plainly</h3>

<p style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 17px; margin: 0 0 18px;">
The script is sequential. The engine's parallelism is a property of the runtime, not of the operators, so the script computes the same answer without the engine's distribution. And a file source is written as a plain file name, on the assumption that the file sits beside the script, because a Texera resource URI means nothing outside the system. Someone exporting a workflow that reads a dataset should expect to put the file next to the script, or to edit that one line. Where two sources read files with the same name, or one shares a name with a file in the zip, the script reads the later one under a numbered name such as <code>data-2.csv</code>, and the export dialog says which file to save under which name.
</p>

<div style="background: #2a241d; color: #f4efe6; border-radius: 16px; padding: 38px 40px; margin: 36px 0 0; text-align: center;">
<h2 style="font-family: Georgia,'Times New Roman',serif; font-weight: 900; font-size: 28px; margin: 0 0 12px; color: #fbf7ef;">
Where This Goes Next
</h2>

<p style="font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 16px; color: #cbc1b1; margin: 0 auto 22px; max-width: 680px;">
The export landed as a series of changes, one operator family at a time, each with its parity tests. A contributor adding an operator now starts from the <a style="color: #f4efe6; font-weight: bold;" href="https://github.com/apache/texera/blob/main/docs/contribution-guidelines/guide-to-add-a-new-operator.md">guide to adding a new operator</a>, which says what the export and the harness ask of it. Development is tracked on GitHub, and design discussion happens there and on <a style="color: #f4efe6; font-weight: bold;" href="https://lists.apache.org/list.html?dev@texera.apache.org">dev@texera.apache.org</a>.
</p>

<a style="display: inline-block; background: #c8451f; color: #fff; font-weight: 800; letter-spacing: .04em; text-decoration: none; padding: 14px 30px; border-radius: 999px; font-family: 'Helvetica Neue',Arial,sans-serif; font-size: 15px;" href="https://github.com/apache/texera/issues/8325" target="_blank" rel="noopener">Follow the work on issue #8325</a>
</div>

</div>

<p style="text-align: center; font-family: Georgia,'Times New Roman',serif; font-style: italic; font-size: 19px; padding: 40px 44px 52px; margin: 0; background: #ffffff; color: #5b5347;">
If you export a workflow and the script does not do what the canvas did, that is a bug worth reporting, and the harness is where its fix will be pinned.
</p>

</div>
