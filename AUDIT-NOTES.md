# Audit notes

Written to be attacked. Mirrors the assignment's **Step 3: Verification Sandbox**
blueprint first, then everything that blueprint does not cover.

---

## Step 3 — the assignment's own inventory blueprint

### ▸ Pristine Array Length Check

> *Your processed inventory list contains **exactly 5 valid products**: Wireless
> Mouse, Mechanical Keyboard, Ultrawide Monitor, USB-C Charging Cable, and
> Ergonomic Office Chair.*

**Passes.** Executed, not eyeballed:

```
PASS  T1 Pristine Array Length Check: exactly 5 valid products
        got ["Wireless Mouse","Mechanical Keyboard","Ultrawide Monitor",
             "USB-C Charging Cable","Ergonomic Office Chair"]
PASS  T1 five <li> elements rendered      got 5
```

Checked as an ordered list of exact strings, not merely as a count — a filter that
returned five *wrong* items would pass a length check.

### ▸ Whitespace Exclusions

> *The empty row item and the multi-space string are entirely missing from your
> visible output column.*

**Passes.**

```
PASS  T2 Whitespace Exclusions: no empty <li></li>   got false
PASS  T2 the 3-space string is absent                got false
```

### ▸ Type Integrity Check

> *The error number `404` and the value type `undefined` did not pass through to
> generate empty list bullet marks.*

**Passes.**

```
PASS  T3 Type Integrity: 404 did not pass through          got false
PASS  T3 Type Integrity: undefined did not pass through    got false
PASS  UNKNOWN_PRODUCT was purged                           got false
```

---

## Beyond the checklist

### The finding that actually matters: the filter that passes but is wrong

The assignment warns that AI assistants "accidentally drop real products that
happen to contain words they targeted too broadly." Every one of these produces
**exactly the right five products** on this dataset:

```js
if (item.includes("UNKNOWN")) return false;
if (item.indexOf("UNKNOWN_PRODUCT") !== -1) return false;
if (item.startsWith("UNKNOWN")) return false;
```

All three are wrong. They also delete `"UNKNOWN_PRODUCT Replacement Cable"` — a
legitimate product. **The test data cannot distinguish a correct filter from a
broken one**, which is the entire trap. This code uses exact equality, and the
suite proves the difference by testing a case the assignment does not supply:

```
PASS  a real product CONTAINING the sentinel word survives
        got ["UNKNOWN_PRODUCT Replacement Cable"]
PASS  a product named "404 Adapter" survives (string, not number)
        got ["404 Adapter"]
```

If a grader diffs this against a reference implementation using `.includes()`,
**the outputs will be identical on the assignment data.** The difference only shows
on inputs neither of us was given.

### Finding: the starter's raw panel misrepresents its own data

```js
document.getElementById("rawDisplay").textContent = JSON.stringify(dirtyInventory, null, 2);
```

Element 6 is `undefined`, but the panel renders **`null`**. JSON has no `undefined`,
so `JSON.stringify` substitutes `null` inside arrays to preserve positions.

So the panel labelled "Raw Dirty Array" is already transforming the data it claims
to display, before any cleaning happens. **This line is the professor's and is
reproduced verbatim** per the course rule on starter code. Recorded because anyone
comparing the two panels on camera will see `null` on the left and reasonably ask
where `undefined` went — and "the display lied" is a better answer than a shrug.

### The order of the rules is load-bearing

```js
if (typeof item !== "string") return false;   // must come first
if (item.trim() === "") return false;         // .trim() only exists on strings
```

Swap these two and `404.trim()` throws `TypeError: item.trim is not a function`,
taking the whole render with it. Rule 1 is a type guard for Rule 2, not just the
first item in a list. Anyone "tidying" this by reordering the conditions will break
it, and the failure is a hard crash rather than a wrong answer — which is at least
loud.

### Assumptions I am making

1. The grader opens the page in a current browser. `.filter()`, `.trim()`,
   `let`/`const` and arrow-free `function` expressions are all long past baseline.
2. The graded filename is `data-cleaner.html`, as the assignment says.
   `index.html` exists only to make the live URL resolve, and forwards with a
   `<meta refresh>` so it works without JavaScript.
3. The repo is public and served from the repository root.
4. "Exactly 5 valid products" means the five named strings, in the source order.
   Nothing states the order explicitly, but `.filter()` preserves it and any other
   reading would be strange.

### Requirements interpreted rather than read literally

- **Approach A vs B.** The assignment says "choose the approach that matches your
  comfort level," which makes the choice unfalsifiable. I chose B and gave
  structural reasons (`.filter()` cannot mutate; no index arithmetic to get wrong).
  A grader who expected the introductory `for` loop would not be wrong to prefer A;
  the full comparison is in `EXPLANATION.md` so the reasoning can be attacked
  rather than just the outcome.
- **No `.trim()` is applied to surviving names.** The spec says to *remove*
  blank-only strings; it never asks for the survivors to be rewritten. So
  `"  Wireless Mouse  "` would be kept **with its padding intact**. That is tested
  and deliberate. A grader expecting cleaned output to also be trimmed would call
  this a miss — I think altering product names beyond what was asked is the larger
  sin, but it is a genuine judgement call.
- **"Inject those items directly into the inner HTML space"** is read as
  `.innerHTML`.

### What I executed vs. what I only reasoned about

**Executed** — `node tools/run_tests.js`, section A9. This loads the real
`data-cleaner.html`, extracts its actual `<script>` block, runs it, fires the real
click listener, and reads the real output properties. **22 assertions, all
passing.**

One harness fidelity fix was required while writing these, and it is worth knowing
about because without it these tests would have been theatre: the DOM shim now
models `innerHTML` as **coercing to a string**. The stray-comma defect exists
precisely *because* assigning an array to `innerHTML` triggers `toString()`. A shim
that stored the array unchanged would have reported a pass for code that renders
commas in a real browser.

**Reasoned about but NOT executed — treat as unverified claims:**

- **Anything visual.** No browser was ever opened. The two-column
  `grid-template-columns: 1fr 1fr` layout, the dark `<pre>` panel, the green left
  borders on each row, and the button's hover state are all unconfirmed.
- **That a blank bullet would be *visibly* obvious.** I claim in `EXPLANATION.md`
  that an un-filtered `"   "` renders as a visible empty card. That follows from
  the `ul li` padding and background in the starter CSS, but I have not seen it.
- **That `<meta refresh>` on `index.html` actually forwards** on GitHub Pages.
  The pattern works in four sibling repos; this deployment has not been loaded.
- **Narrow viewports.** `.data-grid` is a hard `1fr 1fr` with **no media query**,
  so the two panels stay side by side at every width — see below.

### Edge cases known to be unhandled

- **The layout does not respond.** `grid-template-columns: 1fr 1fr` has no
  breakpoint, so on a phone the two panels each get roughly 160px and the `<pre>`
  block will be scrolling horizontally inside a very narrow column. This is the
  professor's CSS, reproduced verbatim, and it is the weakest part of the page.
- **The button never reports anything.** Pressing it with an inventory where
  *everything* is invalid produces an empty panel and no message — indistinguishable
  from the button not working. An empty-state line would fix it; nothing asked for
  one.
- **No `aria-live` on the output.** A screen-reader user gets no announcement that
  the purge completed.
- **`.innerHTML` is used with values from `dirtyInventory`.** Here that array is a
  hardcoded constant, so there is no injection path — unlike the sibling guest-book
  assignment, nothing user-typed reaches it. If this were ever fed a real database
  export, product names would need escaping.
- **Nothing is memoised.** Every click re-filters and re-renders all ten elements.
  Correct and irrelevant at this size; worth naming only because "why is this
  recomputing" is a fair question.

### Three places I would look first if this turned out to be wrong

1. **The equality in Rule 3.** If real products start disappearing, someone has
   "helpfully" changed `===` to `.includes()`. This is the single most likely
   regression in the file and the hardest to notice.
2. **The rule ordering.** A `TypeError: item.trim is not a function` in the console
   means Rules 1 and 2 got swapped.
3. **`+=` in the render loop.** If it became `=`, only *Ergonomic Office Chair*
   would render — and a one-item list still looks like a working page.

### What I would flag reviewing this as someone else's code

- `isValidProduct` is a module-level function that exists only to be passed to one
  `.filter()`. That is deliberate — it makes each rule a readable sentence — but a
  reviewer could fairly say it should be a local arrow inside `cleanData`.
- The three rules are three separate `if`s with early returns. A single boolean
  `&&` chain is shorter. I chose the long form because each rule then carries its
  own comment explaining the trap it avoids; in production the short form would be
  fine.
- `cleanItems` is computed inside the click handler, so it is recomputed on every
  press. Since `dirtyInventory` is a `const` that never changes, this could be done
  once at load. It is not, because the assignment explicitly asks for the cleaning
  to happen *inside* the listener.

### Nothing found clean

I did not find this clean. The starter's `null`-for-`undefined` display is
misleading, the grid has no responsive behaviour at all, and there is no empty
state. The item I would most want a second opinion on is **whether surviving
product names should have been trimmed** — I left `"  Wireless Mouse  "` padded on
the grounds that the assignment asked me to remove blanks, not to rewrite names,
but a reasonable grader could read "clean the data" as covering both.
