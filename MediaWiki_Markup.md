This page forms a quick reference for editing. It is based of the more
detailed version at
<span class="plainlinks">[Wikipedia](http://en.wikipedia.org/wiki/Help:Wiki_markup#External_links)</span>.

## Text Formatting

When making a website, you can format the contents of that page using
HTML tags. A tag consists of two parts; the start and the end. Different
tags have different effects on text. An example of a HTML tag is
`<b>your text</b>`, which appears as **your text**. Wiki markup uses
tags, but not neccessarily the same ones as HTML. For example, although
`<b>your text</b>` is HTML code, it will still produce **your text** if
you put it into a Wiki page. Below is a general outline of the Wiki
syntax; some code uses the HTML tag structure.

<table>
<thead>
<tr class="header">
<th><p>Format &amp; Appearance</p></th>
<th><p>Code</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p><strong>Bold</strong></p></td>
<td><p><code>'''text'''</code></p></td>
</tr>
<tr class="even">
<td><p><em>Italics</em></p></td>
<td><p><code>''text''</code></p></td>
</tr>
<tr class="odd">
<td><p><ins>Underline</ins></p></td>
<td><p><code>&lt;ins&gt;text&lt;/ins&gt;</code></p></td>
</tr>
<tr class="even">
<td><p><del>Strikethrough</del></p></td>
<td><p><code>&lt;del&gt;text&lt;/del&gt;</code></p></td>
</tr>
<tr class="odd">
<td><p>Indent</p></td>
<td><p><code>:text</code><br />
<em>Used when replying to a message on a Wiki page.</em></p></td>
</tr>
<tr class="even">
<td><p>Unordered List</p></td>
<td><p><code>*text</code></p></td>
</tr>
<tr class="odd">
<td><p>Ordered List</p></td>
<td><p><code>#text</code></p></td>
</tr>
<tr class="even">
<td><p><code>Code</code></p></td>
<td><p><code>&lt;code&gt;text&lt;/code&gt;</code></p></td>
</tr>
<tr class="odd">
<td><pre class="text"><code>Syntax highlighted text</code></pre></td>
<td><p><code>&lt;syntaxhighlight lang=&quot;text&quot;&gt;text&lt;/syntaxhighlight&gt;</code> <em><br />
Other languages you might want to use are <strong>edl</strong>, <strong>html4strict</strong>, <strong>html5</strong>, <strong>c</strong>, and <strong>cpp</strong>. All supported languages can be found <a href="http://www.mediawiki.org/wiki/Extension:SyntaxHighlight_GeSHi#Supported_languages">here</a>.</em></p></td>
</tr>
</tbody>
</table>

## Hyperlinks

| Link Type                                          | Code                                                                   | Preview                                                               |
| -------------------------------------------------- | ---------------------------------------------------------------------- | --------------------------------------------------------------------- |
| Link to page on wiki                               | `[[Main_Page\|Main Page]]`                                             | [Main Page](Main_Page "wikilink")                                     |
| Link to page on wiki (renamed)                     | `[[Main_Page\|Home]]`                                                  | [Home](Main_Page "wikilink")                                          |
| Link to external page (with external page icon)    | `[http://www.wikipedia.org Wikipedia]`                                 | [Wikipedia](http://www.wikipedia.org)                                 |
| Link to external page (without external page icon) | `<span class="plainlinks">[http://www.wikipedia.org Wikipedia]</span>` | <span class="plainlinks">[Wikipedia](http://www.wikipedia.org)</span> |
| Link to non-existing page on wiki                  | `[[NONEXISTINGPAGE\|NONEXISTINGPAGE]]`                                 | [NONEXISTINGPAGE](NONEXISTINGPAGE "wikilink")                         |

See [here](http://en.wikipedia.org/wiki/Help:Wiki_markup#Links_and_URLs)
for more link types.

## Tables

``` text
{| border="1" class="wikitable"
|+ Heading
! Column
! Column
! Column
|-
! Row
| Example || Example
|-
! Row
| Example
| Example
|}
```

Produces:

| Column | Column  | Column  |
| ------ | ------- | ------- |
| Row    | Example | Example |
| Row    | Example | Example |

Heading

Similarly,

``` text
{| class="wikitable"
|+ Heading
! Column !! Column !! Column
|-
| Row || Example || Example
|-
| Row || Example || Example
|-
| Row || Example || Example
|}
```

Produces:

| Column | Column  | Column  |
| ------ | ------- | ------- |
| Row    | Example | Example |
| Row    | Example | Example |
| Row    | Example | Example |

Heading

See [here](http://en.wikipedia.org/wiki/Help:Table) for more information
about tables.

## See Also

  - [Article maintenance](Article_maintenance "wikilink")
  - [Contribution Guidelines](Contribution_Guidelines "wikilink")