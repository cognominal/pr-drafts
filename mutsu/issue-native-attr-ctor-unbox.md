Title: `.new` stores a wrongly typed value in a native-typed attribute

Labels: `todo:ticket`, `lane:core`

## What happens

A named argument to `.new` is stored as given in a native-typed attribute
(`has int $.x`, `str`, `num` and the sized and unsigned kinds). It is not
unboxed, so it is neither type-checked, wrapped nor refused:

```raku
class B { has int $.x }; say B.new(x => "no").x
```

| Argument    | Attribute | rakudo                                  | mutsu   |
|-------------|-----------|-----------------------------------------|---------|
| `"no"`      | `int`     | dies: `This type cannot unbox to a native integer: P6opaque, Str` | `no` |
| `3`         | `str`     | dies: `...to a native string: P6opaque, Int` | `3` |
| `3`         | `num`     | dies: `...to a native number: P6opaque, Int` | `3` |
| `2.7`       | `int`     | dies: `...P6opaque, Rat`                | `2.7`   |
| `True`      | `int`     | `1`                                     | `True`  |
| `300`       | `int8`    | `44`                                    | `300`   |
| `2**70`     | `int`     | dies: `Cannot unbox 71 bit wide bigint into native integer. ...` | `1180591620717411303424` |
| `Int`       | `int`     | dies: `Cannot unbox a type object (Int) to int.` | `(Int)` |
| `Int`       | `uint8`   | dies: `... (Int) to an unsigned int.`   | `(Int)` |
| `Str`       | `str`     | dies: `... (Str) to a str.`             | `(Str)` |
| `Nil`       | `int`     | dies: `... (Nil) to int.`               | `(int)` |

The same holds with a `TWEAK` (the full constructor) and through a subclass.

Stores after construction are mostly right already: `$!x = "no"` and
`$b.x = 300` (int8) are checked and wrapped. But a type object or `Nil` is
accepted there too:

```raku
class B { has int $.x is rw }; my $b = B.new; $b.x = Int; say $b.x
# rakudo: Cannot unbox a type object (Int) to int.
# mutsu:  (Int)
```

## Root cause

- `src/runtime/constructor_named_attrs.rs` (`native_ctor_named_attrs`, the
  fast path) exempts native attributes from any check: "the interpreter
  stores the provided value as-is", and so does it.
- `src/runtime/constructor_assignment.rs` (`store_ctor_named_value`, the full
  path) never calls `check_attr_store_type` for a `$` attribute.
- `check_attr_store_type` (`src/runtime/methods_mut_rw_attr.rs`), which every
  other attribute store goes through, lets a type object through because
  `type_matches_value("int", Int)` is true, and lets `Nil` reset a native
  attribute.

## Known remaining difference

A value of the wrong kind dies in mutsu with `X::TypeCheck::Assignment`
(`Type check failed in assignment to $!x; expected int but got Str ("no")`),
the error a native *variable* gives too (`my int $i = "no"`). rakudo throws
an `X::AdHoc` `This type cannot unbox to a native integer: P6opaque, Str`.
That is shared with variables and is not part of this issue.

## Related, not covered

`class B { has Int $.x; submethod BUILD(:$!x) {} }; B.new(x => "no")` is not
type-checked in mutsu (rakudo: `Type check failed in binding to parameter
'$!x'`), for every attribute type, native or not.
