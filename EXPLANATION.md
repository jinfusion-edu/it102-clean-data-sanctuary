# How this works, and why

Written to teach. The interesting part of this assignment is not the filtering —
it is knowing **how wrong a filter can be while still passing the test data.**

---

## The two approaches, side by side

The assignment requires asking for both and then choosing. Here they are.

### Approach A — a standard `for` loop

```js
function cleanData(rawData) {
    const cleanArray = [];

    for (let i = 0; i < rawData.length; i++) {
        const item = rawData[i];

        if (typeof item === "string"
            && item.trim() !== ""
            && item !== "UNKNOWN_PRODUCT") {
            cleanArray.push(item);
        }
    }

    return cleanArray;
}
```

### Approach B — `.filter()` (this is what ships)

```js
function isValidProduct(item) {
    if (typeof item !== "string") return false;
    if (item.trim() === "") return false;
    if (item === "UNKNOWN_PRODUCT") return false;
    return true;
}

function cleanData(rawData) {
    return rawData.filter(isValidProduct);
}
```

### Why B

Both are correct. Both produce identical output on this data. The reasons for B:

1. **The "brand-new array" requirement is structural, not remembered.** R4 says
   `cleanData` must return a new array without mutating the input. In Approach A
   that is true because you happened to write `const cleanArray = []` and push into
   it — a future edit that "optimised" it into `rawData.splice(...)` would break the
   requirement silently. `.filter()` **cannot** mutate its source. The guarantee
   comes from the method.

2. **There is no index arithmetic to get wrong.** `i < rawData.length` is correct;
   `i <= rawData.length` reads almost identically and drops off the end;
   `i < rawData.length - 1` silently discards the last product. The assignment
   explicitly warns that AI-written loops "drop the last index item." Approach B
   has no index at all, so that entire category of bug cannot occur.

3. **The rules read as three sentences.** Pulling the test into `isValidProduct`
   means each rule is a separate line with its own comment, instead of one
   three-clause boolean that has to be parsed all at once.

**The honest case for A:** it is more introductory, it makes the control flow
visible rather than hidden inside a method, and for someone still building a mental
model of iteration, watching an array get built one `push` at a time is genuinely
more instructive. If this were a first-week exercise, A would be the better
teaching choice.

---

## Rule 1 — `typeof item !== "string"`

Removes `404` (a number) and `undefined`.

**Why not just check truthiness?** A tempting one-liner:

```js
rawData.filter(Boolean)      // WRONG for this data
```

`Boolean` removes `undefined` and `""` — but it **keeps `404`**, because `404` is
truthy. You would get a list with a bare number sitting in it. And it would remove
`0` if a product were ever named `"0"`… except `"0"` is a non-empty string and
*is* truthy, so that one is fine. The point is that truthiness answers a different
question than "is this a string", and they coincide only by accident.

**A note on `null`:** `typeof null === "object"`, a famous JavaScript wart. It is
*not* `"null"`. That works in our favour here — `null` is not `"string"`, so this
rule rejects it. There is no `null` in the starter data, but the test suite adds
one to confirm the behaviour rather than assume it.

## Rule 2 — `item.trim() === ""`

Removes `""` and `"   "` in one test.

This is the rule the assignment says AI assistants miss. The naive version:

```js
if (item === "") return false;      // "   " sails straight through
```

Three spaces is not equal to the empty string. It passes, gets rendered as
`<li>   </li>`, and HTML collapses the whitespace when displaying — so you get a
**blank bullet point**: a visible row with nothing in it. The `ul li` style in this
page has padding, a white background, and a green left border, so the empty entry
appears as a distinctly visible empty card. Easy to miss in a screenshot, obvious
once you know to look.

`.trim()` removes whitespace from both ends, so `"   ".trim()` is `""` and one
comparison covers both cases. It also catches tabs, newlines, and Unicode spaces —
tested explicitly.

**Note the ordering.** Rule 2 calls `.trim()`, which only exists on strings. If it
ran before Rule 1, then `404.trim()` would throw `TypeError: item.trim is not a
function` and the whole page would break. Rule 1 is a **type guard** for Rule 2,
and the sequence is load-bearing, not stylistic.

## Rule 3 — `item === "UNKNOWN_PRODUCT"`

This is the one worth slowing down for.

The obvious-looking alternatives all pass the assignment's data:

```js
if (item.includes("UNKNOWN")) return false;          // passes the test data
if (item.indexOf("UNKNOWN_PRODUCT") !== -1) return false;   // passes too
if (item.startsWith("UNKNOWN")) return false;        // passes as well
```

Every one of those produces exactly the right five products here. And every one is
**wrong**, in precisely the way the assignment warns about:

> *AI assistants … accidentally drop real products that happen to contain words
> they targeted too broadly.*

A real catalogue contains things like `"UNKNOWN_PRODUCT Replacement Cable"` or
`"Unknown Origin Coffee Beans"`. A substring filter deletes them. The bug does not
show up in testing, because the test data does not contain the case that breaks
it — which is exactly what makes it dangerous.

**Equality asks the right question.** The sentinel *is* the whole value, so compare
the whole value. The test suite proves the distinction:

```
PASS  a real product CONTAINING the sentinel word survives
        got ["UNKNOWN_PRODUCT Replacement Cable"]
PASS  exact sentinel is still removed
        got []
```

**The general lesson:** when you filter on a sentinel, match the sentinel, not a
fragment of it. Substring matching is a guess about intent; equality is a
statement of it.

## The comma bug in the render loop

```js
let listHTML = "";

cleanItems.forEach(function (productName) {
    listHTML += "<li>" + productName + "</li>";
});

cleanListDisplay.innerHTML = listHTML;
```

The shortcut that looks equivalent:

```js
cleanListDisplay.innerHTML = cleanItems.map(p => "<li>" + p + "</li>");
```

`.map()` returns an **array**. `innerHTML` is a string property, so JavaScript
converts it by calling `toString()` — and `Array.prototype.toString()` joins with
**commas**:

```js
["<li>A</li>", "<li>B</li>"].toString()
// "<li>A</li>,<li>B</li>"
```

Those commas land between the rows as visible text. Adding `.join("")` fixes it.
Building the string by concatenation avoids ever creating an array to convert.

## Why `dirtyInventory` is never modified

`.filter()` reads its source and builds a new array; it has no way to change the
original. That is what keeps the "Raw Dirty Array" panel honest — it can keep
displaying the mess next to the cleaned result, for as many clicks as you like.

Contrast with the mutating methods (`.splice()`, `.sort()`, `.reverse()`,
`.push()`), which change the array in place. Had the cleaning used `.splice()` to
remove bad entries, the left panel's data would be destroyed by the first click and
the comparison the whole page is built around would be gone.

**This is also why clicking the button twice is safe** — and why that is tested.
Each click recomputes from the untouched source, so the output is identical every
time rather than compounding.

## A wart in the starter code worth understanding

```js
document.getElementById("rawDisplay").textContent = JSON.stringify(dirtyInventory, null, 2);
```

The raw panel shows element 6 as **`null`**, not `undefined`.

That is `JSON.stringify` behaving as specified: JSON has no `undefined`. Inside an
**array**, `undefined` becomes `null` (a placeholder is required to keep positions
correct). Inside an **object**, the key is dropped entirely:

```js
JSON.stringify([undefined])       // "[null]"
JSON.stringify({ a: undefined })  // "{}"
```

So the panel labelled "Raw Dirty Array" is already, very slightly, lying about its
own data — before any cleaning happens. This line is the professor's and is
reproduced verbatim. It is a good reminder that *displaying* data is itself a
transformation, and `JSON.stringify` is not a neutral window onto a value.
