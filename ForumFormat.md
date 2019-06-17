*The new Forums support Markdown and with that comes HTML to some degree, this is a compiled list of everything I gathered. It will be posted, eventually, but for now GitHub should roughly support what Discourse supports, so this is good enough for now. I am personally using Typora to write everything before copy&pasting it into a Thread, this means I'll list my preferred ways and other variants as optional in details tags.*

---

# Table of Contents

1. [Introduction](#op-intro)

1. [Basic Markdown](#op-basicMD)
   1. [Headers](#op-basicMD-headers)
   2. [Font Style](#op-basicMD-fontStyles)

---
<a name="op-intro"></a>

# <font color="#55AF55">Introduction</font>

Inside a `code tag` is what I personally consider the best way of doing it, that usually is as Markdown. In `details tags` are alternatives to choose as well as its resulting output. Because the output is also inside a `details tag` I cannot use Markdown and therefore it is done in HTML. Discourse has some exceptions when it comes to Markdown support inside a `details tag` such as images are allowed as:

```
![Alt Text](Image Source URL)
```

I think GitHub is fine for now as it allows to look at the source and that's kinda nice, too.

<a name="op-basicMD"></a>

# <font color="#55AF55">Basic Markdown</font>

*Let's get this thing started with basic Markdown Syntax. You can use HTML, but Markdown was made to be easier to use.*

<a name="op-basicMD-headers"></a>

## <font color="#55AFFF">Headers</font>

<details><summary><kbd>Markdown</kbd></summary>
<pre>
    # Header 1
	## Header 2
	### Header 3
	#### Header 4
</pre>
</details>

<details><summary><kbd>HTML</kbd></summary>
<pre>
    &lt;h1>Header 1&lt;/h1>
    &lt;h2>Header 2&lt;/h2>
    &lt;h3>Header 3&lt;/h3>
    &lt;h4>Header 4&lt;/h4>
</pre>
</details>

<details><summary><kbd>Output</kbd></summary>
<pre>
    <h1>Header 1</h1>
    <h2>Header 2</h2>
    <h3>Header 3</h3>
    <h4>Header 4</h4>
</pre>
</details>
<a name="op-basicMD-fontStyles"></a>

## <font color="#55AFFF">Font Style</font>

<details><summary><kbd>BBCode</kbd></summary>
<pre>
	[I]Italic[/I]
	[B]Bold[/B]
	[I][B]Italic + Bold[/B][/I]
</pre>
</details>

<details><summary><kbd>Markdown</kbd></summary>
<pre>
    *Italic* or _Italic_
    **Bold** or __Bold__
    ***Italic + Bold*** or ___Italic + Bold___
</pre>
</details>

<details><summary><kbd>HTML</kbd></summary>
<pre>
        &lt;i>Italic&lt;/i>
        &lt;b>Bold&lt;/b>
        &lt;i>&lt;b>Italic + Bold&lt;/b>&lt;/i>
</pre>
</details>
<details><summary><kbd>Output</kbd></summary>
        <i>Italic</i><br />
        <b>Bold</b><br />
        <i><b>Italic + Bold</b></i>
</details>


