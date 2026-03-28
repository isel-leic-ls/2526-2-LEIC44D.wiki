## What DSL is
A DSL is a language designed to express solutions in a particular problem space clearly, concisely, and safely.
Think of it as a language that speaks the vocabulary of its domain.  
A DSL is a language tailored to a specific job, making that job easier, safer, and more expressive than using a general‑purpose language.

Examples of domains:
- UI layout
- Build automation
- Database queries
- Infrastructure configuration
- State machines
- Routing
- Graphics or animations

## Why DSLs exist
Because general‑purpose languages can be too verbose or error‑prone for certain tasks. A DSL:
- Simplifies complex tasks
- Reduces boilerplate
- Makes intent clearer
- Prevents invalid states
- Empowers non‑programmers (e.g., business rules DSLs)

## Example
### DSL
This is the DSL:
* ul(\[...\]) means “create a \<ul\> with these items”
* The student doesn’t need to know about createElement, appendChild, etc.  
```
    const list = ul([
      "Apples",
      "Bananas",
      "Cherries"
    ]);
    
    document.body.appendChild(list);
```

### DSL Implementation
Here’s the simple function behind it:

    function ul(items) {
      const ul = document.createElement("ul");

      for (const item of items) {
        const li = document.createElement("li");
        li.textContent = item;
        ul.appendChild(li);
      }

      return ul;
    }

### Adding li() to the DSL
```
const list = ul([
  li("Apples"),
  li("Bananas"),
  li("Cherries")
]);
```

### Implementation with li()
```
function li(text) {
  const el = document.createElement("li");
  const textNode = document.createTextNode(text);
  el.appendChild(textNode);
  return el;
}

function ul(children) {
  const el = document.createElement("ul");
  children.forEach(child => el.appendChild(child));
  return el;
}
```
