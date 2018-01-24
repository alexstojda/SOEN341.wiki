# HTML/CSS Style Guide
**DISCLAIMER:** This document is based off of [this](https://google.github.io/styleguide/htmlcssguide.html#Background) page, with some minor differences.

## Table of Contents
- [1 Background](#1)
- [2 General](#2)
    - [2.1 General Style Rules](#2.1)
        - [2.1.1 Protocol](#2.1.1)
    - [2.2 General Formatting Rules](#2.2)
        - [2.2.1 Indentation](#2.2.1)
        - [2.2.2 Capitalization](#2.2.2)
        - [2.2.3 Trailing Whitespace](#2.2.3)
    - [2.3 General Meta Rules](#2.3)
        - [2.3.1 Encoding](#2.3.1)
        - [2.3.2 Comments](#2.3.2)
        - [2.3.3 Action Items](#2.3.3)
- [3 HTML](#3)
    - [3.1 HTML Style Rules](#3.1)
        - [3.1.1 Document Type](#3.1.1)
        - [3.1.2 HTML Validity](#3.1.2)
        - [3.1.3 Semantics](#3.1.3)
        - [3.1.4 Multimedia Fallback](#3.1.4)
        - [3.1.5 Separation of Concerns](#3.1.5)
        - [3.1.6 Entity References](#3.1.6)
        - [3.1.7 type Attributes](#3.1.7)
    - [3.2 HTML Formatting Rules](#3.2)
        - [3.2.1 General Formatting](#3.2.1)
        - [3.2.2 HTML Quotation MArks](#3.2.2)
- [4 CSS](#4)
    - [4.1 CSS Style Rules](#4.1)
        - [4.1.1 CSS Validity](#4.1.1)
        - [4.1.2 ID and Class Naming](#4.1.2)
        - [4.1.3 ID and Class Name Style](#4.1.3)
        - [4.1.4 Type Selectors](#4.1.4)
        - [4.1.5 Shorthand Properties](#4.1.5)
        - [4.1.6 0 and Units](#4.1.6)
        - [4.1.7 Leading 0s](#4.1.7)
        - [4.1.8 Hexadecimal Notation](#4.1.8)
        - [4.1.9 Prefixes](#4.1.9)
        - [4.1.10 ID and Class Name Delimiters](#4.1.10)
        - [4.1.11 Hacks](#4.1.11)
    - [4.2 CSS Formatting Rules](#4.2)
        - [4.2.1 Declaration Order](#4.2.1)
        - [4.2.2 Block Content Indentation](#4.2.2)
        - [4.2.3 Declaration Stops](#4.2.3)
        - [4.2.4 Property Name Stops](#4.2.4)
        - [4.2.5 Declaration Block Separation](#4.2.5)
        - [4.2.6 Selector and Declaration Separation](#4.2.6)
        - [4.2.7 Rule Separation](#4.2.7)
        - [4.2.8 CSS Quotation Marks](#4.2.8)
    - [4.3 CSS Meta Rules](#4.3)
        - [4.3.1 Section Comments](#4.3.1)
- [Parting Words](#final)

    


# <a name="1"></a>1 Background
This document defines formatting and style rules for HTML and CSS. It aims at improving collaboration, code quality, and enabling supporting infrastructure. It applies to raw, working files that use HTML and CSS. Tools are free to obfuscate, minify, and compile as long as the general code quality is maintained.

# <a name="2"></a>2 General 
## <a name="2.1"></a>2.1 General Style Rules
### <a name="2.1.1"></a>2.1.1 Protocol
Use the HTTPS protocol for embedded resources where possible.

Always use the HTTPS protocol (`https:`) for images and other media files, style sheets, and scripts, unless the respective files are not available over HTTPS.

**HTML:**

    <!-- Not recommended: omits the protocol -->
    <script src="//ajax.googleapis.com/ajax/libs/jquery/3.1.0/jquery.min.js"></script>

    <!-- Not recommended: uses the HTTP protocol -->
    <script src="http://ajax.googleapis.com/ajax/libs/jquery/3.1.0/jquery.min.js"></script>

    <!-- Recommended -->
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.1.0/jquery.min.js"></script>

**CSS:**
    
    /* Not recommended: omits the protocol */
    @import '//fonts.googleapis.com/css?family=Open+Sans';

    /* Not recommended: uses the HTTP protocol */
    @import 'http://fonts.googleapis.com/css?family=Open+Sans';

    /* Recommended */
    @import 'https://fonts.googleapis.com/css?family=Open+Sans';

## <a name="2.2"></a>2.2 General Formatting Rules
### <a name="2.2.1"></a>2.2.1 Indentation

Indent by 4 spaces at a time. Don’t use tabs or mix tabs and spaces for indentation.
Make sure when you use tabs, that your editor uses 4 spaces. Spaces are platform independent, unlike tabs.

**HTML**:

    <ul>
        <li>Fantastic</li>
        <li>Great</li>
    </ul>

**CSS**:

    .example {
        color: blue;
    }

### <a name="2.2.2"></a>2.2.2 Capitalization

Use only lowercase.

All code has to be lowercase: This applies to HTML element names, attributes, attribute values (unless `text/CDATA`),
CSS selectors, properties, and property values (with the exception of strings).

**HTML:**

    <!-- Not recommended -->
    <A HREF="/">Home</A>

    <!-- Recommended -->
    <img src="google.png" alt="Google">

**CSS:**

    /* Not recommended */
    color: #E5E5E5;

    /* Recommended */
    color: #e5e5e5;

### <a name="2.2.3"></a>2.2.3 Trailing Whitespace

Remove trailing white spaces.

Trailing whitespaces are unnecessary and can complicate diffs.

    <!-- Not recommended -->
    <p>What? </p>

    <!-- Recommended -->
    <p>Yes please.</p>

## <a name="2.3"></a>2.3 General Meta Rules
### <a name="2.3.1"></a> 2.3.1 Encoding

Use UTF-8 (no BOM)

Make sure your editor uses UTF-8 as character encoding, without a byte order mark.

Specify the encoding in HTML templates and documents via `<meta charset="utf-8">`. 
Do not specify the encoding of style sheets as these assume UTF-8.

(More on encodings and when and how to specify them can be found in [Handling character encodings in HTML and CSS](https://www.w3.org/International/tutorials/tutorial-char-enc/).)

### <a name="2.3.2"></a>2.3.2 Comments

Explain code as needed, where possible.

Use comments to explain code: What does it cover, what purpose does it serve, why is respective solution used or preferred?

(This item is optional as it is not deemed a realistic expectation to always demand fully documented code. Mileage may vary heavily for HTML and CSS code and depends on the project’s complexity.)

### <a name="2.3.3"></a>2.3.3 Action Items
Mark todos and action items with `<!-- TODO: -->`.

Highlight todos by using the keyword `TODO` only, not other common formats like `@@`.

Append a contact (username or mailing list) in parentheses as with the format `TODO(contact)`.

Append action items after a colon as in `TODO: action item`.

**HTML**
    <!-- TODO: remove optional tags -->
    <ul>
      <li>Apples</li>
      <li>Oranges</li>
    </ul>

**CSS:**

    {# TODO(john.doe): revisit centering #}
    <center>Test</center>

# <a name="3"></a>3 HTML
## <a name="3.1"></a>3.1 HTML Style Rules
### <a name="3.1.1"></a>3.1.1 Document Type

Use HTML5.

HTML5 (HTML syntax) is preferred for all HTML documents: `<!DOCTYPE html>`

(It's recommended to use HTML, as `text/html`. Do not use XHTML. XHTML, as `application/xhtml+xml`
lacks both browser and infrastructure support and offers less room for optimization than HTML.)

Although fine with HTML, do not close void elements, i.e. write `<br>`, not `<br />`.

### <a name="3.1.2"></a>3.1.2 HTML Validity

Use valid HTML where possible.

Use valid HTML code unless that is not possible due to otherwise unattainable performance goals regarding file size.

Use tools such as the [W3C HTML validator](https://validator.w3.org/nu/) to test.

Using valid HTML is a measurable baseline quality attribute that contributes to learning about technical requirements and constraints, and that ensures proper HTML usage.

    <!-- Not recommended -->
    <head>
        <title>Test</title>
    </head>
        
    <!-- Recommended -->
    <!DOCTYPE html>
    <head>
        <meta charset="utf-8">
        <title>Test</title>
    </head>

### <a name="3.1.3"></a>3.1.3 Semantics

Use HTML according to its purpose.

Use elements (sometimes incorrectly called “tags”) for what they have been created for. For example, use heading elements for headings, `p` elements for paragraphs, `a` elements for anchors, etc.

Using HTML according to its purpose is important for accessibility, reuse, and code efficiency reasons.

    <!-- Not recommended -->
    <div onclick="goToRecommendations();">All recommendations</div>

    <!-- Recommended -->
    <a href="recommendations/">All recommendations</a>

### <a name="3.1.4"></a>3.1.4 Multimedia Fallback

Provide alternative contents for multimedia.

For multimedia, such as images, videos, animated objects via `canvas`, make sure to offer alternative access. For images that means use of meaningful alternative text (`alt`) and for video and audio transcripts and captions, if available.

Providing alternative contents is important for accessibility reasons: A blind user has few cues to tell what an image is about without `@alt`, and other users may have no way of understanding what video or audio contents are about either.

(For images whose `alt` attributes would introduce redundancy, and for images whose purpose is purely decorative which you cannot immediately use CSS for, use no alternative text, as in `alt=""`)

    <!-- Not recommended -->
    <img src="spreadsheet.png">

    <!-- Recommended -->
    <img src="spreadsheet.png" alt="Spreadsheet screenshot.">

### <a name="3.1.5"></a>3.1.5 Separation of Concerns

Separate structure from presentation from behavior.

Strictly keep structure (markup), presentation (styling), and behavior (scripting) apart, and try to keep the interaction between the three to an absolute minimum.

That is, make sure documents and templates contain only HTML and HTML that is solely serving structural purposes. Move everything presentational into style sheets, and everything behavioral into scripts.

In addition, keep the contact area as small as possible by linking as few style sheets and scripts as possible from documents and templates.

Separating structure from presentation from behavior is important for maintenance reasons. It is always more expensive to change HTML documents and templates than it is to update style sheets and scripts.

    <!-- Not recommended -->
    <!DOCTYPE html>
    <head>
        <title>HTML sucks</title>
        <link rel="stylesheet" href="base.css" media="screen">
        <link rel="stylesheet" href="grid.css" media="screen">
        <link rel="stylesheet" href="print.css" media="print">
    </head>
    <body>
        <h1 style="font-size: 1em;">HTML sucks</h1>
        <p>I’ve read about this on a few sites but now I’m sure:
            <u>HTML is stupid!!1</u>
        </p>
        <center>I can’t believe there’s no way to control the styling of
        my website without doing everything all over again!</center>
    </body>

    <!-- Recommended -->
    <!DOCTYPE html>
    <head>
        <title>My first CSS-only redesign</title>
        <link rel="stylesheet" href="default.css">
    </head>
    <body>
        <h1>My first CSS-only redesign</h1>
        <p>I’ve read about this on a few sites but today I’m actually
        doing it: separating concerns and avoiding anything in the HTML of
        my website that is presentational.</p>
        <p>It’s awesome!</p>
    </body>

### <a name="3.1.6"></a>3.1.6 Entity References

Do not use entity references.

There is no need to use entity references like `&mdash;`, `&rdquo;`, or `&#x263a;`, assuming the same encoding (UTF-8) is used for files and editors as well as among teams.

The only exceptions apply to characters with special meaning in HTML (like `<` and `&`) as well as control or “invisible” characters (like no-break spaces).

    <!-- Not recommended -->
    The currency symbol for the Euro is &ldquo;&eur;&rdquo;.
    <!-- Recommended -->
    The currency symbol for the Euro is “€”.

### <a name="3.1.7"></a>3.1.7 type Attributes

Omit `type` attributes for style sheets and scripts.

Do not use `type` attributes for style sheets (unless not using CSS) and scripts (unless not using JavaScript).

Specifying type attributes in these contexts is not necessary as HTML5 implies `text/css` and `text/javascript` as defaults. This can be safely done even for older browsers.

    <!-- Not recommended -->
    <link rel="stylesheet" href="https://www.google.com/css/maia.css" type="text/css">

    <!-- Recommended -->
    <link rel="stylesheet" href="https://www.google.com/css/maia.css">

    <!-- Not recommended -->
    <script src="https://www.google.com/js/gweb/analytics/autotrack.js" type="text/javascript"></script>
    <!-- Recommended -->
    <script src="https://www.google.com/js/gweb/analytics/autotrack.js"></script>

## <a name="3.2"></a>3.2 HTML Formatting Rules
### <a name="3.2.1"></a>3.2.1 General Formatting

Use a new line for every block, list, or table element, and indent every such child element.

Independent of the styling of an element (as CSS allows elements to assume a different role per `display` property), put every block, list, or table element on a new line.

Also, indent them if they are child elements of a block, list, or table element.

(If you run into issues around whitespace between list items it’s acceptable to put all `li` elements in one line. A linter is encouraged to throw a warning instead of an error.)

    <blockquote>
        <p><em>Space</em>, the final frontier.</p>
    </blockquote>
    
    <ul>
        <li>Moe
        <li>Larry
        <li>Curly
    </ul>
    
    <table>
        <thead>
            <tr>
                <th scope="col">Income</th>
                <th scope="col">Taxes</th>
            </tr>
        </thead>        
        <tbody>
            <tr>
                <td>$ 5.00</td>
                <td>$ 4.50</td>
            </tr>
        </tbody>
    </table>

### <a name="3.2.2"></a>3.2.2 HTML Quotation Marks

When quoting attributes values, use double quotation marks.

Use double (`""`) rather than single quotation marks (`''`) around attribute values.

    <!-- Not recommended -->
    <a class='maia-button maia-button-secondary'>Sign in</a>

    <!-- Recommended -->
    <a class="maia-button maia-button-secondary">Sign in</a>

# <a name="4"></a>4 CSS
## <a name="4.1"></a>4.1 CSS Style Rules
### <a name="4.1.1"></a>4.1.1 CSS Validity

Use valid CSS where possible.

Unless dealing with CSS validator bugs or requiring proprietary syntax, use valid CSS code.

Use tools such as the [W3C CSS validator](https://jigsaw.w3.org/css-validator/) to test.

Using valid CSS is a measurable baseline quality attribute that allows to spot CSS code that may not have any effect and can be removed, and that ensures proper CSS usage.

### <a name="4.1.2"></a>4.1.2 ID and Class Naming

Make sure to only use IDs when the element is truly unique, else use class names for general elements that are common.

Use meaningful or generic ID and class names.

Instead of presentational or cryptic names, always use ID and class names that reflect the purpose of the element in question, or that are otherwise generic.

Names that are specific and reflect the purpose of the element should be preferred as these are most understandable and the least likely to change.

Generic names are simply a fallback for elements that have no particular or no meaning different from their siblings. They are typically needed as “helpers.”

Using functional or generic names reduces the probability of unnecessary document or template changes.

    /* Not recommended: meaningless */
    #yee-1901 {}

    /* Not recommended: presentational */
    .button-green {}
    .clear {}
    
    /* Recommended: specific */
    #gallery {}
    #login {}
    .video {}

    /* Recommended: generic */
    .aux {}
    .alt {}

### <a name="4.1.3"></a>4.1.3 ID and Class Name Style

Use ID and class names that are as short as possible but as long as necessary.

Try to convey what an ID or class is about while being as brief as possible.

Using ID and class names this way contributes to acceptable levels of understandability and code efficiency.

    /* Not recommended */
    #navigation {}
    .atr {}

    /* Recommended */
    #nav {}
    .author {}

### <a name="4.1.4"></a>4.1.4 Type Selectors

Avoid qualifying ID and class names with type selectors.

Unless necessary (for example with helper classes), do not use element names in conjunction with IDs or classes.

Avoiding unnecessary ancestor selectors is useful for [performance reasons](http://www.stevesouders.com/blog/2009/06/18/simplifying-css-selectors/).

    /* Not recommended */
    ul#example {}
    div.error {}

    /* Recommended */
    #example {}
    .error {}

### <a name="4.1.5"></a> 4.1.5 Shorthand Properties

Use shorthand properties where possible.

CSS offers a variety of [shorthand](https://www.w3.org/TR/CSS21/about.html#shorthand) properties (like `font`) that should be used whenever possible, even in cases where only one value is explicitly set.

Using shorthand properties is useful for code efficiency and understandability.

    /* Not recommended */
    border-top-style: none;
    font-family: palatino, georgia, serif;
    font-size: 100%;
    line-height: 1.6;
    padding-bottom: 2em;
    padding-left: 1em;
    padding-right: 1em;
    padding-top: 0;

    /* Recommended */
    border-top: 0;
    font: 100%/1.6 palatino, georgia, serif;
    padding: 0 1em 2em;

### <a name="4.1.6"></a>4.1.6 0 and Units

Omit unit specification after `“0”` values, unless required.

Do not use units after `0` values unless they are required.

    flex: 0px; /* This flex-basis component requires a unit. */
    flex: 1 1 0px; /* Not ambiguous without the unit, but needed in IE11. */
    margin: 0;
    padding: 0;

### <a name="4.1.7"></a>4.1.7 Leading 0s

Omit leading `“0”`s in values.

Do not use put `0`s in front of values or lengths between -1 and 1.

    font-size: .8em;

### <a name="4.1.8"></a>4.1.8 Hexadecimal Notation

Use 3 character hexadecimal notation where possible.

For color values that permit it, 3 character hexadecimal notation is shorter and more succinct.

    /* Not recommended */
    color: #eebbcc;

    /* Recommended */
    color: #ebc;

### <a name="4.1.9"></a>4.1.9 Prefixes

Prefix selectors with an application-specific prefix (optional).

In large projects as well as for code that gets embedded in other projects or on external sites use prefixes (as namespaces) for ID and class names. Use short, unique identifiers followed by `--` _double dash_.

Using namespaces helps preventing naming conflicts and can make maintenance easier, for example in search and replace operations.

    .adw--help {} /* AdWords */
    #maia--note {} /* Maia */

### <a name="4.1.10"></a>4.1.10 ID and Class Name Delimiters

Separate words in class names by a hyphen, in ID names by underscore.

Do not concatenate words and abbreviations in selectors by any characters (including none at all) other than hyphen/underscoress, in order to improve understanding and scannability.

    /* Recommended */
    #some_unique_element {}
    .some-user-class {}

### <a name="4.1.11"></a>4.1.11 Hacks

Avoid user agent detection as well as CSS “hacks”—try a different approach first.

It’s tempting to address styling differences over user agent detection or special CSS filters, workarounds, and hacks. Both approaches should be considered last resort in order to achieve and maintain an efficient and manageable code base. Put another way, giving detection and hacks a free pass will hurt projects in the long run as projects tend to take the way of least resistance. That is, allowing and making it easy to use detection and hacks means using detection and hacks more frequently — and more frequently is too frequently.

## <a name="4.2"></a>4.2 CSS Formatting Rules

### <a name="4.2.1"></a>4.2.1 Declaration Order

Alphabetize declarations.

Put declarations in alphabetical order in order to achieve consistent code in a way that is easy to remember and maintain.

Ignore vendor-specific prefixes for sorting purposes. However, multiple vendor-specific prefixes for a certain CSS property should be kept sorted (e.g. -moz prefix comes before -webkit).

    background: fuchsia;
    border: 1px solid;
    -moz-border-radius: 4px;
    -webkit-border-radius: 4px;
    border-radius: 4px;
    color: black;
    text-align: center;
    text-indent: 2em;

### <a name="4.2.2"></a>4.2.2 Block Content Indentation

Indent all block content.

Indent all [block content](https://www.w3.org/TR/CSS21/syndata.html#block), that is rules within rules as well as declarations, so to reflect hierarchy and improve understanding.

    @media screen, projection {

        html {
            background: #fff;
            color: #444;
        }

    }

### <a name="4.2.3"></a>4.2.3 Declaration Stops

Use a semicolon after every declaration.

End every declaration with a semicolon for consistency and extensibility reasons.

    /* Not recommended */
    .test {
        display: block;
        height: 100px
    }

    /* Recommended */
    .test {
        display: block;
        height: 100px;
    }

### <a name="4.2.4"></a>4.2.4 Property Name Stops

Use a space after a property name’s colon.

Always use a single space between property and value (but no space between property and colon) for consistency reasons.

    /* Not recommended */
    h3 {
        font-weight:bold;
    }

    /* Recommended */
    h3 {
        font-weight: bold;
    }

### <a name="4.2.5"></a>4.2.5 Declaration Block Separation

Use a space between the last selector and the declaration block.

Always use a single space between the last selector and the opening brace that begins the [declaration block](https://www.w3.org/TR/CSS21/syndata.html#rule-sets).

The opening brace should be on the same line as the last selector in a given rule.

    /* Not recommended: missing space */
    #video{
        margin-top: 1em;
    }

    /* Not recommended: unnecessary line break */
    #video
    {
        margin-top: 1em;
    }

    /* Recommended */
    #video {
        margin-top: 1em;
    }

### <a name="4.2.6"></a>4.2.6 Selector and Declaration Separation

Separate selectors and declarations by new lines.

Always start a new line for each selector and declaration.

    /* Not recommended */
    a:focus, a:active {
        position: relative; top: 1px;
    }

    /* Recommended */
    h1,
    h2,
    h3 {
        font-weight: normal;
        line-height: 1.2;
    }

### <a name="4.2.7"></a>4.2.7 Rule Separation

Separate rules by new lines.

Always put a blank line (two line breaks) between rules.

    html {
        background: #fff;
    }

    body {
        margin: auto;
        width: 50%;
    }

### <a name="4.2.8"></a>4.2.8 CSS Quotation Marks

Use single quotation marks for attribute selectors and property values.

Use single (`''`) rather than double (`""`) quotation marks for attribute selectors or property values. Do not use quotation marks in URI values (url()).

Exception: If you do need to use the `@charset` rule, use double quotation marks—[single quotation marks are not permitted](https://www.w3.org/TR/CSS21/syndata.html#charset).

    /* Not recommended */
    @import url("https://www.google.com/css/maia.css");

    html {
        font-family: "open sans", arial, sans-serif;
    }

    /* Recommended */
    @import url(https://www.google.com/css/maia.css);

    html {
        font-family: 'open sans', arial, sans-serif;
    }

## <a name="4.3"></a>4.3 CSS Meta Rules
### <a name="4.3.1"></a>4.3.1 Section Comments

Group sections by a section comment (optional).

If possible, group style sheet sections together by using comments. Separate sections with new lines.

    /* Header */

    #adw--header {}

    /* Footer */

    #adw--footer {}

    /* Gallery */

    .adw--gallery {}

## <a name="final"></a>Parting Words

There's a lot of work to be done on our project in terms of refactoring the code, and fixing it up according to these coding standards... that being said, when you're working on this project: _be consistent._

If you’re editing code, take a few minutes to look at the code around you and determine its style. If they use spaces around all their arithmetic operators, you should too. If their comments have little boxes of hash marks around them, make your comments have little boxes of hash marks around them too.

The point of having style guidelines is to have a common vocabulary of coding so people can concentrate on what you’re saying rather than on how you’re saying it. We present global style rules here so people know the vocabulary, but local style is also important. If code you add to a file looks drastically different from the existing code around it, it throws readers out of their rhythm when they go to read it. Avoid this.



