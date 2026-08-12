# Test cases

The assignment requires the video to "present and walk through a checklist of how
your application handles different scenarios." This is that checklist.

**Two different kinds of evidence appear below and they are labelled differently:**

- **Executed** — run by `node tools/run_tests.js` (section A9) against the real
  `data-cleaner.html`. The harness extracts the actual `<script>` block, fires the
  real click listener, and reads the real output properties.
- **To demonstrate on camera** — the same cases, performed by hand in a browser.
  **Nothing in this repo has been confirmed visually.** The video is what supplies
  that evidence.

Last executed run: **22 assertions, 0 failures.**

---

## The assignment's inventory blueprint

| Target element state | Success metric | Executed |
|---|---|---|
| **Pristine Array Length Check** | exactly 5 valid products, in source order | ✅ pass |
| **Whitespace Exclusions** | `""` and `"   "` entirely absent from output | ✅ pass |
| **Type Integrity Check** | `404` and `undefined` produced no bullet marks | ✅ pass |

## Additional cases (three normal, three edge)

### Normal

| # | Input | Expected | Executed |
|---|---|---|---|
| N1 | The full `dirtyInventory` | the five named products, in order | ✅ pass |
| N2 | Click the button **twice** | identical output, not doubled | ✅ pass |
| N3 | `cleanData(["404 Adapter"])` | kept — it is a *string*, not the number `404` | ✅ pass |

### Edge

| # | Input | Expected | Executed |
|---|---|---|---|
| **E1** | `cleanData(["UNKNOWN_PRODUCT Replacement Cable"])` | **kept** — the over-filtering trap | ✅ pass |
| E2 | `cleanData(["UNKNOWN_PRODUCT"])` | removed — exact sentinel still purged | ✅ pass |
| E3 | `cleanData([null])` | removed (`typeof null === "object"`) | ✅ pass |
| E4 | `cleanData([true, false])` | removed — booleans are not strings | ✅ pass |
| E5 | `cleanData(["\t", "\n", "  \t "])` | removed — tabs and newlines count as blank | ✅ pass |
| E6 | `cleanData(["  Wireless Mouse  "])` | **kept, still padded** — survivors are not rewritten | ✅ pass |
| E7 | Source array after cleaning | still 10 elements — never mutated | ✅ pass |

**E1 is the case worth showing on camera.** It is the only test here that
distinguishes a correct filter from a broken one, and the assignment's own data
cannot tell them apart.

---

## Video shot list

Do these in order; it runs about three minutes.

1. **Show the page loading.** Point out that the left panel is already populated
   and the right one is empty. Nothing has run yet except the starter's display
   line.

2. **Read the dirty data aloud from the left panel.** Ten entries. Name the four
   kinds of junk: an empty string, a number, a string of spaces, an `undefined`,
   and the `UNKNOWN_PRODUCT` sentinel.

   **While you are here, point at `null`.** Element 6 is `undefined` in the source
   but the panel shows `null`, because `JSON.stringify` has no way to represent
   `undefined` inside an array. That is the starter code's behaviour, not a bug in
   the cleaning — saying so on camera shows you read the output rather than
   assuming it.

3. **Press "Run Data Purge & Render".** Five products appear.

4. **Count them on camera.** Say "exactly five," and name them. Then point out
   what is *absent*: no blank bullet, no `404`, no `undefined`, no
   `UNKNOWN_PRODUCT`, and no commas between rows.

5. **The over-filtering test — E1.** This is the strongest thing you can show.
   Open DevTools → Console and run:

   ```js
   cleanData(["UNKNOWN_PRODUCT Replacement Cable", "UNKNOWN_PRODUCT"])
   ```

   Expected: `["UNKNOWN_PRODUCT Replacement Cable"]` — the real product survives,
   the exact sentinel is removed. Explain that `.includes("UNKNOWN")` would have
   deleted both, and would still have passed every test the assignment gave us.

6. **Show the source array is untouched.** In the Console:

   ```js
   dirtyInventory.length     // 10
   ```

   The left panel still shows the mess. `.filter()` never modified it.

7. **Press the button again.** Output is identical, not doubled — because the
   render replaces `innerHTML` rather than appending, and the source was never
   consumed.

**Not yet recorded — this is a human task.** No video exists for this repo.
