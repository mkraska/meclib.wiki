### `contributor(o, n, i_dir, tol)`
- `o`, `n` as above
- `i_dir` index of the `dir` object
- `tol` coefficient tolerance (same footing as the tolerance passed to `fb_coeffs`)

Purely formative helper: lists the names of every force that will actually contribute a
non-negligible term when `o` is summed along `direction(o[i_dir])` via `sum_dir`. Deliberately
does not reuse `perpendicularp()`, which compares raw (non-normalized) direction vectors and
is not comparable across forces of different arrow length — `contributor()` instead recomputes
the same normalized projection `sum_dir` itself uses.

### `fb_dir(o, n, i_dir, tol, desc)`
Wraps `contributor()` into the usual `[text, flag]` shape. `flag` is always `true` — this is
formative only, with no grading effect. `desc` is a phrase like `"in 1-Richtung"`, appended at
the end of the sentence, kept language/direction-agnostic.