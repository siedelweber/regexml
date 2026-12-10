# Regexml fork and the admitted patch series

This fork at `https://github.com/siedelweber/regexml` is maintained by the pn-transport maintainer for pn-document. It follows `https://github.com/Paligo/regexml` branch `main`. This account describes code revision `3f9fe69c2d6364087409caac7aacee6d56b17f92`, based on upstream `b7af9de246d5dd8220469f0cbc88795b81e65199`. Every source locator below names that code revision unless another revision is stated; paths are relative to this repository's root.

## Kept branches and revision admission

Patch series use branches named `patch-` followed by the upstream base's short object id. A branch named by a published pin is never rewritten, force-pushed or deleted. It may advance by fast-forward with patches, backports and records while preserving every published pinned commit's reachability. Rebasing onto a newer upstream head starts a new branch. The series based on `b7af9de2` is kept on `patch-b7af9de2`; adding this account extends that branch without replacing its admitted code revision.

The maintainer obtains independent review and signs a series before pn-transport moves its pin. pn-transport renews its source, feature, licence, compiler and operation admission for each new pinned revision, including retention of the anchored matcher, operation budget, count-preserving endpoint search and notices. Upstream contributions are separate decisions of pn-transport's project owner. The [counted-repetition offer](https://github.com/helping-kaiser/regexml/pull/1), with commit `fe27721f3d8555a9f251e1ca6df64ed622f37add`, and the [anchored-matcher offer](https://github.com/Paligo/regexml/pull/15), with commit `98d1c6de6855f72cb91516d015c1288fd3b3c06e`, are followed by reading only. This account makes no claim about their current acceptance or remote branch status.

## Ancestry and series

The admitted series inherits the anchored-plus-budget work identified as `helping-kaiser/regexml` revision `feddb83dfdacceff2e81e86e7618ca31acccf910`. Inherited commits keep their original authorship. Git ancestry contains these seven commits in order above upstream `b7af9de246d5dd8220469f0cbc88795b81e65199`:

|Commit|Content|
|------|-------|
|`98d1c6de6855f72cb91516d015c1288fd3b3c06e`|Expose the internal whole-string matcher as `Regex::is_full_match`.|
|`67a165be627f47e119744fe413b5da78c1839bdc`|Add the matcher's operation budget.|
|`0136c03eb98c1e8b06bb060728b869de7944d25a`|Expose `Regex::is_full_match_bounded`.|
|`feddb83dfdacceff2e81e86e7618ca31acccf910`|Add operation-budget tests; the anchored-plus-budget head.|
|`fe27721f3d8555a9f251e1ca6df64ed622f37add`|Preserve XSD repetition membership through counted endpoint search; this is the offered commit unchanged.|
|`ec4a4d90abfa80ec7c45aac7263244a4fad8cd51`|Introduce six private scalar aliases and substitute twelve generic-argument sites.|
|`3f9fe69c2d6364087409caac7aacee6d56b17f92`|Add the bounded nullable-counted preference assertion.|

The public anchored and bounded methods are at `regexml/src/regex.rs:59,85`; the internal bounded call and budget-exhaustion result are at `regexml/src/re_matcher.rs:235–245`. Operations pass through the budget wrapper at `regexml/src/operation.rs:139–150,189`. Removing only the private alias substitutions makes these three modules byte-identical to their anchored-plus-budget versions.

The five inherited bounded-test names remain in `regexml/tests/test_regexml.rs:292,316,341,357,375`. The repetition correction changes one inherited test body: the thirty-character case at `:330` becomes a completed false result, and the hundred-character case at `:335` supplies budget exhaustion. These are inherited and extended tests, not wholly unchanged test bodies. The final commit adds the assertion that `(a|ab|){1,2}.` matches `abc` with a budget of 10,000 (`regexml/src/op_repeat.rs:393`). This account identifies source assertions, not a fresh execution of them.

## Notices and package identity

The root `COPYRIGHT`, `CREDITS.txt`, `LICENSE-APACHE` and `LICENSE-MPL2` are unchanged from upstream `b7af9de246d5dd8220469f0cbc88795b81e65199`. Preserve all four. `COPYRIGHT` includes the Saxon-derived MPL terms, Apache-derived material and Unicode and test-material notices; the package's licence expression does not erase those component notices. `CREDITS.txt` retains the upstream attribution history.

The unchanged `regexml/Cargo.toml:1–22` identifies regexml 0.2.2, edition 2021, with `Apache-2.0 OR MPL-2.0` and the upstream repository URL. Its five normal requirements are ahash, enum_dispatch, icu_casemap, icu_collections and icu_properties; it declares no feature table. pn-transport selects MPL-2.0. The fork account does not alter that selection or claim ownership of upstream material.

## Private scalar aliases

The alias commit declares `type CodePoint = char;` once in each of six modules and substitutes twelve scalar generic arguments. The table counts uses separately from declarations:

|File|Declaration line|Use lines|Uses|
|----|----------------|---------|----|
|`regexml/src/analyze_string.rs`|6|35|1|
|`regexml/src/op_atom.rs`|11|16, 21|2|
|`regexml/src/re_compiler.rs`|26|37, 92, 379|3|
|`regexml/src/re_matcher.rs`|14|21, 288|2|
|`regexml/src/re_program.rs`|8|22, 25, 36|3|
|`regexml/src/regex.rs`|9|106|1|

These are twelve uses of the same scalar type without changing behaviour. Reversing the six declarations and twelve substitutions yields the corresponding files at `fe27721f3d8555a9f251e1ca6df64ed622f37add` byte for byte. The aliases are private names, not distinct scalar types. The behaviour-preservation statement applies to this substitution, not to the preceding repetition correction.

## Count-preserving correction

For XSD, the compiler leaves counts intact instead of applying the XPath nullable-count rewrite (`regexml/src/re_compiler.rs:754`). Maximum zero simplifies to nothing and exactly once to its operand (`:800–806`). Other XSD repetitions construct `Repeat::new` with greedy `true`, initially `xsd: false` (`regexml/src/op_repeat.rs:23–31`). Root optimization (`regexml/src/re_compiler.rs:1023`) recursively reaches children through choice, capture, sequence and repeat (`regexml/src/op_choice.rs:55–59`, `regexml/src/op_capture.rs:37–40`, `regexml/src/op_sequence.rs:53–66`, `regexml/src/op_repeat.rs:54–72`). `Repeat::optimize` sets `xsd` and `nullable`; matching dispatches to count-indexed search at `:92–94`. Sequence optimization preserves this route (`regexml/src/op_sequence.rs:69–72`).

The search at `regexml/src/op_repeat.rs:174–197` expands each reachable `(position, iteration count)` state once within an invocation. Its visited set distinguishes equal positions reached with different counts. Empty transitions are omitted; for a nullable operand, conceptual empty iterations can fill a required minimum, while non-empty iterations advance the subject. The effective count bound is the lesser of the declared maximum and the subject length plus one. The argument relies on XSD having no backreferences or position-dependent empty matches (`:156–173`). It bounds this state search, not arbitrary work inside an operand or across nested searches.

## Semantics and limits

The corrected XSD route answers whole-string membership with preserved repetition counts. It returns distinct endpoints in descending order and promises no upstream greedy-first preference. Captures inside repetitions may come from an explored path rather than the reported derivation. pn-document uses membership, not those captures. XPath retains its other traversal, including known wrong answers for nullable counts and repeated non-empty endpoints; the retained-behaviour controls and the membership table are at `regexml/src/op_repeat.rs:434–445,453`. This correction does not claim general XPath repair.

The bounded matcher reports `Error::BudgetExceeded` rather than a silent membership answer when its operation budget is exhausted (`regexml/src/re_matcher.rs:235–245`). The counter measures matcher operations, not wall time. It is not a general allocation meter or a ceiling on all preparation and nested implementation work. The queue and visited sets have no separate allocation budget here. Compilation also performs an empty-input probe (`regexml/src/regex.rs:29`), before a bounded matching call. The fixed search-state argument is therefore not a general cost guarantee for an arbitrary operand.

## Confirmation of the admitted source facts

At `3f9fe69c2d6364087409caac7aacee6d56b17f92`, the anchored matcher, operation budget and bounded API descend from `feddb83dfdacceff2e81e86e7618ca31acccf910`, and its budget tests remain with the stated correction and extension. The six local scalar aliases and twelve sites have the per-file counts given above, without a behaviour change from the alias substitution. After the compiler simplifications, root optimization (`regexml/src/re_compiler.rs:1023`) enables the XSD route in `Repeat::optimize` (`regexml/src/op_repeat.rs:54–72`), dispatched at `:92–94`; sequence optimization preserves it (`regexml/src/op_sequence.rs:69–72`). These are confirmations about that exact code revision, independent of the later commit carrying this account.
