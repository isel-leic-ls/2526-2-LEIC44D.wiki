## What the DOM Is
The DOM (Document Object Model) is a tree‑like representation of a web page that the browser creates from your HTML.  
Think of it this way:
* HTML is text.
* The browser reads that text and builds a tree of objects.
* JavaScript can then access, modify, add, or remove parts of that tree.

So the DOM is:
* A structured model of the page
* Made of nodes (elements, text, attributes, comments)
* Live — if you change it, the page updates instantly
* Accessible from JavaScript (document, createElement, appendChild, etc.)

When you write:
```
<div>
  <h1>Hello</h1>
  <p>World</p>
</div>
```
The browser turns it into a tree of nodes:
* \<div\> is the parent
* \<h1\> and \<p\> are children
* "Hello" and "World" are text nodes inside them

This tree structure is exactly what the DOM represents.

## HTML as a DOM Tree
```mermaid
graph TD
    A[Document] --> B[html]
    B --> C[head]
    B --> D[body]

    D --> E[div]
    E --> F[h1]
    F --> G["Hello"]
    E --> H[p]
    H --> I["World"]
```
This corresponds to:
```
<html>
  <head></head>
  <body>
    <div>
      <h1>Hello</h1>
      <p>World</p>
    </div>
  </body>
</html>
```