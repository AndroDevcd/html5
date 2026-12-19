# html5

An HTML5 parser for [Sharp](https://github.com/AndroDevcd/Sharp): the WHATWG parsing algorithm - the tokenizer with its
states and character references, the tree builder with its insertion modes, the adoption agency algorithm, foster
parenting, implied tags, quirks modes, SVG and MathML content, fragment parsing - so that broken markup gives the tree a
browser builds. With it a serializer back to HTML and CSS selectors over the tree. A port of
[parse5](https://github.com/inikulin/parse5) (the parser and the serializer) and of
[css-select](https://github.com/fb55/css-select) / [css-what](https://github.com/fb55/css-what) (the selectors). Written
entirely in Sharp, no native code; nothing runs: no scripts, no fetching.

The parser passes the html5lib conformance suites: every tokenizer file (6712 case runs) and every tree-construction
file (1756 cases; the 8 that need scripting are skipped, since scripting is off here).

## Install

```
hone install github.com/androdevcd/html5
```

```
import ( html5 )
```

Needs Sharp 0.8.0 or newer.

## Use

```
import ( std.io, html5 )

def main() {
    doc := html5.parse(text);                                   // an html_document, as a browser would build it
    println(doc.title());                                       // the text of <title>, "Shop & more"
    println(doc.mode);                                          // "no-quirks", "quirks" or "limited-quirks"

    links := doc.select("article a[href]");                     // CSS selectors: a list of html_element, in document order
    foreach(a in links) {
        println((a.attribute("href") ?: "") + " " + a.text());  // attribute() is null when the attribute is missing
    }
    h2 := doc.first("article.featured h2");                     // one element or null
    println(h2!!.text());                                       // "Hello"
    println(h2!!.parent()!!.id());                              // "first"
    println(doc.first("circle")!!.namespace_name());            // "svg": elements know their namespace

    frag := html5.parse_fragment("<li>one<li>two", "ul");       // the fragment algorithm with its context element
    println(frag.to_html());                                    // <li>one</li><li>two</li>

    println(doc.first("p")!!.inner_html());                     // the serializer: inner_html() and to_html()
    println(doc.to_html());
}
```

What an element answers: `name()`, `namespace` / `namespace_name()`, `attribute(name)` (null when missing),
`attribute_or(name, fallback)`, `has_attribute(name)`, `attributes` (the list, in document order), `id()`, `classes()`,
`has_class(word)`, `text()` (the text of everything below, in one call), `children()` (the element children),
`nodes()` (every child node), `parent()`, `next_element()`, `previous_element()`, `select(selector)`,
`first(selector)`, `to_html()`, `inner_html()`. A document also has `root()`, `head()`, `body()`, `title()`,
`doctype()`. A `<template>` keeps its content in `template_content`, a fragment, as the DOM does.

Broken markup is repaired the way the standard says:

```
html5.parse("<table>text<tr><td>cell</table>").body()!!.to_html()
    // <body>text<table><tbody><tr><td>cell</td></tr></tbody></table></body>   (text foster-parented before the table)
html5.parse("<b><i>x</b>y</i>").body()!!.inner_html()
    // <b><i>x</i></b><i>y</i>                                                  (the adoption agency algorithm)
```

A selector used again and again is compiled once:

```
links := html5.selector("a[href^=\"/\"]");
links.select(doc);   links.first(doc);   links.count(doc);   links.matches(element);
```

The tree can be changed: `append`, `insert_before`, `remove`, `detach`, `set_attribute`, `remove_attribute`, and new
nodes are made with `new html_element("li", html_namespace.html)`, `new html_text("...")`, `new html_comment("...")`.

The pieces are reachable on their own: `html_tokenizer` (hand it an `html_token_sink`), `html_tree_builder`,
`html_serializer`, `html_selector`.

### Selectors

Type selectors (case insensitive), `*`, `.class`, `#id`, attribute selectors `[name]` `[name=v]` `[name~=v]`
`[name|=v]` `[name^=v]` `[name$=v]` `[name*=v]` `[name!=v]` with quoted or plain values and the ` i` / ` s` case flags,
the combinators ` ` `>` `+` `~`, selector lists with commas, `:first-child` `:last-child` `:only-child`
`:first-of-type` `:last-of-type` `:only-of-type` `:nth-child(an+b | odd | even)` `:nth-last-child()`
`:nth-of-type()` `:nth-last-of-type()` `:not(...)` `:is(...)` `:where(...)` `:empty` `:root`, CSS escapes and comments.
A selector that starts with a combinator (`> li`, `~ p`) is relative to the node it runs on. As in browsers, the values
of the attributes HTML defines as case insensitive (`type`, `lang`, `rel`, `dir`, `method` ...) compare without regard
to case. A selector that is not understood throws `html_selector_exception` with the reason and the position.

### Serializing

`to_html()` writes the standard's "serializing HTML fragments" algorithm: text with `&amp; &lt; &gt; &nbsp;` escaped,
attribute values with `&amp; &quot; &nbsp;`, every attribute double quoted, void elements without an end tag, the text of
`script` / `style` / `xmp` / `iframe` / `noembed` / `noframes` / `plaintext` as it is, namespaced attributes as
`xlink:href` / `xml:lang` / `xmlns:xlink`, a template's content, `<!--comments-->`, `<!DOCTYPE name>`.

## Tests

```
sharpc -P <this folder> -tests -run
```

107 tests in the groups `html5.tokenizer` (the 13 html5lib tokenizer files, one test each), `html5.tree` (the 56
html5lib tree-construction files, one test each; a failing case is reported by file, index and input),
`html5.serializer` (parse5's serialization cases, and a round trip of every tree-construction document through
`to_html()`), `html5.selectors` (css-select's qwery and attribute tests over its fixture page) and `html5.api` (the
examples above, run). The suite's data files travel in `tests/data/` with their licenses.

## What is not here

- **Scripting is off.** `<noscript>` holds elements (what a browser without scripts builds); the 8 html5lib cases marked
  `#script-on` are skipped. There is no switch for it yet.
- **Parse errors are counted, not reported**: `html_tokenizer.error_count` and `html_tree_builder.error_count` say how
  many, nothing says where or which. The suites' error lists are not compared.
- **No source positions** on nodes (parse5's `sourceCodeLocationInfo`), no streaming (the text is parsed whole), no
  encoding sniffing (the input is a Sharp string, UTF-8; a `<meta charset>` is not read).
- **Selectors left out**: `:has()`, `:contains()`, `:nth-child(... of S)`, pseudo-elements (`::before`), namespaces
  (`svg|circle`), the form states (`:checked`, `:disabled`, `:enabled`, `:selected`, `:required`, `:optional`),
  `:lang()`, `:link`, `:visited`, `:hover`, `:focus`, `:target`, `:scope`, and css-select's own extensions
  (`:icontains`, `:first`, `:last`, `:eq()`, `:gt()`, `:lt()`, `:even`, `:odd`, `:header`, `:parent`, `:button`,
  `:input`, custom pseudos). The selector tests are the part of css-select's suite that uses what is here (qwery,
  attributes); its sizzle and nwmatcher pages are not ported.
- The tokenizer's `xmlViolation.test` file is skipped: it describes an XML-coercion mode that is not part of the HTML
  tokenizer (parse5 skips it too).
- The serializer has one mode (the standard's). html5lib's serializer tests, which describe an optional-tag-omitting
  serializer with options, do not apply to it.
- A tree is not always writable back to the same tree - HTML's own limit, not the port's: an `<a>` inside an `<a>`, a
  `<p>` inside a `<p>` (the parser closes the outer one when it reads the inner tag), a carriage return in text. The
  round-trip test names and skips exactly those.
- Nothing is cached per node: `text()` walks the subtree each time, `select()` walks the descendants each time (a
  selector is compiled once). The classes are not thread safe.

## License

Apache 2.0, see LICENSE. This is a port; the notices of the works it is ported from are in NOTICE:

- parse5 - Copyright (c) 2013-2019 Ivan Nikulin - MIT License (the parser and the serializer)
- css-select and css-what - Copyright (c) Felix Böhm - BSD 2-Clause License (the selectors)
- html5lib-tests - Copyright (c) 2006-2013 James Graham, Geoffrey Sneddon, and other contributors - MIT License (the
  data files in tests/data)
