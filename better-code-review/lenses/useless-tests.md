# Lens: useless-tests

`test-gaps` asks whether the tests would notice a wrong change. This lens asks the opposite: which of the tests the change adds would notice nothing that is not already noticed? A test that cannot fail, or fails only together with another, still costs reading, running and updating on every later change.

## Signals

Used whenever the diff adds or changes tests.

## Pursue

For each added or changed test, try to name the bug it catches that nothing else catches. If you cannot, find out which of these is the reason, and show it:

- **Green on revert.** Undo the production change in your head and keep the test. If it still passes, it is not evidence for this change: say what makes it pass anyway (a default value, a generated or framework path that already produces the result, a fixture that bypasses the new code). Propose removing it only if another remaining test pins the behaviour; if none does, the requirement is unproven and the test needs repair, which is `test-gaps`' finding, not this lens's.
- **Guaranteed by the compiler or the types.** Reflection on generated signatures, checks that a field has a type, a cast that cannot fail. If changing the thing back would stop the production code or the remaining tests from compiling, the test adds nothing. Name the line that would no longer compile.
- **Guaranteed by something else's code.** The behaviour comes from a generator, a framework, a library or the language runtime, not from this change: annotations copied by a code generator, an empty list staying empty through `map`, a container wiring a bean. Point to where that code lives. Whether it has its own tests is worth a line in the finding, but filling that gap belongs to its owner, not to this change.
- **Already tested elsewhere.** Another test in the diff or in the existing suite exercises the same branch with an assertion at least as strong. Name it with `path:line`. Upstream or shared tests count when they cover the same rule at the same strength.
- **Same branch twice.** Two tests feed inputs that take the same path because the code does not treat them differently (empty versus non-empty, two values from one equivalence class). Show the code that has no branch for the difference.
- **Pass-through.** A test whose subject is a one-line delegation, an overload that forwards a default, a getter or setter, a constant. Check whether a kept test already runs the line.
- **Tests what the change did not touch.** Assertions on code, configuration or definitions the diff leaves as they were.
- **Redundant assertions inside a useful test.** `verify` on a call that is also stubbed and whose result is asserted, a not-null check right before an equality check on the same value. Report these as the smallest repair: remove the lines, keep the test.

Then check the proposed removals **together**. Several arguments above lean on the tests that stay ("the remaining tests would not compile", "the null test already covers it"). A removal is allowed only if, after every removal you suggest, a remaining test or a named guarantee pins the behaviour it was about. If none does, whether because of the removal or because nothing pinned it to begin with, drop that removal.

## Reporting

A finding's fields are read this way:

- **location**: the test method, or the assertion lines for a redundant-assertion finding
- **trigger**: the reason it catches nothing new, with the evidence: the covering test, the compiler or framework guarantee, or the revert that stays green, each with `path:line`
- **consequence**: what keeping it costs: a test that can never fail and suggests coverage that is not there, or a second place to update for one behaviour
- **repair**: which test or lines to delete, and which remaining test or guarantee still covers the behaviour afterwards

Tests that share one reason (all reflection checks in one class, for example) are one finding. Scoring: impact is 1, because nothing misbehaves; the cost is only harder reading and changing. Likelihood follows the scale as usual (often 5, since the cost is paid on every later change), so the score stays at 5 or below: `Low`, and not challenged. Grade it `traced` or `demonstrated`, or drop it: name the covering test or guarantee, never "probably covered".

## Not a finding

- The only test that pins a behaviour, however trivial it looks.
- A boundary the code does treat specially, even if the test for it is small.
- A regression test for the defect the change fixes, if it fails with the fix reverted.
- A unit test and an integration test of the same behaviour, when each catches a failure the other cannot (logic versus wiring). Say which failure each one catches before calling either redundant.
- Tests the change did not add or modify.
- Tests that a written project rule or an enforced coverage gate requires. Quote the rule under Notes.
- Test style that follows the project's existing tests.
