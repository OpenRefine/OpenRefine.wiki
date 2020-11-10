*Other functions supported by the [[General Refine Expression Language]] (GREL)*

See also: [[GREL Functions]]

### type(o)

Returns the type of `o`, such as `undefined`, `string`, `number`, etc.

### hasField(o, string name)

Returns a boolean indicating whether `o` has a field called `name`. For
example, `cell.hasField("value")` always returns `true`, as every cell
has a `value` field.

### coalesce(o1, o2, o3, ...)

*OpenRefine 3.0 onwards only*

Returns the first non-null from a series of values (the list of
`objects` o1, o2, o3 ...).

Example of use is: `coalesce(value,"")`

This would return an empty string "" if the value was null, but
otherwise, return the value.

### jsonize(value)

Quotes a value as a JSON literal value.

### parseJson(string s)

Parses `s` as JSON. `get` can then be used with `parseJson`, e.g.,

    parseJson(" { 'a' : 1 } ").get("a")

returns 1.

To get all instances from a JSON array called "keywords" having the same
object string name of "text", combine with the `forEach()` function to
iterate over the array, e.g.,

JSON:

    {
       "status":"OK",
       "url":"",
       "language":"english",
       "keywords":[
          {
             "text":"York en route",
             "relevance":"0.974363"
          },
          {
             "text":"Anthony Eden",
             "relevance":"0.814394"
          },
          {
             "text":"President Eisenhower",
             "relevance":"0.700189"
          }
       ]
    }

GREL expression:

    forEach(value.parseJson().keywords,v,v.text).join(":::")

will output like this:

`York en route:::Anthony Eden:::President Eisenhower`

### cross(cell c, string projectName, string columnName)

Returns an array of zero or more rows in the project `projectName` for
which the cells in their column `columnName` have the same content as
cell `c` (similar to a lookup).

See the [Recipes page for ways to use cross()](https://github.com/OpenRefine/OpenRefine/wiki/Recipes#combining-datasets). 

### facetCount(choiceValue, string facetExpression, string columnName)

Returns the facet count corresponding to the given choice value

| gift  | recipient | price |
| ----- | --------- | ----- |
| lamp  | mary      | 20    |
| clock | john      | 54    |
| watch | amit      | 80    |
| clock | claire    | 62    |

If we wanted to show how many of each gift we had given, we could use
the following expression:

``` 
  facetCount(value, "value", "gift")
```

This would then complete the table as so:

| gift  | recipient | price | count |
| ----- | --------- | ----- | ----- |
| lamp  | mary      | 20    | 1     |
| clock | john      | 54    | 2     |
| watch | amit      | 80    | 1     |
| clock | claire    | 62    | 2     |

## Jsoup XML and HTML parsing functions

-----

A tutorial of the below HTML functions is shown in [StrippingHTML](https://github.com/OpenRefine/OpenRefine/wiki/StrippingHTML)

### parseHtml(string s)

returns a full HTML document and adds any missing closing tags.

You can then extract or `.select()` which portions of the HTML document
you need for further splitting, partitioning, etc.

An example of extracting all table rows `<tr>` from a `<div>` using
`parseHtml().select()` together is described more in depth at [StrippingHTML](https://github.com/OpenRefine/OpenRefine/wiki/StrippingHTML).

### parseXml(string s)

returns a full XML document and adds any missing closing tags.

You can then extract or `.select()` which portions of the XML document
you need for further splitting, partitioning, etc.

### select(Element e, String s)

returns an element from an HTML doc element using selector syntax.

This function can be used with most of the Jsoup selector syntax as
documented here:
<http://jsoup.org/cookbook/extracting-data/selector-syntax>

----

#### Example:

`value.parseHtml().select("div#content")[0].select("tr").toString()`

`value.parseXml().select("div[id='content']")[0].select("tr").toString()`

You can even parseHtml more than once when needed for deeply embedded
data, like CDATA HTML, etc.

`value.parseHtml().select("description")[0].htmlText().parseHtml().select("tr:contains(satellite)")`

----

### htmlAttr(Element e, String s)

returns a value from an attribute on an HTML Element.

### xmlAttr(Element e, String s)

returns a value from an attribute on an XML Element.

### htmlText(Element e)

returns the text from within an HTML element (including all child
elements).

----

#### Example HTML
```html
<div class="commentthread_comment_text" id="comment_content_2577697791650773248">
  Me : Make a 2nd game ?
 <br>Dev : Nah man , too much work.
 <br>Me : So what's it gonna be ?
 <br>Dev : REMASTER !!!!
 <br>
```

and apply new GREL function `htmlText()`
```
value.parseHtml().select("div.commentthread_comment_text")[0].htmlText()
```

parse and output, removes any new lines and consecutive whitespaces found:

```
Me : Make a 2nd game ? Dev : Nah man , too much work. Me : So what's it gonna be ? Dev : REMASTER !!!!
```
----

### wholeText(Element e)

*OpenRefine 3.5 onwards only*

Selects the (unencoded) text of an element and its children,
including any newlines and spaces, and returns unencoded, un-normalized text

----

#### Example HTML
```html
<div class="commentthread_comment_text" id="comment_content_2577697791650773248">
  Me : Make a 2nd game ?
 <br>Dev : Nah man , too much work.
 <br>Me : So what's it gonna be ?
 <br>Dev : REMASTER !!!!
 <br>
```

and apply GREL function `wholeText()`
```
value.parseHtml().select("div.commentthread_comment_text")[0].wholeText()
```

parse and output stays consistent as original, keeping any new lines and whitespaces found:

```
  Me : Make a 2nd game ?
 Dev : Nah man , too much work.
 Me : So what's it gonna be ?
 Dev : REMASTER !!!!
```
----

### xmlText(Element e)

returns the text from within an XML element (including all child
elements).

### innerHtml(Element e)

returns the innerHtml of an HTML element. This will include text and
elements within the element selected

### innerXml(Element e)

returns the innerXml of an XML element. This will \*only\* include
nested elements from within the selected element. Text from the selected
element level will not be included.

### outerHtml(Element e)

returns the outerHtml of an HTML element. (Note: outerHtml Indicates the
rendered text and HTML tags including the start and end tags, of the
current element.)

### ownText(Element e)

Gets the text owned by the selected XML or HTML element only; does not
get the combined text of all children.
