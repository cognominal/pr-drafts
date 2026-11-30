# RakuAST grammar: keep the tentative parse of a failed parse

## Summary

A tool that reads code as it is typed (an editor, a language server, a REPL) mostly
sees code that does not parse yet. A failed parse gives it only an exception, but at
the moment of the error the parse tree up to it is still on the call stack: one frame
per rule that has started and not finished, each with the children it had finished.
This PR lets a caller keep that **tentative parse**.

```text
my $*TENTATIVE-PARSE := nqp::hash();      # opt in
compile($code, :target<parse>)            # fails
  ...
    typed-panic / typed-sorry
      keep-tentative-parse                # first error only
        walk the caller frames, innermost first
          a frame whose lexical self is a cursor
          other than the one of the frame below is a rule:
            name      its code name
            from      self.pos (where the rule started)
            children  the captures of its own cursor ($!cstack, .MATCH),
                      plus @termstack / @opstack in an EXPR frame
        $*TENTATIVE-PARSE<pos>   = the high-water mark
        $*TENTATIVE-PARSE<nodes> = the open rules, outermost first
```

On `my $a = 1; $a = (`, the nodes are:

```text
comp-unit → statementlist {statement: my $a = 1}
  → statement → EXPR {term: $a, infixish: =}
  → termish → circumfix:sym<( )>
```

It is not limited to the end of the input. An error in the middle of the code
(`$a = 1 +* 2; say 3`, "Two terms in a row") gives the open rules up to the error,
and `pos` says how far the parse went.

```diff
 method typed-panic($name, *%opts) {
+    self.keep-tentative-parse;
     $*R.panic: self.build-exception($name, |%opts);
 }
 method typed-sorry($name, *%opts) {
+    self.keep-tentative-parse;
```

Without `$*TENTATIVE-PARSE`, `keep-tentative-parse` returns after one dynamic
variable lookup, and only on an error.

**Limits.**

- It reads NQP internals: `$!cstack`, `$!name`, the lexical `self` of each frame,
  and `EXPR`'s `@termstack` and `@opstack`. The new test pins them.
- A rule whose `self` the optimizer lowered to a local is missing from the nodes.
  Its children are then counted with the rule above it, still at the right
  positions.
- The stack shows the alternative the parser was trying when it gave up.
- Errors raised after the parse, by the resolver, leave nothing.

It is used by rak's interactive REPL to find the syntax nodes under the cursor while a
line is typed (https://github.com/cognominal/rak, `docs/adr/0013-the-tentative-parse.md`
on branch `rak`).

## Evidence

- **Before:** catching the `X::Comp` of `my $a = 1; $a = (` from
  `compile(:target<parse>)` gives no Match at all; the frames are gone.
- **After:** `t/02-rakudo/tentative-parse.t` (new), on main 7373516532:

```text
ok 1 - the outermost rule                   comp-unit
ok 2 - the innermost: the open parenthesis  circumfix:sym<( )>
ok 3 - the open assignment                  an EXPR node
ok 4 - its finished term: $a                child '' 11..13
ok 5 - its finished operator                child infixish
ok 6 - the parse reached the end            pos == chars
ok 7 - an error in the middle               pos < chars
ok 8 - still gives the open rules           statementlist
ok 9 - a parse that succeeds leaves it empty
```

The same with `RAKUDO_RAKUAST=1`. The test skips where the parse grammar has no
`keep-tentative-parse`. `make test` passes: 601 files, 11193 tests.

## Merge Danger

**Door:** two-way

The method is new and opt-in. Removing it again only affects callers of
`$*TENTATIVE-PARSE`.

**Blast Radius:** none

An ordinary compilation never binds `$*TENTATIVE-PARSE`, so the only cost is a
dynamic variable lookup on each panic and sorry.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
