# RangeClampModelReceipt

[配布ZIPをダウンロード](./RangeClampModelReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


A free offline diagnostic and bounded policy-change planner for the Swing DefaultBoundedRangeModel used by controls such as sliders and scrollbars. Compare old and proposed operations, preserve specified observations with minimum permitted edits, and export a receipt replayable against a real headless JVM.

## Why this is useful

Given value=40, extent=30, min=0, max=100, request value=80 and extent=20. Setting value first clamps it to 70 (maximum - existing extent); setting extent afterward does not recover the lost 10. Setting extent before value can reach 80, but emits two change notifications instead of the single event of setRangeProperties. Changing the adjusting flag before vs after a series can produce the same final state but a different set of event snapshots. The flag does not suppress actual ChangeEvents on this implementation. A listener can defer its own work based on the flag.

There is also a signed-int boundary issue: on the pinned JVM, setMaximum creates a wide interval if requested maximum minus the resulting minimum exceeds Integer.MAX_VALUE. In such cases the observed value moves to that minimum and the extent becomes zero, even if the mathematical range could retain them. Example: value=-5, extent=0, min=-2147483648, max=-5. Setting max=-1 leaves value -5 and produces a span of 2147483647; setting max=0 is one unit wider and the observed value becomes -2147483648. An exact-integer reference would keep -5. Both states satisfy the range invariant; the difference is not an invalid model claim or a universal Java guarantee.

RangeClampModelReceipt makes final values, intermediate setter states, event counts/timing by subcall position, adjusting flags, exact range math and known runtime differences separate observations. It is a compatibility workbench, not a graphical control library, wider range implementation, or claim of market demand.

## Run

Linux, existing OpenJDK 21.0.13.1 and Python 3.12.16 standard library as tested. Headless, no network or installation. Unknown Java/platform or unexpected model/native difference yields HOLD.

    python3 range_clamp_model.py plan examples/01-atomic-vs-value-first-serial.json --out receipt.json --export replay
    python3 range_clamp_model.py check examples/01-atomic-vs-value-first-serial.json receipt.json
    python3 replay/replay.py replay/recipe.json --out-dir reproduced

Use fresh output paths. Successful selection exports the Java probe source, standalone Python replay, exact contract recipe, snapshot trace and canonical final observation bytes. The latter are not a serialized Swing model.

## Contract (version 1)

Each fixture is {"initial":[value,extent,minimum,maximum]} with signed 32-bit integers and the mathematical condition minimum <= value <= value+extent <= maximum, extent >= 0. Initial adjusting is false. Up to four fixtures, eight policy steps, one to five distinct ordered choices per step. Each step has old and choices; choice 0 is the candidate baseline.

Operations have op and args:
- value, extent, minimum, maximum: one signed-int argument. adjusting: 0 or 1.
- range [value,extent,min,max,adjusting] = one real setRangeProperties call.
- serial [value,extent,min,max,adjusting,orderID] = five real setter calls in a single policy step, per order below. All five calls and their emitted ChangeEvents are retained, including no-event calls.
- construct [value,extent,min,max]: create a new model, only bounded -1000000..1000000 constructor inputs, including ordinary invalid combinations to observe native IllegalArgumentException. On success adjusting=false and epoch advances; on rejection retain old model. reset [] reconstructs the original fixture and advances epoch; noop [] is unchanged. Neither creation nor reset emits the observed ChangeListener event. Event totals accumulate through the entire trial, even after reset or reconstruction.

Order IDs:
- 0: minimum, maximum, value, extent, adjusting
- 1: maximum, minimum, extent, value, adjusting
- 2: value, extent, minimum, maximum, adjusting
- 3: adjusting, minimum, maximum, extent, value
- 4: minimum, maximum, extent, value, adjusting
- 5: adjusting, value, extent, maximum, minimum

Views specify fixture, stage (0 initial), metric and target. old preserves old observation, candidate preserves baseline, soft minimizes changes; at least one hard view. state is the entire snapshot. The planner minimizes number of changed policy steps, then changed selected observations relative to baseline, then lexicographic index order. It searches the full earliest feasible depth. A cap of 10000 (or smaller supplied cap) never certifies a partial same-depth winner. match/repair exit 0; hold_* exit 3 with no export; input or failed receipt verification exit 2. check recomputes, including native execution. A measured expected constructor exception is a selectable observation; unexplained native divergence is HOLD.

## Observation versus reference

Properties are listed [value,extent,minimum,maximum,adjusting]. right_endpoint=value+extent, span=max-min, upper_value=max-extent, left_gap=value-min, right_gap=max-value-extent are Python exact integer derived quantities; invariant checks mathematical validity. span_exceeds_int indicates a wide range, not an error.

The mathematical projection uses exact integers and a specific priority corresponding to the tested ordinary setter behavior: value clamps into [min,max-extent]; extent into [0,max-value]; minimum can extend maximum, raise value and shorten extent; maximum can lower minimum, shorten extent and move value lower. For range, first resolve crossed minimum/maximum at proposed maximum, include requested value in the outer range, then clip extent. Java API specifies constraints and notification behavior; this exact priority projection is a comparison reference, not a claim of normative implementation for every class or version. Observed maximum uses pinned signed-32-bit behavior: if resulting span > INT_MAX, the selected range collapses to min/extent=0. Math reference keeps exact span and corrects the arguments without wrap.

- calls / call_states: [setter-name, post-call actual properties], even for unchanged calls. events: [zero-based subcall index, listener-observed properties]. Event source identity is checked in Java. event_states, event_count, adjusting_event_count, settled_event_count, no_event_calls and cumulative totals let a contract distinguish final equivalence from event equivalence. The terms adjusting/settled indicate the actual flag at callback, not a count of user gestures or timing in seconds.
- requested and corrected_fields compare explicitly requested properties to actual final state; changed_fields compares previous and final. New epoch and expected exception retention are separate.
- math_reference_steps is the exact-integer projection through the whole stage from the same prior actual state. local_math_steps instead reevaluates each call from its immediately previous actual state. Differences [callIndex,mathState,actualState] distinguish originated local differences from propagation; math_final_match may be true despite different intermediate steps. For reset/construct/no-call stages the comparison traces are empty and reference final is the resulting state; constructor success/rejection is separately checked against the valid mathematical condition within its bounded constructor scope.
- known_maximum_span_difference flags observed local differences only attributable to the wide maximum call. This is not a model/native mismatch. Every raw native observation is compared with its expected implementation model; unexpected deviation yields hold_native before selection.

Example 01 shows value-first vs atomic, 02 same final with different events, 16 signed-int width boundary, 17 unchanged maximum argument that can still change extent, 20 intermediate wide-span difference, 32 intentionally infeasible. See VALIDATION.md for actual checks.

## Limits and sources

Sequential synthetic DefaultBoundedRangeModel, EDT operation trace, one registered observation listener, no real UI layout/drags, concurrent mutation, reentrant custom listeners, external devices/files, serialized models, arbitrary subclasses, financial/security applications, or compatibility guarantees beyond the tested scope. The maximum-span observation is version-specific. The API's range invariant is separate from the exact-math reference and native measured arithmetic.

Official Java SE 21: [BoundedRangeModel](https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/javax/swing/BoundedRangeModel.html), [DefaultBoundedRangeModel](https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/javax/swing/DefaultBoundedRangeModel.html). The API already supplies setters and ChangeListener; the distinctive utility here is bounded candidate search, stage/event contracts, exact integer diagnostics and standalone replay. IndexBoundsReceipt handles isolated index checks, RangeViewReceipt TreeMap views, ListSelectionReceipt index-based selection, all different mechanisms.
