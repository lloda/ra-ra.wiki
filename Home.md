<html>
<!-- ra-ra (version 0.1, updated 2016 September 29)

(c) Daniel Llorens 2016

Permission is granted to copy, distribute and/or modify this document
under the terms of the GNU Free Documentation License, Version 1.3 or
any later version published by the Free Software Foundation; with no
Invariant Sections, no Front-Cover Texts, and no Back-Cover Texts. -->
<!-- Created by GNU Texinfo 6.3, http://www.gnu.org/software/texinfo/ -->
<head>
<title>ra-ra: An array library for C++1z</title>

<meta name="description" content="ra-ra: An array library for C++1z">
<meta name="keywords" content="ra-ra: An array library for C++1z">
<meta name="resource-type" content="document">
<meta name="distribution" content="global">
<meta name="Generator" content="makeinfo">
<meta http-equiv="Content-Type" content="text/html; charset=utf-8">
<link href="#Top" rel="start" title="Top">
<link href="dir.html#Top" rel="up" title="(dir)">
<style type="text/css">
<!--
a.summary-letter {text-decoration: none}
blockquote.indentedblock {margin-right: 0em}
blockquote.smallindentedblock {margin-right: 0em; font-size: smaller}
blockquote.smallquotation {font-size: smaller}
div.display {margin-left: 3.2em}
div.example {margin-left: 3.2em}
div.lisp {margin-left: 3.2em}
div.smalldisplay {margin-left: 3.2em}
div.smallexample {margin-left: 3.2em}
div.smalllisp {margin-left: 3.2em}
kbd {font-style: oblique}
pre.display {font-family: inherit}
pre.format {font-family: inherit}
pre.menu-comment {font-family: serif}
pre.menu-preformatted {font-family: serif}
pre.smalldisplay {font-family: inherit; font-size: smaller}
pre.smallexample {font-size: smaller}
pre.smallformat {font-family: inherit; font-size: smaller}
pre.smalllisp {font-size: smaller}
span.nolinebreak {white-space: nowrap}
span.roman {font-family: initial; font-weight: normal}
span.sansserif {font-family: sans-serif; font-weight: normal}
ul.no-bullet {list-style: none}
-->
</style>


</head>

<body lang="en">
<h1 class="settitle" align="center">ra-ra: An array library for C++1z</h1>





<a name="Top"></a>
<div class="header">
<p>
Next: <a href="#Overview" accesskey="n" rel="next">Overview</a>, Up: <a href="dir.html#Top" accesskey="u" rel="up">(dir)</a> &nbsp; </p>
</div>
<a name="ra_002dra"></a>
<h1 class="top">ra-ra</h1>

<p>ra-ra (version 0.1, updated 2016 September 29)
</p>
<p>(c) Daniel Llorens 2016
</p>
<div class="smalldisplay">
<pre class="smalldisplay">Permission is granted to copy, distribute and/or modify this document
under the terms of the GNU Free Documentation License, Version 1.3 or
any later version published by the Free Software Foundation; with no
Invariant Sections, no Front-Cover Texts, and no Back-Cover Texts.
</pre></div>


<p>ra-ra is a general purpose multidimensional array and expression template library for C++14/C++17. Please remember that this manual is a work in progress. There are many errors and whole sections yet to be written.
</p>
<table class="menu" border="0" cellspacing="0">
<tr><td align="left" valign="top">&bull; <a href="#Overview" accesskey="1">Overview</a>:</td><td>&nbsp;&nbsp;</td><td align="left" valign="top">Array programming and C++.
</td></tr>
<tr><td align="left" valign="top">&bull; <a href="#Usage" accesskey="2">Usage</a>:</td><td>&nbsp;&nbsp;</td><td align="left" valign="top">Everything you can do with ra-ra.
</td></tr>
<tr><td align="left" valign="top">&bull; <a href="#Reference" accesskey="3">Reference</a>:</td><td>&nbsp;&nbsp;</td><td align="left" valign="top">Systematic list of types and functions.
</td></tr>
<tr><td align="left" valign="top">&bull; <a href="#Hazards" accesskey="4">Hazards</a>:</td><td>&nbsp;&nbsp;</td><td align="left" valign="top">User beware.
</td></tr>
<tr><td align="left" valign="top">&bull; <a href="#The-future" accesskey="5">The future</a>:</td><td>&nbsp;&nbsp;</td><td align="left" valign="top">Could be even better.
</td></tr>
</table>



<hr>
<a name="Overview"></a>
<div class="header">
<p>
Next: <a href="#Usage" accesskey="n" rel="next">Usage</a>, Previous: <a href="#Top" accesskey="p" rel="prev">Top</a>, Up: <a href="#Top" accesskey="u" rel="up">Top</a> &nbsp; </p>
</div>
<a name="Overview-1"></a>
<h2 class="chapter">1 Overview</h2>

<p>A multidimensional array is a container whose elements can be looked up using a multi-index (i₀, i₁, ...). Each of the indices i₀, i₁, ... has a fixed range [0, n₀), [0, n₁), ... so the array is &lsquo;rectangular&rsquo;. The number of indices in the multi-index is the <em>rank</em> of the array, and the list (n₀, n₁, ... nᵣ₋₁) is the <em>shape</em> of the array. We speak of a rank-<em>r</em> array or of an <em>r</em>-array.
</p>
<p>Often we deal with multidimensional <em>expressions</em> where the elements aren&rsquo;t stored anywhere, but are computed on demand when the expression is looked up. In this general sense, an &lsquo;array&rsquo; is just a function of integers with a rectangular domain.
</p>
<p>Arrays (also called <em>matrices</em>, <em>vectors</em>, or <em>tensors</em>) are everywhere in math and many other fields, and it is enormously useful to be able to manipulate arrays as individual entities rather than as aggregates. Not only is
</p>
<pre class="verbatim">A = B+C;
</pre>
<p>much more compact and easier to read than
</p>
<pre class="verbatim">for (int i=0; i!=m; ++i)
    for (int j=0; j!=n; ++j)
        for (int k=0; k!=p; ++k)
            A(i, j, k) = B(i, j, k)+C(i, j, k);
</pre>
<p>but it&rsquo;s also safer and less redundant. For example, the order of the loops may be something you don&rsquo;t really care about.
</p>
<p>However, if array operations are implemented naively, a piece of code such as <code>A=B+C</code> may result in the creation of a temporary to hold <code>B+C</code> which is then assigned to <code>A</code>. Needless to say this is very wasteful if the arrays involved are large.
</p>
<p>Fortunately the problem is almost as old as aggregate data types, and other programming languages have addressed it with optimizations such as &lsquo;loop fusion&rsquo; REF, &lsquo;drag along&rsquo; REF, or &lsquo;deforestation&rsquo; REF. In the C++ context the technique of &lsquo;expression templates&rsquo; was pioneered in the late 90s by libraries such as Blitz++ REF. It works by making <code>B+C</code> into an &lsquo;expression object&rsquo; which holds references to its arguments and executes the sum only when its elements are looked up. The compiler removes the temporary expression objects during optimization, so that <code>A=B+C</code> results (in principle) in the same generated code as the complicated loop nest above.
</p>
<table class="menu" border="0" cellspacing="0">
<tr><td align="left" valign="top">&bull; <a href="#Rank-polymorphism" accesskey="1">Rank polymorphism</a>:</td><td>&nbsp;&nbsp;</td><td align="left" valign="top">What makes arrays special.
</td></tr>
<tr><td align="left" valign="top">&bull; <a href="#Drag-along-and-beating" accesskey="2">Drag along and beating</a>:</td><td>&nbsp;&nbsp;</td><td align="left" valign="top">The basic array optimizations.
</td></tr>
<tr><td align="left" valign="top">&bull; <a href="#Why-C_002b_002b" accesskey="3">Why C++</a>:</td><td>&nbsp;&nbsp;</td><td align="left" valign="top">High level, low level.
</td></tr>
<tr><td align="left" valign="top">&bull; <a href="#Guidelines" accesskey="4">Guidelines</a>:</td><td>&nbsp;&nbsp;</td><td align="left" valign="top">How ra-ra tries to do things.
</td></tr>
<tr><td align="left" valign="top">&bull; <a href="#Other-libraries" accesskey="5">Other libraries</a>:</td><td>&nbsp;&nbsp;</td><td align="left" valign="top">Inspiration and desperation.
</td></tr>
</table>

<hr>
<a name="Rank-polymorphism"></a>
<div class="header">
<p>
Next: <a href="#Drag-along-and-beating" accesskey="n" rel="next">Drag along and beating</a>, Up: <a href="#Overview" accesskey="u" rel="up">Overview</a> &nbsp; </p>
</div>
<a name="Rank-polymorphism-1"></a>
<h3 class="section">1.1 Rank polymorphism</h3>

<p><em>Rank polymorphism</em> is the ability to treat an array of rank <em>r</em> as an array of lower rank where the elements are themselves arrays.
</p>
<p>For example, think of a matrix A, a 2-array with sizes (n₀, n₁) where the elements A(i₀, i₁) are numbers. If we consider the subarrays (rows) A(0, ...), A(1, ...), ..., A(n₀-1, ...) as individual elements, then we have a new view of A as a 1-array of size n₀ with those rows as elements. We say that the rows A(i₀)≡A(i₀, ...) are the 1-<em>cells</em> of A, and the numbers A(i₀, i₁) are 0-cells of A. For an array of arbitrary rank <em>r</em> the (<em>r</em>-1)-cells of A are called its <em>items</em>.
</p>
<p>An obvious way to store an array in linearly addressed memory is to place its items one after another. So we would store a 3-array as
</p>
<blockquote>
<p>A: [A(0), A(1), ...]
</p></blockquote>

<p>and the items of A(i₀), etc. are in turn stored in the same way, so
</p>
<blockquote>
<p>A: [A(0): [A(0, 0), A(0, 1) ...], ...]
</p></blockquote>

<p>and the same for the items of A(i₀, i₁), etc.
</p>
<blockquote>
<p>A: [[A(0, 0): [A(0, 0, 0), A(0, 0, 1) ...], A(0, 1): [A(0, 1, 0), A(0, 1, 1) ...]], ...]
</p></blockquote>

<p>This way to lay out an array in memory is called <em>row-major order</em> or <em>C-order</em>, since it&rsquo;s the default order for arrays in C (see <a href="#Other-libraries">Other libraries</a>). A row-major array A with sizes (n₀, n₁, ... nᵣ₋₁) can be looked up like this:
</p>
<blockquote>
<p>A(i₀, i₁, ...) = (storage-of-A) [(((i₀n₁ + i₁)n₂ + i₂)n₃ + ...)+iᵣ₋₁] = (storage-of-A) [o + s₀i₀ + s₁i₁ +  ...]
</p></blockquote>

<p>where the numbers (s₀, s₁, ...) are called the <em>strides</em> or the <em>dope vector</em> REF. Note that the &lsquo;linear&rsquo; or &lsquo;raveled&rsquo; address [o + s₀i₀ + s₁i₁ +  ...] is an affine function of (i₀, i₁, ...). Therefore if we represent an array as a tuple
</p>
<blockquote>
<p>A ≡ ((storage-of-A), o, (s₀, s₁, ...))
</p></blockquote>

<p>then any affine transformation of the indices can be achieved simply by modifying the numbers (o, (s₀, s₁, ...)), with no need to touch the storage. This includes very common operations such as: transposing axes, reversing the order along an axis, most cases of slicing, and some important cases of reshaping or tiling the array.
</p>
<p>A trivial example is the i₀-th item of A:
</p>
<blockquote>
<p>A(i₀) ≡ ((storage-of-A), o+s₀i₀, (s₁, ...))
</p></blockquote>

<p>Note that we can iterate over these items by simply bumping the pointer o+s₀i₀. This means that iterating over (k&gt;0)-cells doesn&rsquo;t cost any  more than iterating over 0-cells.
</p>
<hr>
<a name="Drag-along-and-beating"></a>
<div class="header">
<p>
Next: <a href="#Why-C_002b_002b" accesskey="n" rel="next">Why C++</a>, Previous: <a href="#Rank-polymorphism" accesskey="p" rel="prev">Rank polymorphism</a>, Up: <a href="#Overview" accesskey="u" rel="up">Overview</a> &nbsp; </p>
</div>
<a name="Drag-along-and-beating-1"></a>
<h3 class="section">1.2 Drag along and beating</h3>




<hr>
<a name="Why-C_002b_002b"></a>
<div class="header">
<p>
Next: <a href="#Guidelines" accesskey="n" rel="next">Guidelines</a>, Previous: <a href="#Drag-along-and-beating" accesskey="p" rel="prev">Drag along and beating</a>, Up: <a href="#Overview" accesskey="u" rel="up">Overview</a> &nbsp; </p>
</div>
<a name="Why-C_002b_002b-1"></a>
<h3 class="section">1.3 Why C++</h3>

<p>Of course the main reason is that (this being a personal project) I&rsquo;m more familiar with C++ than with other languages to which the following applies.
</p>
<p>However, C++ is unique in that it supports the low level control that is necessary for interoperation with external libraries and languages, but still has the abstraction power to create the features we want even though the language has no native support for most of them.
</p>
<p>The classic array languages, APL and J, have their support for arrays baked in. The same is true for other languages with array facilities such as Fortran or Octave/Matlab. Array libraries for general purpose languages usually depend heavily on C extensions. In Numpy&rsquo;s case this is both for reasons of flexibility (e.g. to obtain predictable memory layout and machine types) and of performance.
</p>
<p>On the other extreme, an array library for C would be hampered by the limited means of abstraction in the language (no polymorphism, no metaprogramming, etc.) so that the natural choice of C programmers is to resort to code generators, which eventually turn into new languages.
</p>
<p>In C++, a library is enough.
</p>
<hr>
<a name="Guidelines"></a>
<div class="header">
<p>
Next: <a href="#Other-libraries" accesskey="n" rel="next">Other libraries</a>, Previous: <a href="#Why-C_002b_002b" accesskey="p" rel="prev">Why C++</a>, Up: <a href="#Overview" accesskey="u" rel="up">Overview</a> &nbsp; </p>
</div>
<a name="Guidelines-1"></a>
<h3 class="section">1.4 Guidelines</h3>

<p>ra-ra attempts to be general, consistent, and transparent.
</p>
<p>Generality is achieved by removing arbitrary restrictions and by adopting the rank extension mechanism of J. ra-ra supports array operations with an arbitrary number of arguments. Any of the arguments in an array expression can be read from or written to. Arrays or array expressions can be of any rank. Slicing operations work for subscripts of any rank, as in APL. You can freely use your own types as array elements.
</p>
<p>Consistency is achieved by having a clear set of concepts and having the realizations of those concepts adhere to the concept as closely as possible. ra-ra offers a few different types of views and containers, but it should be possible to use them interchangeably whenever the properties that justify their existence are not involved. When this isn&rsquo;t possible, it&rsquo;s a bug. For example, you can currently create a higher rank iterator on a <code>View</code> but not a <code>SmallView</code>; this is a bug.
</p>
<p>Sometimes consistency requires a choice. For example, given array views A and B, <code>A=B</code> copies the contents of view B into view A. To change view A instead (to treat A as a pointer) would be the default meaning of A=B for C++ types, and result in better consistency with the rest of the language, but I have decided that having consistency between views and containers (which &lsquo;are&rsquo; their contents in a sense that views aren&rsquo;t) is more important.
</p>
<p>Transparency is achieved by avoiding opaque types. An array view consists of a pointer and a list of strides and I see no point in hiding that. Manipulating the strides directly is often useful. A container consists of storage and a view and that isn&rsquo;t hidden either. Some of the types have an obscure implementation but I consider that a defect. Ideally you should be able to rewrite expressions on the fly, or plug in your own traversal methods or storage handling.
</p>
<p>That isn&rsquo;t to mean that you need to be in command of a lot of internal detail to be able to use the library. I hope to have provided a high level interface to most operations and a reasonably sweet syntax. However, transparency is critical to achieve interoperation with external libraries and languages. When you need to, you&rsquo;ll be able to guarantee that your array is stored by compact columns or that the real parts are interleaved with the imaginary parts.
</p>
<hr>
<a name="Other-libraries"></a>
<div class="header">
<p>
Previous: <a href="#Guidelines" accesskey="p" rel="prev">Guidelines</a>, Up: <a href="#Overview" accesskey="u" rel="up">Overview</a> &nbsp; </p>
</div>
<a name="Other-array-libraries"></a>
<h3 class="section">1.5 Other array libraries</h3>

<p>Here I try to list the C++ array libraries that I know of, or libraries that I think deserve a mention for the way they deal with arrays. It is not an extensive review, since I have only used a few of these libraries myself. Please follow the links if you want to be properly informed.
</p>
<p>Since the C++ standard library doesn&rsquo;t offer a standard multidimensional array type, some libraries for specific tasks (linear algebra operations, finite elements, optimization) offer an accessory array library, which may be more or less general. Other libraries have generic array interfaces without needing to provide an array type. FFTW is a good example, maybe because it isn&rsquo;t C++!
</p>
<p>C++ offers multidimensional arrays as a legacy feature from C, e.g. <code>int a[3][4]</code>. These decay to pointers when you do nearly anything with them, don&rsquo;t know their own sizes or rank, and are generally too limited.
</p>
<p>The C++ standard library also offers a number of containers that can be used as 1-arrays, of which the most important are <code>&lt;array&gt;</code>, <code>&lt;vector&gt;</code> and <code>&lt;valarray&gt;</code>. Neither supports higher ranks out of the box, but <code>&lt;valarray&gt;</code> offers array operations for 1-arrays. ra-ra makes use of <code>&lt;array&gt;</code> and <code>&lt;vector&gt;</code> for storage and bootstrapping so we&rsquo;ll mention these containers from time to time.
</p>
<p>Blitz++ (REF) pioneered the use of expression templates in C++. It supported higher rank arrays, as high as it was practical in C++ at the time, but not dynamic rank. It also supported small arrays with compile time sizes, and convenience features such as Fortran-order constructors and arbitrary lower bounds for the array indices (both of which ra-ra doesn&rsquo;t support on purpose). Storage for large arrays was reference-counted, while in ra-ra that is optional but not the default. It placed a strong emphasis on performance, with array traversal methods such as blocking, space filling curves, etc. To date it remains, I believe, one of the most general array libraries for C++. However, the implementation had to fight the limitations of C++98 and it offered no general rank extension mechanism.
</p>
<p>TODO More libraries.
</p>
<p>TODO Maybe review other languages, at least the important ones (Fortran/APL/J/Matlab/Numpy).
</p>
<hr>
<a name="Usage"></a>
<div class="header">
<p>
Next: <a href="#Reference" accesskey="n" rel="next">Reference</a>, Previous: <a href="#Overview" accesskey="p" rel="prev">Overview</a>, Up: <a href="#Top" accesskey="u" rel="up">Top</a> &nbsp; </p>
</div>
<a name="Usage-1"></a>
<h2 class="chapter">2 Usage</h2>

<p>This is an extended exposition of the features of ra-ra and is probably best read in order. For details on specific functions or types, please see <a href="#Reference">Reference</a>.
</p>
<table class="menu" border="0" cellspacing="0">
<tr><td align="left" valign="top">&bull; <a href="#Using-ra_002dra" accesskey="1">Using ra-ra</a>:</td><td>&nbsp;&nbsp;</td><td align="left" valign="top">ra-ra is a header-only library.
</td></tr>
<tr><td align="left" valign="top">&bull; <a href="#Containers-and-views" accesskey="2">Containers and views</a>:</td><td>&nbsp;&nbsp;</td><td align="left" valign="top">Data objects.
</td></tr>
<tr><td align="left" valign="top">&bull; <a href="#Array-operations" accesskey="3">Array operations</a>:</td><td>&nbsp;&nbsp;</td><td align="left" valign="top">Building and executing expressions.
</td></tr>
<tr><td align="left" valign="top">&bull; <a href="#Rank-extension" accesskey="4">Rank extension</a>:</td><td>&nbsp;&nbsp;</td><td align="left" valign="top">How array operands are matched.
</td></tr>
<tr><td align="left" valign="top">&bull; <a href="#Subarray-iteration" accesskey="5">Subarray iteration</a>:</td><td>&nbsp;&nbsp;</td><td align="left" valign="top">At any rank.
</td></tr>
<tr><td align="left" valign="top">&bull; <a href="#Slicing" accesskey="6">Slicing</a>:</td><td>&nbsp;&nbsp;</td><td align="left" valign="top">Subscripting is a special operation.
</td></tr>
<tr><td align="left" valign="top">&bull; <a href="#Special-objects" accesskey="7">Special objects</a>:</td><td>&nbsp;&nbsp;</td><td align="left" valign="top">Not arrays, yet arrays.
</td></tr>
<tr><td align="left" valign="top">&bull; <a href="#The-rank-conjunction" accesskey="8">The rank conjunction</a>:</td><td>&nbsp;&nbsp;</td><td align="left" valign="top">J comes to C++.
</td></tr>
<tr><td align="left" valign="top">&bull; <a href="#Compatibility" accesskey="9">Compatibility</a>:</td><td>&nbsp;&nbsp;</td><td align="left" valign="top">With the STL and others.
</td></tr>
<tr><td align="left" valign="top">&bull; <a href="#Extension">Extension</a>:</td><td>&nbsp;&nbsp;</td><td align="left" valign="top">Using your own types and more.
</td></tr>
<tr><td align="left" valign="top">&bull; <a href="#Internals">Internals</a>:</td><td>&nbsp;&nbsp;</td><td align="left" valign="top">For all the world to see.
</td></tr>
</table>

<hr>
<a name="Using-ra_002dra"></a>
<div class="header">
<p>
Next: <a href="#Containers-and-views" accesskey="n" rel="next">Containers and views</a>, Up: <a href="#Usage" accesskey="u" rel="up">Usage</a> &nbsp; </p>
</div>
<a name="Using-ra_002dra-1"></a>
<h3 class="section">2.1 Using ra-ra</h3>

<p>ra-ra is a header only library with no dependencies, so you just need to place the <code>ra/</code> folder somewhere in your include path and add <code>#include &lt;ra/operators.H&gt;</code> and <code>&lt;ra/io.H&gt;</code> at the top of your sources.
</p>
<p>A C++14 compiler with partial C++17 support is required. At the time of writing this means gcc 6.2 with <code>-std=c++1z</code>. Most tests pass under clang 3.9 with a couple of extra flags (<code>-Wno-missing-braces</code>, <code>-DRA_OPTIMIZE_SMALLVECTOR=0</code>).
</p>
<p>Here is a minimal program:
</p>
<div class="example">
<pre class="verbatim">#include &lt;ra/operators.H&gt;
#include &lt;ra/io.H&gt;
#include &lt;iostream&gt;

int main()
{
    ra::Owned&lt;char, 2&gt; A({2, 5}, &quot;helloworld&quot;);
    std::cout &lt;&lt; format_array(transpose&lt;1, 0&gt;(A), false, &quot;|&quot;) &lt;&lt; std::endl;
}
</pre><pre class="example">  -|
h|w
e|o
l|r
l|l
d|d
</pre></div>


<hr>
<a name="Containers-and-views"></a>
<div class="header">
<p>
Next: <a href="#Array-operations" accesskey="n" rel="next">Array operations</a>, Previous: <a href="#Using-ra_002dra" accesskey="p" rel="prev">Using ra-ra</a>, Up: <a href="#Usage" accesskey="u" rel="up">Usage</a> &nbsp; </p>
</div>
<a name="Containers-and-views-1"></a>
<h3 class="section">2.2 Containers and views</h3>

<p>ra-ra offers two kinds of data objects. The first is the <em>container</em>, whose defining characteristic is that it owns its data. Creating a container uses memory and destroying it causes that memory to be freed.
</p>
<p>There are three kinds of containers: fixed size, fixed rank/variable size, and variable rank. Here fixed means &lsquo;compile time constant&rsquo; while variable is normally a run time constant. (Some variable size arrays can be resized but variable rank arrays cannot normally have their rank changed. Instead, you create a new container or view with the rank you want.)
</p>
<p>For example:
</p>
<div class="example">
<pre class="verbatim">{
    ra::Small&lt;double, 2, 3&gt; a(0.);       // a fixed size 2x3 array
    ra::Owned&lt;double, 2&gt; b({2, 3}, 0.);  // a variable size 2x3 array
    ra::Owned&lt;double&gt; c({2, 3}, 0.);     // a variable rank 2x3 array
    // a, b, c destroyed at end of scope
}
</pre></div>

<p>The main reason to have all these different types is performance; the compiler can do a much better job when it knows the size or the rank of the array. Also, the sizes of a fixed size array do not need to be stored in memory so if you have thousands of small arrays it certainly pays off to use the fixed size types for them. Fixed size or fixed rank arrays are also safer to use; sometimes ra-ra will be able to detect errors in the sizes or ranks of array operands at compile time, if the appropriate types are used.
</p>
<p>Container constructors come in two main forms. The first takes a single argument which is copied into the new container. This argument provides shape information if the container type requires it.
</p>
<div class="example">
<pre class="verbatim">ra::Small&lt;double, 2, 3&gt; a = 0.;  // 0. is copied into a
ra::Small&lt;double, 2, 3&gt; b = a;   // the contents of a are copied into b
ra::Owned&lt;double&gt; c = a;         // c takes the size of a and a is copied into c
ra::Owned&lt;double&gt; d = 0.;        // d is a 0-array with one element d()==0.
</pre></div>

<p>The second form takes two arguments, one giving the shape, the second the contents.
</p>
<div class="example">
<pre class="verbatim">ra::Owned&lt;double, 2&gt; a({2, 3}, 1.);  // a has size 2x3 and be filled with 1.
ra::Owned&lt;double&gt; b({2, 3}, a);      // b has size 2x3 and a is copied into b
</pre></div>

<p>The last example may result in an error if the shape of <code>a</code> and {2,&nbsp;<!-- /@w -->3} don&rsquo;t match. Here the shape of <code>1.</code> (which is ()) matches (2,&nbsp;<!-- /@w -->3) by a mechanism of rank extension (see <a href="#Rank-extension">Rank extension</a>).
</p>
<p>Finally, there are special constructors where the content argument is either a pointer or an <code>std::initializer_list</code>. This argument isn&rsquo;t used for shape <a name="DOCF1" href="#FOOT1"><sup>1</sup></a>, but only as the (row-major) ravel of the content. The pointer constructor is unsafe —use at your own risk! Nested <code>std::initializer_list</code> isn&rsquo;t supported yet, but may be supported in the future.
</p>
<div class="example">
<pre class="verbatim">ra::Owned&lt;double, 2&gt; a({2, 3}, {1, 2, 3, 4, 5, 6}); // {{1, 2, 3}, {4, 5, 6}}

double bx[6] = {1, 2, 3, 4, 5, 6}
ra::Owned&lt;double, 2&gt; b({3, 2}, bx); // {{1, 2}, {3, 4}, {5, 6}}

double cx[4] = {1, 2, 3, 4}
ra::Owned&lt;double, 2&gt; c({3, 2}, cx); // *** WHO NOSE ***

using sizes = mp::int_list&lt;2, 3&gt;;
using strides = mp::int_list&lt;1, 2&gt;;
ra::SmallArray&lt;real, sizes, strides&gt; a { 1, 2, 3, 4, 5, 6 }; // {{1, 2, 3}, {4, 5, 6}} stored column-major
</pre></div>

<p>Sometimes the pointer constructor gets in the way (TODO): </p>
<div class="example">
<pre class="verbatim">ra::Owned&lt;char const *, 1&gt; A({3}, &quot;hello&quot;); // ERROR: try to convert char to char const *
ra::Owned&lt;char const *, 1&gt; A({3}, ra::scalar(&quot;hello&quot;)); // ok, &quot;hello&quot; is a single item
std::cout &lt;&lt; format_array(A, false, &quot;|&quot;) &lt;&lt; std::endl;
</pre><pre class="example">  -| hello|hello|hello
</pre></div>


<p>A <em>view</em> is similar to a container in that it points to actual data in memory. However, the view doesn&rsquo;t own that data and destroying the view won&rsquo;t affect it. For example:
</p>
<div class="example">
<pre class="verbatim">ra::Owned&lt;double&gt; c({2, 3}, 0.);     // a variable rank 2x3 array
{
    auto c1 = c(1);                  // the first row of array c
    // c1 is destroyed here
}
// can still use c here
</pre></div>

<p>The data accessed through a view is the data of the &lsquo;root&rsquo; container, so modifying the first will be reflected in the latter.
</p>
<div class="example">
<pre class="verbatim">ra::Owned&lt;double&gt; c({2, 3}, 0.);
auto c1 = c(1);
c1(2) = 9.;                      // c(1, 2) = 9.
</pre></div>

<p>Just as for containers, there are separate types of views depending on whether the size is known at compile time, the rank is known at compile time but the size is not, or neither the size nor the rank are known at compile time. ra-ra has functions to create the most common kinds of views:
</p>
<div class="example">
<pre class="verbatim">ra::Owned&lt;double&gt; c({2, 3}, {1, 2, 3, 4, 5, 6});
auto ct = transpose&lt;1, 0&gt;(c); // {{1, 4}, {2, 5}, {3, 6}}
auto cr = reverse(c, 0); // {{4, 5, 6}, {1, 2, 3}}
</pre></div>

<p>However, views can point to anywhere in memory and that memory doesn&rsquo;t have to belong to a ra-ra container. For example:
</p>
<div class="example">
<pre class="verbatim">int raw[6] = {1, 2, 3, 4, 5, 6};
ra::View&lt;int&gt; v1({{2, 3}, {3, 1}}, raw); // view with sizes {2, 3} strides {3, 1}
ra::View&lt;int&gt; v2({2, 3}, raw);           // same, default C (row-major) strides
</pre></div>

<p>Containers can be treated as views and the container types convert implicitly to view types of the same &lsquo;fixedness&rsquo;. Therefore if you declare a function
</p>
<div class="example">
<pre class="verbatim">void f(ra::View&lt;int, 3&gt; &amp; v);
</pre></div>

<p>you may pass it an object of type <code>ra::Owned&lt;int, 3&gt;</code>.
</p>

<hr>
<a name="Array-operations"></a>
<div class="header">
<p>
Next: <a href="#Rank-extension" accesskey="n" rel="next">Rank extension</a>, Previous: <a href="#Containers-and-views" accesskey="p" rel="prev">Containers and views</a>, Up: <a href="#Usage" accesskey="u" rel="up">Usage</a> &nbsp; </p>
</div>
<a name="Array-operations-1"></a>
<h3 class="section">2.3 Array operations</h3>

<p>To apply an operation to each element of an array, use the function <code>for_each</code>. The array is traversed in an order that is decided by the library.
</p>
<div class="example">
<pre class="verbatim">ra::Small&lt;double, 2, 3&gt; a = {1, 2, 3, 4, 5, 6};
real s = 0.;
for_each([&amp;s](auto &amp;&amp; a) { s+=a; }, a);
</pre><pre class="example">&rArr; s = 21.
</pre></div>

<p>To construct an array expression but stop short of executing it, use the function <code>map</code>. The expression will be executed implicitly when it is assigned to a view, printed out, etc.
</p>
<div class="example">
<pre class="verbatim">using T = ra::Small&lt;double, 2, 2&gt;;
T a = {1, 2, 3, 4};
T b = {10, 20, 30, 40};
T c = map([](auto &amp;&amp; a, auto &amp;&amp; b) { return a+b; }, a, b); // (1)
</pre><pre class="example">&rArr; c = { 11, 22, 33, 44 }
</pre></div>

<p>Expressions may take any number of arguments and be nested arbitrarily.
</p>
<div class="example">
<pre class="verbatim">T d = 0;
for_each([](auto &amp;&amp; a, auto &amp;&amp; b, auto &amp;&amp; d) { d = a+b; }, a, b, d); // same as (1)
for_each([](auto &amp;&amp; ab, auto &amp;&amp; d) { d = ab; },
map([](auto &amp;&amp; a, auto &amp;&amp; b) { return a+b; }, a, b), d); // same as (1)
</pre></div>

<p>The operator of an expression may return a reference and you may assign to an expression in that case. ra-ra will complain if the expression is somehow not assignable.
</p>
<div class="example">
<pre class="verbatim">T d = 0;
map([](auto &amp; d) -&gt; decltype(auto) { return d; }, d) // just pass d along
= map([](auto &amp;&amp; a, auto &amp;&amp; b) { return a+b; }, a, b); // same as (1)
</pre></div>

<p>ra-ra defines many shortcuts for common array operations. You can of course just do:
</p>
<div class="example">
<pre class="verbatim">T c = a+b; // same as (1)
</pre></div>

<hr>
<a name="Rank-extension"></a>
<div class="header">
<p>
Next: <a href="#Subarray-iteration" accesskey="n" rel="next">Subarray iteration</a>, Previous: <a href="#Array-operations" accesskey="p" rel="prev">Array operations</a>, Up: <a href="#Usage" accesskey="u" rel="up">Usage</a> &nbsp; </p>
</div>
<a name="Rank-extension-1"></a>
<h3 class="section">2.4 Rank extension</h3>

<p>Rank extension is the mechanism that allows <code>R+S</code> to be defined even when <code>R</code>, <code>S</code> may have different ranks. The idea is an interpolation of the following basic cases.
</p>
<p>Suppose first that <code>R</code> and <code>S</code> have the same rank. We require that the shapes be the same. Then the shape of <code>R+S</code> will be the same as the shape of either <code>R</code> or <code>S</code> and the elements of <code>R+S</code> will be
</p>
<blockquote>
<p><code>(R+S)(i₀ i₁ ... i₍ᵣ₋₁₎) = R(i₀ i₁ ... i₍ᵣ₋₁₎) + S(i₀ i₁ ... i₍ᵣ₋₁₎)</code>
</p></blockquote>

<p>where <code>r</code> is the rank of <code>R</code>.
</p>
<p>Now suppose that <code>S</code> has rank 0. The shape of <code>R+S</code> is the same as the shape of <code>R</code> and the elements of <code>R+S</code> will be
</p>
<blockquote>
<p><code>(R+S)(i₀ i₁ ... i₍ᵣ₋₁₎) = R(i₀ i₁ ... i₍ᵣ₋₁₎) + S()</code>.
</p></blockquote>

<p>The two rules above are supported by all primitive array languages, e.g. Matlab REF. But suppose that <code>S</code> has rank <code>s</code>, where <code>0&lt;s&lt;r</code>. Looking at the expressions above, it seems natural to define <code>R+S</code> by
</p>
<blockquote>
<p><code>(R+S)(i₀ i₁ ... i₍ₛ₋₁₎ ... i₍ᵣ₋₁₎) = R(i₀ i₁ ... i₍ₛ₋₁₎ ... i₍ᵣ₋₁₎) + S(i₀ i₁ ... i₍ₛ₋₁₎)</code>.
</p></blockquote>

<p>That is, after we run out of indices in <code>S</code>, we simply repeat the elements. We have aligned the shapes so:
</p>
<blockquote>
<pre class="verbatim">[n₀ n₁ ... n₍ₛ₋₁₎ ... n₍ᵣ₋₁₎]
[n₀ n₁ ... n₍ₛ₋₁₎]
</pre></blockquote>

<p>This rank extension rule is used by J REF and is known as <em>prefix agreement</em>. (The opposite rule of <em>suffix agreement</em> is used, for example, in Numpy REF.)
</p>
<p>You can verify that the prefix agreement rule is distributive. Therefore it can be applied to nested expressions or to expressions with any number of arguments. This rule is applied systematically throughout ra-ra, even in assignment expressions. For example,
</p>
<div class="example">
<pre class="verbatim">ra::Small&lt;int, 3&gt; x {3, 5, 9};
ra::Small&lt;int, 3, 2&gt; a = x; // assign x(i) to each a(i, j)
</pre><pre class="example">&rArr; a = {{3, 3}, {5, 5}, {9, 9}}
</pre></div>

<div class="example">
<pre class="verbatim">ra::Small&lt;int, 3&gt; x(0.);
ra::Small&lt;int, 3, 2&gt; a = {1, 2, 3, 4, 5, 6};
x += a; // sum the rows of a
</pre><pre class="example">&rArr; x = {3, 7, 11}
</pre></div>

<div class="example">
<pre class="verbatim">ra::Owned&lt;double, 3&gt; a({5, 3, 3}, ra::_0);
ra::Owned&lt;double, 2&gt; b({5}, 0.);
b += transpose&lt;0, 1, 1&gt;(a); // b(i) = ∑ⱼ a(i, j, j)
</pre><pre class="example">&rArr; b = {0, 3, 6, 9, 12}
</pre></div>

<p>An obvious weakness of prefix agreement is that sometimes the axes you want to match are not the prefix axes. Obviously transposing the axes before extension is a workaround. For a more general form of rank extension, see <a href="#The-rank-conjunction">The rank conjunction</a>.
</p>
<p>Other languages have a feature similar to rank extension called &lsquo;broadcasting&rsquo;. For example, in the way it&rsquo;s implemented in Numpy, an array of shape [A B 1 D] will match an array of shape [A B C D]. The process of broadcasting consists in inserting so-called &lsquo;singleton dimensions&rsquo; (axes with size one) to align the axes that one wishes to match. This is more general than prefix agreement, because any axes can be matched. You can think of prefix agreement as the case where all the singleton dimensions are added to the end of the shape.
</p>
<p>Singleton broadcasting isn&rsquo;t entirely general either, since it doesn&rsquo;t handle transposition. Another drawback is that it muddles the distinction between a scalar and a vector of size 1. Sometimes, an axis of size 1 is no more than that, and if 2!=3 is a size error, it isn&rsquo;t obvious why 1!=2 shouldn&rsquo;t be.
</p>
<hr>
<a name="Subarray-iteration"></a>
<div class="header">
<p>
Next: <a href="#Slicing" accesskey="n" rel="next">Slicing</a>, Previous: <a href="#Rank-extension" accesskey="p" rel="prev">Rank extension</a>, Up: <a href="#Usage" accesskey="u" rel="up">Usage</a> &nbsp; </p>
</div>
<a name="Subarray-iteration-1"></a>
<h3 class="section">2.5 Subarray iteration</h3>

<hr>
<a name="Slicing"></a>
<div class="header">
<p>
Next: <a href="#Special-objects" accesskey="n" rel="next">Special objects</a>, Previous: <a href="#Subarray-iteration" accesskey="p" rel="prev">Subarray iteration</a>, Up: <a href="#Usage" accesskey="u" rel="up">Usage</a> &nbsp; </p>
</div>
<a name="Slicing-1"></a>
<h3 class="section">2.6 Slicing</h3>

<p>Slicing is an array extension of the subscripting operation. However, tradition and convenience have given it a special status in most array languages, together with some peculiar semantics that ra-ra supports.
</p>
<p>The form of the scripting operator <code>A(i₀, i₁, ...)</code> makes it plain that <code>A</code> is a function of <code>rank(A)</code> integer arguments. Therefore an array extension is immediately available through <code>map</code>. For example:
</p>
<div class="example">
<pre class="verbatim">ra::Owned&lt;double, 1&gt; a = {1., 2., 3., 4.};
ra::Owned&lt;int, 1&gt; i = {1, 3};
map(a, i) = 77.;
</pre><pre class="example">&rArr; a = {1., 77., 3, 77.}
</pre></div>

<p>Just as with any use of <code>map</code>, array arguments are subject to the prefix agreement rule.
</p>
<div class="example">
<pre class="verbatim">ra::Owned&lt;double, 2&gt; a({2, 2}, {1., 2., 3., 4.});
ra::Owned&lt;int, 1&gt; i = {1, 0};
ra::Owned&lt;double, 1&gt; b = map(a, i, 0);
</pre><pre class="example">&rArr; b = {3., 1.} // {a(1, 0), a(0, 0)}
</pre></div>

<div class="example">
<pre class="verbatim">ra::Owned&lt;int, 1&gt; j = {0, 1};
b = map(a, i, j);
</pre><pre class="example">&rArr; b = {3., 2.} // {a(1, 0), a(0, 1)}
</pre></div>

<p>The latter is a form of sparse subscripting.
</p>
<p>Most array operations (e.g. <code>+</code>) are defined through <code>map</code> in this way. For example, <code>A+B+C</code> is defined as <code>map(+, A, B, C)</code> (or the equivalent <code>map(+, map(+, A, B), C)</code>). Not so for the subscripting operation:
</p>

<div class="example">
<pre class="verbatim">ra::Owned&lt;double, 2&gt; A({2, 2}, {1., 2., 3., 4.});
ra::Owned&lt;int, 1&gt; i = {1, 0};
ra::Owned&lt;int, 1&gt; j = {0, 1};
// {{A(i₀, j₀), A(i₀, j₁)}, {A(i₁, j₀), A(i₁, j₁)}}
ra::Owned&lt;double, 2&gt; b = A(i, j);
</pre><pre class="example">&rArr; b = {{3., 4.}, {1., 2.}}
</pre></div>

<p><code>A(i, j, ...)</code> is the <em>outer product</em> of the indices <code>(i, j, ...)</code> with operator <code>A</code>.
</p>
<p>This operation sees much more use in practice than <code>map(A, i, j ...)</code>. Besides, when the subscripts <code>i, j, ...</code> are scalars or <em>linear ranges</em> (integer sequences of the form <code>(o, o+s, ..., o+s*(n-1))</code>, the subscripting can be performed inmediately at constant cost and without needing to construct an expression object. This optimization is called <em>beating</em> REF. ra-ra is not smart enough to know when an arbitrary expression might be a linear range, so the following special objects are provided:
</p>
<dl>
<dt><a name="index-iota"></a>Special&nbsp;object<!-- /@w -->: <strong>iota</strong> <em>count [start:0 [step:1]]</em></dt>
<dd><p>Create a linear range <code>start, start+step, ... start+step*(count-1)</code>.
</p></dd></dl>

<p>This can used anywhere an array expression is expected.
</p>
<div class="example">
<pre class="verbatim">ra::Owned&lt;int, 1&gt; a = ra::iota(4, 3 -2);
</pre><pre class="example">&rArr; a = {3, 1, -1, -3}
</pre></div>

<p>Here, <code>b</code> and <code>c</code> are <code>View</code>s (see <a href="#Containers-and-views">Containers and views</a>).
</p><div class="example">
<pre class="verbatim">ra::Owned&lt;int, 1&gt; a = {1, 2, 3, 4, 5, 6};
auto b = a(iota(3));
auto c = a(iota(3, 3));
</pre><pre class="example">&rArr; a = {1, 2, 3}
&rArr; a = {4, 5, 6}
</pre></div>

<dl>
<dt><a name="index-all"></a>Special&nbsp;object<!-- /@w -->: <strong>all</strong></dt>
<dd><p>Create a linear range <code>0, 1, ... (nᵢ-1)</code> when used as a subscript for the <code>i</code>-th argument of a subscripting expression.
</p></dd></dl>

<p>This object cannot stand alone as an array expression. All the examples below result in <code>View</code> objects:
</p>
<div class="example">
<pre class="verbatim">ra::Owned&lt;int, 2&gt; a({3, 2}, {1, 2, 3, 4, 5, 6});
auto b = a(ra::all, ra::all); // (1) a view of the whole of a
auto c = a(iota(3), iota(2)); // same as (1)
auto d = a(iota(3), ra::all); // same as (1)
auto e = a(ra:all, iota(2)); // same as (1)
auto f = a(0, ra::all); // first row of a
auto g = a(ra::all, 1); // second column of a
</pre></div>

<p><code>all</code> is a special case (<code>dots&lt;1&gt;</code>) of the more general object <code>dots</code>.
</p>
<dl>
<dt><a name="index-dots_003cn_003e"></a>Special&nbsp;object<!-- /@w -->: <strong>dots&lt;n&gt;</strong></dt>
<dd><p>Equivalent to as many instances of <code>ra::all</code> as indicated by <code>n</code>, which must not be negative. Each instance takes the place of one argument to the subscripting operation.
</p></dd></dl>

<p>This object cannot stand alone as an array expression. All the examples below result in <code>View</code> objects:
</p>
<div class="example">
<pre class="verbatim">auto h = a(ra::all, ra::all); // same as (1)
auto i = a(ra::all, ra::dots&lt;1&gt;); // same as (1)
auto j = a(ra::dots&lt;2&gt;); // same as (1)
auto k = a(ra::dots&lt;0&gt;, ra::dots&lt;2&gt;); // same as (1)
auto l = a(0, ra::dots&lt;1&gt;); // first row of a
auto m = a(ra::dots&lt;1&gt;, 1); // second column of a
</pre></div>

<p>This is useful when writing rank-generic code, see <code>examples/maxwell.C</code> in the distribution for an example.
</p>
<p>In addition to the special objects listed above, you can also omit any trailing <code>ra::all</code> subscripts. For example:
</p>
<div class="example">
<pre class="verbatim">ra::Owned&lt;int, 3&gt; a({2, 2, 2}, {1, 2, 3, 4, 5, 6, 7, 8});
auto a0 = a(0); // same as a(0, ra::all, ra::all)
auto a10 = a(1, 0); // same as a(1, 0, ra::all)
</pre><pre class="example">&rArr; a0 = {{1, 2}, {3, 4}}
&rArr; a10 = {5, 6}
</pre></div>

<p>This supports the notion (see <a href="#Rank-polymorphism">Rank polymorphism</a>) that a 3-array is also an 2-array where the elements are 1-arrays themselves, or a 1-array where the elements are 2-arrays. This important property is directly related to the mechanism of rank extension (see <a href="#Rank-extension">Rank extension</a>).
</p>
<hr>
<a name="Special-objects"></a>
<div class="header">
<p>
Next: <a href="#The-rank-conjunction" accesskey="n" rel="next">The rank conjunction</a>, Previous: <a href="#Slicing" accesskey="p" rel="prev">Slicing</a>, Up: <a href="#Usage" accesskey="u" rel="up">Usage</a> &nbsp; </p>
</div>
<a name="Special-objects-1"></a>
<h3 class="section">2.7 Special objects</h3>

<hr>
<a name="The-rank-conjunction"></a>
<div class="header">
<p>
Next: <a href="#Compatibility" accesskey="n" rel="next">Compatibility</a>, Previous: <a href="#Special-objects" accesskey="p" rel="prev">Special objects</a>, Up: <a href="#Usage" accesskey="u" rel="up">Usage</a> &nbsp; </p>
</div>
<a name="The-rank-conjunction-1"></a>
<h3 class="section">2.8 The rank conjunction</h3>

<p>We have seen in <a href="#Subarray-iteration">Subarray iteration</a> that it is possible to treat an r-array as an array of lower rank with subarrays as its elements. In the <code>.iter&lt;cell rank&gt;()</code> construction, this &lsquo;exploding&rsquo; is performed (notionally) on the argument; the operation of the array expression is applied blindly to these cells, whatever they turn out to be.
</p>
<div class="example">
<pre class="verbatim">for_each(sort, A.iter&lt;1&gt;()); // (in ra-ra) sort is a regular function, cell rank must be given
for_each(sort, A.iter&lt;0&gt;()); // (in ra-ra) error, bad cell rank
</pre></div>

<p>The array language J has instead the concept of <em>verb rank</em>. Every function (or <em>verb</em>) has an associated cell rank for each of its arguments. Therefore <code>.iter&lt;cell rank&gt;()</code> is not needed.
</p>
<div class="example">
<pre class="verbatim">for_each(sort_rows, A); // (not in ra-ra) will iterate over 1-cells of A, sort_rows knows
</pre></div>

<p>ra-ra doesn&rsquo;t have &lsquo;verb ranks&rsquo; yet. In practice one can think of ra-ra&rsquo;s operations as having a rank of 0. However, ra-ra supports a limited form of J&rsquo;s <em>rank conjunction</em>.
</p>
<p>This is an operator that takes one verb (such operators are known as <em>adverbs</em> in J) and produces another verb with different ranks. These ranks are used for rank extension through prefix agreement, but then the original verb is used on the cells that result. The rank conjunction can be nested, and this allows repeated rank extension before the innermost operation is applied.
</p>
<p>A standard example is &lsquo;outer product&rsquo;.
</p>
<div class="example">
<pre class="verbatim">ra::Owned&lt;int, 1&gt; a = {1, 2, 3};
ra::Owned&lt;int, 1&gt; b = {40, 50};
ra::Owned&lt;int, 2&gt; axb = map(ra::wrank&lt;0, 1&gt;([](auto &amp;&amp; a, auto &amp;&amp; b) { return a*b; }),
                            a, b)
</pre><pre class="example">&rArr; axb = {{40, 80, 120}, {50, 100, 150}}
</pre></div>

<p>It works like this. The verb <code>ra::wrank&lt;0, 1&gt;([](auto &amp;&amp; a, auto &amp;&amp; b) { return a*b; })</code> has verb ranks (0, 1), so the 0-cells of <code>a</code> are paired with the 1-cells of <code>b</code>. In this case <code>b</code> has a single 1-cell. The frames and the cell shapes of each operand are:
</p>
<div class="example">
<pre class="verbatim">a: 3 |
b:   | 2
</pre></div>

<p>Now the frames are rank-extended through prefix agreement.
</p>
<div class="example">
<pre class="verbatim">a: 3 |
b: 3 | 2
</pre></div>

<p>Now we need to perform the operation on each cell. The verb <code>[](auto &amp;&amp; a, auto &amp;&amp; b) { return a*b; }</code> has verb ranks (0, 0). This results in the 0-cells of <code>a</code> (which have shape ()) being rank-extended to the shape of the 1-cells of <code>b</code> (which is (2)).
</p>
<div class="example">
<pre class="verbatim">a: 3 | 2
b: 3 | 2
</pre></div>

<p>This use of the rank conjunction is packaged in ra-ra as the <a href="#x_002dfrom"><code>from</code></a> operator. It supports any number of arguments, not only two.
</p>
<div class="example">
<pre class="verbatim">ra::Owned&lt;int, 1&gt; a = {1, 2, 3};
ra::Owned&lt;int, 1&gt; b = {40, 50};
ra::Owned&lt;int, 2&gt; axb = from([](auto &amp;&amp; a, auto &amp;&amp; b) { return a*b; }), a, b)
</pre><pre class="example">&rArr; axb = {{40, 80, 120}, {50, 100, 150}}
</pre></div>

<p>Another example is matrix multiplication. For 2-array arguments C, A and B with shapes C: (m, n) A: (m, p) and B: (p, n), we want to perform the operation C(i, j) += A(i, k)*B(k, j). The axis alignment gives us the ranks we need to use.
</p>
<div class="example">
<pre class="verbatim">C: m |   | n
A: m | p |
B:   | p | n
</pre></div>

<p>First we&rsquo;ll align the first axes of C and A using the cell ranks (1, 1, 2). The cell shapes are:
</p>
<div class="example">
<pre class="verbatim">C: m | n
A: m | p
B:   | p n
</pre></div>

<p>Then we&rsquo;ll use the ranks (1, 0, 1) on the cells:
</p>
<div class="example">
<pre class="verbatim">C: m |   | n
A: m | p |
B:   | p | n
</pre></div>

<p>The final operation is a standard operation on arrays of scalars. In actual ra-ra syntax:
</p>
<div class="example">
<pre class="verbatim">ra::Owned A({3, 2}, {1, 2, 3, 4, 5, 6});
ra::Owned B({2, 3}, {7, 8, 9, 10, 11, 12});
ra::Owned C({3, 3}, 0.);
for_each(ra::wrank&lt;1, 1, 2&gt;(ra::wrank&lt;1, 0, 1&gt;([](auto &amp;&amp; c, auto &amp;&amp; a, auto &amp;&amp; b) { c += a*b; })), C, A, B);
</pre><pre class="example">&rArr; C = {{27, 30, 33}, {61, 68, 75}, {95, 106, 117}}
</pre></div>

<p>Note that <code>wrank</code> cannot be used to transpose axes in general.
</p>
<p>I hope that in the future something like <code>C(i, j) += A(i, k)*B(k, j)</code>, where <code>i, j, k</code> are special objects, can be automatically translated to the requisite combination of <code>wrank</code> and perhaps also <code>transpose</code>. For the time being, you have to align or transpose the axes yourself.
</p>
<hr>
<a name="Compatibility"></a>
<div class="header">
<p>
Next: <a href="#Extension" accesskey="n" rel="next">Extension</a>, Previous: <a href="#The-rank-conjunction" accesskey="p" rel="prev">The rank conjunction</a>, Up: <a href="#Usage" accesskey="u" rel="up">Usage</a> &nbsp; </p>
</div>
<a name="Compatibility-1"></a>
<h3 class="section">2.9 Compatibility</h3>

<hr>
<a name="Extension"></a>
<div class="header">
<p>
Next: <a href="#Internals" accesskey="n" rel="next">Internals</a>, Previous: <a href="#Compatibility" accesskey="p" rel="prev">Compatibility</a>, Up: <a href="#Usage" accesskey="u" rel="up">Usage</a> &nbsp; </p>
</div>
<a name="Extension-1"></a>
<h3 class="section">2.10 Extension</h3>

<hr>
<a name="Internals"></a>
<div class="header">
<p>
Previous: <a href="#Extension" accesskey="p" rel="prev">Extension</a>, Up: <a href="#Usage" accesskey="u" rel="up">Usage</a> &nbsp; </p>
</div>
<a name="Internals-1"></a>
<h3 class="section">2.11 Internals</h3>

<hr>
<a name="Reference"></a>
<div class="header">
<p>
Next: <a href="#Hazards" accesskey="n" rel="next">Hazards</a>, Previous: <a href="#Usage" accesskey="p" rel="prev">Usage</a>, Up: <a href="#Top" accesskey="u" rel="up">Top</a> &nbsp; </p>
</div>
<a name="Reference-1"></a>
<h2 class="chapter">3 Reference</h2>

<dl>
<dt><a name="index-map"></a>Function: <strong>map</strong> <em>op expr ...</em></dt>
<dd><p>Create array expression that applies <var>op</var> to <var>expr</var> ...
</p></dd></dl>

<p>For example:
</p><div class="example">
<pre class="verbatim">ra::Owned&lt;double, 1&gt; x = map(cos, ra::Small&lt;double, 1&gt; {0.});
</pre><pre class="example">&rArr; x = { 1. }
</pre></div>

<p><var>op</var> can return a reference. A typical use is subscripting. For example (TODO better example, e.g. using STL types):
</p>
<div class="example">
<pre class="verbatim">ra::Owned&lt;int, 2&gt; x = {{3, 3}, 0.};
map([](auto &amp;&amp; i, auto &amp;&amp; j) -&gt; int &amp; { return x(i, j); },
    ra::Owned&lt;int, 1&gt; {0, 1, 1, 2}, ra::Owned&lt;int, 1&gt; {1, 0, 2, 1})
  = 1;
</pre><pre class="example">&rArr; x = {{0, 1, 0}, {1, 0, 1}, {0, 1, 0}}
</pre></div>

<p>Here the anonymous function can be replaced by simply <code>x</code>. Remember that unspecified return type defaults to (value) <code>auto</code>, so either a explicit type or <code>decltype(auto)</code> should be used to return a reference.
</p>
<dl>
<dt><a name="index-for_005feach"></a>Function: <strong>for_each</strong> <em>op expr ...</em></dt>
<dd><p>Create array expression that applies <var>op</var> to <var>expr</var> ..., and traverse it.
</p></dd></dl>

<p><var>op</var> should normally return <code>void</code>. For example:
</p><div class="example">
<pre class="verbatim">double s = 0.;
for_each([&amp;s](auto &amp;&amp; a) { s+=a; }, ra::Small&lt;double, 1&gt; {1., 2., 3})
</pre><pre class="example">&rArr; s = 6.
</pre></div>

<dl>
<dt><a name="index-pack"></a>Function: <strong>pack</strong> <em>&lt;type&gt; expr ...</em></dt>
<dd><p>Create array expression that brace-constructs <var>type</var> from <var>expr</var>.
</p></dd></dl>

<dl>
<dt><a name="index-cast"></a>Function: <strong>cast</strong> <em>&lt;type&gt; expr</em></dt>
<dd><p>Create array expression that casts <var>expr</var> into <var>type</var>.
</p></dd></dl>

<dl>
<dt><a name="index-pick"></a>Function: <strong>pick</strong> <em>select_expr expr ...</em></dt>
<dd><p>Create array expression that selects the first of <var>expr</var> ... if <var>select_expr</var> is 0, the second if <var>select_expr</var> is 1, and so on. The expressions that are not selected are not looked up.
</p></dd></dl>

<p>This function cannot be defined using <var>map</var>, because <var>map</var> looks up each one of its argument expressions before calling <var>op</var>.
</p>
<p>For example:
</p><div class="example">
<pre class="verbatim">    ra::Small&lt;int, 3&gt; s {2, 1, 0};
    ra::Small&lt;char const *, 3&gt; z = pick(s, s*s, s+s, sqrt(s));
</pre><pre class="example">  &rArr; z = {1.41421, 2, 0}
</pre></div>

<dl>
<dt><a name="index-where"></a>Function: <strong>where</strong> <em>pred_expr true_expr false_expr</em></dt>
<dd><p>Create array expression that selects <var>true_expr</var> if <var>pred_expr</var> is <code>true</code>, and <var>false_expr</var> if <var>pred_expr</var> is <code>false</code>. The expression that is not selected is not looked up.
</p></dd></dl>

<p>For example:
</p><div class="example">
<pre class="verbatim">    ra::Owned&lt;double, 1&gt; s {1, -1, 3, 2};
    s = where(s&gt;=2, 2, s); // saturate s
</pre><pre class="example">  &rArr; s = {1, -1, 2, 2}
</pre></div>

<a name="x_002dfrom"></a><dl>
<dt><a name="index-from"></a>Function: <strong>from</strong> <em>op ... expr</em></dt>
<dd><p>Create outer product expression. This is defined as <em>E(i00, i01 ..., i10, i11, ..., ...) = op(expr0(i01, i01 ...), expr1(i10, i11, ...) ...)</em>.
</p></dd></dl>

<p>For example:
</p><div class="example">
<pre class="verbatim">    ra::Owned&lt;double, 1&gt; a {1, 2, 3};
    ra::Owned&lt;double, 1&gt; b {10, 20, 30};
    ra::Owned&lt;double, 2&gt; axb = from([](auto &amp;&amp; a, auto &amp;&amp; b) { return a*b; }, a, b)
</pre><pre class="example">  &rArr; axb = {{10, 20, 30}, {20, 40, 60}, {30, 60, 90}}
</pre></div>

<div class="example">
<pre class="verbatim">    ra::Owned&lt;int, 1&gt; i {2, 1};
    ra::Owned&lt;int, 1&gt; j {0, 1};
    ra::Owned&lt;double, 2&gt; A({3, 2}, {1, 2, 3, 4, 5, 6});
    ra::Owned&lt;double, 2&gt; Aij = from(A, i, j)
</pre><pre class="example">  &rArr; Aij = {{6, 5}, {4, 3}}
</pre></div>

<p>The last example is more or less how <code>A(i, j)</code> is actually implemented (see <a href="#The-rank-conjunction">The rank conjunction</a>).
</p>
<a name="x_002dwrank"></a><dl>
<dt><a name="index-wrank"></a>Function: <strong>wrank</strong> <em>&lt;input_rank ...&gt; op</em></dt>
<dd><p>Wrap op using a rank conjunction (see <a href="#The-rank-conjunction">The rank conjunction</a>).
</p></dd></dl>

<p>For example: TODO
</p><div class="example">
<pre class="verbatim"></pre><pre class="example">  &rArr; x = 0
</pre></div>

<dl>
<dt><a name="index-transpose"></a>Function: <strong>transpose</strong> <em>&lt;axes ...&gt; view</em></dt>
<dd><p>Create a new view by transposing the axes of <var>view</var>.
</p></dd></dl>

<p>This operation does not work on arbitrary array expressions yet. TODO FILL
</p>
<dl>
<dt><a name="index-diag"></a>Function: <strong>diag</strong> <em>view</em></dt>
<dd><p>Equivalent to <code>transpose&lt;0, 0&gt;(view)</code>.
</p></dd></dl>

<dl>
<dt><a name="index-reverse"></a>Function: <strong>reverse</strong> <em>view axis</em></dt>
<dd><p>Create a new view by reversing axis <var>k</var> of <var>view</var>.
</p></dd></dl>

<p>This is equivalent to <code>view(ra::dots&lt;k&gt;, ra::iota(view.size(k), view.size(k)-1, -1))</code>.
</p>
<p>This operation does not work on arbitrary array expressions yet. TODO FILL
</p>
<dl>
<dt><a name="index-stencil"></a>Function: <strong>stencil</strong> <em>view lo hi</em></dt>
<dd><p>Create a stencil on <var>view</var> with lower bounds <var>lo</var> and higher bounds <var>hi</var>.
</p></dd></dl>

<p><var>lo</var> and <var>hi</var> are rank-1 expressions indicating the extent of the stencil on each dimension. Scalars are rank extended, that is, <var>lo</var>=0 is equivalent to <var>lo</var>=(0, 0, ..., 0) with length equal to the rank <code>r</code> of <var>view</var>. The stencil view has twice as many axes as <var>view</var>. The first <code>r</code> dimensions are the same as those of <var>view</var> except that they have their sizes reduced by <var>lo</var>+<var>hi</var>. The last <code>r</code> dimensions correspond to the stencil around each element of <var>view</var>; the center element is at <code>s(i0, i1, ..., lo(0), lo(1), ...)</code>.
</p>
<p>This operation does not work on arbitrary array expressions yet. TODO FILL
</p>
<dl>
<dt><a name="index-collapse"></a>Function: <strong>collapse</strong></dt>
<dd><p>TODO
</p></dd></dl>

<dl>
<dt><a name="index-explode"></a>Function: <strong>explode</strong></dt>
<dd><p>TODO
</p></dd></dl>

<dl>
<dt><a name="index-format_005farray"></a>Function: <strong>format_array</strong> <em>expr [print_shape? [first_axis_separator [second_axis_separator ...]]]</em></dt>
<dd><p>TODO
</p></dd></dl>

<dl>
<dt><a name="index-ptr"></a>Function: <strong>ptr</strong> <em>pointer</em></dt>
<dd><p>TODO
</p></dd></dl>

<dl>
<dt><a name="index-vector"></a>Function: <strong>vector</strong> <em>foreign_vector</em></dt>
<dd><p>TODO
</p></dd></dl>

<dl>
<dt><a name="index-scalar"></a>Function: <strong>scalar</strong> <em>expr</em></dt>
<dd><p>TODO
</p></dd></dl>

<hr>
<a name="Hazards"></a>
<div class="header">
<p>
Next: <a href="#The-future" accesskey="n" rel="next">The future</a>, Previous: <a href="#Reference" accesskey="p" rel="prev">Reference</a>, Up: <a href="#Top" accesskey="u" rel="up">Top</a> &nbsp; </p>
</div>
<a name="Hazards-1"></a>
<h2 class="chapter">4 Hazards</h2>

<p>ra-ra applies its principles systematically and that can result in
surprises.
</p>
<p>behavior of operator= between views, construction of views.
</p>
<p>a = b = c doesn&rsquo;t work (expr = expr returns void).
</p>
<p>rank extension in assignment of low rank = high rank.
</p>
<ol>
<li> Item 0
</li><li> Item 1
</li><li> Item 2
</li></ol>

<hr>
<a name="The-future"></a>
<div class="header">
<p>
Previous: <a href="#Hazards" accesskey="p" rel="prev">Hazards</a>, Up: <a href="#Top" accesskey="u" rel="up">Top</a> &nbsp; </p>
</div>
<a name="The-future-1"></a>
<h2 class="chapter">5 The future</h2>

<p>Wishlist and acknowledged bugs.
</p>

<div class="footnote">
<hr>
<h4 class="footnotes-heading">Footnotes</h4>

<h3><a name="FOOT1" href="#DOCF1">(1)</a></h3>
<p>You can still use pointer or <code>std::initializer_list</code> for shape by using the functions <code>ptr</code> or <code>vector</code>.</p>
</div>
<hr>



</body>
</html>
