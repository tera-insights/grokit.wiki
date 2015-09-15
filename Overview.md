<h1 id="introduction">Introduction</h1>

<p><strong>Rgrokit</strong> is a collection of <strong>R</strong> packages intended to interface with the <strong>grokit</strong> software published by Tera Insights. The primary purpose of these libraries is to act as a front-end for writing, running, and viewing database queries performed by <strong>grokit</strong>. Additional tools include visualization of native <strong>R</strong> objects and limited <strong>R</strong> to <strong>C++</strong> cross compilation. It is recommended that these packages be used online at <a href="terainsights.net">Tera Insights</a>; offline usage is supported but has limited functionality and is primarily employed for debugging. </p>

<p><div class="toc">
<ul>
<li><a href="#introduction">Introduction</a></li>
<li><a href="#gtbase">gtBase</a><ul>
<li><a href="#data">Data</a></li>
<li><a href="#templates">Templates</a><ul>
<li><a href="#types">Types</a></li>
</ul>
</li>
<li><a href="#expressions">Expressions</a><ul>
<li><a href="#constants">Constants</a></li>
<li><a href="#variables">Variables</a></li>
<li><a href="#operators">Operators</a></li>
<li><a href="#function-call">Function Call</a><ul>
<li><a href="#dot-function">Dot Function</a></li>
</ul>
</li>
<li><a href="#udf-call">UDF Call</a></li>
<li><a href="#ternary-conditional-operator">Ternary Conditional Operator</a></li>
<li><a href="#control-stuctures">Control Stuctures</a></li>
<li><a href="#method">Method</a></li>
</ul>
</li>
<li><a href="#Waypoints">Waypoints</a><ul>
<li><a href="#gi">GI</a></li>
<li><a href="#gla">GLA</a></li>
<li><a href="#filter">Filter</a></li>
<li><a href="#gf">GF</a></li>
<li><a href="#generator">Generator</a></li>
<li><a href="#gt">GT</a></li>
<li><a href="#join">Join</a></li>
</ul>
</li>
<li><a href="#inputs-and-outputs">Inputs and Outputs</a></li>
<li><a href="#usage-notes">Usage Notes</a></li>
<li><a href="#results">Results</a></li>
<li><a href="#tutorials">Tutorials</a><ul>
<li><a href="#basic-query">Basic Query</a></li>
<li><a href="#tpc-h-benchmarks">TPC-H Benchmarks</a><ul>
<li><a href="#pricing-summary-report">Pricing Summary Report</a></li>
<li><a href="#minimum-cost-supplier">Minimum Cost Supplier</a></li>
<li><a href="#shipping-priority-queue">Shipping Priority Queue</a></li>
<li><a href="#local-supplier-volume">Local Supplier Volume</a></li>
<li><a href="#forecasting-revenue-change">Forecasting Revenue Change</a></li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
<li><a href="#gtstats">gtStats</a></li>
<li><a href="#gttranslator">gtTranslator</a><ul>
<li><a href="#arguments">Arguments</a></li>
<li><a href="#statements">Statements</a><ul>
<li><a href="#constant">Constant</a></li>
<li><a href="#declaration">Declaration</a></li>
<li><a href="#assignment">Assignment</a></li>
<li><a href="#for-eacheach">For-EachEach</a></li>
<li><a href="#loops">Loops</a></li>
<li><a href="#control">Control</a></li>
<li><a href="#switch">Switch</a></li>
<li><a href="#locals">Locals</a></li>
<li><a href="#return">Return</a></li>
<li><a href="#block">Block</a></li>
<li><a href="#expression">Expression</a></li>
</ul>
</li>
<li><a href="#expressions-1">Expressions</a><ul>
<li><a href="#constants-1">Constants</a></li>
<li><a href="#variables-1">Variables</a></li>
<li><a href="#types-1">Types</a></li>
<li><a href="#field-access">Field Access</a></li>
<li><a href="#operators-1">Operators</a></li>
<li><a href="#functions">Functions</a></li>
<li><a href="#casting">Casting</a></li>
</ul>
</li>
<li><a href="#tutorials-1">Tutorials</a><ul>
<li><a href="#average-value">Average Value</a></li>
<li><a href="#linear-regression">Linear Regression</a></li>
</ul>
</li>
</ul>
</li>
</ul>
</div>
</p>



<h1 id="gtbase">gtBase</h1>

<p>Short for <strong>grokit base</strong>, this library establishes the basic waypoint scheme used in queries  and provides access to several aggregate functions. Expanding upon the former, the <strong>datapath</strong> system employed by <strong>Grokit</strong> pipelines the data through a series of waypoints at which various types of computation are performed. These waypoints can be thought of roughly equivalent to sub-queries in <strong>SQL</strong> and the overall structure of a query can be visualized as an inverted tree, as demonstrated later. As a pre-cursor to the overview of the waypoint system, first the individual components of them must be discussed.</p>

<blockquote>
  <p>It should be noted that no actual computation using the data is done using <strong>rgrokit</strong>. The <strong>R</strong> code formats a user query and calls a system command to begin <strong>datapath</strong> once a result is desired. As such, some basic checks are impossible to perform, one key example being type checking. It may be the case that a user will write a query using <strong>rgrokit</strong> that has an error in the first line with an exception not be thrown until the very end of query when the query is actually run. Because of this, it is highly recommended that the user run the queries using either the online application or in batches. Interactive use is offered with no guarantees and while it will be at least as good as batch use, there are few benefits.</p>
</blockquote>



<h2 id="data">Data</h2>

<p>Implemented in <strong>R</strong> using the <strong>S3</strong> class system, each waypoint has class <strong>data</strong> and at least one additional class describing which type of waypoint it represents. Although every waypoint is characterized by the output of tuples, the method of computation and required inputs var,; the various classifications of which are described below. When constructed organically by the provided functions, every instance of <strong>data</strong> exists as a <strong>list</strong> and is guaranteed an element <strong>schema</strong> which is a named <strong>character</strong> whose names correspond to the attribute names of the dataset represented. For those unfamiliar with tabular data, these attribute names can be thought of as the column names of a <strong>data frame</strong>. Each row represents a tuple. To query the available attributes of object  <strong>x</strong> with class <strong>data</strong>, simply use <code>names(x$schema)</code>.</p>

<blockquote>
  <p>For those interested in the back-end functionality:</p>
  
  <p>The actual elements of <strong>schema</strong> are attributes used by the system in the back-end, which can sometimes differ from those that the user is exposed to, typically for the sake of user convenience. Although the user generally does need to be aware of these, nonetheless one example for the curious is that a <strong>join</strong> on two attributes will seemingly retain both attributes, although in truth only the one on the left is actually kept.</p>
</blockquote>



<h2 id="templates">Templates</h2>

<p>Similar to the templating mechanism in <strong>C++</strong>, each waypoint is passed template parameters in addition to the inputs, which are used to further customize the functionality of that waypoint. The pairing of a waypoint and its templates is referred to as a <strong>templated function</strong> and exists independently of the data that the waypoint will process. One basic example is the <code>sep</code> argument in <code>ReadCSV</code>, which is used in the same manner as in <code>base::read.csv</code>. As in this example, the user is typically not directly exposed to templates and instead specifies them using arguments in the provided functions. As in <strong>C++</strong>, each template parameter is either a type or a constant value, although there are less restrictions on the format of such a constant than in <strong>C++</strong>. Similar to <strong>R</strong> and unlike <strong>C++</strong>, each template argument is usually required to have a fixed name, as template arguments are stored as associative arrays (i.e. a list in <strong>R</strong>).</p>



<h3 id="types">Types</h3>

<p>Although less visual to the typical user than templated function, <strong>rgrokit</strong> also supports a type system in which <em>every</em> type can be though of as templated, although some types do not require any actual template arguments. In general, templated types are specified by either a single symbol, such as <code>integer</code>, or a call. Within such a call, each argument should be appropriately named and either a literal value or a templated type itself. Within <strong>gtBase</strong>, types are currently used only in <strong>ReadCSV</strong>. Below are some commonly used types:</p>

<table>
<thead>
<tr>
  <th>Name</th>
  <th>Description</th>
  <th>Template Arguments</th>
</tr>
</thead>
<tbody><tr>
  <td>Int</td>
  <td>32-bit signed integer</td>
  <td>N/A</td>
</tr>
<tr>
  <td>Double</td>
  <td>64-bit signed double</td>
  <td>N/A</td>
</tr>
<tr>
  <td>Category</td>
  <td>A static enumeration</td>
  <td><code>dict</code>, <code>values</code>, <code>start.at</code></td>
</tr>
<tr>
  <td>Factor</td>
  <td>A dynamic enumeration</td>
  <td><code>dict</code></td>
</tr>
<tr>
  <td>Vector</td>
  <td>A fixed-size vector</td>
  <td><code>size</code>, <code>direction</code>, <code>type</code></td>
</tr>
<tr>
  <td>Matrix</td>
  <td>A fixed-size matrix</td>
  <td><code>nrow</code>, <code>ncol</code>, <code>type</code></td>
</tr>
</tbody></table>




<h2 id="expressions">Expressions</h2>

<p>At its most basic level, an expression is either a constant, an identifier, or a call. In the latter case, the call may be an operator such as <code>+</code> and each argument must itself be an expression. Some examples are <code>1</code>, <code>a</code>, <code>a + 1</code>, and <code>f(a + 1, b * 2)</code>. Because <code>R</code> is a functional language, it interprets many control structures as calls. For example, <code>if(a == 1) 2 else 3)</code> is equivalent to <code>`if`(a == 1, 2, 3)</code>. In fact, even the function declaration <code>f &lt;- function(x) { x + 1 }</code> is is expressible in this format as <code>`&lt;-`(f, `function`(x(), {x + 1}))</code>. In short, almost anything that <strong>R</strong> can interpret is parsed as an expression.</p>

<p>Within <strong>grokit base</strong> there are several uses for expressions that are discussed later. In general, each expression is evaluated within the environment of some waypoint. As such, the variables which can be referenced correspond to the names of the columns of said waypoint. In addition, every expression can be thought of as strongly typed and hence functions require certain types for their arguments. It should be noted that type checking occurs only at run-time. The following is a description of how expressions are interpreted for the purposes of this library:</p>



<h3 id="constants">Constants</h3>

<p>Constant values are translated as is. No discrepancy is marked between integer and doubles, e.g. <code>1L</code>, <code>1</code>, and <code>1.0</code> are equivalent. The supported classes are <strong>character</strong>, <strong>Date</strong>, <strong>numeric</strong>, and <strong>logical</strong>.</p>



<h3 id="variables">Variables</h3>

<p>Each variable is specified by a symbol and will be required to be an attribute of the data being used almost always.</p>



<h3 id="operators">Operators</h3>

<p>Due to the reliance on the native <strong>R</strong> parser, only a subset of operators valid in <strong>R</strong> are supported, although the purpose of some has been changed. It is important to note that every operator is restricted to certain types.</p>

<p>The following table is organized in a descending fashion based on precedence.</p>

<table>
<thead>
<tr>
  <th>Operator(s)</th>
  <th>Purpose</th>
  <th>Associativity<sup><a href="#one">1</a></sup></th>
</tr>
</thead>
<tbody><tr>
  <td>::</td>
  <td>Library Access</td>
  <td>Left-to-Right</td>
</tr>
<tr>
  <td><span>$</span></td>
  <td>Method Call</td>
  <td>Left-to-Right</td>
</tr>
<tr>
  <td>[</td>
  <td>UDF Call</td>
  <td>Left-to-Right</td>
</tr>
<tr>
  <td><span class="MathJax_Preview"></span><span class="MathJax" id="MathJax-Element-1-Frame" role="textbox" aria-readonly="true"><nobr><span class="math" id="MathJax-Span-1" style="width: 2.205em; display: inline-block;"><span style="display: inline-block; position: relative; width: 1.954em; height: 0px; font-size: 111%;"><span style="position: absolute; clip: rect(1.804em 1000.003em 3.106em -0.348em); top: -2.7em; left: 0.003em;"><span class="mrow" id="MathJax-Span-2"><span class="mo" id="MathJax-Span-3" style="font-family: MathJax_Main;">(</span><span class="mo" id="MathJax-Span-4" style="font-family: MathJax_Main;">⋯</span><span class="mo" id="MathJax-Span-5" style="font-family: MathJax_Main;">)</span></span><span style="display: inline-block; width: 0px; height: 2.705em;"></span></span></span><span style="border-left-width: 0.003em; border-left-style: solid; display: inline-block; overflow: hidden; width: 0px; height: 1.225em; vertical-align: -0.331em;"></span></span></nobr></span><script type="math/tex" id="MathJax-Element-1">(\cdots)</script></td>
  <td>Function Call<sup><a href="#two">2</a></sup></td>
  <td>Left-to-Right</td>
</tr>
<tr>
  <td>^</td>
  <td>Bitwise XOR</td>
  <td>Right-to-Left</td>
</tr>
<tr>
  <td>-, +</td>
  <td>Unary Plus, Minus</td>
  <td>Right-to-Left</td>
</tr>
<tr>
  <td><span class="MathJax_Preview"></span><span class="MathJax" id="MathJax-Element-2-Frame" role="textbox" aria-readonly="true"><nobr><span class="math" id="MathJax-Span-6" style="width: 3.506em; display: inline-block;"><span style="display: inline-block; position: relative; width: 3.156em; height: 0px; font-size: 111%;"><span style="position: absolute; clip: rect(1.804em 1000.003em 2.905em -0.398em); top: -2.7em; left: 0.003em;"><span class="mrow" id="MathJax-Span-7"><span class="mi" id="MathJax-Span-8" style="font-family: MathJax_Main;">%</span><span class="mo" id="MathJax-Span-9" style="font-family: MathJax_Main; padding-left: 0.153em;">⋯</span><span class="mi" id="MathJax-Span-10" style="font-family: MathJax_Main; padding-left: 0.153em;">%</span></span><span style="display: inline-block; width: 0px; height: 2.705em;"></span></span></span><span style="border-left-width: 0.003em; border-left-style: solid; display: inline-block; overflow: hidden; width: 0px; height: 1.003em; vertical-align: -0.108em;"></span></span></nobr></span><script type="math/tex" id="MathJax-Element-2">\%\cdots\%</script></td>
  <td>Various Operators</td>
  <td>Right-to-Left</td>
</tr>
<tr>
  <td>*, /</td>
  <td>Multiplication, Division</td>
  <td>Left-to-Right</td>
</tr>
<tr>
  <td>+, -</td>
  <td>Addition, Subtraction</td>
  <td>Left-to-Right</td>
</tr>
<tr>
  <td>&lt;, &gt;, &lt;=, &gt;=, ==, !=</td>
  <td>Comparison</td>
  <td>N/A<sup><a href="#three">3</a></sup></td>
</tr>
<tr>
  <td>!</td>
  <td>Logical Negation</td>
  <td>Right-to-Left</td>
</tr>
<tr>
  <td>&amp;&amp;, &amp;</td>
  <td>Logical, Bitwise AND</td>
  <td>Left-to-Right</td>
</tr>
<tr>
  <td>| |, |</td>
  <td>Logical, Bitwise OR</td>
  <td>Left-to-Right</td>
</tr>
</tbody></table>


<blockquote>
  <p>1: <a></a>Associativity refers to the parser and does not guarantee legality. For example, both <code>a[][]</code> and <code>a::b::c</code> are parsable but illegal. <br>
  2: <a></a>Technically not an operator, this appears as a note of its precedence. <br>
  3: <a></a>An expression such as <code>a &lt; b &lt; c</code> is not parsable and will result in an error during parsing.</p>
</blockquote>



<h3 id="function-call">Function Call</h3>

<p>A function call can appear throughout an expression, specified exactly as one would call a function in native <strong>R</strong>. Due to the non-existence of nested namespaces,the name of the function must either be a symbol or have a single scope operator, e.g. <code>a::b()</code>. Nested scope operators, as seen in <code>a::b::c()</code> will cause an error to be thrown. Note that these calls are performed using <strong>C++</strong>; as such, type checking occurs which may result in an error at run-time and no such function may take a variable number of arguments.</p>



<h4 id="dot-function">Dot Function</h4>

<p>The dot function, <code>.()</code>, can be used to perform evaluation within an expression in the environment of <strong>R</strong>. Requiring a single expression, it will immediately evaluate its argument and insert the result as a constant into the expression. Such a process is required to create values of some classes, such as <strong>Date</strong>, within an expression. The following demonstrates its usages.</p>



<pre class="prettyprint"><code class=" hljs haskell"><span class="hljs-preprocessor">## Filters the data on the condition b &lt; a</span>
<span class="hljs-typedef"><span class="hljs-keyword">data</span>[b &lt; a]</span>

<span class="hljs-preprocessor">## Filters the data on the condition b &lt; 4 </span>
<span class="hljs-title">a</span> &lt;- <span class="hljs-number">4</span>
<span class="hljs-typedef"><span class="hljs-keyword">data</span>[b &lt; .<span class="hljs-container">(<span class="hljs-title">a</span>)</span>]</span>

<span class="hljs-preprocessor">## b cannot be found an an error is thrown</span>
<span class="hljs-typedef"><span class="hljs-keyword">data</span>[.<span class="hljs-container">(<span class="hljs-title">b</span> &lt; <span class="hljs-title">a</span>)</span>]</span>
</code></pre>



<h3 id="udf-call">UDF Call</h3>

<p>In addition to standard function calls, the user also has access to user-defined functions. Such functions typically require template arguments and are much more generalized, one example of which is the ability to possibly take an arbitrary number of inputs. Such a call is represented in <strong>R</strong> via a combination of the subset operator and a standard call, e.g. <code>a[b = c](d)</code>. Recall from before that a templated function exists separately from its input and that this example should be conceptualized as a call to <code>a[b = c]</code> given a single argument <code>d</code>. Also, remember that template arguments are usually named; if this is the case, the user is required to use argument names in the call, <em>regardless of the ordering of the arguments</em>. Lastly, although some <strong>UDF</strong>s do not require any template arguments, the method in which they are called is the same, e.g. <code>a[](d)</code>. Due to the way in which expressions are parsed, <em>the call to <code>[</code> cannot be omitted</em>.</p>



<h3 id="ternary-conditional-operator">Ternary Conditional Operator</h3>

<p>Known as the ternary operator in most languages, the inline <code>if</code> expression is also supported, e.g. <code>1 + if (bool) 2 else 3 &gt; 4</code>. Unlike standard <strong>R</strong>, an <code>else</code> branch must be given and both return values must have the same type. Implicit type conversion is allowed, in which case the type of the first branch is used. For example, <code>if (FALSE) 1 else 2.5</code> will return 2. As a note of warning, the parser is greedy when deciding what to include in the branch expressions. The first example in this section is parsed such that the result of the conditional is <code>3 &gt; 4</code> when <code>a</code> evaluates to <code>TRUE</code>, which results in a type error as a boolean is not freely convertible to an integer. Parenthesis are required for the behavior in <code>1 + (if (a) 2 else 3) &gt; 4</code>. Users are recommended to <em>always</em> include parenthesis.</p>



<h3 id="control-stuctures">Control Stuctures</h3>

<p>While technically functions in <strong>R</strong>, loops, switch,es and conditionals are not supported.</p>



<h3 id="method">Method</h3>

<p>In general, a method is a function that is evaluated within a given environment. For those of you experienced with <strong>Java</strong> or <strong>C++</strong>, this is most likely already known. However, most <strong>R</strong> users probably have not come across a method call, although they are present in the form of <strong>reference classes</strong>. As such, they are called in the same way using the <code>$</code> operator, e.g. <code>a$b(c, d)</code>. In this example, the method <code>b</code> is called on <code>a</code> and given arguments <code>c</code> and <code>d</code>.</p>



<h2 id="Waypoints">Waypoints</h2>

<p>As discussed above, every waypoint exists as a <strong>list</strong> with class <strong>data</strong> in addition to at least one other class that differentiates the various classifications of waypoints. Currently, there exists the following types:</p>

<table>
<thead>
<tr>
  <th>Class</th>
  <th>Description</th>
  <th>Templated</th>
</tr>
</thead>
<tbody><tr>
  <td>GI</td>
  <td>The least standardized class, <strong>G</strong>eneralized <strong>I</strong>nputs read data from the disk.</td>
  <td>Yes</td>
</tr>
<tr>
  <td>GLA</td>
  <td><strong>G</strong>eneral <strong>L</strong>inear <strong>A</strong>ggregates are responsible for the majority of computation.</td>
  <td>Yes</td>
</tr>
<tr>
  <td>Filter</td>
  <td>Essentially the analogue of the subset operator <code>[</code> for waypoints.</td>
  <td>No</td>
</tr>
<tr>
  <td>GF</td>
  <td>A <strong>G</strong>eneralized <strong>F</strong>ilter is used for tasks too complex for a <strong>filter</strong> to handle.</td>
  <td>Yes</td>
</tr>
<tr>
  <td>Generator</td>
  <td>The simplest way in which new columns are appended to the data.</td>
  <td>No</td>
</tr>
<tr>
  <td>GT</td>
  <td><strong>G</strong>eneralized <strong>T</strong>ransforms can create new columns using previous results.</td>
  <td>Yes</td>
</tr>
<tr>
  <td>Join</td>
  <td>Combines two datasets row-by-row based on whether given attributes are equal.</td>
  <td>No</td>
</tr>
</tbody></table>




<h3 id="gi">GI</h3>

<p>To begin a query, first the dataset(s) must be read from the disk and then used as a source for various computation. This is the only type of waypoint that does not require input data. Examples include <code>Read</code>, <code>ReadCSV</code>, and <code>ReadGI</code>; which read relational, character-separated, and generalized data; respectively.</p>

<p>Also falling in this category is <code>as.data</code> which is responsible for transforming <strong>R</strong> objects such as <strong>data frames</strong> into datasets usable by the system. Beneath the surface, this is essentially a wrapper for serializing <code>R</code> objects, writing to the disk, and then calling <code>ReadCSV</code>.</p>



<h3 id="gla">GLA</h3>

<p>A <strong>GLA</strong> is a function that is arbitrarily parallelizable. As such, it is required that such a function return the same result regardless of the order in which it receives the tuples. With regards to aggregation, the waypoint maintains a state that is possibly altered while processing tuples and then returns information about that state. Additionally, <strong>GLA</strong>s are allowed to be iterable in which case they pass over the data multiple times. The specification of the inputs and outputs passed to a <strong>GLA</strong> are discussed below.</p>



<h3 id="filter">Filter</h3>

<p>Accessed using the subset operator, this waypoint filters the data based on a given boolean-valued expression. The expression is evaluated for each tuple in the input data and returns only those tuples for which the expression evaluated to <code>TRUE</code>.</p>

<p>Within <strong>R</strong>, the function <code>data.[</code> is responsible for the production of every <strong>filter</strong>. For example, the filter <code>a[b &gt; 3]</code> returns the subset of the data represented by <code>a</code> in which attribute <code>b</code> is greater than 3.</p>



<h3 id="gf">GF</h3>

<p>A more powerful version of the <strong>filter</strong> in which information about previous tuples can be used. One example is a random sampling in which the probability in which the probability of being selected is based on the number of tuples already selected. In contrast, a <strong>filter</strong> could not handle anything more complex than a simple random sample.</p>



<h3 id="generator">Generator</h3>

<p>Like a <strong>filter</strong>, a <strong>generator</strong> processes each tuple independently. Given a list of named expressions by the user, it evaluates the expressions for each tuples and appends the values under the given names. The <code>Generate</code> function is responsible for creation of all  such  waypoints.</p>

<p>Given data set <code>a</code>, <code>Generated(a, d = b + c, e = b * c)</code> appends two columns, labelled <code>d</code> and <code>e</code>, to the data represented by <code>a</code> and returns the result. The value of attribute <code>d</code> in any given row is equal to the value of attribute <code>b</code> in that row plus the value of attribute <code>c</code> in that row; the same is true for <code>e</code> with multiplication occuring instead of addition.</p>



<h3 id="gt">GT</h3>

<p>Functioning similarly to a <strong>Generator</strong>, a <strong>GT</strong> takes inputs from a single other waypoint and appends a constant number of values. However, it can also use the result of other waypoints and the values of previous tuples during computation. For example, one can produce a generalized linear model of the data using a <strong>GLA</strong> to produce the model and then use the model in a <strong>GT</strong> to perform prediction on an entirely new data set.</p>



<h3 id="join">Join</h3>

<p>In order to combine two datasets row-by-row, a <strong>join</strong> can be used. Given a number of attributes from one waypoint (the <em>left</em>) and the same amount of attributes from another (the <em>right</em>), the <strong>join</strong> will produce the subset of their Cartesian product in which the attributes from the left were each equal to the corresponding attribute of the right. In layman terms, the join will proceed through the left row-by-row. For each tuple, it will seek to match the given attributes to tuples in the right. Whenever it finds a match, it will concatenate the two matching tuples and add them to the result. If possible, the user should place the smalelr of the two tables on the right; doing so improves both run-time and memory usage.</p>

<p>In order to match values that are based on an expression and not a single attribute, it is necessary to first use a <strong>Generator</strong>.</p>

<p>A <span class="MathJax_Preview"></span><span class="MathJax" id="MathJax-Element-3-Frame" role="textbox" aria-readonly="true"><nobr><span class="math" id="MathJax-Span-11" style="width: 0.553em; display: inline-block;"><span style="display: inline-block; position: relative; width: 0.503em; height: 0px; font-size: 111%;"><span style="position: absolute; clip: rect(1.654em 1000.003em 2.655em -0.398em); top: -2.5em; left: 0.003em;"><span class="mrow" id="MathJax-Span-12"><span class="mi" id="MathJax-Span-13" style="font-family: MathJax_Math; font-style: italic;">θ</span></span><span style="display: inline-block; width: 0px; height: 2.505em;"></span></span></span><span style="border-left-width: 0.003em; border-left-style: solid; display: inline-block; overflow: hidden; width: 0px; height: 0.892em; vertical-align: -0.053em;"></span></span></nobr></span><script type="math/tex" id="MathJax-Element-3">\theta</script>-join can be performed using a join with no matching attributes given and filtering the result.</p>

<p>It is possible for a join to produce a table with more rows than either the left or the right, as demonstrated in the following.</p>

<table>
<thead>
<tr>
  <th>Left</th>
  <th></th>
  <th>Right</th>
  <th>​</th>
  <th>Join</th>
  <th>​</th>
  <th>​</th>
  <th>​</th>
  <th>​</th>
</tr>
</thead>
<tbody><tr>
  <td>ID1</td>
  <td>Name1</td>
  <td>ID2</td>
  <td>Name2</td>
  <td>ID1</td>
  <td>Name1</td>
  <td>ID2</td>
  <td>Name2</td>
  <td></td>
</tr>
<tr>
  <td>1</td>
  <td>A</td>
  <td>1</td>
  <td>Z</td>
  <td>1</td>
  <td>A</td>
  <td>1</td>
  <td>Z</td>
  <td></td>
</tr>
<tr>
  <td>1</td>
  <td>B</td>
  <td>1</td>
  <td>Y</td>
  <td>1</td>
  <td>A</td>
  <td>1</td>
  <td>Y</td>
  <td></td>
</tr>
<tr>
  <td>2</td>
  <td>A</td>
  <td>2</td>
  <td>Z</td>
  <td>1</td>
  <td>B</td>
  <td>1</td>
  <td>Z</td>
  <td></td>
</tr>
<tr>
  <td>2</td>
  <td>B</td>
  <td>2</td>
  <td>Y</td>
  <td>1</td>
  <td>B</td>
  <td>1</td>
  <td>Y</td>
  <td></td>
</tr>
<tr>
  <td>​</td>
  <td></td>
  <td></td>
  <td></td>
  <td>2</td>
  <td>A</td>
  <td>2</td>
  <td>Z</td>
  <td></td>
</tr>
<tr>
  <td>​</td>
  <td></td>
  <td></td>
  <td></td>
  <td>2</td>
  <td>A</td>
  <td>2</td>
  <td>Y</td>
  <td></td>
</tr>
<tr>
  <td>​</td>
  <td></td>
  <td></td>
  <td></td>
  <td>2</td>
  <td>B</td>
  <td>2</td>
  <td>Z</td>
  <td></td>
</tr>
<tr>
  <td>​</td>
  <td></td>
  <td></td>
  <td></td>
  <td>2</td>
  <td>B</td>
  <td>2</td>
  <td>Y</td>
  <td></td>
</tr>
</tbody></table>




<h2 id="inputs-and-outputs">Inputs and Outputs</h2>

<p>As previously mentioned, both <strong>GLA</strong>s and <strong>GT</strong>s have input data coming from another waypoint and outputs. Rather than receiving data directly from a previous waypoint, the user is usually allowed to transform the output between the point at which it was produced and where it is used as input. Consider <code>Median</code>, which is a very typical example of a function that constructs such a waypoint. The header is as follows:</p>



<pre class="prettyprint"><code class=" hljs livecodeserver">Median(data, <span class="hljs-built_in">number</span>.bins = <span class="hljs-number">1000</span>, <span class="hljs-built_in">sort</span>.threshold = <span class="hljs-number">1000</span>, inputs = AUTO, outputs = <span class="hljs-built_in">result</span>)</code></pre>

<p>The general format of these arguments, and not specifically for <code>Median</code>, is discussed below:</p>

<dl>
<dt>data</dt>
<dd>An object of class <strong>data</strong>, i.e. a waypoint, that is the source of the input.</dd>

<dt>number.bins, sort.threshold</dt>
<dd>Template arguments to the <strong>GLA</strong>.</dd>

<dt>inputs</dt>
<dd>Inputs should be a set of literal expressions, given as arguments in a call to <code>c</code> or possibly a single expression in the case of a single input. Examples include <code>c(a)</code>, <code>c(a, b + d)</code>, <code>a + b + d</code>, and <code>c(a, b, d)</code>, where <code>a</code>, <code>b</code>, and <code>d</code> are attributes of <code>data</code>. Although it would appear that using this format might result in errors because <code>a</code>, <code>b</code>, and <code>d</code> are not actual defined variables, the expressions are not fully evaluated within the scope of <strong>R</strong>.</dd>

<dt>outputs</dt>
<dd>Specified similarly to <code>inputs</code> except that only symbols, and not expressions, are allowed. These symbols are then used as the names of the attributes produced by this waypoint. For example, <code>c(a, b, d)</code> is allowed but not <code>c(a + b, d)</code>.</dd>
</dl>

<p>There are usually additional checks depending on the waypoint being constructed. For example, in <code>Median</code> the number of outputs must be one and both template arguments must be whole numbers.</p>

<p>In some extreme cases, not all of these arguments may be required. For example, <code>GLM</code> in <strong>gtStats</strong> and <code>GroupBy</code> do not take <code>inputs</code> as an argument. In addition, the structure of the templated arguments can be quite complex and even affect the inputs to the waypoints. For <code>Median</code>, the template arguments are simply two integers but in a  <code>GroupBy</code> the template argument <code>orderAtts</code> explicitly specifies additional inputs.</p>

<p>Lastly, quite often <code>inputs</code>, <code>outputs</code>, or both have a default value of <code>AUTO</code>; this is used simply as an internal keyword that is interpreted on a case-by-case basis and is discussed in the documentation for each waypoint function in which it appears. In the case of <code>Median</code>, <code>inputs = AUTO</code> is directive to use every attribute of <code>data</code> as an input to the <strong>GLA</strong>. If a default value other than <code>AUTO</code> appears, it is treated the same as if the user had supplied the value. In the above example, <code>outputs = result</code> simply means that the output of the waypoint is labelled as <code>result</code> unless the user supplies some other value.</p>



<h2 id="usage-notes">Usage Notes</h2>

<p>Currently, the re-use of a waypoint is disallowed. In addition, the names of the outputs for every waypoint must be distinct.</p>



<h2 id="results">Results</h2>

<p>The last step of the query is to write the result to the disk and additionally either import it into <strong>R</strong> or visualize it using the web application. Both <code>as.object</code> and <code>as.data.frame</code> will return the final result as an <strong>R</strong> object, either as a <strong>list</strong> or a <strong>data frame</strong>, respectively. The latter is not recommended for results that are <strong>JSON</strong> as the structure is not tabular like a data frame. In order to visualize the object, <code>View</code> is used.</p>

<p>In some cases, the user will want to store the result on the disk but not use it further. <code>Store</code> and <code>GetResult</code> will write the dataset represented by a waypoint to the disk, either as a binary relation or a text file, respectively. Currently supported formats for the text file are <code>.json</code>and <code>.csv</code>.</p>



<h2 id="tutorials">Tutorials</h2>



<h3 id="basic-query">Basic Query</h3>

<p>At its most basic level, a query will involve at least one <strong>Read</strong> waypoint and a <strong>result</strong> call. In order to perform any sort of computation on the data, it will involved at least one other waypoint, as demonstrated in the following:</p>



<pre class="prettyprint"><code class=" hljs oxygene"><span class="hljs-keyword">library</span>(gtBase) ## loads the <span class="hljs-keyword">library</span>

data &lt;- <span class="hljs-keyword">Read</span>(lineitem100g) ## data <span class="hljs-keyword">is</span> assigned a waypoint <span class="hljs-keyword">of</span> <span class="hljs-keyword">type</span> <span class="hljs-keyword">Read</span>

agg &lt;- Median(data, number.bins = <span class="hljs-number">100</span>, inputs = c(l_tax, l_extendedprice)) ## agg <span class="hljs-keyword">is</span> a GLA waypoint

View(agg) ## query <span class="hljs-keyword">has</span> been <span class="hljs-keyword">set</span>-up <span class="hljs-keyword">and</span> <span class="hljs-keyword">is</span> now run</code></pre>

<p>In this example, the median is computed for both the <code>l_tax</code> and <code>l_extendedprice</code> columns in the relational data labeled <code>lineitem100g</code>. The <code>Median</code> function requires two template arguments, <code>number.bins</code> and <code>sort.threshold</code>, the latter of which was given a default value.</p>



<h3 id="tpc-h-benchmarks">TPC-H Benchmarks</h3>

<p>The following queries are adapted from the benchmarks for <strong>TPC-H</strong>, which can be found <a href="http://www.tpc.org/tpch/spec/tpch2.17.0.pdf">here</a> in section 2.4. Although not crucial to the understanding of these queries, this document contains supplementary information such as queries written in an <strong>SQL</strong>-like language and a description of the data sets being used.</p>

<p>For those unfamiliar with the database operations <strong>Group By</strong> and <strong>Order By</strong>, a brief description can be found <a href="http://en.wikipedia.org/wiki/SQL#Queries">here</a>.</p>



<h4 id="pricing-summary-report">Pricing Summary Report</h4>

<p>This query first filters the data by selection only those tuples whose value of <code>l_shipdate</code> is at least 90 days before <code>1998-12-01</code>, employing the dot function to do so. Afterwards,  a group is constructed for each distinct pairing of <code>l_returnflag</code> and <code>l_linestatus</code> and various statistics are computed for each group.</p>

<p>The syntax for the <strong>GLA</strong> <code>GroupBy</code> can be quite complex. Currently, there are two supported formats, the other of which is used below. The abreviated form is used below and the next query will demonstrate the other.</p>



<pre class="prettyprint"><code class=" hljs mathematica">lineitem &lt;- <span class="hljs-keyword">Read</span>(lineitem1t)

selline &lt;- lineitem[l_shipdate &lt;= .(as.<span class="hljs-keyword">Date</span>(<span class="hljs-string">"1998-12-01"</span>)) - <span class="hljs-number">90</span>]

groupby &lt;- GroupBy(
  selline,
  group = c(rf = l_returnflag, ls = l_linestatus),
  sum_disc_price = <span class="hljs-keyword">Sum</span>(l_extendedprice * (<span class="hljs-number">1</span> - l_discount)),
  sum_charge = <span class="hljs-keyword">Sum</span>(l_extendedprice * (<span class="hljs-number">1</span> - l_discount) * (<span class="hljs-number">1</span> + l_tax)),
  avg_qty = Average(l_quantity),
  count_order = <span class="hljs-keyword">Count</span>(),
  sum_qty = <span class="hljs-keyword">Sum</span>(l_quantity),
  avg_price = Average(l_extendedprice),
  sum_base_price = <span class="hljs-keyword">Sum</span>(l_extendedprice),
  avg_disc = Average(l_discount)
)

orderby &lt;- OrderBy(
  groupby,
  asc(rf),
  dsc(ls),
  rank = rank
)

View(orderby)</code></pre>



<h4 id="minimum-cost-supplier">Minimum Cost Supplier</h4>

<p>In this next query, the minimum cost for each part whose name ends in “BRASS” and whose size is 15 is found and returned alongside information regarding the supplier for which the price was minimal. Of these suppliers, only the hundred with the largest account balance are returned. Only suppliers located in “Europe” are considered. Note that there may be be less than 100 suppliers depending on how the data was generated.</p>

<p>Because this query is rather complex, each part is labelled and discussed below.</p>



<pre class="prettyprint"><code class=" hljs scss">## Reads
part &lt;- <span class="hljs-function">Read(part1t)</span>
supplier &lt;- <span class="hljs-function">Read(supplier1t)</span>
partsupp &lt;- <span class="hljs-function">Read(partsupp1t)</span>
nation &lt;- <span class="hljs-function">Read(nation1t)</span>
region &lt;- <span class="hljs-function">Read(region1t)</span>

## Filters
selpart &lt;- part<span class="hljs-attr_selector">[match(p_type$ToString(), ".*BRASS") &amp;&amp; p_size == 15]</span>
selregion &lt;- region<span class="hljs-attr_selector">[r_name == "EUROPE"]</span>

## Joins
j1 &lt;- <span class="hljs-function">Join(nation, n_regionkey, selregion, r_regionkey)</span>
j2 &lt;- <span class="hljs-function">Join(supplier, s_nationkey, j1, n_nationkey)</span>
j3 &lt;- <span class="hljs-function">Join(partsupp, ps_partkey, selpart, p_partkey)</span>
j4 &lt;- <span class="hljs-function">Join(j3, ps_suppkey, j2, s_suppkey)</span>

## GLAs
groupby &lt;- <span class="hljs-function">GroupBy(j4,
                   group = p_partkey,
                   <span class="hljs-function">ExtremeTuples(inputs = <span class="hljs-function">c(s_acctbal, s_name, n_name, p_mfgr, s_address, s_phone, s_comment)</span>,
                                 <span class="hljs-function">min(ps_supplycost)</span>)</span>
                  )</span>

orderby &lt;- <span class="hljs-function">OrderBy(groupby, <span class="hljs-function">dsc(s_acctbal)</span>, <span class="hljs-function">asc(n_name)</span>, <span class="hljs-function">asc(s_name)</span>, <span class="hljs-function">asc(p_partkey)</span>, limit = <span class="hljs-number">100</span>)</span>

## Result
<span class="hljs-function">View(orderby)</span></code></pre>

<dl>
<dt>Reads</dt>
<dd>This section reads in the five relations that will be used.</dd>

<dt>Filters</dt>
<dd>The first filter selects the parts whose names end in “BRASS” and whose size is 15. This is done by calling the <code>ToString</code> method on the <code>p_type</code> attribute and then comparing it to a regular expression using <code>match</code> in addition to checking that <code>p_size == 15</code>.</dd>

<dd>The second filter selects the region whose name is “Europe”.</dd>

<dt>Joins</dt>
<dd>The first join is between nation and region by which only European nations are kept. This is done by matching the <code>n_regionkey</code> attribute to <code>r_regionkey</code> in <code>selregion</code>, which was filtered to only contain region keys corresponding to the “Europe” region. Because each region encompasses multiple countries, we know that <code>selregion</code> is smaller than <code>nation</code> and hence it goes on the right.</dd>

<dd>The next join proceeds in a similar fashion in order to select suppliers that are located in a country present in the first join, i.e. a country in the “Europe” region. Once again, we can ensure that the smaller table is on the right and do so.</dd>

<dd>Next, the suppliers of those parts in the previous filter are found. There are four suppliers per part and hence the suppliers are on the left in the join.</dd>

<dd>Lastly, the information regarding the location of each supplier is concatenated with the information for each supplier for each part. Choosing which table to put on the right is much more involved here than it was above. Initially, <code>part</code> is 20 times as large as <code>supplier</code> and hence <code>partsupp</code> is eighty times as large. However, <code>part</code> is filtered by a much stricter condition than <code>supplier</code> is.  Approximately one in five suppliers is chosen, as five out of 25 possible nations for a supplier are in “Europe”. Only around one in 250 parts is kept because there are 50 equally likely sizes and each type has a one fifth chance of ending in “BRASS”. Therefore,  <code>j3</code> is roughly <span class="MathJax_Preview"></span><span class="MathJax" id="MathJax-Element-4-Frame" role="textbox" aria-readonly="true"><nobr><span class="math" id="MathJax-Span-14" style="width: 2.455em; display: inline-block;"><span style="display: inline-block; position: relative; width: 2.205em; height: 0px; font-size: 111%;"><span style="position: absolute; clip: rect(1.204em 1000.003em 2.805em -0.348em); top: -2.25em; left: 0.003em;"><span class="mrow" id="MathJax-Span-15"><span class="mfrac" id="MathJax-Span-16" style="padding-left: 0.103em; padding-right: 0.103em;"><span style="display: inline-block; position: relative; width: 1.954em; height: 0px;"><span style="position: absolute; clip: rect(1.754em 1000.003em 2.555em -0.448em); top: -2.8em; left: 50%; margin-left: -0.898em;"><span class="mrow" id="MathJax-Span-17"><span class="mn" id="MathJax-Span-18" style="font-size: 70.7%; font-family: MathJax_Main;">4</span><span class="mo" id="MathJax-Span-19" style="font-size: 70.7%; font-family: MathJax_Main;">⋅</span><span class="mn" id="MathJax-Span-20" style="font-size: 70.7%; font-family: MathJax_Main;">20</span><span class="mo" id="MathJax-Span-21" style="font-size: 70.7%; font-family: MathJax_Main;">⋅</span><span class="mn" id="MathJax-Span-22" style="font-size: 70.7%; font-family: MathJax_Main;">5</span></span><span style="display: inline-block; width: 0px; height: 2.405em;"></span></span><span style="position: absolute; clip: rect(1.804em 1000.003em 2.555em -0.398em); top: -2.05em; left: 50%; margin-left: -0.548em;"><span class="mn" id="MathJax-Span-23" style="font-size: 70.7%; font-family: MathJax_Main;">250</span><span style="display: inline-block; width: 0px; height: 2.405em;"></span></span><span style="position: absolute; clip: rect(0.853em 1000.003em 1.204em -0.448em); top: -1.249em; left: 0.003em;"><span style="border-left-width: 1.954em; border-left-style: solid; display: inline-block; overflow: hidden; width: 0px; height: 1.25px; vertical-align: 0.003em;"></span><span style="display: inline-block; width: 0px; height: 1.054em;"></span></span></span></span></span><span style="display: inline-block; width: 0px; height: 2.255em;"></span></span></span><span style="border-left-width: 0.003em; border-left-style: solid; display: inline-block; overflow: hidden; width: 0px; height: 1.558em; vertical-align: -0.497em;"></span></span></nobr></span><script type="math/tex" id="MathJax-Element-4"> \frac{4 \cdot 20 \cdot 5}{250}</script> times as large as <code>j2</code> and hence <code>j2</code> is placed on the right.</dd>

<dt>GLAs</dt>
<dd>A GroupBy is performed based on <code>p_partkey</code>. For each distinct part, the lowest value of <code>ps_supplycost</code> is found and only those tuples that achieve this minimum are kept.</dd>

<dd>The final step of the query is to order the result based on <code>s_acctbal</code> in descending order and select the first hundred tuples.</dd>
</dl>



<h4 id="shipping-priority-queue">Shipping Priority Queue</h4>

<p>This query finds orders made by customers in the “Building” industry before <code>1995-03-15</code> that had the largest value.  Up to ten orders are returned, with the dates of those orders breaking ties between orders of equal value. </p>



<pre class="prettyprint"><code class=" hljs haskell"><span class="hljs-title">customer</span> &lt;- <span class="hljs-type">Read</span>(customer1t)
<span class="hljs-title">orders</span> &lt;- <span class="hljs-type">Read</span>(orders1t)
<span class="hljs-title">lineitem</span> &lt;- <span class="hljs-type">Read</span>(lineitem1t)

<span class="hljs-title">selcust</span> &lt;- customer[c_mktsegment == <span class="hljs-string">"BUILDING"</span>]
<span class="hljs-title">selord</span> &lt;- orders[o_orderdate &lt; .(<span class="hljs-keyword">as</span>.<span class="hljs-type">Date</span>(<span class="hljs-string">"1995-03-15"</span>))]
<span class="hljs-title">selline</span> &lt;- lineitem[l_shipdate &gt; .(<span class="hljs-keyword">as</span>.<span class="hljs-type">Date</span>(<span class="hljs-string">"1995-03-15"</span>))]

<span class="hljs-title">j1</span> &lt;- <span class="hljs-type">Join</span>(selord, o_custkey, selcust, c_custkey)
<span class="hljs-title">j2</span> &lt;- <span class="hljs-type">Join</span>(selline, l_orderkey, j1, o_orderkey)

<span class="hljs-title">groupby</span> &lt;- <span class="hljs-type">GroupBy</span>(j2,
                   group = c(l_orderkey, o_orderdate, o_shippriority),
                   revenue = <span class="hljs-type">Sum</span>(l_extendedprice * (<span class="hljs-number">1</span> - l_discount))
                  )

<span class="hljs-title">orderby</span> &lt;- <span class="hljs-type">OrderBy</span>(groupby, dsc(revenue), asc(o_orderdate), limit = <span class="hljs-number">10</span>)

<span class="hljs-type">View</span>(orderby)</code></pre>

<p>Originally, for each order there are between one and seven rows in <code>lineitem</code>, the exact number being random. Because <code>l_shipdate</code> is always greater than <code>o_orderdate</code> of the corresponding order, we can filter <code>lineitem</code> as above and make the second join more efficient. Also note that the the <code>selline</code> is the larger of the two tables and so it is placed on the left. </p>

<p>We can also nearly guarantee that in the smaller table is on the right for the first join as well. It is is given that the number of orders is exactly ten times the number of customers. Furthermore, approximately one in five customers is selected, as there are five equally likely industries for a customer to be a member of. Likewise, approximately one in two orders is selected, as each <code>o_orderdate</code> is randomly picked from a uniform distribution in which <code>1995-03-15</code> is near the middle. Therefore, <code>selord</code> is approximately 25 times as large as <code>selcust</code>.</p>

<p>Lastly, note that <code>o_orderdate</code> and <code>o_shippriority</code> are grouping attributes in addition to <code>l_orderkey</code>. For each order, both of these will be constant and hence the inclusion of them does not change how groups are formed. They are included so that they will be included in the final result. In general, this is how information about each group should be retained during a <strong>Group By</strong>.</p>



<h4 id="local-supplier-volume">Local Supplier Volume</h4>

<p>This query computes, for each Asian nation, how much internal trade there was in the year 1994. Here, internal trade refers to a transaction in which the customer and the supplier are in the same country. Each entry in <code>lineitem</code> is considered separately, independent of the others associated with the order it is part of.</p>



<pre class="prettyprint"><code class=" hljs haskell"><span class="hljs-title">customer</span> &lt;- <span class="hljs-type">Read</span>(customer1t)
<span class="hljs-title">orders</span> &lt;- <span class="hljs-type">Read</span>(orders1t)
<span class="hljs-title">lineitem</span> &lt;- <span class="hljs-type">Read</span>(lineitem1t)
<span class="hljs-title">supplier</span> &lt;- <span class="hljs-type">Read</span>(supplier1t)
<span class="hljs-title">nation</span> &lt;- <span class="hljs-type">Read</span>(nation1t)
<span class="hljs-title">region</span> &lt;- <span class="hljs-type">Read</span>(region1t)

<span class="hljs-title">selregion</span> &lt;- region[r_name == <span class="hljs-string">"ASIA"</span>]
<span class="hljs-title">selord</span> &lt;- orders[o_orderdate &gt;= .(<span class="hljs-keyword">as</span>.<span class="hljs-type">Date</span>(<span class="hljs-string">"1994-01-01"</span>)) &amp;&amp; o_orderdate &lt;= .(<span class="hljs-keyword">as</span>.<span class="hljs-type">Date</span>(<span class="hljs-string">"1995-01-01"</span>))]

<span class="hljs-title">j1</span> &lt;- <span class="hljs-type">Join</span>(nation, n_regionkey, selregion, r_regionkey)
<span class="hljs-title">j2</span> &lt;- <span class="hljs-type">Join</span>(customer, c_nationkey, j1, n_nationkey)
<span class="hljs-title">j3</span> &lt;- <span class="hljs-type">Join</span>(selord, o_orderkey, j2, c_custkey)
<span class="hljs-title">j4</span> &lt;- <span class="hljs-type">Join</span>(lineitem, l_orderkey, j3, o_orderkey)
<span class="hljs-title">j5</span> &lt;- <span class="hljs-type">Join</span>(j4, c(l_suppkey, c_nationkey), supplier, c(s_suppkey, s_nationkey))

<span class="hljs-title">groupby</span> &lt;- <span class="hljs-type">GroupBy</span>(j5,
                   group = n_name,
                   revenue = <span class="hljs-type">Sum</span>(l_extendedprice * (<span class="hljs-number">1</span> - l_discount))
                  )

<span class="hljs-title">orderby</span> &lt;- <span class="hljs-type">OrderBy</span>(groupby, dsc(revenue))

<span class="hljs-type">View</span>(orderby)</code></pre>

<p>The crux off the computation in this query is the joins and their efficiency. In order, the joins are used to selection cuntries in Asia, select customers in those countries, select their orders, select the entries in <code>lineitem</code> associated with each order, and, lastly, keep only those entries that are supplied intranationally. This last step is performed by using a multi-join; by joining on both <code>suppkey</code> and <code>nationkey</code> we are finding the supplier for each entry in <code>j4</code> and then keeping only those for which the country matches the origin of the order.</p>

<p>It is crucial that the last join is a multi-join between suppliers and orders. Had we combined the two tables before the last step, the result would have been monstrously large and infeasible to use. As mentioned before, it is possible for a join to produce a table much larger than either of its inputs. In this case, each supplier in a given country would be matched with every customer in that country. If a country had 100 thousand of each, the result would be 10 billion rows per country. However, this is avoided by waiting to merge the two until the end. Instead, we effectively look-up the supplier for each entry in <code>lineitem</code> and only take that entry into account if the supplier is in the country in which that entry was ordered.</p>



<h4 id="forecasting-revenue-change">Forecasting Revenue Change</h4>

<p>This query computes the additional revenue that would be brought in by not applying discount between 5% and 7% on items shipped in 1994 when less than 24 were bought at once.</p>



<pre class="prettyprint"><code class=" hljs haskell"><span class="hljs-title">lineitem</span> &lt;- <span class="hljs-type">Read</span>(lineitem1t)

<span class="hljs-title">selline</span> &lt;- lineitem[   l_shipdate &gt;= .(<span class="hljs-keyword">as</span>.<span class="hljs-type">Date</span>(<span class="hljs-string">"1994-01-01"</span>))
                    &amp;&amp; l_shipdate &lt;  .(<span class="hljs-keyword">as</span>.<span class="hljs-type">Date</span>(<span class="hljs-string">"1995-01-01"</span>))
                    &amp;&amp; l_discount &lt;= <span class="hljs-number">0.07</span>
                    &amp;&amp; l_discount &gt;= <span class="hljs-number">0.05</span>
                    &amp;&amp; l_quantity &lt;  <span class="hljs-number">24</span>]

<span class="hljs-title">agg</span> &lt;- <span class="hljs-type">Sum</span>(selline, l_extendedprice * l_discount, revenue)

<span class="hljs-type">View</span>(agg)</code></pre>



<h1 id="gtstats">gtStats</h1>

<p>Building upon <strong>gtBase</strong>, <strong>grokit statistics</strong> introduces several new <strong>GLA</strong>s with a focus on machine learning, including clustering and generalized linear models. Due to the complex nature of these algorithms, specifying the template arguments and inputs is a more involved process and one should carefully read their respective help pages before using them.</p>



<h1 id="gttranslator">gtTranslator</h1>

<p><strong>grokit translator</strong> makes it possible for the user to define <strong>GLA</strong>s in <strong>R</strong> and then have them cross-compiled to <strong>C++</strong> before being used in a query. Although this lacks the full flexibility of writing <strong>GLA</strong>s directly in the back-end, the user does gain partial access to template arguments. This translation is performed by the function <code>MakeGLA</code> which returns a function that has similar structure to other functions providing access to <strong>GLA</strong>s, such as <code>Median</code>.</p>

<p>The format of the arguments to <code>MakeGLA</code>resembles a hybrid between those of <code>setClass</code> and <code>setRefClass</code>, which are used to specify <strong>S4</strong> classes and <strong>reference classes</strong> respectively. Because each <strong>GLA</strong> is its own <strong>C++</strong> class, both types and fields must be specified, with the former also being given types.</p>

<p>Because <code>MakeGLA</code> relies heavily on the <strong>R</strong> parser to perform cross-compilation, many of its arguments are not fully evaluated before they are used. Therefore, it is imperative that the user passes literal <strong>R</strong> code when directed to. For example, the <code>representation</code> argument is required to be a call to <code>list</code>. It cannot be an identifier that represents a <code>list</code>.</p>



<h2 id="arguments">Arguments</h2>

<dl>
<dt>types</dt>
<dd>An unnamed call to <code>list</code> in which the elements are symbols. These symbols are used to label the input types to the <strong>GLA</strong> and can be later referenced in the <code>constants</code> arguments to provide access to template arguments.</dd>

<dt>constants</dt>
<dd>A named call to <code>list</code> in which the names correspond to the fields of the class that are constants. Values should either be constant-valued expressions, which requires them to not contain any identifiers, or be in the form of <code>a$b</code>, where <code>a</code> is an element of <code>types</code> and <code>b</code> is a property of the type that <code>a</code> represents.</dd>

<dt>representation</dt>
<dd>A named call to <code>list</code>in which the names correspond to the fields of the class that are not constants and the values evaluate to templated types as discussed below.</dd>

<dt>prototype</dt>
<dd>Either a literal call to <code>function</code> or an identifier of a previously constructed function. This function acts as the constructor of the class and while closely resembling the equivalent argument in <code>setClass</code>, it is much more flexible.</dd>

<dt>AddItem</dt>
<dd>Either a literal call to <code>function</code> or an identifier of a previously constructed function. The arguments of this function should be used as they would in other <strong>R</strong> functions. Each argument is allowed the option of being assigned a default value. If specified, the default value must be a templated type; this type is then used as the type of the parameter and is compared to the type of the input data to check for compatibility. If no default value is given, the type of the parameter is assumed to be the type of the input data. This function is called once for each tuple in the input data, with the first expression given being used as the first argument and so forth.</dd>

<dt>AddState</dt>
<dd>Either a literal call to <code>function</code> or an identifier of a previously constructed function with exactly one argument given. No default value should be given because the type of this parameter will always be the class of this <strong>GLA</strong>. As such, this argument will have fields that can be accessed in the body of this function using the <code>$</code> operator, which will act like the <strong>S4</strong> operator <code>@</code>. This function is used to combine two states that have been constructed on separate cores in parallel.</dd>

<dt>GetResult</dt>
<dd>Either a literal call to <code>function</code> or an identifier of a previously constructed function. The arguments to this function will be used as the default value of <code>outputs</code> in the function returned by <code>MakeGLA</code>. In addition, every argument is requirerequiredd to have a default value that is a templated type which are then used as the output types of this <strong>GLA</strong>. These types can either be basic types, such as <strong>DOUBLE</strong> and <strong>INTEGER</strong>, or <strong>JSON</strong>. Other complex types such as <strong>VECTOR</strong> are not currently supported. In the case of <strong>JSON</strong> output, only a single output is allowed. Within the body of the function, there should be at least one call to <code>return</code>. These calls are not restricted to a single argument as in <code>base::return</code>; instead, if basic output types were used, there should be a number of unnamed arguments equal to the number of outputs. If <strong>JSON</strong> was used, each argument is required to have a name and there is no restriction on the amount.</dd>
</dl>



<h2 id="statements">Statements</h2>

<p>Each function body is either composed of a single statement, such as <code>f(a, b) a + b</code>, or a call to the bracket function, <code>{</code>, whose arguments are all statements. Regardless of the format, these are treated the same in this translator. The following table briefly describes the various types of statements and their support in this translator:</p>

<table>
<thead>
<tr>
  <th>Type</th>
  <th>Example(s)</th>
  <th>Description</th>
  <th>Support</th>
</tr>
</thead>
<tbody><tr>
  <td>constant</td>
  <td><code>1</code>, <code>var</code></td>
  <td>a constant value or a single identifier</td>
  <td>Ignored</td>
</tr>
<tr>
  <td>declaration</td>
  <td><code>a &lt;- type</code></td>
  <td>declares a new value with the specified type</td>
  <td>Yes</td>
</tr>
<tr>
  <td>assignment</td>
  <td><code>a &lt;- val</code></td>
  <td>assigns an expressions to a variable</td>
  <td>Yes</td>
</tr>
<tr>
  <td>for-each</td>
  <td><code>for</code></td>
  <td>a <code>for-each</code> loop</td>
  <td>No</td>
</tr>
<tr>
  <td>loops</td>
  <td><code>repeat</code>, <code>while</code></td>
  <td>various types of loops</td>
  <td>Yes</td>
</tr>
<tr>
  <td>control</td>
  <td><code>break</code>, <code>next</code></td>
  <td>control statements within a loop</td>
  <td>Yes</td>
</tr>
<tr>
  <td>switch</td>
  <td><code>switch</code></td>
  <td>switch on an integer argument</td>
  <td>No</td>
</tr>
<tr>
  <td>locals</td>
  <td><code>locals</code></td>
  <td>compact format for multiple declarations</td>
  <td>Yes</td>
</tr>
<tr>
  <td>return</td>
  <td><code>return</code></td>
  <td>used for function return, no implicit return values</td>
  <td>Yes</td>
</tr>
<tr>
  <td>block</td>
  <td><code>{ block }</code></td>
  <td>delimits a new block and namespace</td>
  <td>Yes</td>
</tr>
<tr>
  <td>expression</td>
  <td>a + b</td>
  <td>expression seen in place of a statement</td>
  <td>Yes</td>
</tr>
</tbody></table>




<h3 id="constant">Constant</h3>

<p>A constant statement is comprised solely of either an identifier or a literal logical, numeric, or character value. One example is <code>function(x) {1; 2}</code>. In <strong>R</strong>, this can be useful as such a statement is used as the value of the body of the code and possibly as a return statement; for example, the above example will always return <code>2</code> due to the second constant-valued statement, although the first line is entirely useless. Because implicit return statements are not supported in <strong>C++</strong>, statements of this type are ignored with a warning.</p>



<h3 id="declaration">Declaration</h3>

<p>Unlike <strong>R</strong>, variables in <strong>C++</strong> are declared with a fixed type. As a compromise between the two, both implicit and explicit type declaration is supported; however, in both cases the type is still constant for the lifetime of the object. Declaration statements allow the user to explicitly define the type of a new object. The format of a declaration is <code>a &lt;- type</code>, where <code>type</code> is a templated type and <code>a</code> is a symbol representing an identifier. Attempting to declare an already declared variable or an object other than a symbol will result in an error.</p>



<h3 id="assignment">Assignment</h3>

<p>Building upon <strong>C++11</strong>, assignment statements are supported for undeclared variables through the use of the <code>auto</code> keyword. However, this is less safe than explicit declaration and can result in mismatched type errors. For example, <code>a &lt;- 1L; a &lt;- "b"</code> is perfectly in <strong>R</strong> but the equivalent in <strong>C++</strong> will cause a compilation error. This is because <code>a</code> is both declared with type <code>int</code>, initialized with value <code>1</code>, and then assigned a string value “b”, which is disallowed because strings are not implicitly convertible to integers. On the other hand, <code>a &lt;- 1L; a &lt;- 1.2</code> is perfectly valid in <strong>C++</strong>; although <code>a</code> has type <code>int</code> and is assigned a value of type <code>double</code>, no error is thrown because the value <code>1.2</code> is implicitly cast as an <code>int</code>. Due to these nuances of <strong>C++</strong> that are not present in <strong>R</strong>, it is recommended that users inexperienced with <strong>C++</strong> use explicit type declaration wherever possible.</p>



<h3 id="for-eacheach">For-EachEach</h3>

<p>Although commonly referred to as a “for loop”, <strong>R</strong> only supports iteration over an object. Due to inefficiency at run-time, such loops are not supported. In order to use a traditional for loop, a while loop within a new block is an exact substitution.</p>



<h3 id="loops">Loops</h3>

<p>Both <code>while</code> and <code>repeat</code> are supported, the latter functioning as a while-true loop.</p>



<h3 id="control">Control</h3>

<p>Both <code>break</code> and <code>next</code> statements are supported. Currently, no checks are performed to ensure these are with-in the body a loop, which would result in an error at compile-time. Although the labeling feature of <strong>C++</strong> would improve the versatility of such commands, this is currently not supported.</p>



<h3 id="switch">Switch</h3>

<p>Switch is currently not supported.</p>



<h3 id="locals">Locals</h3>

<p>The <code>locals</code> function functions as a compact representation of multiple declarations. The argument list should be in the form of <code>name = type</code>. Each pairing is treated as a separate declaration and translated accordingly</p>



<h3 id="return">Return</h3>

<p>Outside of <code>GetResult</code>, <code>return</code> is directly translated and expects a single argument. Otherwise, it functions as described previously. In either case, no checks are executed in order to guarantee that there exists a return statement in every possible branch. If such is the case, an error is thrown at compile-time.</p>



<h3 id="block">Block</h3>

<p>Although generally unnecessary and therefore unused, the <strong>R</strong> parser supports blocks of code outside of control structures such as <code>function</code>, <code>if</code>, and <code>for</code>. For example, <code>function(x) { a &lt;- 1; { b &lt;- 2 }; b}</code> is perfectly valid. Unlike <strong>R</strong>, blocks in <strong>C++</strong> serve to enclose namespaces and affect which variables are defined. If translated to <strong>C++</strong>, the previous example would be invalid. Because <code>b</code> was declared within the inner block, it would not be able to be referenced outside of said block. One of the primary uses of this feature is to create a for-loop, as demonstrated below:</p>

<div>
<div>
<pre class="prettyprint"><code class=" hljs php"><span class="hljs-comment">## Translatable Code</span>
<span class="hljs-function"><span class="hljs-keyword">function</span><span class="hljs-params">(x)</span> {</span>
    sum = <span class="hljs-number">0</span>
    {
        counter = <span class="hljs-number">0</span>
        <span class="hljs-keyword">while</span> (counter </code></pre></div></div>

<h3 id="expression">Expression</h3>

<p>Alternatively, a statement could be a single expression, the specification of which is discussed below. In such a case, it is unlikely that the statement will actually have any functionality. For example, the statement <code>1 + 2</code> is not at all useful. Although such a statement can be meaningful in <strong>R</strong> by affecting the return value of a function, this is not in the case in <strong>C++</strong>. The rare case in which a single expression may be meaningful is a call to a function whose arguments are taken by reference. In addition, an unnecessary statement does not have a negative impact on the running of the <strong>GLA</strong> because the compiler will recognize it as inconsequential and therefore the expression will never be computed.</p>



<h2 id="expressions-1">Expressions</h2>

<p>The general definition of an expression in <strong>R</strong> was described previously when discussing <strong>grokit base</strong>. In order to accommodate translation to <strong>C++</strong>, <code>MakeGLA</code> interprets expressions differently in several key aspects:</p>



<h3 id="constants-1">Constants</h3>

<p>Translated as is. Distinctions are made as much as possible between types in order to allow the user more control. For example, <code>1L</code> is translated as an integer but both <code>1</code> and <code>1.0</code> are treated as a double.</p>

<p>In addition, any variable declared as part of <code>constants</code> is treated as a constant. As such, it is allowed as a template argument of types.</p>



<h3 id="variables-1">Variables</h3>

<p>Variables used in an expression must have been previously declared and initialized with one exception. When on the left hand side of an assignment, a variable does not need to be declared so long as it is being directly assigned to. For example, if <code>a</code> is not previously declared, <code>a = 1</code> is legal but <code>a[[1]] = 1</code> is not.</p>

<p>A variable can be declared as an argument of <code>representation</code>, as an argument of <code>locals</code>, in a declaration statement, or by being assigned a value.</p>

<p>A variable can be initialized as an argument of <code>prototype</code> or by being assigned a value.</p>

<p>In order to being a valid identifier, the name of the variable must being with an alphabetical character followed by any number of alphanumeric characters and underscores. Note that this is significantly different from the restrictions in <strong>R</strong> in which periods are allowed anywhere in the name.</p>



<h3 id="types-1">Types</h3>

<p>A type can be constructed in one of three ways: as part of <code>types</code>, using the <code>typeof</code> function, or as a templated type. In the latter case, the type is translated as described in <strong>grokit base</strong>.</p>

<p><code>typeof</code> is interpreted as <code>decltype</code> in <strong>C++11</strong> and takes a single argument. That argument must still comply with the rules for specifying an expression, including the use of initialized variables.</p>



<h3 id="field-access">Field Access</h3>

<p>In the body of <code>AddState</code>, it is possible to access the fields of the single argument. This is done via the <code>$</code> operator. For example, if the header of <code>AddState</code> is <code>AddState(o)</code>, then within the body of <code>AddState</code> the expression <code>o$x</code> is valid if <code>x</code> is the name of an argument in <code>representation</code>; otherwise, an error is thrown. Note that this includes that the case that <code>x</code> is the name of a constant as there is no need to access <code>o</code> to retrieve the constant value.</p>



<h3 id="operators-1">Operators</h3>

<p>The following is the set of operators listed in order of precedence. However, some of these operators may fail when types are checked. For example, if <code>a</code> is an integer then <code>a[[1]]</code> is legal in <strong>R</strong> but a compilation error occur upon being translated to <strong>C++</strong>.</p>

<table>
<thead>
<tr>
  <th>Operator(s)</th>
  <th>Purpose</th>
  <th>Associativity<sup><a href="#one">1</a></sup></th>
</tr>
</thead>
<tbody><tr>
  <td>::</td>
  <td>Library Access</td>
  <td>Left-to-Right</td>
</tr>
<tr>
  <td><span>$</span></td>
  <td>Field Access</td>
  <td>Left-to-Right</td>
</tr>
<tr>
  <td>[[</td>
  <td>Element Access</td>
  <td>Left-to-Right</td>
</tr>
<tr>
  <td><span class="MathJax_Preview"></span><span class="MathJax" id="MathJax-Element-5-Frame" role="textbox" aria-readonly="true"><nobr><span class="math" id="MathJax-Span-24" style="width: 2.205em; display: inline-block;"><span style="display: inline-block; position: relative; width: 1.954em; height: 0px; font-size: 111%;"><span style="position: absolute; clip: rect(1.804em 1000.003em 3.106em -0.348em); top: -2.7em; left: 0.003em;"><span class="mrow" id="MathJax-Span-25"><span class="mo" id="MathJax-Span-26" style="font-family: MathJax_Main;">(</span><span class="mo" id="MathJax-Span-27" style="font-family: MathJax_Main;">⋯</span><span class="mo" id="MathJax-Span-28" style="font-family: MathJax_Main;">)</span></span><span style="display: inline-block; width: 0px; height: 2.705em;"></span></span></span><span style="border-left-width: 0.003em; border-left-style: solid; display: inline-block; overflow: hidden; width: 0px; height: 1.225em; vertical-align: -0.331em;"></span></span></nobr></span><script type="math/tex" id="MathJax-Element-5">(\cdots)</script></td>
  <td>Function Call<sup><a href="#two">2</a></sup></td>
  <td>Left-to-Right</td>
</tr>
<tr>
  <td>^</td>
  <td>Bitwise XOR</td>
  <td>Right-to-Left</td>
</tr>
<tr>
  <td>**</td>
  <td>Exponentiation</td>
  <td>Right-to-Left</td>
</tr>
<tr>
  <td>-, +</td>
  <td>Unary Plus, Minus</td>
  <td>Right-to-Left</td>
</tr>
<tr>
  <td>%%</td>
  <td>Modulus</td>
  <td>Right-to-Left</td>
</tr>
<tr>
  <td>%*%</td>
  <td>Schur Product</td>
  <td>Right-to-Left</td>
</tr>
<tr>
  <td>*, /</td>
  <td>Multiplication, Division</td>
  <td>Left-to-Right</td>
</tr>
<tr>
  <td>+, -</td>
  <td>Addition, Subtraction</td>
  <td>Left-to-Right</td>
</tr>
<tr>
  <td>&lt;, &gt;, &lt;=, &gt;=, ==, !=</td>
  <td>Comparison</td>
  <td>N/A<sup><a href="#three">3</a></sup></td>
</tr>
<tr>
  <td>!</td>
  <td>Logical Negation</td>
  <td>Right-to-Left</td>
</tr>
<tr>
  <td>&amp;&amp;, &amp;</td>
  <td>Logical, Bitwise AND</td>
  <td>Left-to-Right</td>
</tr>
<tr>
  <td>| |, |</td>
  <td>Logical, Bitwise OR</td>
  <td>Left-to-Right</td>
</tr>
</tbody></table>




<h3 id="functions">Functions</h3>

<p>Functions call are translated as is. Any periods present in the name of the function are replaced with underscores.</p>



<h3 id="casting">Casting</h3>

<p>Type conversion is performed using the family of <code>as.</code> functions, such as <code>as.integer</code>. The portion of the call following <code>as.</code> must be a valid type. For example, <code>as.matrix(nrow = 3, ncol = 3)(a)</code> is a valid expression that converts converts <code>a</code> to an object with type <code>matrix(nrow = 3, ncol = 3)</code>. In addition to templated types, both types defined in <code>types</code> and a call to <code>typeof</code> may be used. An example of the latter is <code>as.typeof(b)(a)</code>.</p>



<h2 id="tutorials-1">Tutorials</h2>



<h3 id="average-value">Average Value</h3>

<p>In the following example, we construct a <strong>GLA</strong> that computes the total number of elements in a set and their sum. It returns both of these and the average value in a <strong>JSON</strong> format.</p>



<pre class="prettyprint"><code class=" hljs axapta">library(gtTranslator)

gla &lt;- MakeGLA(representation = list(<span class="hljs-keyword">count</span> = integer, <span class="hljs-keyword">sum</span> = <span class="hljs-keyword">double</span>),
               prototype = function(<span class="hljs-keyword">count</span> = <span class="hljs-number">0</span>L, <span class="hljs-keyword">sum</span> = <span class="hljs-number">0</span>){},
               AddItem = function(x) {<span class="hljs-keyword">sum</span> = <span class="hljs-keyword">sum</span> + x; <span class="hljs-keyword">count</span> = <span class="hljs-keyword">count</span> + <span class="hljs-number">1</span>L},
               AddState = function(o) {<span class="hljs-keyword">sum</span> = <span class="hljs-keyword">sum</span> + o$<span class="hljs-keyword">sum</span>; <span class="hljs-keyword">count</span> = <span class="hljs-keyword">count</span> + o$<span class="hljs-keyword">count</span>},
               GetResult = function(result = JSON) {<span class="hljs-keyword">return</span>(average = <span class="hljs-keyword">sum</span> / <span class="hljs-keyword">count</span>, <span class="hljs-keyword">sum</span> = <span class="hljs-keyword">sum</span>, <span class="hljs-keyword">count</span> = <span class="hljs-keyword">count</span>)})

data &lt;- Read(lineitem10g)

agg &lt;- gla(data, inputs = l_tax, outputs = avg_tax)

View(agg)</code></pre>

<dl>
<dt>representation</dt>
<dd>There will be two non-constant fields in this class, the integer <code>count</code> and the double <code>sum</code>. The first is used to track the total sum of the inputs received; the latter, the total number of inputs seen.</dd>

<dt>prototype</dt>
<dd>Initially, both of these are zero. Note the discrepancy between the types of the zero values.</dd>

<dt>AddItem</dt>
<dd>Each input value is added to the total sum and the count is incremented to account for having processed one more input.</dd>

<dt>AddState</dt>
<dd>In order to acculmulate two different states, their respective values of <code>count</code> and <code>sum</code> are added together.</dd>

<dt>GetResult</dt>
<dd>The default name of the output returned by this <strong>GLA</strong> is <code>result</code> and the output type is <strong>JSON</strong>. Alternatively, three outputs could have been used with types <strong>DOUBLE</strong>, <strong>DOUBLE</strong>, and <strong>INTEGER</strong>, respectively. If this were the case, then the arguments to <code>return</code> should be unnamed.</dd>
</dl>

<p>The rest of the query is straightforward and follows the methodology demonstrated in the examples of <strong>grokit base</strong>.</p>



<h3 id="linear-regression">Linear Regression</h3>

<p>Next, the creation of a more complex <strong>GLA</strong> that makes use of <strong>matrices</strong> will be demonstrated. For those unfamiliar with the computation done during ordinary least squares, a brief description can be found <a href="http://en.wikipedrepresentationia.org/wiki/Ordinary_least_squares#Estimation">here</a>. For sake of brevity, the proceeding discussion will use the same names for the various objects.</p>

<p>It may not be immediately obvious how such an algorithm is performed in parallel. Let <span class="MathJax_Preview"></span><span class="MathJax" id="MathJax-Element-6-Frame" role="textbox" aria-readonly="true"><nobr><span class="math" id="MathJax-Span-29" style="width: 0.703em; display: inline-block;"><span style="display: inline-block; position: relative; width: 0.603em; height: 0px; font-size: 111%;"><span style="position: absolute; clip: rect(1.904em 1000.003em 2.655em -0.448em); top: -2.5em; left: 0.003em;"><span class="mrow" id="MathJax-Span-30"><span class="mi" id="MathJax-Span-31" style="font-family: MathJax_Math; font-style: italic;">n</span></span><span style="display: inline-block; width: 0px; height: 2.505em;"></span></span></span><span style="border-left-width: 0.003em; border-left-style: solid; display: inline-block; overflow: hidden; width: 0px; height: 0.614em; vertical-align: -0.053em;"></span></span></nobr></span><script type="math/tex" id="MathJax-Element-6">n</script> be the size of the sample data and let <span class="MathJax_Preview"></span><span class="MathJax" id="MathJax-Element-7-Frame" role="textbox" aria-readonly="true"><nobr><span class="math" id="MathJax-Span-32" style="width: 0.603em; display: inline-block;"><span style="display: inline-block; position: relative; width: 0.553em; height: 0px; font-size: 111%;"><span style="position: absolute; clip: rect(1.904em 1000.003em 2.855em -0.498em); top: -2.5em; left: 0.003em;"><span class="mrow" id="MathJax-Span-33"><span class="mi" id="MathJax-Span-34" style="font-family: MathJax_Math; font-style: italic;">p</span></span><span style="display: inline-block; width: 0px; height: 2.505em;"></span></span></span><span style="border-left-width: 0.003em; border-left-style: solid; display: inline-block; overflow: hidden; width: 0px; height: 0.836em; vertical-align: -0.275em;"></span></span></nobr></span><script type="math/tex" id="MathJax-Element-7">p </script> be the number of predictors. Hence, <span class="MathJax_Preview"></span><span class="MathJax" id="MathJax-Element-8-Frame" role="textbox" aria-readonly="true"><nobr><span class="math" id="MathJax-Span-35" style="width: 0.953em; display: inline-block;"><span style="display: inline-block; position: relative; width: 0.853em; height: 0px; font-size: 111%;"><span style="position: absolute; clip: rect(1.654em 1000.003em 2.655em -0.398em); top: -2.5em; left: 0.003em;"><span class="mrow" id="MathJax-Span-36"><span class="mi" id="MathJax-Span-37" style="font-family: MathJax_Math; font-style: italic;">X<span style="display: inline-block; overflow: hidden; height: 1px; width: 0.003em;"></span></span></span><span style="display: inline-block; width: 0px; height: 2.505em;"></span></span></span><span style="border-left-width: 0.003em; border-left-style: solid; display: inline-block; overflow: hidden; width: 0px; height: 0.892em; vertical-align: -0.053em;"></span></span></nobr></span><script type="math/tex" id="MathJax-Element-8"> X </script>, a matrix in which each row is a vector of predictors, is an <span class="MathJax_Preview"></span><span class="MathJax" id="MathJax-Element-9-Frame" role="textbox" aria-readonly="true"><nobr><span class="math" id="MathJax-Span-38" style="width: 2.555em; display: inline-block;"><span style="display: inline-block; position: relative; width: 2.305em; height: 0px; font-size: 111%;"><span style="position: absolute; clip: rect(2.055em 1000.003em 3.056em -0.448em); top: -2.7em; left: 0.003em;"><span class="mrow" id="MathJax-Span-39"><span class="mi" id="MathJax-Span-40" style="font-family: MathJax_Math; font-style: italic;">n</span><span class="mo" id="MathJax-Span-41" style="font-family: MathJax_Main; padding-left: 0.203em;">×</span><span class="mi" id="MathJax-Span-42" style="font-family: MathJax_Math; font-style: italic; padding-left: 0.203em;">p</span></span><span style="display: inline-block; width: 0px; height: 2.705em;"></span></span></span><span style="border-left-width: 0.003em; border-left-style: solid; display: inline-block; overflow: hidden; width: 0px; height: 0.892em; vertical-align: -0.275em;"></span></span></nobr></span><script type="math/tex" id="MathJax-Element-9"> n \times p </script> matrix and <span class="MathJax_Preview"></span><span class="MathJax" id="MathJax-Element-10-Frame" role="textbox" aria-readonly="true"><nobr><span class="math" id="MathJax-Span-43" style="width: 2.605em; display: inline-block;"><span style="display: inline-block; position: relative; width: 2.355em; height: 0px; font-size: 111%;"><span style="position: absolute; clip: rect(1.454em 1000.003em 2.655em -0.398em); top: -2.5em; left: 0.003em;"><span class="mrow" id="MathJax-Span-44"><span class="msubsup" id="MathJax-Span-45"><span style="display: inline-block; position: relative; width: 1.504em; height: 0px;"><span style="position: absolute; clip: rect(1.654em 1000.003em 2.655em -0.398em); top: -2.5em; left: 0.003em;"><span class="mi" id="MathJax-Span-46" style="font-family: MathJax_Math; font-style: italic;">X<span style="display: inline-block; overflow: hidden; height: 1px; width: 0.003em;"></span></span><span style="display: inline-block; width: 0px; height: 2.505em;"></span></span><span style="position: absolute; top: -2.75em; left: 0.903em;"><span class="mi" id="MathJax-Span-47" style="font-size: 70.7%; font-family: MathJax_Math; font-style: italic;">T<span style="display: inline-block; overflow: hidden; height: 1px; width: 0.103em;"></span></span><span style="display: inline-block; width: 0px; height: 2.355em;"></span></span></span></span><span class="mi" id="MathJax-Span-48" style="font-family: MathJax_Math; font-style: italic;">X<span style="display: inline-block; overflow: hidden; height: 1px; width: 0.003em;"></span></span></span><span style="display: inline-block; width: 0px; height: 2.505em;"></span></span></span><span style="border-left-width: 0.003em; border-left-style: solid; display: inline-block; overflow: hidden; width: 0px; height: 1.114em; vertical-align: -0.053em;"></span></span></nobr></span><script type="math/tex" id="MathJax-Element-10"> X^T X </script> is a <span class="MathJax_Preview"></span><span class="MathJax" id="MathJax-Element-11-Frame" role="textbox" aria-readonly="true"><nobr><span class="math" id="MathJax-Span-49" style="width: 2.455em; display: inline-block;"><span style="display: inline-block; position: relative; width: 2.205em; height: 0px; font-size: 111%;"><span style="position: absolute; clip: rect(2.055em 1000.003em 3.056em -0.498em); top: -2.7em; left: 0.003em;"><span class="mrow" id="MathJax-Span-50"><span class="mi" id="MathJax-Span-51" style="font-family: MathJax_Math; font-style: italic;">p</span><span class="mo" id="MathJax-Span-52" style="font-family: MathJax_Main; padding-left: 0.203em;">×</span><span class="mi" id="MathJax-Span-53" style="font-family: MathJax_Math; font-style: italic; padding-left: 0.203em;">p</span></span><span style="display: inline-block; width: 0px; height: 2.705em;"></span></span></span><span style="border-left-width: 0.003em; border-left-style: solid; display: inline-block; overflow: hidden; width: 0px; height: 0.892em; vertical-align: -0.275em;"></span></span></nobr></span><script type="math/tex" id="MathJax-Element-11"> p \times p </script> matrix, the size of which is entire independent of <span class="MathJax_Preview"></span><span class="MathJax" id="MathJax-Element-12-Frame" role="textbox" aria-readonly="true"><nobr><span class="math" id="MathJax-Span-54" style="width: 0.703em; display: inline-block;"><span style="display: inline-block; position: relative; width: 0.603em; height: 0px; font-size: 111%;"><span style="position: absolute; clip: rect(1.904em 1000.003em 2.655em -0.448em); top: -2.5em; left: 0.003em;"><span class="mrow" id="MathJax-Span-55"><span class="mi" id="MathJax-Span-56" style="font-family: MathJax_Math; font-style: italic;">n</span></span><span style="display: inline-block; width: 0px; height: 2.505em;"></span></span></span><span style="border-left-width: 0.003em; border-left-style: solid; display: inline-block; overflow: hidden; width: 0px; height: 0.614em; vertical-align: -0.053em;"></span></span></nobr></span><script type="math/tex" id="MathJax-Element-12"> n </script>. Furthermore, <span class="MathJax_Preview"></span><span class="MathJax" id="MathJax-Element-13-Frame" role="textbox" aria-readonly="true"><nobr><span class="math" id="MathJax-Span-57" style="width: 7.81em; display: inline-block;"><span style="display: inline-block; position: relative; width: 7.01em; height: 0px; font-size: 111%;"><span style="position: absolute; clip: rect(1.704em 1000.003em 3.206em -0.398em); top: -2.75em; left: 0.003em;"><span class="mrow" id="MathJax-Span-58"><span class="msubsup" id="MathJax-Span-59"><span style="display: inline-block; position: relative; width: 1.504em; height: 0px;"><span style="position: absolute; clip: rect(1.654em 1000.003em 2.655em -0.398em); top: -2.5em; left: 0.003em;"><span class="mi" id="MathJax-Span-60" style="font-family: MathJax_Math; font-style: italic;">X<span style="display: inline-block; overflow: hidden; height: 1px; width: 0.003em;"></span></span><span style="display: inline-block; width: 0px; height: 2.505em;"></span></span><span style="position: absolute; top: -2.75em; left: 0.903em;"><span class="mi" id="MathJax-Span-61" style="font-size: 70.7%; font-family: MathJax_Math; font-style: italic;">T<span style="display: inline-block; overflow: hidden; height: 1px; width: 0.103em;"></span></span><span style="display: inline-block; width: 0px; height: 2.355em;"></span></span></span></span><span class="mi" id="MathJax-Span-62" style="font-family: MathJax_Math; font-style: italic;">X<span style="display: inline-block; overflow: hidden; height: 1px; width: 0.003em;"></span></span><span class="mo" id="MathJax-Span-63" style="font-family: MathJax_Main; padding-left: 0.303em;">=</span><span class="mo" id="MathJax-Span-64" style="font-family: MathJax_Size1; vertical-align: 0.003em; padding-left: 0.303em;">∑</span><span class="msubsup" id="MathJax-Span-65" style="padding-left: 0.153em;"><span style="display: inline-block; position: relative; width: 1.154em; height: 0px;"><span style="position: absolute; clip: rect(1.904em 1000.003em 2.655em -0.398em); top: -2.5em; left: 0.003em;"><span class="mi" id="MathJax-Span-66" style="font-family: MathJax_Math; font-style: italic;">x</span><span style="display: inline-block; width: 0px; height: 2.505em;"></span></span><span style="position: absolute; clip: rect(1.704em 1000.003em 2.505em -0.448em); top: -2.7em; left: 0.603em;"><span class="mi" id="MathJax-Span-67" style="font-size: 70.7%; font-family: MathJax_Math; font-style: italic;">T<span style="display: inline-block; overflow: hidden; height: 1px; width: 0.103em;"></span></span><span style="display: inline-block; width: 0px; height: 2.355em;"></span></span><span style="position: absolute; clip: rect(1.754em 1000.003em 2.505em -0.448em); top: -2.05em; left: 0.603em;"><span class="mi" id="MathJax-Span-68" style="font-size: 70.7%; font-family: MathJax_Math; font-style: italic;">i</span><span style="display: inline-block; width: 0px; height: 2.355em;"></span></span></span></span><span class="msubsup" id="MathJax-Span-69"><span style="display: inline-block; position: relative; width: 0.903em; height: 0px;"><span style="position: absolute; clip: rect(1.904em 1000.003em 2.655em -0.398em); top: -2.5em; left: 0.003em;"><span class="mi" id="MathJax-Span-70" style="font-family: MathJax_Math; font-style: italic;">x</span><span style="display: inline-block; width: 0px; height: 2.505em;"></span></span><span style="position: absolute; top: -2.2em; left: 0.603em;"><span class="mi" id="MathJax-Span-71" style="font-size: 70.7%; font-family: MathJax_Math; font-style: italic;">i</span><span style="display: inline-block; width: 0px; height: 2.355em;"></span></span></span></span></span><span style="display: inline-block; width: 0px; height: 2.755em;"></span></span></span><span style="border-left-width: 0.003em; border-left-style: solid; display: inline-block; overflow: hidden; width: 0px; height: 1.447em; vertical-align: -0.386em;"></span></span></nobr></span><script type="math/tex" id="MathJax-Element-13"> X^T X = \sum x_i^T x_i </script>, where <span class="MathJax_Preview"></span><span class="MathJax" id="MathJax-Element-14-Frame" role="textbox" aria-readonly="true"><nobr><span class="math" id="MathJax-Span-72" style="width: 1.054em; display: inline-block;"><span style="display: inline-block; position: relative; width: 0.953em; height: 0px; font-size: 111%;"><span style="position: absolute; clip: rect(1.654em 1000.003em 2.555em -0.398em); top: -2.25em; left: 0.003em;"><span class="mrow" id="MathJax-Span-73"><span class="msubsup" id="MathJax-Span-74"><span style="display: inline-block; position: relative; width: 0.903em; height: 0px;"><span style="position: absolute; clip: rect(1.904em 1000.003em 2.655em -0.398em); top: -2.5em; left: 0.003em;"><span class="mi" id="MathJax-Span-75" style="font-family: MathJax_Math; font-style: italic;">x</span><span style="display: inline-block; width: 0px; height: 2.505em;"></span></span><span style="position: absolute; top: -2.2em; left: 0.603em;"><span class="mi" id="MathJax-Span-76" style="font-size: 70.7%; font-family: MathJax_Math; font-style: italic;">i</span><span style="display: inline-block; width: 0px; height: 2.355em;"></span></span></span></span></span><span style="display: inline-block; width: 0px; height: 2.255em;"></span></span></span><span style="border-left-width: 0.003em; border-left-style: solid; display: inline-block; overflow: hidden; width: 0px; height: 0.781em; vertical-align: -0.219em;"></span></span></nobr></span><script type="math/tex" id="MathJax-Element-14"> x_i </script> is the <span class="MathJax_Preview"></span><span class="MathJax" id="MathJax-Element-15-Frame" role="textbox" aria-readonly="true"><nobr><span class="math" id="MathJax-Span-77" style="width: 0.403em; display: inline-block;"><span style="display: inline-block; position: relative; width: 0.353em; height: 0px; font-size: 111%;"><span style="position: absolute; clip: rect(1.704em 1000.003em 2.655em -0.448em); top: -2.5em; left: 0.003em;"><span class="mrow" id="MathJax-Span-78"><span class="mi" id="MathJax-Span-79" style="font-family: MathJax_Math; font-style: italic;">i</span></span><span style="display: inline-block; width: 0px; height: 2.505em;"></span></span></span><span style="border-left-width: 0.003em; border-left-style: solid; display: inline-block; overflow: hidden; width: 0px; height: 0.836em; vertical-align: -0.053em;"></span></span></nobr></span><script type="math/tex" id="MathJax-Element-15">i</script>th row of <span class="MathJax_Preview"></span><span class="MathJax" id="MathJax-Element-16-Frame" role="textbox" aria-readonly="true"><nobr><span class="math" id="MathJax-Span-80" style="width: 0.953em; display: inline-block;"><span style="display: inline-block; position: relative; width: 0.853em; height: 0px; font-size: 111%;"><span style="position: absolute; clip: rect(1.654em 1000.003em 2.655em -0.398em); top: -2.5em; left: 0.003em;"><span class="mrow" id="MathJax-Span-81"><span class="mi" id="MathJax-Span-82" style="font-family: MathJax_Math; font-style: italic;">X<span style="display: inline-block; overflow: hidden; height: 1px; width: 0.003em;"></span></span></span><span style="display: inline-block; width: 0px; height: 2.505em;"></span></span></span><span style="border-left-width: 0.003em; border-left-style: solid; display: inline-block; overflow: hidden; width: 0px; height: 0.892em; vertical-align: -0.053em;"></span></span></nobr></span><script type="math/tex" id="MathJax-Element-16"> X </script>, i.e. the set of predictor values for the <span class="MathJax_Preview"></span><span class="MathJax" id="MathJax-Element-17-Frame" role="textbox" aria-readonly="true"><nobr><span class="math" id="MathJax-Span-83" style="width: 0.403em; display: inline-block;"><span style="display: inline-block; position: relative; width: 0.353em; height: 0px; font-size: 111%;"><span style="position: absolute; clip: rect(1.704em 1000.003em 2.655em -0.448em); top: -2.5em; left: 0.003em;"><span class="mrow" id="MathJax-Span-84"><span class="mi" id="MathJax-Span-85" style="font-family: MathJax_Math; font-style: italic;">i</span></span><span style="display: inline-block; width: 0px; height: 2.505em;"></span></span></span><span style="border-left-width: 0.003em; border-left-style: solid; display: inline-block; overflow: hidden; width: 0px; height: 0.836em; vertical-align: -0.053em;"></span></span></nobr></span><script type="math/tex" id="MathJax-Element-17">i</script>th point in the data. Because addition is associative and commutative, we can break this summation up over several cores and add the results. The same is true of <span class="MathJax_Preview"></span><span class="MathJax" id="MathJax-Element-18-Frame" role="textbox" aria-readonly="true"><nobr><span class="math" id="MathJax-Span-86" style="width: 7.31em; display: inline-block;"><span style="display: inline-block; position: relative; width: 6.559em; height: 0px; font-size: 111%;"><span style="position: absolute; clip: rect(1.704em 1000.003em 3.206em -0.398em); top: -2.75em; left: 0.003em;"><span class="mrow" id="MathJax-Span-87"><span class="msubsup" id="MathJax-Span-88"><span style="display: inline-block; position: relative; width: 1.504em; height: 0px;"><span style="position: absolute; clip: rect(1.654em 1000.003em 2.655em -0.398em); top: -2.5em; left: 0.003em;"><span class="mi" id="MathJax-Span-89" style="font-family: MathJax_Math; font-style: italic;">X<span style="display: inline-block; overflow: hidden; height: 1px; width: 0.003em;"></span></span><span style="display: inline-block; width: 0px; height: 2.505em;"></span></span><span style="position: absolute; top: -2.75em; left: 0.903em;"><span class="mi" id="MathJax-Span-90" style="font-size: 70.7%; font-family: MathJax_Math; font-style: italic;">T<span style="display: inline-block; overflow: hidden; height: 1px; width: 0.103em;"></span></span><span style="display: inline-block; width: 0px; height: 2.355em;"></span></span></span></span><span class="mi" id="MathJax-Span-91" style="font-family: MathJax_Math; font-style: italic;">Y<span style="display: inline-block; overflow: hidden; height: 1px; width: 0.203em;"></span></span><span class="mo" id="MathJax-Span-92" style="font-family: MathJax_Main; padding-left: 0.303em;">=</span><span class="mo" id="MathJax-Span-93" style="font-family: MathJax_Size1; vertical-align: 0.003em; padding-left: 0.303em;">∑</span><span class="msubsup" id="MathJax-Span-94" style="padding-left: 0.153em;"><span style="display: inline-block; position: relative; width: 1.154em; height: 0px;"><span style="position: absolute; clip: rect(1.904em 1000.003em 2.655em -0.398em); top: -2.5em; left: 0.003em;"><span class="mi" id="MathJax-Span-95" style="font-family: MathJax_Math; font-style: italic;">x</span><span style="display: inline-block; width: 0px; height: 2.505em;"></span></span><span style="position: absolute; clip: rect(1.704em 1000.003em 2.505em -0.448em); top: -2.7em; left: 0.603em;"><span class="mi" id="MathJax-Span-96" style="font-size: 70.7%; font-family: MathJax_Math; font-style: italic;">T<span style="display: inline-block; overflow: hidden; height: 1px; width: 0.103em;"></span></span><span style="display: inline-block; width: 0px; height: 2.355em;"></span></span><span style="position: absolute; clip: rect(1.754em 1000.003em 2.505em -0.448em); top: -2.05em; left: 0.603em;"><span class="mi" id="MathJax-Span-97" style="font-size: 70.7%; font-family: MathJax_Math; font-style: italic;">i</span><span style="display: inline-block; width: 0px; height: 2.355em;"></span></span></span></span><span class="mi" id="MathJax-Span-98" style="font-family: MathJax_Math; font-style: italic;">y<span style="display: inline-block; overflow: hidden; height: 1px; width: 0.003em;"></span></span></span><span style="display: inline-block; width: 0px; height: 2.755em;"></span></span></span><span style="border-left-width: 0.003em; border-left-style: solid; display: inline-block; overflow: hidden; width: 0px; height: 1.447em; vertical-align: -0.386em;"></span></span></nobr></span><script type="math/tex" id="MathJax-Element-18"> X^T Y = \sum x_i^T y </script>.</p>



<pre class="prettyprint"><code class=" hljs php">library(gtTranslator)

gla &lt;- MakeGLA(types = <span class="hljs-keyword">list</span>(xType),
               constants = <span class="hljs-keyword">list</span>(size = xType<span class="hljs-variable">$size</span>),
               representation = <span class="hljs-keyword">list</span>(count = integer, XXT = translator::matrix(ncol = size, nrow = size), XY = xType),
               prototype = <span class="hljs-function"><span class="hljs-keyword">function</span><span class="hljs-params">(count = <span class="hljs-number">0</span>, XXT = zeros<span class="hljs-params">(size, size)</span>, XY = zeros<span class="hljs-params">(size)</span>)</span>{</span>},
               AddItem = <span class="hljs-function"><span class="hljs-keyword">function</span><span class="hljs-params">(x, y)</span> {</span>
                 count = count + <span class="hljs-number">1</span>L
                 XXT = XXT + x * x<span class="hljs-variable">$t</span>()
                 XY = XY + x * y
               },
               AddState = <span class="hljs-function"><span class="hljs-keyword">function</span><span class="hljs-params">(o)</span> {</span>
                 count = count + o<span class="hljs-variable">$count</span>
                 XXT = XXT + o<span class="hljs-variable">$XXT</span>
                 XY = XY + o<span class="hljs-variable">$XY</span>
               },
               GetResult = <span class="hljs-function"><span class="hljs-keyword">function</span><span class="hljs-params">(result = JSON)</span> {</span>
                 <span class="hljs-keyword">return</span>(beta = XXT<span class="hljs-variable">$i</span>() * XY, count = count)
               })

data &lt;- Read(lineitem10g)

agg &lt;- gla(data, inputs = c(translator::MakeVector[](l_extendedprice, l_tax, l_discount), l_quantity))

result &lt;- <span class="hljs-keyword">as</span>.object(agg)</code></pre>

<dl>
<dt>types</dt>
<dd>In general, linear regression expects a set of sample data, in which element is vector of predictors paired with a response value. In order to make this <strong>GLA</strong> as generalized as possible, the exact type of the vector is not hard-coded which allows for the vector to be of any size and contain any type of data. In order to so, we assign <code>xType</code> the type of the first input, the vector of predictors.</dd>

<dt>constants</dt>
<dd>The size of the input vector in assigned to the variable <code>size</code>. This will allow for various data structures to be constructed with the appropriate size.</dd>

<dt>representation</dt>
<dd><code>count</code> is used to compute <span class="MathJax_Preview"></span><span class="MathJax" id="MathJax-Element-19-Frame" role="textbox" aria-readonly="true"><nobr><span class="math" id="MathJax-Span-99" style="width: 0.703em; display: inline-block;"><span style="display: inline-block; position: relative; width: 0.603em; height: 0px; font-size: 111%;"><span style="position: absolute; clip: rect(1.904em 1000.003em 2.655em -0.448em); top: -2.5em; left: 0.003em;"><span class="mrow" id="MathJax-Span-100"><span class="mi" id="MathJax-Span-101" style="font-family: MathJax_Math; font-style: italic;">n</span></span><span style="display: inline-block; width: 0px; height: 2.505em;"></span></span></span><span style="border-left-width: 0.003em; border-left-style: solid; display: inline-block; overflow: hidden; width: 0px; height: 0.614em; vertical-align: -0.053em;"></span></span></nobr></span><script type="math/tex" id="MathJax-Element-19"> n </script>. While this is not strictly necessary, it is computed for sake of analytics. <code>XXT</code> is used to compute the value of <span class="MathJax_Preview"></span><span class="MathJax" id="MathJax-Element-20-Frame" role="textbox" aria-readonly="true"><nobr><span class="math" id="MathJax-Span-102" style="width: 2.605em; display: inline-block;"><span style="display: inline-block; position: relative; width: 2.355em; height: 0px; font-size: 111%;"><span style="position: absolute; clip: rect(1.454em 1000.003em 2.655em -0.398em); top: -2.5em; left: 0.003em;"><span class="mrow" id="MathJax-Span-103"><span class="mi" id="MathJax-Span-104" style="font-family: MathJax_Math; font-style: italic;">X<span style="display: inline-block; overflow: hidden; height: 1px; width: 0.003em;"></span></span><span class="msubsup" id="MathJax-Span-105"><span style="display: inline-block; position: relative; width: 1.504em; height: 0px;"><span style="position: absolute; clip: rect(1.654em 1000.003em 2.655em -0.398em); top: -2.5em; left: 0.003em;"><span class="mi" id="MathJax-Span-106" style="font-family: MathJax_Math; font-style: italic;">X<span style="display: inline-block; overflow: hidden; height: 1px; width: 0.003em;"></span></span><span style="display: inline-block; width: 0px; height: 2.505em;"></span></span><span style="position: absolute; top: -2.75em; left: 0.903em;"><span class="mi" id="MathJax-Span-107" style="font-size: 70.7%; font-family: MathJax_Math; font-style: italic;">T<span style="display: inline-block; overflow: hidden; height: 1px; width: 0.103em;"></span></span><span style="display: inline-block; width: 0px; height: 2.355em;"></span></span></span></span></span><span style="display: inline-block; width: 0px; height: 2.505em;"></span></span></span><span style="border-left-width: 0.003em; border-left-style: solid; display: inline-block; overflow: hidden; width: 0px; height: 1.114em; vertical-align: -0.053em;"></span></span></nobr></span><script type="math/tex" id="MathJax-Element-20"> X X^T </script>. This differs from the above discussion because the input is expected to be represented as a column and not a row. Likewise, <code>XY</code> is used to compute the value of <span class="MathJax_Preview"></span><span class="MathJax" id="MathJax-Element-21-Frame" role="textbox" aria-readonly="true"><nobr><span class="math" id="MathJax-Span-108" style="width: 1.504em; display: inline-block;"><span style="display: inline-block; position: relative; width: 1.354em; height: 0px; font-size: 111%;"><span style="position: absolute; clip: rect(1.654em 1000.003em 2.855em -0.398em); top: -2.5em; left: 0.003em;"><span class="mrow" id="MathJax-Span-109"><span class="mi" id="MathJax-Span-110" style="font-family: MathJax_Math; font-style: italic;">X<span style="display: inline-block; overflow: hidden; height: 1px; width: 0.003em;"></span></span><span class="mi" id="MathJax-Span-111" style="font-family: MathJax_Math; font-style: italic;">y<span style="display: inline-block; overflow: hidden; height: 1px; width: 0.003em;"></span></span></span><span style="display: inline-block; width: 0px; height: 2.505em;"></span></span></span><span style="border-left-width: 0.003em; border-left-style: solid; display: inline-block; overflow: hidden; width: 0px; height: 1.114em; vertical-align: -0.275em;"></span></span></nobr></span><script type="math/tex" id="MathJax-Element-21"> Xy</script>. By requiring the input to be in column, the matrix <span class="MathJax_Preview"></span><span class="MathJax" id="MathJax-Element-22-Frame" role="textbox" aria-readonly="true"><nobr><span class="math" id="MathJax-Span-112" style="width: 1.504em; display: inline-block;"><span style="display: inline-block; position: relative; width: 1.354em; height: 0px; font-size: 111%;"><span style="position: absolute; clip: rect(1.654em 1000.003em 2.855em -0.398em); top: -2.5em; left: 0.003em;"><span class="mrow" id="MathJax-Span-113"><span class="mi" id="MathJax-Span-114" style="font-family: MathJax_Math; font-style: italic;">X<span style="display: inline-block; overflow: hidden; height: 1px; width: 0.003em;"></span></span><span class="mi" id="MathJax-Span-115" style="font-family: MathJax_Math; font-style: italic;">y<span style="display: inline-block; overflow: hidden; height: 1px; width: 0.003em;"></span></span></span><span style="display: inline-block; width: 0px; height: 2.505em;"></span></span></span><span style="border-left-width: 0.003em; border-left-style: solid; display: inline-block; overflow: hidden; width: 0px; height: 1.114em; vertical-align: -0.275em;"></span></span></nobr></span><script type="math/tex" id="MathJax-Element-22"> Xy </script> is no longer required to be transposed prior to computing <span class="MathJax_Preview"></span><span class="MathJax" id="MathJax-Element-23-Frame" role="textbox" aria-readonly="true"><nobr><span class="math" id="MathJax-Span-116" style="width: 0.803em; display: inline-block;"><span style="display: inline-block; position: relative; width: 0.703em; height: 0px; font-size: 111%;"><span style="position: absolute; clip: rect(1.104em 1000.003em 2.605em -0.448em); top: -2.25em; left: 0.003em;"><span class="mrow" id="MathJax-Span-117"><span class="texatom" id="MathJax-Span-118"><span class="mrow" id="MathJax-Span-119"><span class="munderover" id="MathJax-Span-120"><span style="display: inline-block; position: relative; width: 0.653em; height: 0px;"><span style="position: absolute; clip: rect(1.654em 1000.003em 2.855em -0.448em); top: -2.5em; left: 0.003em;"><span class="mi" id="MathJax-Span-121" style="font-family: MathJax_Math; font-style: italic;">β<span style="display: inline-block; overflow: hidden; height: 1px; width: 0.003em;"></span></span><span style="display: inline-block; width: 0px; height: 2.505em;"></span></span><span style="position: absolute; clip: rect(1.854em 1000.003em 2.305em -0.348em); top: -3.001em; left: 0.153em;"><span class="mo" id="MathJax-Span-122" style="font-family: MathJax_Main;">^</span><span style="display: inline-block; width: 0px; height: 2.705em;"></span></span></span></span></span></span></span><span style="display: inline-block; width: 0px; height: 2.255em;"></span></span></span><span style="border-left-width: 0.003em; border-left-style: solid; display: inline-block; overflow: hidden; width: 0px; height: 1.447em; vertical-align: -0.275em;"></span></span></nobr></span><script type="math/tex" id="MathJax-Element-23"> \hat{\beta} </script>.</dd>

<dt>prototype</dt>
<dd>Each variable is computed additively and hence their initial values are all zero.</dd>

<dt>AddItem</dt>
<dd>The count is incremented. The values <span class="MathJax_Preview"></span><span class="MathJax" id="MathJax-Element-24-Frame" role="textbox" aria-readonly="true"><nobr><span class="math" id="MathJax-Span-123" style="width: 2.355em; display: inline-block;"><span style="display: inline-block; position: relative; width: 2.105em; height: 0px; font-size: 111%;"><span style="position: absolute; clip: rect(1.304em 1000.003em 2.705em -0.398em); top: -2.25em; left: 0.003em;"><span class="mrow" id="MathJax-Span-124"><span class="msubsup" id="MathJax-Span-125"><span style="display: inline-block; position: relative; width: 0.903em; height: 0px;"><span style="position: absolute; clip: rect(1.904em 1000.003em 2.655em -0.398em); top: -2.5em; left: 0.003em;"><span class="mi" id="MathJax-Span-126" style="font-family: MathJax_Math; font-style: italic;">x</span><span style="display: inline-block; width: 0px; height: 2.505em;"></span></span><span style="position: absolute; top: -2.2em; left: 0.603em;"><span class="mi" id="MathJax-Span-127" style="font-size: 70.7%; font-family: MathJax_Math; font-style: italic;">i</span><span style="display: inline-block; width: 0px; height: 2.355em;"></span></span></span></span><span class="msubsup" id="MathJax-Span-128"><span style="display: inline-block; position: relative; width: 1.154em; height: 0px;"><span style="position: absolute; clip: rect(1.904em 1000.003em 2.655em -0.398em); top: -2.5em; left: 0.003em;"><span class="mi" id="MathJax-Span-129" style="font-family: MathJax_Math; font-style: italic;">x</span><span style="display: inline-block; width: 0px; height: 2.505em;"></span></span><span style="position: absolute; clip: rect(1.704em 1000.003em 2.505em -0.448em); top: -2.7em; left: 0.603em;"><span class="mi" id="MathJax-Span-130" style="font-size: 70.7%; font-family: MathJax_Math; font-style: italic;">T<span style="display: inline-block; overflow: hidden; height: 1px; width: 0.103em;"></span></span><span style="display: inline-block; width: 0px; height: 2.355em;"></span></span><span style="position: absolute; clip: rect(1.754em 1000.003em 2.505em -0.448em); top: -2.05em; left: 0.603em;"><span class="mi" id="MathJax-Span-131" style="font-size: 70.7%; font-family: MathJax_Math; font-style: italic;">i</span><span style="display: inline-block; width: 0px; height: 2.355em;"></span></span></span></span></span><span style="display: inline-block; width: 0px; height: 2.255em;"></span></span></span><span style="border-left-width: 0.003em; border-left-style: solid; display: inline-block; overflow: hidden; width: 0px; height: 1.392em; vertical-align: -0.386em;"></span></span></nobr></span><script type="math/tex" id="MathJax-Element-24"> x_i x_i^T </script> and <span class="MathJax_Preview"></span><span class="MathJax" id="MathJax-Element-25-Frame" role="textbox" aria-readonly="true"><nobr><span class="math" id="MathJax-Span-132" style="width: 1.954em; display: inline-block;"><span style="display: inline-block; position: relative; width: 1.754em; height: 0px; font-size: 111%;"><span style="position: absolute; clip: rect(1.654em 1000.003em 2.655em -0.398em); top: -2.25em; left: 0.003em;"><span class="mrow" id="MathJax-Span-133"><span class="msubsup" id="MathJax-Span-134"><span style="display: inline-block; position: relative; width: 0.903em; height: 0px;"><span style="position: absolute; clip: rect(1.904em 1000.003em 2.655em -0.398em); top: -2.5em; left: 0.003em;"><span class="mi" id="MathJax-Span-135" style="font-family: MathJax_Math; font-style: italic;">x</span><span style="display: inline-block; width: 0px; height: 2.505em;"></span></span><span style="position: absolute; top: -2.2em; left: 0.603em;"><span class="mi" id="MathJax-Span-136" style="font-size: 70.7%; font-family: MathJax_Math; font-style: italic;">i</span><span style="display: inline-block; width: 0px; height: 2.355em;"></span></span></span></span><span class="msubsup" id="MathJax-Span-137"><span style="display: inline-block; position: relative; width: 0.803em; height: 0px;"><span style="position: absolute; clip: rect(1.904em 1000.003em 2.855em -0.448em); top: -2.5em; left: 0.003em;"><span class="mi" id="MathJax-Span-138" style="font-family: MathJax_Math; font-style: italic;">y<span style="display: inline-block; overflow: hidden; height: 1px; width: 0.003em;"></span></span><span style="display: inline-block; width: 0px; height: 2.505em;"></span></span><span style="position: absolute; top: -2.1em; left: 0.503em;"><span class="mi" id="MathJax-Span-139" style="font-size: 70.7%; font-family: MathJax_Math; font-style: italic;">i</span><span style="display: inline-block; width: 0px; height: 2.355em;"></span></span></span></span></span><span style="display: inline-block; width: 0px; height: 2.255em;"></span></span></span><span style="border-left-width: 0.003em; border-left-style: solid; display: inline-block; overflow: hidden; width: 0px; height: 0.892em; vertical-align: -0.331em;"></span></span></nobr></span><script type="math/tex" id="MathJax-Element-25"> x_i y_i </script> are added to the respective summations.</dd>

<dt>AddState</dt>
<dd>As each computation is additive, it is a simple matter to combine two states simply by summing their fields.</dd>

<dt>GetResult</dt>
<dd>A <strong>JSON</strong> is return containing <span class="MathJax_Preview"></span><span class="MathJax" id="MathJax-Element-26-Frame" role="textbox" aria-readonly="true"><nobr><span class="math" id="MathJax-Span-140" style="width: 8.361em; display: inline-block;"><span style="display: inline-block; position: relative; width: 7.51em; height: 0px; font-size: 111%;"><span style="position: absolute; clip: rect(1.554em 1000.003em 3.106em -0.448em); top: -2.7em; left: 0.003em;"><span class="mrow" id="MathJax-Span-141"><span class="texatom" id="MathJax-Span-142"><span class="mrow" id="MathJax-Span-143"><span class="munderover" id="MathJax-Span-144"><span style="display: inline-block; position: relative; width: 0.653em; height: 0px;"><span style="position: absolute; clip: rect(1.654em 1000.003em 2.855em -0.448em); top: -2.5em; left: 0.003em;"><span class="mi" id="MathJax-Span-145" style="font-family: MathJax_Math; font-style: italic;">β<span style="display: inline-block; overflow: hidden; height: 1px; width: 0.003em;"></span></span><span style="display: inline-block; width: 0px; height: 2.505em;"></span></span><span style="position: absolute; clip: rect(1.854em 1000.003em 2.305em -0.348em); top: -3.001em; left: 0.153em;"><span class="mo" id="MathJax-Span-146" style="font-family: MathJax_Main;">^</span><span style="display: inline-block; width: 0px; height: 2.705em;"></span></span></span></span></span></span><span class="mo" id="MathJax-Span-147" style="font-family: MathJax_Main; padding-left: 0.303em;">=</span><span class="mo" id="MathJax-Span-148" style="font-family: MathJax_Main; padding-left: 0.303em;">(</span><span class="mi" id="MathJax-Span-149" style="font-family: MathJax_Math; font-style: italic;">X<span style="display: inline-block; overflow: hidden; height: 1px; width: 0.003em;"></span></span><span class="msubsup" id="MathJax-Span-150"><span style="display: inline-block; position: relative; width: 1.504em; height: 0px;"><span style="position: absolute; clip: rect(1.654em 1000.003em 2.655em -0.398em); top: -2.5em; left: 0.003em;"><span class="mi" id="MathJax-Span-151" style="font-family: MathJax_Math; font-style: italic;">X<span style="display: inline-block; overflow: hidden; height: 1px; width: 0.003em;"></span></span><span style="display: inline-block; width: 0px; height: 2.505em;"></span></span><span style="position: absolute; top: -2.75em; left: 0.903em;"><span class="mi" id="MathJax-Span-152" style="font-size: 70.7%; font-family: MathJax_Math; font-style: italic;">T<span style="display: inline-block; overflow: hidden; height: 1px; width: 0.103em;"></span></span><span style="display: inline-block; width: 0px; height: 2.355em;"></span></span></span></span><span class="msubsup" id="MathJax-Span-153"><span style="display: inline-block; position: relative; width: 1.404em; height: 0px;"><span style="position: absolute; clip: rect(1.804em 1000.003em 3.106em -0.398em); top: -2.7em; left: 0.003em;"><span class="mo" id="MathJax-Span-154" style="font-family: MathJax_Main;">)</span><span style="display: inline-block; width: 0px; height: 2.705em;"></span></span><span style="position: absolute; top: -2.9em; left: 0.403em;"><span class="texatom" id="MathJax-Span-155"><span class="mrow" id="MathJax-Span-156"><span class="mo" id="MathJax-Span-157" style="font-size: 70.7%; font-family: MathJax_Main;">−</span><span class="mn" id="MathJax-Span-158" style="font-size: 70.7%; font-family: MathJax_Main;">1</span></span></span><span style="display: inline-block; width: 0px; height: 2.405em;"></span></span></span></span><span class="mi" id="MathJax-Span-159" style="font-family: MathJax_Math; font-style: italic;">X<span style="display: inline-block; overflow: hidden; height: 1px; width: 0.003em;"></span></span><span class="mi" id="MathJax-Span-160" style="font-family: MathJax_Math; font-style: italic;">y<span style="display: inline-block; overflow: hidden; height: 1px; width: 0.003em;"></span></span></span><span style="display: inline-block; width: 0px; height: 2.705em;"></span></span></span><span style="border-left-width: 0.003em; border-left-style: solid; display: inline-block; overflow: hidden; width: 0px; height: 1.503em; vertical-align: -0.331em;"></span></span></nobr></span><script type="math/tex" id="MathJax-Element-26"> \hat{\beta} = (X X^T)^{-1} Xy </script> and the total number of elements processed. Tte latter is returned purely as a diagnostic in order to demonstrate that all tuples were processed.</dd>
</dl>

<p>The only point of interest in the rest of the query is use of <code>MakeVector</code>. This is a <strong>UDF</strong> transforms a list of inputs into a vector. As impressed earlier, the brackets were still used despite the absence of template arguments. Additionally, had the template argument <code>direction = "row"</code> been used, the algorithm would more closely resemble the computations on the linked page. This is omitted for the sake of simplicity.</p>