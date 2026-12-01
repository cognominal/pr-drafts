Title: fix: .new unboxes into native-typed attributes

## Summary

A named argument to `.new` was stored as given in a native-typed attribute
(`has int $.x`, `str`, `num`, the sized and unsigned kinds). Neither
constructor path checked it: `B.new(x => "no").x` was `"no"` for an `int`
attribute, an `int8` kept 300, `True` stayed `True`, and a type object or
`Nil` sat in the native slot.

- `native_ctor_named_attrs` (the fast path) and `store_ctor_named_value` (the
  full path, e.g. with a `TWEAK`) now pass a value meant for a native `$`
  attribute through `check_attr_store_type`, the check every other attribute
  store makes. An `int8` wraps (300 → 44), an enum unboxes to its value, a
  `Str` for an `int` dies, and so does a bigint too wide for it.
- `check_attr_store_type` refuses a type object or `Nil` for a native
  attribute, with rakudo's message: `Cannot unbox a type object (Int) to
  int.` (`an unsigned int`, `a num`, `a str` for the other kinds, from the new
  `native_types::native_unbox_target`). This also fixes `$b.x = Int` and
  `$!x = Nil` after construction, which stored the type object.

Closes #NNNN

## Remaining difference

A value of the wrong kind dies with `X::TypeCheck::Assignment` (`Type check
failed in assignment to $!x; expected int but got Str ("no")`), as a native
variable already does. rakudo throws an `X::AdHoc` `This type cannot unbox to
a native integer: P6opaque, Str`. That message is shared with `my int $i =
"no"` and is left alone here.

## Not covered

`class B { has Int $.x; submethod BUILD(:$!x) {} }; B.new(x => "no")` is still
unchecked (rakudo: `Type check failed in binding to parameter '$!x'`), for
every attribute type. Separate issue.

## Test plan

- New `t/oo/attribute/attribute-construction-unbox.t` (13 tests) passes on
  mutsu and on rakudo.
- `scripts/dev gate --focus t/oo/attribute` plus the whitelisted
  `S12-attributes`, `S12-construction` and `S02-types/native*` roast files:

```
gate-20261201-042109-v03f: passed (exit 0)
  verdict: pass  profile quick  tree cc50a013ed7a  commit c02cc9eea6
  focus: 320 t/, 21 roast file(s)
  branch      pass  1s
  checks      pass  50s
  clippy      pass  0s
  cargo-test  pass  125s
  t-focus     pass  13s
  roast-focus pass  2s
```

🤖 Generated with [Claude Code](https://claude.com/claude-code)
