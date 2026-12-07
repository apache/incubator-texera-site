---
title: "Introducing Python UDF UI Parameters in Texera"
linkTitle: "Python UDF UI Parameters"
slug: "python-udf-ui-parameters"
date: 2026-12-07
author: Carlos Ernesto Alvarez Berumen
description: "Expose settings in a Python UDF so the person running the workflow can change values from the property panel."
images:
  - /images/blog_hero/python-udf-ui-parameters.png
tags: ["python", "udf", "ui-parameters", "workflows"]
---

<style>
.ui-parameter-feature{font-family:"Helvetica Neue",Arial,sans-serif;color:#14110f;background:#fff;line-height:1.65;padding:24px 44px 40px}
.ui-parameter-feature>.feature-kicker+p{font-family:Georgia,"Times New Roman",serif;font-size:21px;line-height:1.5}
.ui-parameter-feature p,.ui-parameter-feature li{font-size:17px;line-height:1.65}
.ui-parameter-feature h2{font-family:Georgia,"Times New Roman",serif;font-weight:900;font-size:32px;letter-spacing:-.01em;margin:48px 0 6px;line-height:1.1;color:#14110f}
.ui-parameter-feature h2::after{content:"";display:block;width:60px;height:3px;background:#14110f;margin:6px 0 22px}
.ui-parameter-feature .section-number{font-family:"Helvetica Neue",Arial,sans-serif;font-size:14px;font-weight:800;color:#c8451f;letter-spacing:.1em;border:2px solid #c8451f;border-radius:999px;padding:3px 11px;margin-right:10px;white-space:nowrap}
.ui-parameter-feature pre{background:#fbf7ef;border:2px solid #14110f;border-radius:10px;padding:16px 18px;margin:20px 0 24px;font-size:14.5px;white-space:pre-wrap;overflow-wrap:anywhere}
.ui-parameter-feature pre code{font-size:inherit;white-space:inherit}
.ui-parameter-feature .csv-example{width:fit-content;min-width:9rem;padding:10px 16px}
.ui-parameter-feature figure{margin:26px 0 30px}
.ui-parameter-feature img{max-width:100%;height:auto;display:block;margin:0 auto;border:1px solid #ddd;border-radius:10px}
.ui-parameter-feature figcaption{font-size:14px;line-height:1.5;text-align:center;font-style:italic;color:#5b5347;margin-top:8px}
.ui-parameter-feature table{width:100%;margin:24px 0;border-collapse:collapse}
.ui-parameter-feature th,.ui-parameter-feature td{padding:12px;border:1px solid #ddd}
.ui-parameter-feature th{background:#fbf7ef}
.ui-parameter-feature .feature-kicker{font-family:"Helvetica Neue",Arial,sans-serif;font-size:14px!important;font-weight:800;letter-spacing:.08em;text-transform:uppercase;color:#c8451f;margin:0 0 28px}
@media(max-width:600px){.ui-parameter-feature{padding:12px 4px 24px}.ui-parameter-feature h2{font-size:27px;line-height:1.35}.ui-parameter-feature pre{padding:12px;font-size:12px}.ui-parameter-feature p,.ui-parameter-feature li{font-size:16px}}
</style>

<div class="ui-parameter-feature">

<figure>
<img alt="Python UDF editor on the left and Parameters panel on the right" src="/images/blog_hero/python-udf-ui-parameters.png"/>
<figcaption>Declaring <code>threshold</code> in the script (left) adds a row to the Parameters panel (right), where its value is 0.5.</figcaption>
</figure>

<p class="feature-kicker"><strong>Feature Introduction · Apache Texera</strong></p>

<p>Python user-defined functions (UDFs) let the UDF author add custom logic to Texera. The person running the workflow may want to change a score threshold, a maximum number of results, or a switch for an optional step between runs.</p>

<p>With Python UDF UI parameters in Texera 1.3, the UDF author defines each parameter in the script. The person running the workflow can set its value in the operator’s <strong>Parameters</strong> panel and rerun the workflow without editing the script.</p>

<p>Python UDF UI parameters are available on the Python UDF, 2-in Python UDF, and 1-out Python UDF operators. The supported classes are <code>ProcessTupleOperator</code>, <code>ProcessBatchOperator</code>, <code>ProcessTableOperator</code>, and <code>GenerateOperator</code>.</p>

<h2><span class="section-number">01</span> Expose a score threshold</h2>

<p>In this example, the UDF author exposes the cutoff for a numeric <code>score</code> column. The Python UDF expects each score to be present and passes through records that meet the threshold.</p>

{{< highlight python >}}
from pytexera import *

class ProcessTupleOperator(UDFOperatorV2):
    @overrides
    def open(self) -> None:
        self.threshold = self.UiParameter(
            "threshold", AttributeType.DOUBLE
        ).value

    @overrides
    def process_tuple(
        self, tuple_: Tuple, port: int
    ) -> Iterator[Optional[TupleLike]]:
        if tuple_["score"] >= self.threshold:
            yield tuple_
{{< /highlight >}}

<p>The declaration gives the parameter a name, <code>threshold</code>, and a type, <code>AttributeType.DOUBLE</code>. Texera detects the declaration in <code>open()</code> and shows a corresponding row in the property panel. The <code>.value</code> property supplies the converted number to the UDF when it opens. The tuple-processing method then uses that value for each record.</p>

<h2><span class="section-number">02</span> Change the value and rerun</h2>

<p>For a small input you can reproduce, save the following as a CSV file:</p>

<pre class="csv-example"><code>score
0.42
0.76
0.91
</code></pre>

<p>Then configure the workflow:</p>

<ol>
<li>
<p>Upload the CSV to a dataset. Add a <strong>CSV File Scan</strong> operator, select the uploaded CSV in its <strong>File</strong> field, and leave <strong>Header</strong> enabled. The operator infers <code>score</code> as a <strong>double</strong>. Connect its output to a <strong>Python UDF</strong>.</p>
</li>
<li>
<p>Paste the code above into the UDF’s code editor. Keep <strong>Retain input columns</strong> enabled to carry <code>score</code> into the output.</p>
</li>
<li>
<p>In the <strong>Parameters</strong> panel, enter <code>0.5</code> in the Value field for <code>threshold</code>.</p>
</li>
<li>
<p>Run the workflow and inspect the Python UDF’s output in the results panel.</p>
</li>
<li>
<p>Change the value to <code>0.8</code> and rerun the workflow.</p>
</li>
</ol>

<figure>
<img alt="Changing the threshold value to 0.8" src="/images/blog_hero/python-udf-ui-parameters-value.png"/>
<figcaption>The Value field shows <code>0.8</code> before the second run.</figcaption>
</figure>

<p>With the example CSV, expect these results from the two runs.</p>

<table>
<thead>
<tr>
<th>Threshold entered in the panel</th>
<th>Scores retained</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>0.5</code></td>
<td><code>0.76</code>, <code>0.91</code></td>
</tr>
<tr>
<td><code>0.8</code></td>
<td><code>0.91</code></td>
</tr>
</tbody>
</table>

<h2><span class="section-number">03</span> Add parameters from the panel</h2>

<p>You can also start in the UI. Choose <strong>Add parameter</strong>, enter a name, select a type, and confirm. Texera adds the declaration to <code>open()</code> and creates the method if needed.</p>

<figure>
<img alt="Adding an integer max_results parameter" src="/images/blog_hero/python-udf-ui-parameters-add.png"/>
<figcaption>Choosing integer for the new <code>max_results</code> parameter.</figcaption>
</figure>

<p>For an integer named <code>max_results</code>, Texera inserts this line.</p>

{{< highlight python >}}
self.max_results = self.UiParameter(name="max_results", type=AttributeType.INT).value
{{< /highlight >}}

<p>Read <code>self.max_results</code> in the processing code to use the value entered in the panel. Both keyword arguments, as shown here, and positional arguments, as in the threshold example, work.</p>

<h3>Good to know</h3>

<ul>
<li><strong>Name</strong> and <strong>Type</strong> come from the script and are read-only in the panel. <strong>Value</strong> is editable.</li>
<li>Editing a declaration updates its row. Texera keeps existing values by name, so enter a new value if you rename a parameter.</li>
<li>Commented-out declarations do not appear in the panel.</li>
</ul>

<h2><span class="section-number">04</span> Choose a type that matches the setting</h2>

<p>Enter a value as text in the panel. Texera converts it to the declared type when the UDF opens.</p>

<table>
<thead>
<tr><th scope="col">Type</th><th scope="col">Example value</th></tr>
</thead>
<tbody>
<tr><td><code>STRING</code></td><td><code>high</code></td></tr>
<tr><td><code>INT</code> or <code>LONG</code></td><td><code>10</code></td></tr>
<tr><td><code>DOUBLE</code></td><td><code>0.5</code></td></tr>
<tr><td><code>BOOL</code></td><td><code>true</code> or <code>false</code> (case-insensitive)</td></tr>
<tr><td><code>TIMESTAMP</code></td><td><code>2026-11-17T09:00:00Z</code> (ISO 8601)</td></tr>
</tbody>
</table>

<p>Texera treats timestamps without a time zone as UTC. Empty text is valid for <code>STRING</code>. Other types require a value that can be converted. The UDF author can enforce additional rules in the script, such as requiring the threshold to be between zero and one.</p>

<h2><span class="section-number">05</span> Learn more</h2>

<p>In Texera 1.3, Python Lambda Function and Python Table Reducer are separate operators outside the scope of Python UDF UI parameters. See the <a href="https://github.com/apache/texera/blob/v1.3.0-incubating/docs/reference/operators/user-defined-functions/python/_index.md#ui-parameters">parameter reference</a>, the <a href="https://github.com/apache/texera/blob/v1.3.0-incubating/docs/tutorials/guide-to-use-python-udf.md">Python UDF tutorial</a>, or the <a href="https://github.com/apache/texera/pull/5912">implementation PR</a> for more details.</p>

<p>Try exposing one setting you regularly change in a Python UDF and share how it works for your workflow with the <a href="/community/">Texera community</a>.</p>

</div>
