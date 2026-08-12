# The Clean Data Sanctuary (Array Filtering & Cleaning)

IT102 · Introduction to Programming · Seattle Colleges

A side-by-side data cleaning demo. The left panel shows a deliberately broken
inventory array as it arrived; press the button and the right panel shows only the
usable product names.

## What it does

`dirtyInventory` holds ten elements that simulate a broken database export: real
product names mixed with an empty string, a number (`404`), a string of nothing but
spaces, `undefined`, and an `UNKNOWN_PRODUCT` error sentinel.

`cleanData()` returns a **new** array containing only genuine product names. The
original is never modified, which is what lets both panels stay on screen together.
Five of the ten survive.

## Files

| File | Purpose |
|---|---|
| `data-cleaner.html` | **The graded file.** Page, styles, and script in one file, as the assignment specifies. |
| `index.html` | A redirect to `data-cleaner.html`, so the live URL works without renaming the graded file. |
| `EXPLANATION.md` | How and why the code works, written to teach. |
| `AUDIT-NOTES.md` | Self-audit against the assignment's own checklist. |
| `TEST-CASES.md` | The test checklist and its recorded results. |

## How to run it

No dependencies, no build step, no server required.

```bash
git clone https://github.com/jinfusion-edu/it102-clean-data-sanctuary.git
cd it102-clean-data-sanctuary
```

Then open `data-cleaner.html` in a browser. Or serve it locally:

```bash
python -m http.server 8000
# then visit http://localhost:8000/data-cleaner.html
```

**Live:** <https://edu.jinfusion.dev/it102-clean-data-sanctuary/>

## Expected output

On load, the **Raw Dirty Array** panel is already populated (the starter code does
this) and **Sanitized Inventory** is empty.

Pressing **Run Data Purge & Render** fills the right panel with exactly five rows:

```
Wireless Mouse
Mechanical Keyboard
Ultrawide Monitor
USB-C Charging Cable
Ergonomic Office Chair
```

No blank bullets, no `404`, no `undefined`, no `UNKNOWN_PRODUCT`, and no commas
between rows.

> **One thing to notice in the left panel:** `undefined` is displayed as `null`.
> That is not a bug in this code — it is what `JSON.stringify` does to `undefined`
> inside an array, and the line that renders it is the professor's. See
> `AUDIT-NOTES.md`.

## AI collaboration — tools and prompts

**Tool used:** Claude (Anthropic), via Claude Code.

### Prompt 1 — the cleaning logic (the assignment's own prompt, verbatim)

> Act as a senior JavaScript instructor. I have a messy array containing bad data
> points:
>
> ```js
> const dirtyInventory = ["Wireless Mouse", "", "Mechanical Keyboard", 404, "Ultrawide Monitor", "   ", undefined, "USB-C Charging Cable", "UNKNOWN_PRODUCT", "Ergonomic Office Chair"];
> ```
>
> Write a clean, introductory JavaScript function called `cleanData` that accepts
> this array as a parameter. The function must filter the array and return a
> brand-new array containing ONLY valid product name strings.
>
> It must remove:
>
> 1. Items that are not strings (like numbers or undefined values).
> 2. Strings that are completely empty `""` or contain only blank spacing `"   "`.
> 3. Items that equal the error text `"UNKNOWN_PRODUCT"`.
>
> Provide two alternative approaches for me to look at:
>
> Approach A: Using a standard `for` loop pushing to a new clean array.
> Approach B: Using the built-in `.filter()` array method.
>
> Keep the code beginner-friendly and return only the clean function
> configurations.

### Which approach was chosen, and why

The assignment requires you to evaluate both and pick one. **Approach B
(`.filter()`) ships.** Both approaches are in `EXPLANATION.md` with the full
comparison; the short version is that `.filter()` cannot mutate its input and
always returns a new array, so the "brand-new array" requirement is guaranteed by
the method rather than by remembering to honour it.

### What I changed after reviewing the output

Auditing rather than pasting is the graded skill, so the findings live in
`AUDIT-NOTES.md`. In summary: the `UNKNOWN_PRODUCT` rule had to be an **exact
equality** test rather than a substring match, because a substring test is the
precise over-filtering defect this assignment warns about; and the blank-string
rule needed `.trim()` rather than a falsy check, because a falsy check happens to
work on `""` but misses `"   "` entirely.

## Verification

The tests are executable. They load this exact file, run its real script against a
DOM shim, fire the real click listener, and read the real output elements.

```bash
node ../../tools/run_tests.js
```

Section **A9** covers this assignment: 22 assertions, all passing as of the last
commit (89 across the whole course suite). See `TEST-CASES.md` for the checklist
and `AUDIT-NOTES.md` for what is *not* covered — notably that nothing here has
been confirmed visually in a browser.
