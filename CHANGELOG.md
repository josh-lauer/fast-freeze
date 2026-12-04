# Changelog

## 0.2.2 (2026-12-03)

No change to what `deep_freeze` freezes or to its options.

- A call that opens more than 96 already-frozen containers no longer pays about three times as much for each. The record of them is now a table of the gem's own that doubles as it fills, in place of a Ruby Hash.
- A plain Set is frozen without a method call, as a plain String, Array and Hash already were. Freezing a Set is about a third faster, and a deep nest of plain Sets frozen with little stack left is put aside like any other container instead of raising `SystemStackError`. A subclass of Set, or a Set with a `freeze` of its own, still has it called.

## 0.2.1 (2026-12-03)

No change to what `deep_freeze` freezes or to its options.

- A call made close to the end of the stack no longer runs off it. Every 8 levels of nesting it asks Ruby whether the stack is nearly used up, and if so puts the container aside to open later, as it already did past 128 levels. Before, a value nested about 100 deep and frozen from a thread or fiber with little stack left could overflow the stack, and a few such overflows ended the process.
- The list of containers put aside, and the record of frozen containers already opened, are hidden from `ObjectSpace`. Before, code run by a `freeze` method could find the list and put something in it that is not an object, which crashed the process.
- The record is made without calling `Hash#compare_by_identity`, so a program that redefines that method no longer changes what gets frozen.
- A call that opens more than 96 already-frozen containers does one Hash operation for each instead of two.
- The check for a Set no longer runs for plain objects, which are never one on Ruby 4.0.
- The README says that a call that raised can leave a container frozen with unfrozen things inside it, and that such a value should not be passed again with `trust_frozen: true`.

## 0.2.0 (2026-11-25)

- `trust_frozen:` now defaults to `false`. A container found already frozen is walked like any other, so one that was frozen by hand with unfrozen things in it is frozen through. Pass `trust_frozen: true` for the behaviour of 0.1.0, where a frozen container is skipped.

## 0.1.0 (2026-11-25)

- `Fast::Freeze.deep_freeze(value, trust_frozen: true, recurse_into_structs: false)`.
