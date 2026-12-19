# Issues and PRs

Upstream PRs and issues, and issues in my own repos. Seven series: the MoarVM crash investigation (below), [tuios hover help](#tuios-hover-help-newhelp), [rak: irak feedback](#rak-irak-feedback-before-submission), [rak: atuin](#rak-atuin-history-and-search-in-irak), [rakudo: tentative parse](#rakudo-the-tentative-parse-of-a-failed-parse), [oh-my-pi: OSC 133 marks](#oh-my-pi-osc-133-marks), and [mutsu: native attributes](#mutsu-new-and-native-typed-attributes) (at the end).

An hourly check, [`tools/watch.sh`](tools/watch.sh), looks at every PR and issue linked here on GitHub. When one changed, it shows a desktop notice and starts a Claude agent in the tuios session `pr-drafts`, which updates this page, commits, pushes and leaves a summary in the tuios Inbox. A systemd user timer runs it: [`tools/systemd/`](tools/systemd/), installed with `systemctl --user link` on both files, then `systemctl --user enable --now pr-drafts-watch.timer`.

## At a glance

- [MoarVM crash investigation](#moarvm-crash-investigation-issues-and-prs)
- [tuios: hover help](#tuios-hover-help-newhelp)
- [rak: irak feedback](#rak-irak-feedback-before-submission)
- [rak: atuin](#rak-atuin-history-and-search-in-irak)
- [rakudo: tentative parse](#rakudo-the-tentative-parse-of-a-failed-parse)
- [oh-my-pi: OSC 133 marks](#oh-my-pi-osc-133-marks)
- [mutsu: native attributes](#mutsu-new-and-native-typed-attributes)

## Contents

- [MoarVM crash investigation: issues and PRs](#moarvm-crash-investigation-issues-and-prs)
  - [Overview](#overview)
  - [MoarVM](#moarvm)
    - [#1 Close a bound stdin through libuv, not behind its back](#1-close-a-bound-stdin-through-libuv-not-behind-its-back)
  - [NQP](#nqp)
    - [#3 Write bytecode files to a temporary file and rename it into place](#3-write-bytecode-files-to-a-temporary-file-and-rename-it-into-place)
  - [roast](#roast)
    - [#2 Test tapping a stdout after the process bound to it exited](#2-test-tapping-a-stdout-after-the-process-bound-to-it-exited)
  - [Rakudo](#rakudo)
    - [#4 Issue: closing a Proc's `.out` early buffers the rest of the output without limit](#4-issue-closing-a-procs-out-early-buffers-the-rest-of-the-output-without-limit)
  - [Not attributed to a repo](#not-attributed-to-a-repo)
    - [#5 SIGSEGV of 20 Nov 04:49](#5-sigsegv-of-20-nov-0449)
  - [Layout](#layout)
  - [Suggested order](#suggested-order)
- [tuios: hover help (newhelp)](#tuios-hover-help-newhelp)
  - [T1 Hover help explains the dock and the desktop](#t1-hover-help-explains-the-dock-and-the-desktop)
  - [T2 Hover help explains the rail and the panes](#t2-hover-help-explains-the-rail-and-the-panes)
  - [T3 Hover help stands aside for the leader menu](#t3-hover-help-stands-aside-for-the-leader-menu)
  - [T4 An opt-in ? control on the dock](#t4-an-opt-in--control-on-the-dock)
- [rak: irak feedback before submission](#rak-irak-feedback-before-submission)
  - [R1 \[RFE\] in irak add feedback before submission](#r1-rfe-in-irak-add-feedback-before-submission)
  - [R2 Terminal::LineEditor: an `&on-finish` callback, and a timeout on terminal queries](#r2-terminallineeditor-an-on-finish-callback-and-a-timeout-on-terminal-queries)
- [rak: atuin history and search in irak](#rak-atuin-history-and-search-in-irak)
  - [A1 Terminal::LineEditor: stop the input parser without blocking in read](#a1-terminallineeditor-stop-the-input-parser-without-blocking-in-read)
- [rakudo: the tentative parse of a failed parse](#rakudo-the-tentative-parse-of-a-failed-parse)
  - [P1 RakuAST grammar: keep the tentative parse of a failed parse](#p1-rakuast-grammar-keep-the-tentative-parse-of-a-failed-parse)
- [oh-my-pi: OSC 133 marks](#oh-my-pi-osc-133-marks)
  - [O1 The OSC 133 marks on a user message leave the command empty](#o1-the-osc-133-marks-on-a-user-message-leave-the-command-empty)
  - [O2 Put the user message between the OSC 133 B and C marks](#o2-put-the-user-message-between-the-osc-133-b-and-c-marks)
  - [O3 Relay browser tests fail wherever Chromium can launch](#o3-relay-browser-tests-fail-wherever-chromium-can-launch)
- [mutsu: `.new` and native-typed attributes](#mutsu-new-and-native-typed-attributes)
  - [M1 Issue: `.new` stores a wrongly typed value in a native-typed attribute](#m1-issue-new-stores-a-wrongly-typed-value-in-a-native-typed-attribute)
  - [M2 fix: .new unboxes into native-typed attributes](#m2-fix-new-unboxes-into-native-typed-attributes)

# MoarVM crash investigation: issues and PRs

Status as of 2026-11-24 (checked on GitHub). #1 and #3 are merged, and Rakudo main carries both; #4 is filed; #2 is ready to submit. Each body links back here and to rak.

**Claude session:** `c931c668-6e04-4d17-8ea8-8a92fadb9e27`. Resume it with `cd ~/git/cognominal---moarvm && claude --resume c931c668-6e04-4d17-8ea8-8a92fadb9e27`; transcript in `~/.claude/projects/-home-cog-git-cognominal---moarvm/c931c668-6e04-4d17-8ea8-8a92fadb9e27.jsonl`.

**Trigger:** MoarVM kept crashing on this machine while I worked on rak, and one run took down my whole terminal session. I asked Claude to investigate the core dumps (4 × SIGABRT, 2 × SIGBUS, 1 × SIGSEGV) and the out-of-memory kill, reproduce each with a minimal program, and fix them against the upstream repos. Each cause sat in a different layer, so the fixes span MoarVM, NQP, roast and Rakudo.

Status values: **WIP** (work in progress) · **tested** (fix written and verified locally) · **unsubmitted** · **submitted** · **accepted** · **open** (no fix yet)

## Overview

| # | Repo | Kind | Fixes | Status | Needs |
|---|---|---|---|---|---|
| 1 | MoarVM | [PR](https://github.com/MoarVM/MoarVM/pull/2087) | 4 × SIGABRT | merged | — |
| 2 | roast | PR | test for #1 | tested | submit |
| 3 | NQP | [PR](https://github.com/Raku/nqp/pull/882) | 2 × SIGBUS, SIGSEGV | merged | — |
| 4 | Rakudo | [issue](https://github.com/rakudo/rakudo/issues/6951) | OOM | filed | — |
| 5 | — | crash | SIGSEGV | diagnosed | #3 merged |

#1, #3 and #4 are submitted. Details per repo below.

---

## MoarVM

### #1 Close a bound stdin through libuv, not behind its back

- **Status:** submitted 2026-11-21 as [MoarVM/MoarVM#2087](https://github.com/MoarVM/MoarVM/pull/2087). lizmat commented "Thanks!" on 2026-11-21 and **approved** it on 2026-11-23 at 19:36, without comment. **Merged** by lizmat on 2026-11-24 at 13:01 UTC (merge commit fbae51aca, `2026.11-21-gfbae51aca`), no further comment. Within minutes lizmat bumped it down the chain: NQP 5fbb82e9ab "Bump MoarVM for bound stdin close fix, cognominal++" (13:03, MOAR_REVISION 2026.11-21-gfbae51aca), then Rakudo 8e36510f59 "Bump NQP for bound stdin close fix, cognominal++" (13:18, NQP_REVISION 2026.11-12-g5fbb82e9a). Not yet in a Rakudo release. On 2026-11-24 the `rak` branch (cognominal/rak) merged Rakudo main 8e36510f59 (merge commit c4fa682132, pushed), so it now runs MoarVM 2026.11-21-gfbae51aca and NQP 2026.11-12-g5fbb82e9a with this fix. `make rak-test` passes; `make test` fails 17 files, all of which failed before the merge (44 earlier failures now pass). Installing the new MoarVM while a rak process was running hit ETXTBSY on `install/bin/moar`, and `make install` overwrote `libmoar.so` in place: the same class of problem as #3, in MoarVM's install step. Not reported upstream yet. Rechecked 2026-11-25: no new activity since the merge.
- **Branch:** `fix-bind-stdin-close` in `~/git/cognominal---moarvm`, 1 commit (94401a2a9) on `upstream/main` 5249be7aa (MoarVM/MoarVM), pushed to `cognominal/MoarVM-hamt`
- **Patch:** [`moarvm/0001-Close-a-bound-stdin-through-libuv-not-behind-its-bac.patch`](moarvm/0001-Close-a-bound-stdin-through-libuv-not-behind-its-bac.patch)
- **PR body:** [`moarvm/pr-fix-bind-stdin-close.md`](moarvm/pr-fix-bind-stdin-close.md)
- **Depends on:** nothing
- **Needed by:** #2 (roast test)
- **What:** `src/io/procops.c`. When a process whose stdin was bound to another process's stdout exits, MoarVM called `close()` on a descriptor still owned by the producer's `uv_pipe_t`. A later read made libuv `abort()` in `uv__epoll_ctl_flush`. The fix closes it through `uv_close` on the owning handle, and falls back to `close()` only when no handle owns it.
- **Tested:**
  - repro aborts 3/3 before, exits normally 3/3 after
  - roast test #2: fails on Rakudo Star 2026.08, passes 5/5 with the fix
  - rakudo#3057 fd-leak check unchanged
  - roast `S17-procasync/*`, `S32-io/pipe.t`, `S29-os/system.t`: same results before and after
- **Next:** submit #2 (roast); optionally bump the `rak` branch's NQP to 2026.11-12-g5fbb82e9a to pick up the fix.

## NQP

### #3 Write bytecode files to a temporary file and rename it into place

- **Status:** submitted 2026-11-21 as [Raku/nqp#882](https://github.com/Raku/nqp/pull/882). **Approved** by lizmat on 2026-11-21, approved again by lizmat on 2026-11-23 (same commit 5b8779a). At 17:59 the same day lizmat pushed a second commit to the PR branch, 1578b1590 "Change temporary file naming to use current time": the temp name becomes `$filename.tmp-` ~ `nqp::time()` instead of `nqp::getpid()`, "to avoid issues with maybe in the future having two threads writing bytecode files at the same time". Mergeable, not merged yet (checked 2026-11-23). Later on 2026-11-23 lizmat answered cognominal's off-topic comment (and noted MoarVM already stores ASCII strings at 1 byte/codepoint); cognominal replied off topic again, then asked whether the failing JS/JVM tests still matter. CI on the PR: all MoarVM jobs (Lin/Mac/Win, plain and reloc) pass; the three JVM jobs (Lin, Mac, Win) fail. Not yet checked whether JVM also fails on nqp main. cognominal's local branch is now one commit behind `cognominal/nqp`. cognominal is a Raku org member, so may be able to merge it directly. **Merged** by lizmat on 2026-11-23 22:45 UTC (merge commit 69b1eaf), with the comment "Thanks for the PR, it was well appreciated." The JVM failures were not addressed before merging. After the merge coke asked whether the "random" temp file name is a concern; lizmat answered that it is the same filename plus a random extension, in the target directory, so no cross-filesystem issue. Checked again 2026-11-24: nothing new on the PR since then (10 comments, 2 approvals); coke has not replied to lizmat. #5 should now be fixed too, once a Rakudo build picks up this NQP. Rakudo main picked it up in 66a03eea15 "Bomp NQP for bytecode writing fix, cognominal++" (NQP_REVISION 2026.11-7-g69b1eafe0). On 2026-11-24 the `rak` branch (cognominal/rak) bumped NQP_REVISION from 2026.08-25-gf681164c5 to 2026.11-7-g69b1eafe0 (commit 9f266f40f5, pushed), with Rakudo's Unicode 18.0 test data cherry-picked (21607b372f, e1058f0baa). `make rak-test` passes. `make test` fails on exactly the same 61 files as a baseline build with the old NQP: the rak branch's own failures, none caused by the bump.
- **Discussion:** the rest of the thread is off topic: lizmat offered the name "srak" (srak.rocks) for a Raku shell, and pointed out that [`App::Rak`](https://raku.land/zef:lizmat/App::Rak) already installs a `rak` executable, a name clash for the rak project (R1). cognominal replied on 2026-11-21 with off-topic political remarks and a plan to port Rust's `regex` crate to MoarVM for UTF-8. On 2026-11-23 at 19:26 lizmat answered: she knowingly supports Ukraine, asks for a URL about the vrurg remark, notes MoarVM already handles UTF-8 (NFG), stores ASCII strings at 1 byte per codepoint and short strings inline in the header, and that Larry Wall left after 6.d (2018) while Jonathan Worthington is on indefinite hiatus. Nothing in it bears on the PR.
- **Branch:** `atomic-mbc-write` in `~/git/cognominal---nqp`, 1 commit (5b8779a8f) on `upstream/main` 5397dd7da (Raku/nqp), pushed to `cognominal/nqp`
- **Patch:** [`nqp/0001-Write-bytecode-files-to-a-temporary-file-and-rename-.patch`](nqp/0001-Write-bytecode-files-to-a-temporary-file-and-rename-.patch)
- **PR body:** [`nqp/pr-atomic-mbc-write.md`](nqp/pr-atomic-mbc-write.md)
- **Depends on:** nothing
- **What:** `src/vm/moar/QAST/QASTCompilerMAST.nqp`, `assemble_to_file`. Rebuilding truncated `.moarvm` files that running processes had memory-mapped, which caused SIGBUS. The writer now writes `$filename.tmp-$pid` (`.tmp-<nqp::time>` after lizmat's follow-up commit) and renames it over the target.
- **Tested:**
  - recompiling gives the output a new inode, leaves no temp file, and the output runs
  - NQP `make test`: 150 files, 13746 tests, all pass
- **Reproduced:** recompiling a `.moarvm` file while a process is blocked in one of its subs makes that process fail when it resumes, 3/3 per variant (wrong-type and string-heap errors). With the patched NQP doing the recompile: 3/3 normal exit.
- **Not tested:** the SIGBUS itself (needs the file to shrink under a mapped page; the diagnosis rests on the two core dumps' fault offsets); Windows `rename` over an existing file.
- **Next:** wait for the merge.

## roast

### #2 Test tapping a stdout after the process bound to it exited

- **Status:** tested, unsubmitted
- **Branch:** `bind-stdin-tap-after-exit` in `~/git/cognominal---roast`, 1 commit (1e6f0c19e) on `upstream/master` 7639d08 (Raku/roast)
- **Patch:** [`roast/0001-Test-tapping-a-stdout-after-the-process-bound-to-it-.patch`](roast/0001-Test-tapping-a-stdout-after-the-process-bound-to-it-.patch)
- **PR body:** [`roast/pr-bind-stdin-tap-after-exit.md`](roast/pr-bind-stdin-tap-after-exit.md)
- **Depends on:** #1, merged 2026-11-24 and in Rakudo main since 8e36510f59; not in a release yet. On older Rakudos the test fails, as it does on Rakudo Star 2026.08.
- **What:** adds test 18 to `S17-procasync/bind-handles.t`. It runs in a subprocess, so an abort fails one test instead of killing the file.
- **To submit:** push the branch to your roast fork, open the PR against `Raku/roast` `master` with `roast/pr-bind-stdin-tap-after-exit.md`, which references MoarVM/MoarVM#2087. #1 is merged, so it can go now; check the test passes on a Rakudo main build first.

## Rakudo

### #4 Issue: closing a Proc's `.out` early buffers the rest of the output without limit

- **Status:** filed 2026-11-21 as [rakudo/rakudo#6951](https://github.com/rakudo/rakudo/issues/6951). Still open, no comment or assignee (checked 2026-11-29). On 2026-11-29 lizmat triaged it with the labels IO, ASYNC, needs research and infinite hang. No PR: the fix needs a design decision first.
- **Draft:** [`rakudo/issue-proc-out-close-oom.md`](rakudo/issue-proc-out-close-oom.md)
- **Depends on:** nothing to file it. The likely fix (close the read end so the producer gets SIGPIPE) would need a new MoarVM operation to close one output pipe of a running process: a follow-up MoarVM PR that doesn't exist yet.
- **What:** `run 'yes', :out` then `.out.close` never returns and memory grows until the OOM killer steps in. Output piles up in MoarVM's read queue (Rakudo grants unlimited read permits) and in `Proc`'s `Channel`.
- **Tested:**
  - peak memory measured on Rakudo Star 2026.08: 0.8 GB for 300 MB of discarded output, 1.4 GB for 1 GB
  - an attempted Rakudo-only fix (discard output after close) only slowed the growth, so it was dropped
  - the workaround in the draft (kill the process instead of closing `.out`) was run: one line printed, returns, 166 MB peak
- **Checked:** the "about 45 GB" figure matches the systemd-oomd log of 20 Nov 16:49: 15.7 GB RAM plus 29.5 GB swap in use, machine-wide.
- **Next:** follow the discussion on #6951; if option B is chosen, it needs a MoarVM PR for an op that closes one output pipe of a running process.

## Not attributed to a repo

### #5 SIGSEGV of 20 Nov 04:49

- **Status:** diagnosed, most likely the same cause as #3 ([Raku/nqp#882](https://github.com/Raku/nqp/pull/882)). No separate fix. Rakudo main has the fix since 66a03eea15, and the `rak` branch since 9f266f40f5 (2026-11-24).
- **What crashed:** a Rakudo REPL (`rak/install/bin/moar`, no script argument) on the main thread, inside `READ`, called from `IO::Handle.get` → `get-line-slow-path` → `repl-read`: it was waiting for the next line of input.
- **Proven from the core:**
  - a dispatch op loaded a null inline-cache entry and called through it (`call *(%rbx)`, rbx = 0)
  - the interpreter's `cur_op` lies inside `READ`'s bytecode, but its `bytecode_start` points elsewhere, and `cur_op` sits 290 bytes into a 296-byte frame where no dispatch op fits, so the frame metadata and the bytes being run disagree
  - some frames have names that exist in no current Rakudo source, such as `<Argument 'count' should be greater than zero>`: names read from the wrong place in the string heap
  - every `blib/*.moarvm` file the process had mapped is marked `(deleted)` or was rewritten after the process started
- **Inferred:** the REPL sat idle at its prompt while Rakudo was rebuilt in place under it. When input arrived, it resumed on the rebuilt bytes with the old metadata. A reproduction of this pattern (see #3) gives the same kind of corruption: frames running foreign bytecode and garbled string-heap lookups. It didn't produce a SIGSEGV in a few tries, so the link is strong but not demonstrated end to end.
- **To avoid it now:** quit running REPLs and programs before rebuilding Rakudo, or install to a separate prefix. #3 removes the cause.

---

## Layout

One folder per upstream repo. Each holds the `git format-patch` files of its PRs and the PR or issue bodies to paste.

| Folder | Upstream | Items | Session |
|---|---|---|---|
| [`moarvm/`](moarvm/) | MoarVM/MoarVM | #1 | `c931c668` |
| [`nqp/`](nqp/) | Raku/nqp | #3 | `c931c668` |
| [`roast/`](roast/) | Raku/roast | #2 | `c931c668` |
| [`rakudo/`](rakudo/) | rakudo/rakudo | #4 | `c931c668` |
| [`tuios/`](tuios/) | Gaurav-Gosain/tuios | T1–T4 | `25d34f6d` |
| [`rak/`](rak/) | cognominal/rak | R1 | `c931c668` |
| [`terminal-lineeditor/`](terminal-lineeditor/) | japhb/Terminal-LineEditor | R2, A1 | `7c865896`, `9ae20bec` |
| [`oh-my-pi/`](oh-my-pi/) | can1357/oh-my-pi | O1–O3 | `40df6d54`, `955da6aa`, `3dfd2fbb` |

Sessions are local Claude Code sessions (no web link). The full IDs and resume commands are at the top of each series.

## Suggested order

1. ~~Submit #1 (MoarVM) and #3 (NQP)~~ done: MoarVM#2087, nqp#882.
2. ~~File #4 (Rakudo issue)~~ done: rakudo#6951.
3. Submit #2 (roast): #1 merged 2026-11-24, so it is ready.
4. Update the status column here as each one is submitted and accepted.

---

# tuios: hover help (newhelp)

Status as of 2026-12-19. **Accepted: all four landed on main, with your authorship.** On 2026-12-19 Gaurav [closed the stack](https://github.com/Gaurav-Gosain/tuios/pull/2448#issuecomment-7863202820) after landing it himself: a1e556b42 (T1), 57c96b3cd (T2), 1ac4cd63e (T3), 5e8d869ec (T4). GitHub shows the PRs as closed, not merged, because he rebased and committed them on main; our 2026-11-28 rebase (T1 143388466 … T4 ada55101d) was never force-pushed and [`tuios/note-2448-rebased-2.md`](tuios/note-2448-rebased-2.md) was never posted, and neither is needed now. He changed three things on the way: 7b180eede splits the semicolon help strings, 083ffe28c drops the inline comments (a new repo rule, enforced by a test), and b8e019bf2 gives hover help **no default key**, since built-in prefix+h took the key from users who had bound it; the action can be bound by name, is in the palette, and the dock `?` control turns it on. Manual test config: [`tuios/manual-test.toml`](tuios/manual-test.toml). Earlier: Gaurav reviewed the whole stack on #2448 and asked for three fixes (see T4 below); he will land the four together once they are in. All three are fixed and tested. The review was answered in [a comment on #2448](https://github.com/Gaurav-Gosain/tuios/pull/2448#issuecomment-7174953557). The stack was then rebased onto main 3fd531be4 (T1 a28c8d4d2, T2 4731e93d5, T3 b13e1f2cf, T4 2e8171ba9) and the ceiling commit dropped, since main now has room for the stack. It was retested, force-pushed to [cognominal/tuios](https://github.com/cognominal/tuios), and the four PRs were marked ready for review, with [a note on #2448](https://github.com/Gaurav-Gosain/tuios/pull/2448#issuecomment-7175431671): [#2445](https://github.com/Gaurav-Gosain/tuios/pull/2445), [#2446](https://github.com/Gaurav-Gosain/tuios/pull/2446), [#2447](https://github.com/Gaurav-Gosain/tuios/pull/2447), [#2448](https://github.com/Gaurav-Gosain/tuios/pull/2448). Each targets `main`, so T2–T4 also show the commits of the PRs under them. The patches here are regenerated from the rebased stack.

**Trigger:** my own feature work on tuios: bringing Gaurav-Gosain/tuios#1859 (help mode) up to date.

A stacked series that redoes Gaurav-Gosain/tuios#1859 (help mode) on current main, as **hover help**: Ctrl+b h toggles a borderless explainer next to the thing it explains. No localisation. Worktree: `~/.local/share/tuios/worktrees/Gaurav-Gosain---tuios/newhelp`. Branches `feat/newhelp-N-<topic>`, each on the one before. Files are in [`tuios/`](tuios/).

**Claude session:** `25d34f6d-d9d7-4dfb-bf4a-f84f83552d81`. Resume it with `cd ~/git/Gaurav-Gosain---tuios && claude --resume 25d34f6d-d9d7-4dfb-bf4a-f84f83552d81`; transcript in `~/.claude/projects/-home-cog-git-Gaurav-Gosain---tuios/25d34f6d-d9d7-4dfb-bf4a-f84f83552d81.jsonl`. The review fixes come from `90a8f840-ce9a-48f8-8058-e53867313d6d`: `cd ~/.local/share/tuios/worktrees/Gaurav-Gosain---tuios/newhelp && claude --resume 90a8f840-ce9a-48f8-8058-e53867313d6d`; transcript in `~/.claude/projects/-home-cog--local-share-tuios-worktrees-Gaurav-Gosain---tuios-newhelp/90a8f840-ce9a-48f8-8058-e53867313d6d.jsonl`.

| # | What | PR | Needs |
|---|---|---|---|
| T1 | engine, dock, desktop | #2445 | main |
| T2 | rail and panes | #2446 | T1 |
| T3 | aside for leader menu | #2447 | T2 |
| T4 | `?` control on the dock | #2448 | T3 |

All four are accepted (landed on main 2026-12-19). After the rebase the stack fits under the 50,000,000-byte ceiling, so T1 no longer raises it (that was your decision of 2026-11-20). Branches are `feat/newhelp-N-<topic>`.

### T1 Hover help explains the dock and the desktop

- **Status:** **accepted** 2026-12-19, landed on main as a1e556b42 and the PR closed ([comment](https://github.com/Gaurav-Gosain/tuios/pull/2445#issuecomment-7863203417)); earlier: submitted as a draft, [Gaurav-Gosain/tuios#2445](https://github.com/Gaurav-Gosain/tuios/pull/2445) (2026-11-24), branch `feat/newhelp-1-engine` pushed to `cognominal/tuios`; rebased and force-pushed 2026-11-25, marked ready for review the same day
- **Activity:** 2026-11-24, I commented that the four PRs are drafts so people can look at them before they go stale, and that they are smaller than my earlier attempt (#1859) to fit Gaurav's directives. No review yet. Only the GitGuardian check runs on T1–T4; it passes.
- **Commit:** 143388466 on origin/main b89f70f10 (rebased 2026-11-28, local only until pushed; before: a28c8d4d2 on 3fd531be4, rebased 2026-11-25; before: the ceiling commit 7d91c76e4, then a49e8b84f, on 4c12ece99)
- **Patch:** [`tuios/0001-feat-hover-help-explains-the-dock-and-the-desktop.patch`](tuios/0001-feat-hover-help-explains-the-dock-and-the-desktop.patch)
- **PR body:** [`tuios/pr1-engine.md`](tuios/pr1-engine.md)
- **Tested:**
  - 8 e2e tests in `e2e/tui/hover_help_test.go`: pass on the real and sim backends, and all 8 fail on main
  - 2026-11-25, review fixes 1 and 2:
    - `TestHoverHelpExplainsEachMeter` (new) fails with the old meter widths
    - the help keys moved from the shifted arrows to ctrl+alt with the arrows and the page keys
    - new unit tests `TestHoverHelpShadowsNoDefaultBinding` and `TestDefaultHelpKeysAreBoundInNoOtherTable` each found 14 clashes with the old keys, and pass with the new ones
  - `just check --changed` green
  - the unit tests of config, input, app and cmd/tuios pass
  - `TestIdleCostStaysLow` passes
  - size against main 3fd531be4: +102,400 B on linux/amd64, +107,008 B on windows/amd64 (49,955,840 B, 44,160 B under the 50,000,000 B ceiling)
- **Next:** nothing; landed.

### T2 Hover help explains the rail and the panes

- **Status:** **accepted** 2026-12-19, landed on main as 57c96b3cd and the PR closed ([comment](https://github.com/Gaurav-Gosain/tuios/pull/2446#issuecomment-7863204035)); earlier: submitted as a draft, [Gaurav-Gosain/tuios#2446](https://github.com/Gaurav-Gosain/tuios/pull/2446) (2026-11-24), branch `feat/newhelp-2-rail-panes` pushed to `cognominal/tuios`; rebased and force-pushed 2026-11-25, marked ready for review the same day
- **Commit:** 1e3c870ff on T1 143388466 (before: 4731e93d5)
- **Patch:** [`tuios/0002-feat-hover-help-explains-the-rail-and-the-panes.patch`](tuios/0002-feat-hover-help-explains-the-rail-and-the-panes.patch)
- **PR body:** [`tuios/pr2-rail-panes.md`](tuios/pr2-rail-panes.md)
- **Tested:**
  - 11 hover help e2e tests pass on the real and sim backends
  - 2026-11-25, review fix 3: where parts overlap, the pointer picks the highest layer first. `TestHoverHelpExplainsThePaneOnTop` (new) fails without it, showing the pane hidden under a popup
  - the 2 new tests fail on a T1 build
  - `just check --changed` green
  - the unit tests pass
  - `TestIdleCostStaysLow` passes
  - size against T1: +32,768 B on linux/amd64, +27,648 B on windows/amd64, 16,512 B under the ceiling
  - 2026-11-21: fixed after your manual test. A rail section's explainer covered the rest of the rail; it now goes beside the rail. The rail test checks it, and fails on the old build
- **Next:** nothing; landed.

### T3 Hover help stands aside for the leader menu

- **Status:** **accepted** 2026-12-19, landed on main as 1ac4cd63e and the PR closed ([comment](https://github.com/Gaurav-Gosain/tuios/pull/2447#issuecomment-7863204676)); earlier: submitted as a draft, [Gaurav-Gosain/tuios#2447](https://github.com/Gaurav-Gosain/tuios/pull/2447) (2026-11-24), branch `feat/newhelp-3-leader` pushed to `cognominal/tuios`; rebased and force-pushed 2026-11-25, marked ready for review the same day
- **Commit:** eb50cb44d on T2 1e3c870ff (before: b13e1f2cf)
- **Patch:** [`tuios/0003-feat-hover-help-stands-aside-for-the-leader-menu.patch`](tuios/0003-feat-hover-help-stands-aside-for-the-leader-menu.patch)
- **PR body:** [`tuios/pr3-leader.md`](tuios/pr3-leader.md)
- **Tested:**
  - 12 hover help e2e tests pass on the real and sim backends (rerun 2026-11-25 after the review fixes)
  - the new test fails on a T2 build, and on a build without the pointer freeze
  - `just check --changed` green
  - `TestIdleCostStaysLow` passes, renders=0
  - size: +0 B on all three targets
- **Next:** nothing; landed.

### T4 An opt-in ? control on the dock

- **Status:** **accepted** 2026-12-19, landed on main as 5e8d869ec and the PR closed; earlier: submitted as a draft, [Gaurav-Gosain/tuios#2448](https://github.com/Gaurav-Gosain/tuios/pull/2448) (2026-11-24), branch `feat/newhelp-4-dock-control` pushed to `cognominal/tuios`; changes requested 2026-11-25, fixed, rebased and force-pushed the same day, review answered, all four marked ready; approved 2026-11-28 pending a rebase onto new main
- **Activity:** 2026-11-25, Gaurav [reviewed the whole stack](https://github.com/Gaurav-Gosain/tuios/pull/2448#issuecomment-7160295455) here. He likes the direction and will land the four together once three things are fixed. He placed all three in T1's commit ee501bdbe, but the third is in T2's code:
  1. `internal/app/render_dock.go:556-562`: CPU and RAM hover hits are off by the 2-column `MarginRight` of `sysInfoStyle` (each part is measured with the margin, the joined segment carries it once). Measure the parts without the margin.
  2. `internal/config/help_actions.go:24-31` with `internal/input/handler.go:441-445`: the default help keys shadow tuios keys, since `hoverHelpKey` runs first. With hover help on, shift+up/down/pgup/pgdown stop scrolling in terminal mode, shift+left/right stop word moves in copy mode, and the rail's reorder keys likely go too. Skip the help keys in copy mode and rail focus, or pick unbound defaults; he would like the reachability test to check cross-section shadowing.
  3. `internal/app/hover_help.go:228-239`: `helpSmallestAt` ignores stacking order, so with floating panes a hidden smaller pane wins. Prefer the topmost pane (`WindowAt`, by `HitZ`), then the smallest part inside it.
- **Fixes (2026-11-25):**
  1. Fixed in T1, in `renderDockRightCells` (`internal/app/dock_components.go`, not `render_dock.go`): each readout is measured without the margin. `TestHoverHelpExplainsEachMeter` fails without the fix.
  2. Fixed in T1. The defaults are now ctrl+alt+arrows to walk, ctrl+alt+pgup/pgdown to scroll, and alt+shift+h, which no other table binds. Your choice of keys. `TestHoverHelpShadowsNoDefaultBinding` presses every section's defaults with hover help on. `TestDefaultHelpKeysAreBoundInNoOtherTable` checks the help defaults against every table, including the GUI client's. Each found 14 clashes on the old keys. `docs/KEYBINDINGS.md` warns that Ghostty on Linux keeps ctrl+alt+arrows.
  3. Fixed in T2. Each part has a layer: the desktop, then each pane at `HitZ`+1, then the dock and the rail. The pointer picks the highest layer, then the smallest part. `TestHoverHelpExplainsThePaneOnTop` fails without the fix.
  The negative controls are in `e2e/tui/NEGATIVE_CONTROLS.md`.
- **Commit:** ada55101d on T3 eb50cb44d (before: 2e8171ba9)
- **Patch:** [`tuios/0004-feat-an-opt-in-control-on-the-dock-for-hover-help.patch`](tuios/0004-feat-an-opt-in-control-on-the-dock-for-hover-help.patch)
- **PR body:** [`tuios/pr4-dock-control.md`](tuios/pr4-dock-control.md)
- **Tested:**
  - 13 hover help e2e tests pass on the real and sim backends (2026-11-25, after the fixes)
  - the new test fails on a T3 build
  - `just check --changed` green
  - the unit tests of config, app, input and cmd/tuios pass
  - `TestIdleCostStaysLow` passes
  - size at the head: 49,590,432 B linux/amd64, 49,986,048 B windows/amd64 (13,952 B under the 50,000,000 B ceiling; the fixes cost 512 B on Windows)
  - after the rebase onto 3fd531be4 (2026-11-25): the hover help e2e tests pass at each branch on the real and sim backends (8, 11, 12 and 13), the unit tests of app, input, config, cmd/tuios, lint and skills pass, and `just check --changed` and `just size` pass at the head
  - `just check --changed` at the head, 2026-11-25: green. lint first failed when `/tmp` hit its quota and passed on rerun
  - one `cmd/tuios` run failed with "unknown option: -X"; four reruns passed, cause not found
- **Reply to the review:** [`tuios/reply-2448-review.md`](tuios/reply-2448-review.md), [posted](https://github.com/Gaurav-Gosain/tuios/pull/2448#issuecomment-7174953557) 2026-11-25
- **Note on the rebase:** [`tuios/note-2448-rebased.md`](tuios/note-2448-rebased.md), [posted](https://github.com/Gaurav-Gosain/tuios/pull/2448#issuecomment-7175431671) 2026-11-25
- **Approval:** 2026-11-28, Gaurav [wrote](https://github.com/Gaurav-Gosain/tuios/pull/2448#issuecomment-7235618158) that all three fixes look right and that the shadowing test found real clashes. Once the four are rebased onto main he will land them together, and on the way in split the few help strings that use a semicolon into two sentences, to match the rest of the UI text. Main has since moved to b89f70f10 (2026-11-28), and GitHub reports all four PRs as conflicting.
- **Rebase (2026-11-28):** onto main b89f70f10 with `scripts/rebase.sh --update-refs origin/main`. Only T1 conflicted: main's new Files view and hover help touched the same lines in `internal/config/actions.go` (actions), `internal/config/registry.go` (`contextOnlyScope` gains `ScopeFiles` and `ScopeHelp`) and `internal/input/reachability_test.go` (sections `k.Files` and `k.Help`); both sides kept. The seven help strings with a semicolon were split into two sentences, through fixups in their own commits (five in T1, one in T2, one in T4).
- **Retested (2026-11-28):**
  - hover help e2e, real and sim: T1 8, T2 11, T3 12, T4 13, all pass
  - unit tests of `internal/config`, `internal/input`, `internal/app` pass, so the help keys clash with none of the Files view's
  - `just check --changed` green (`fix` reports one `SplitSeq` hint in `hover_help_test.go`, not a failure)
  - size at the head against main: linux/amd64 +135,168, darwin/arm64 +116,384, windows/amd64 +137,216; main's ceiling is now 60,000,000
  - builds need `GOTMPDIR=~/.cache/gotmp` on this machine: `/tmp` is a nearly full tmpfs and the linker fails with "disk quota exceeded"
- **Landed (2026-12-19):** Gaurav [closed the stack](https://github.com/Gaurav-Gosain/tuios/pull/2448#issuecomment-7863202820) with the four commits on main (a1e556b42, 57c96b3cd, 1ac4cd63e, 5e8d869ec) plus his follow-ups 7b180eede (semicolons), 083ffe28c (no inline comments) and b8e019bf2 (no default hover help key).
- **Next:** nothing; landed. The force-push and the second rebase note are moot. Optionally delete the `feat/newhelp-*` branches on cognominal/tuios and remove the `newhelp` worktree.

---

# rak: irak feedback before submission

**Trigger:** a feature request of mine for irak, the interactive rak: before running a submission, insert `my` before undeclared variables and color each word by what it denotes; a second Enter within a second runs it.

**Claude sessions:**

- R1 was filed from `c931c668-6e04-4d17-8ea8-8a92fadb9e27` (the MoarVM session, see above).
- R2 and the implementation of R1 come from `7c865896-317a-4fb4-8b4a-9676a664420e`. Resume it with `cd ~/.local/share/tuios/worktrees/cognominal---rak/irak-feedback && claude --resume 7c865896-317a-4fb4-8b4a-9676a664420e`; transcript in `~/.claude/projects/-home-cog--local-share-tuios-worktrees-cognominal---rak-irak-feedback/7c865896-317a-4fb4-8b4a-9676a664420e.jsonl`.

| # | Repo | Kind | Topic | Status |
|---|---|---|---|---|
| R1 | rak | [issue](https://github.com/cognominal/rak/issues/1) | irak feedback | WIP |
| R2 | LineEditor | [PR](https://github.com/japhb/Terminal-LineEditor/pull/15) | on-finish | submitted |

### R1 [RFE] in irak add feedback before submission

- **Status:** filed 2026-11-21 as [cognominal/rak#1](https://github.com/cognominal/rak/issues/1), label `enhancement`. The first issue of the repo: issues were enabled for it.
- **Body:** [`rak/issue-irak-feedback.md`](rak/issue-irak-feedback.md), also kept in the rak repo as `.scratch/irak/issues/01-feedback-before-submission.md` on branch `rak` (not committed yet).
- **Contents:** the proposed behavior (where `my` goes, typos left alone, the one-second window) and an implementation in three parts: analysis by compiling without running, an `&on-finish` hook to propose upstream to Terminal::LineEditor, and coloring through a subclass of its input field.
- **Open point:** compiling for the analysis runs `BEGIN` and `use` once more.
- **Work:** being implemented by Claude in the tuios session `cognominal-rak-irak-feedback`, branch `irak-feedback` from `rak`, worktree `~/.local/share/tuios/worktrees/cognominal---rak/irak-feedback`. It is built against the latest NQP `main` (5397dd7da) and the MoarVM it pins, newer than the NQP_REVISION of `rak`.
- **Status:** WIP. Pushed to branch [`irak-feedback`](https://github.com/cognominal/rak/tree/irak-feedback) of cognominal/rak: 6cd8eb21d8 (the feature), 01a1a6dc23 (tracks the Terminal::LineEditor patch) and b4e8f70a24 (variables and paths highlighted, the terminal cheat sheet).
- **Works:** the first Enter colors each word; a second Enter within a second runs the line; `NO_COLOR` turns the colors off. `my` goes before the first occurrence of an undeclared variable, wherever it compiles. Variables are italic and paths blue (redirection targets always, command arguments when they read as paths). The convention is in `PLANS/highlight.md`.
- **Cheat sheet:** `tools/rak-cheatsheet.raku` (`make rak-cheatsheet`) renders `PLANS/docs/CHEATSHEET.md` as `PLANS/docs/CHEATSHEET.ans` with irak's highlighting; read it with `less -R`. The cheat sheet and the three irak tutorials moved to `PLANS/docs/`.
- **Tests:** `t/02-rakudo/rak/022-irak-feedback.t` (42 tests), `023-cheatsheet.t` (5), `t/02-rakudo/repl.t` and `make rak-test` pass.
- **Does not work yet:** the insertion of `my` does not show up in the live REPL, although the analysis tests pass. The colors are lost as soon as the line is edited.
- **Comment:** posted 2026-11-21 as [issuecomment-7068783661](https://github.com/cognominal/rak/issues/1#issuecomment-7068783661); text in [`rak/comment-irak-feedback-wip.md`](rak/comment-irak-feedback-wip.md).
- **Depends on:** R2. Until it is merged, the rak build applies R2 as `tools/build/rak-line-editor-patches/Terminal-LineEditor-0.0.23.patch` to the pinned Terminal::LineEditor 0.0.23.
- **Next:** make the `my` insertion work in the live REPL, keep the colors while editing, then merge into `rak` and close R1.

### R2 Terminal::LineEditor: an `&on-finish` callback, and a timeout on terminal queries

- **Status:** submitted 2026-11-23 as [japhb/Terminal-LineEditor#15](https://github.com/japhb/Terminal-LineEditor/pull/15)
- **Branch:** `on-finish` in `~/git/japhb---Terminal-LineEditor`, 2 commits (371eff6, 2f97d14) on 97fa744 (release 0.0.23, still upstream `main`). Pushed to the fork [cognominal/Terminal-LineEditor](https://github.com/cognominal/Terminal-LineEditor/tree/on-finish) (remote `fork`).
- **Patches:** [`terminal-lineeditor/0001-Time-out-terminal-queries-in-read-input.patch`](terminal-lineeditor/0001-Time-out-terminal-queries-in-read-input.patch), [`terminal-lineeditor/0002-Add-an-on-finish-callback-to-read-input-and-prompt.patch`](terminal-lineeditor/0002-Add-an-on-finish-callback-to-read-input-and-prompt.patch)
- **PR body:** [`terminal-lineeditor/pr-on-finish.md`](terminal-lineeditor/pr-on-finish.md)
- **Depends on:** nothing
- **Needed by:** R1 (applied as a patch in the meantime)
- **What:** `lib/Terminal/LineEditor/RawTerminalInput.rakumod`.
  - `read-input` and `prompt` take `:&on-finish`, called with the buffer on Enter: `True` finishes, a string replaces the buffer and keeps editing, a false value keeps editing.
  - The cursor-position and screen-size queries are sent together and time out after `$.query-timeout` (1 s), falling back to column 1 and 80 columns. A terminal that never answered hung the prompt.
- **Tested:** the module's own tests pass; irak uses both changes (see R1).
- **Submitted:** as one PR with both commits. They are independent, so they can still be split if the maintainer asks.

---

# rak: atuin history and search in irak

**Trigger:** a request of mine to integrate [atuin](https://atuin.sh) with rak. irak now records each submission in atuin, and `Ctrl-R` runs `atuin search`. Handing the terminal to atuin exposed a Terminal::LineEditor bug: after leaving raw mode, its input thread steals the next key. The rak side is on branch `rak` of cognominal/rak (e986c9f2e7 and its parents), and is documented in `rak-plans/features/atuin.md`. The `atuin import irak` importer is on branch [`rak`](https://github.com/cognominal/atuin/tree/rak) of the fork cognominal/atuin. It is not proposed upstream.

**Claude session:** `9ae20bec-1f97-4585-9e2c-d2252a47882a`. Resume it with `cd ~/.local/share/tuios/worktrees/atuinsh---atuin/rak && claude --resume 9ae20bec-1f97-4585-9e2c-d2252a47882a`; transcript in `~/.claude/projects/-home-cog--local-share-tuios-worktrees-atuinsh---atuin-rak/9ae20bec-1f97-4585-9e2c-d2252a47882a.jsonl`.

| # | Repo | Kind | Topic | Status |
|---|---|---|---|---|
| A1 | LineEditor | PR | parser stop | tested |

### A1 Terminal::LineEditor: stop the input parser without blocking in read

- **Status:** tested, unsubmitted.
- **Branch:** `parser-stop` in `~/git/japhb---Terminal-LineEditor`, 1 commit (6476dc9) on 97fa744 (release 0.0.23, still upstream `main`). Pushed to the fork [cognominal/Terminal-LineEditor](https://github.com/cognominal/Terminal-LineEditor/tree/parser-stop) (remote `fork`).
- **Patch:** [`terminal-lineeditor/0001-Stop-the-input-parser-without-blocking-in-read.patch`](terminal-lineeditor/0001-Stop-the-input-parser-without-blocking-in-read.patch)
- **PR body:** [`terminal-lineeditor/pr-parser-stop.md`](terminal-lineeditor/pr-parser-stop.md)
- **Depends on:** nothing. It applies to 0.0.23 without R2, and rak applies it after R2 as patch 3/3 of `tools/build/rak-line-editor-patches/Terminal-LineEditor-0.0.23.patch`.
- **What:** `lib/Terminal/LineEditor/RawTerminalInput.rakumod`.
  - The parser waits with `poll(2)` in 50 ms slices and reads the descriptor with `read(2)`. It checks between slices whether it should stop.
  - Each `start-parser` starts a new generation, and older parsers stop.
  - `enter-raw-mode` drains output instead of flushing the terminal, so keys typed ahead are kept.
- **Tested:**
  - On 0.0.23 with only this commit, under `script(1)`: a child run after leaving raw mode gets `hello` instead of `ello`, and two prompts return `ab` and `xy`, typed later or ahead. Stock 0.0.23 hangs on the second prompt.
  - The module's tests pass.
  - In rak, all 14 irak tests pass, including `032-irak-atuin-search.t`, and `Ctrl-R` works with the real atuin.
- **Caveat:** stock 0.0.23 loses keys that arrive in the same chunk as a cursor-position answer. That quirk is not in this PR's scope, and a real terminal sends the answer and the keys separately.
- **Submit:** `gh pr create -R japhb/Terminal-LineEditor --head cognominal:parser-stop --title "Stop the input parser without blocking in read" --body-file terminal-lineeditor/pr-parser-stop.md`

---

# rakudo: the tentative parse of a failed parse

**Trigger:** in irak, the help palette (Alt-h) suggests the help section for the syntax under the cursor, from the cursor path. While a line is typed it rarely parses, and a failed parse gave no tree. I asked whether the unfinished parse tree could be kept and used, also for errors in the middle of the input. It can: at the error, the open rules are on the call stack. rak keeps them in `src/Rak/Grammar.nqp` (ADR 0013 on branch `rak`, commit 962492cc7d); P1 proposes the same hook upstream.

**Claude session:** `a3bd1783-74b6-4080-8710-232c3c6794c8`. Resume it with `cd ~/.local/share/tuios/worktrees/cognominal---rak/rak && claude --resume a3bd1783-74b6-4080-8710-232c3c6794c8`; transcript in `~/.claude/projects/-home-cog--local-share-tuios-worktrees-cognominal---rak-rak/a3bd1783-74b6-4080-8710-232c3c6794c8.jsonl`.

| # | Repo | Kind | Topic | Status |
|---|---|---|---|---|
| P1 | rakudo | PR | tentative parse | tested |

### P1 RakuAST grammar: keep the tentative parse of a failed parse

- **Status:** tested, unsubmitted.
- **Branch:** `tentative-parse` in `~/wt/cognominal---rak/tentative-parse` (a worktree of `~/git/cognominal---rak`; tuios session `cognominal---rak-tentative-parse`), 1 commit (4b88bd5364) on `upstream/main` 7373516532 (rakudo/rakudo). Not pushed anywhere yet.
- **Patch:** [`rakudo/0001-RakuAST-keep-the-tentative-parse-of-a-failed-parse.patch`](rakudo/0001-RakuAST-keep-the-tentative-parse-of-a-failed-parse.patch)
- **PR body:** [`rakudo/pr-tentative-parse.md`](rakudo/pr-tentative-parse.md)
- **What:** `src/Raku/Grammar.nqp` gains `keep-tentative-parse`, called from `typed-panic` and `typed-sorry`. When a caller binds `$*TENTATIVE-PARSE` to an empty hash, the first error leaves in it `pos` (the high-water mark) and `nodes`: the rules open on the call stack, outermost first, each with its name, start and finished children. It works for an error anywhere, not only at the end of the input. New test `t/02-rakudo/tentative-parse.t`.
- **Depends on:** nothing. rak carries the same method in `src/Rak/Grammar.nqp` meanwhile.
- **Tested:** the new test (9 tests) passes with and without `RAKUDO_RAKUAST=1`; upstream main now parses with `Raku::Grammar` by default. `make test` passes (601 files, 11193 tests). In rak, `make rak-test` passes, apart from the 4 known TODOs.
- **Limits:** it reads NQP internals (`$!cstack`, `$!name`, lexical `self`, EXPR's `@termstack`/`@opstack`); a rule whose `self` the optimizer lowered is missing from the nodes.
- **To submit:** push `tentative-parse` to a fork of rakudo/rakudo, open a PR against `main` with the body above.

---

# oh-my-pi: OSC 133 marks

**Trigger:** omp sends OSC 133, but the tuios scrollback browser (`<leader> s`) lists no command in an omp pane. Diagnosed in tuios, then filed upstream instead of working around it in tuios.

**Claude session:** `40df6d54-c106-447d-acd9-d8c333c2a809`. Resume it with `cd ~/.local/share/tuios/worktrees/Gaurav-Gosain---tuios/omp-osc133 && claude --resume 40df6d54-c106-447d-acd9-d8c333c2a809`; transcript in `~/.claude/projects/-home-cog--local-share-tuios-worktrees-Gaurav-Gosain---tuios-omp-osc133/40df6d54-c106-447d-acd9-d8c333c2a809.jsonl`.

| # | Repo | Kind | Topic | Status |
|---|---|---|---|---|
| O1 | oh-my-pi | [issue](https://github.com/can1357/oh-my-pi/issues/20123) | OSC 133 | accepted |
| O2 | oh-my-pi | PR | fixes O1 | superseded |
| O3 | oh-my-pi | issue | relay tests | drafted |

### O1 The OSC 133 marks on a user message leave the command empty

- **Status:** accepted: filed 2026-11-22 as [can1357/oh-my-pi#20123](https://github.com/can1357/oh-my-pi/issues/20123), closed as completed by `can1357` on 2026-11-27, fixed on `main` by `f2b6a85da7`
- **Body:** [`oh-my-pi/issue-osc133-empty-command.md`](oh-my-pi/issue-osc133-empty-command.md)
- **What:** `UserMessageComponent.render()` in `packages/tui/src/chat/user-message.ts` puts `133;A` at the start of the bubble and `133;B`, `C` and `D;0` together at the end of its last row. The message lands in the prompt span, and the command span (`B`..`C`) is empty. tuios's scrollback parser (`internal/scrollback/parser.go`, `parseWithMarkers`) skips a block with an empty command, so an omp pane lists none.
- **Proposed:** emit `B` right after `A`, keep `C` and `D` at the end of the same render, so the caret fix of #8030 holds. Optionally move `D` after the reply.
- **Checked:** a `script` recording of omp 19.1.0 with two prompts: 6 copies of each mark (repaints write them again), all with `B`, `C` and `D` adjacent. `main` places the marks the same way.
- **Related:** #8030 and #6115 (the caret bug), #17145 and #17307 (OSC 7501 side effects of the same marks).
- **Depends on:** nothing
- **Not done:** no workaround in tuios. tuios also drops a `working` OSC 7501 record on `133;A` (`internal/session/program_status.go`), as #17145 describes for Rex; omp now turns the marks off while a run is active.
- **Response:** on 2026-11-22 the maintainers' bot `roboomp` reproduced it on `main` and opened [can1357/oh-my-pi#20124](https://github.com/can1357/oh-my-pi/pull/20124), "fix(tui): placed user message in the osc 133 command span": `133;A` + `133;B` open the bubble, `133;C` + `133;D;0` close it, the same layout as O2. Moving `D` after the reply is left out.
- **Fate:** on 2026-11-27 `can1357` closed #20124 unmerged: the reactive TUI rewrite removed `user-message.ts`. They ported the fix onto the new painter in [`f2b6a85da7`](https://github.com/can1357/oh-my-pi/commit/f2b6a85da7) ("fix(tui): placed user prompts in the osc 133 command span"), on `main`, not yet released (latest v19.2.1, 2026-11-25). `A` + `B` open each prompt mark, `C` + `D;0` close it in the same write. The mark wraps only the prompt's first text row, written once when it enters scrollback (#20793), so a multi-line prompt lists by its first line. They thanked @cognominal for the report and pointer, then closed #20123.
- **Next:** once a release includes `f2b6a85da7`, check in a tuios pane that `<leader> s` lists omp prompts.

### O2 Put the user message between the OSC 133 B and C marks

- **Status:** superseded, never submitted. #20124 (the bot's version of the same fix) was closed unmerged on 2026-11-27 and the fix landed instead as `f2b6a85da7` on the new painter (see O1). The `feat/osc133` branch targets the removed `user-message.ts` and can be deleted.
- **Claude session:** `955da6aa-b5de-4b8a-8c6f-f479a2f0ffe7`. Resume it with `cd ~/.local/share/tuios/worktrees/can1357---oh-my-pi/feat-osc133 && claude --resume 955da6aa-b5de-4b8a-8c6f-f479a2f0ffe7`; transcript in `~/.claude/projects/-home-cog--local-share-tuios-worktrees-can1357---oh-my-pi-feat-osc133/955da6aa-b5de-4b8a-8c6f-f479a2f0ffe7.jsonl`.
- **Branch:** `feat/osc133` in `~/.local/share/tuios/worktrees/can1357---oh-my-pi/feat-osc133`, commit `da62163174`, on `main` at `e1a9f4b41d`. Pushed to my fork: https://github.com/cognominal/oh-my-pi/tree/feat/osc133 (remote `fork` in the worktree).
- **Patch:** [`oh-my-pi/0001-fix-tui-put-the-user-message-between-the-OSC-133-B-a.patch`](oh-my-pi/0001-fix-tui-put-the-user-message-between-the-OSC-133-B-a.patch)
- **PR body:** [`oh-my-pi/pr-feat-osc133.md`](oh-my-pi/pr-feat-osc133.md)
- **What:** `UserMessageComponent.render()` emits `133;A` + `133;B` before the bubble and `133;C` + `133;D;0` after it, so the message is the command span. Fixes O1 (#20123).
- **Tested:** tuios's `ParseBlocks` through a `go test -overlay` test (old layout 0 blocks, new 1 block with the message); live in a tuios 0.13.2 pane, where `capture-pane --commands` splits at each prompt and `<leader> s` lists them; the OSC 133 tests in `coding-agent` and `tui` pass. `bun check` passes, Rust half included (rustup installed 2026-11-22). `bun run test:rs`: 7341 of 7366; 17 `omp-vcs` failures come from my `diff.mnemonicprefix` (pass with `GIT_CONFIG_GLOBAL=/dev/null`), 8 `omp-shell` ones from this machine's zsh, glibc and curses. No Rust changed. Full `bun run test` on 2026-11-22: 238 of 248 chunks pass; the 10 failing files fail on the base commit too (desktop, relay browser, `mise` network, `cargo`, and an order-flaky `memory-tools.test.ts`).
- **Not tested:** Ghostty's click-to-move with the message cells now marked as input.
- **Depends on:** nothing. Fixes O1.
- **Submit:** `gh repo fork can1357/oh-my-pi --remote=false`, push `feat/osc133` to the fork, and `gh pr create -R can1357/oh-my-pi --head cognominal:feat/osc133 --title "fix(tui): put the user message between the OSC 133 B and C marks" --body-file oh-my-pi/pr-feat-osc133.md` (drop the title line from the body first). After creation, add the PR link and `by @cognominal` to the changelog entry, push, and tick the checklist.

### O3 Relay browser tests fail wherever Chromium can launch

- **Status:** drafted, not filed (no matching issue on GitHub, checked 2026-11-23).
- **Claude session:** `3dfd2fbb-d39f-4e92-9fc6-945b472cf896`. Resume it with `cd ~/git/cognominal---pr-drafts && claude --resume 3dfd2fbb-d39f-4e92-9fc6-945b472cf896`; transcript in `~/.claude/projects/-home-cog-git-cognominal---pr-drafts/3dfd2fbb-d39f-4e92-9fc6-945b472cf896.jsonl`.
- **Trigger:** the full `bun run test` run for O2.
- **Body:** [`oh-my-pi/issue-browser-relay-tests.md`](oh-my-pi/issue-browser-relay-tests.md)
- **What:** on `main` (`e1a9f4b41d`) with system Chromium 157, `browser-relay-tab-isolation.test.ts` fails 12 of 13 because it opens the extension's `options.html`, deleted in `f2b60070e0` (2026-11-20). `browser-background-input.test.ts` fails 3 of 4 with `no-extension`; cause guessed, not confirmed. CI stays green, presumably because its runners skip both files (`skipIf(!CHROMIUM_AVAILABLE)`).
- **Checked:** rebuilt the extension with `bun run gen:relay-extension`: no change. The extension ID Chromium assigns matches `unpackedExtensionId`.
- **Depends on:** nothing. Not caused by O2: same failures on its base commit.
- **Submit:** `gh issue create -R can1357/oh-my-pi --title "Relay browser tests fail wherever Chromium can launch, since the native-host refactor" --body-file oh-my-pi/issue-browser-relay-tests.md` (drop the title line from the body first).

---

# mutsu: `.new` and native-typed attributes

**Trigger:** while adding rak's sigil attributes to mrak (rak on mutsu, `cognominal/mrak`), a probe showed that `class B { has int $.x }; B.new(x => "no").x` gives `"no"` in mutsu, where rakudo dies. Only construction skipped native unboxing; method stores, defaults, variables and parameters already checked it.

**Claude session:** `9c5b54fb-83e0-4bc3-b060-3210f95409a7`. Resume it with `cd ~/.local/share/tuios/worktrees/cognominal---mrak/mrak && claude --resume 9c5b54fb-83e0-4bc3-b060-3210f95409a7`; transcript in `~/.claude/projects/-home-cog--local-share-tuios-worktrees-cognominal---mrak-mrak/9c5b54fb-83e0-4bc3-b060-3210f95409a7.jsonl`.

| # | Repo | Kind | Topic | Status |
|---|---|---|---|---|
| M1 | mutsu | issue | native attrs | drafted |
| M2 | mutsu | PR | fixes M1 | tested |

### M1 Issue: `.new` stores a wrongly typed value in a native-typed attribute

- **Status:** drafted, unfiled.
- **Body:** [`mutsu/issue-native-attr-ctor-unbox.md`](mutsu/issue-native-attr-ctor-unbox.md)
- **What:** a named argument to `.new` lands unchecked in a native attribute: a `Str` in an `int`, 300 in an `int8`, `True`, a bigint, a type object or `Nil`. The issue has a rakudo/mutsu table, the root cause in `constructor_named_attrs.rs`, `constructor_assignment.rs` and `check_attr_store_type`, and two notes: the error-class difference left as is (`X::TypeCheck::Assignment` vs rakudo's `X::AdHoc`) and the unchecked `BUILD(:$!x)` binding, a separate bug.
- **Labels:** `todo:ticket`, `lane:core`.
- **Depends on:** nothing.
- **To submit:** file on tokuhirom/mutsu with the body above, then put its number into M2's `Closes #NNNN`.

### M2 fix: .new unboxes into native-typed attributes

- **Status:** tested, unsubmitted.
- **Branch:** `fix/native-int-attr-rejects-str` in `~/wt/cognominal---mrak/fix-native-int-attr-rejects-str` (a worktree of the mrak repo; tuios session `cognominal---mrak-fix-native-int-attr-rejects-str`), 1 commit (`3c206b83ab`) on `upstream/main` `4c4b6378dc` (tokuhirom/mutsu). Not pushed anywhere yet.
- **Patch:** [`mutsu/0001-fix-.new-unboxes-into-native-typed-attributes.patch`](mutsu/0001-fix-.new-unboxes-into-native-typed-attributes.patch)
- **PR body:** [`mutsu/pr-fix-native-int-attr-rejects-str.md`](mutsu/pr-fix-native-int-attr-rejects-str.md)
- **What:** both constructor paths pass a value meant for a native `$` attribute through `check_attr_store_type`, which now also refuses a type object or `Nil` with rakudo's `Cannot unbox a type object (Int) to int.` (new `native_types::native_unbox_target`). New test `t/oo/attribute/attribute-construction-unbox.t`, news entry `news/2026-12/native-attribute-construction-unbox.md`.
- **Depends on:** M1 (for the issue number in `Closes`).
- **Tested:** the new test (13) passes on mutsu and rakudo. `scripts/dev gate` (quick profile), focused on `t/oo/attribute` and the 21 whitelisted `S12-attributes`, `S12-construction` and `S02-types/native*` roast files: pass (`gate-20261201-042109-v03f`). A first run focused on the whole `S12-attributes` folder flagged `trusts.t`, which is not whitelisted (a listed non-goal) and fails tests 4-9 the same way without the fix.
- **To submit:** push the branch to a fork, open a PR against `main` with the body above, enable auto-merge (merge, not squash).
