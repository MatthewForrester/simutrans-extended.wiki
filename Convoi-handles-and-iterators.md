# FOR and associated macros

These macros are defined in [/utils/for.h](https://github.com/jamespetts/simutrans-extended/blob/master/utils/for.h) and as far as I can tell they have no counterpart in the Standard code. Google searches for key parts of the code all lead back to Extended, so it appears that they were written especially for this fork.

Happily, this is one of the best-documented parts of the Simutrans code:

```c++
/* FOR(type, elem, container)
 * FORX(type, elem, container, step)
 *
 * Iterate over container, which has type type, and optionally do step on every iteration.
 * The current element is put into elem.
 * elem can be
 * - a plain variable name (x), which makes a copy of the element
 * - a const copy (const x)
 * - a reference (& x) or
 * - a const reference (const& x).
 *
 * This simplifies the usual pattern
 *   for (vector<int>::iterator i = container.begin(), end = container.end(); i != end; ++i) {
 *     int& elem = *i;
 *     ...
 *   }
 * to
 *   FOR(vector<int>, & elem, container) {
 *     ...
 *   }
 *
 * FORT()/FORTX() need to be used, if type is a dependent name.
 */
```
VSCode finds 573 references in 119 files, plus many more "inactive references", which appear to me to also be normal uses of these macros.

## Examples of parameters passed

```
FOR   (type, elem, container) source
FOR   (vector_tpl<bridge_desc_t const*>, const i, matching) brueckenbauer.cc#L167
```