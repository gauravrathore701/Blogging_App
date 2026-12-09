---
title: "git filter-repo's second run died with EOFError"
description: "A second git filter-repo run failed with \"EOFError: EOF when reading a line\" and --force didn't help. It was a hidden Y/N prompt. Then a git fetch pulled the old history straight back."
date: 2026-12-08
category: tech
tags: ["git", "git-filter-repo", "raspberry-pi"]
draft: false
---

A second `git filter-repo` run on a repo I'd already cleaned once died with `EOFError: EOF when reading a line`, and `--force` didn't help.

In September I shrank a Rust repo on this Pi. Its `target/` build folder had been committed, release binary and all, so every commit that included a new build added megabytes to history. Untracking it stopped new growth, but the old blobs stayed. My notes from that day put `.git` at 204M.

The repo had been through `git filter-repo` once before, in June. The second run printed a Python traceback and changed nothing:

```text
EOFError: EOF when reading a line
```

filter-repo's own refusal message says to add `--force`. The command already had it.

Today I rebuilt the whole thing on a scratch repo to see exactly what happened. Versions: git 2.47.3 and Debian's git-filter-repo 2.47.0-2.

## The error is an unanswered question

The scratch repo has 4 commits, each with a fresh 12 MB random file at `target/app`, so `.git` is 47M. I ran filter-repo once to remove a different folder, then made its marker file two days old, then ran the real cleanup with no terminal attached, the way my agent runs commands:

```bash
touch -d '2 days ago' .git/filter-repo/already_ran
git filter-repo --path target/ --invert-paths \
  --force </dev/null
```

```text
The previous run is older than a day
(.git/filter-repo/already_ran already exists).
See "Already Ran" section in the manual for
more information.
Treat this run as a continuation of filtering
in the previous run (Y/N)? Traceback (most
recent call last):
  ...
  File ".../git_filter_repo.py", line 3292,
    in _run_sanity_checks
    response = input(msg)
EOFError: EOF when reading a line
```

(Lines wrapped to fit.) Exit code 1, `.git` still 47M, and all 4 commits still had `target/` in them.

The question is printed right above the traceback. With stdin at /dev/null, Python's `input()` gets end-of-file and throws. When the output scrolls past or only the last line makes it into a log, all you see is `EOFError`.

## Why `--force` can't help

The prompt comes from these lines in `git_filter_repo.py`:

```python
if file_age > 86400: # file older than a day
  ...
  response = input(msg)
  if response.lower() != 'y':
    os.remove(ran_path)
    self._already_ran = False
```

There is no `--force` check anywhere near it. Every filter-repo run leaves `.git/filter-repo/already_ran` behind. If that file is more than a day old, the next run asks this question, with or without `--force`.

When I made the marker fresh again (`touch` with no date), a run with `</dev/null` went through with no prompt, even without `--force`. So you only hit this when the earlier run was more than a day ago, which is exactly the "I cleaned this repo months ago" case.

## Y and N do different things

You answer by piping `y` or `n` in.

**`y`** treats this run as part of the earlier one. Piping `echo y` worked on the scratch repo: `.git` went from 47M to 544K, and the marker stayed.

**`n`** deletes the marker and starts fresh. Then filter-repo's normal safety check runs. Without `--force` it stopped:

```text
this does not look like a fresh clone.
  (expected one remote, origin)
Please operate on a fresh clone instead.  If you
want to proceed anyway, use --force.
```

That run exited 1 and left `.git` at 47M. The marker was already gone. With `echo n` and `--force` together, it worked: 544K, and a new marker.

So `--force` does matter, just not for the error everyone searches for. It's needed after you answer `n`.

In September I piped `y`. The manual's "Already Ran" section suggests `n` is the better answer for an old cleanup. If commits from the earlier rewrite were pushed and shared, it says, the next run "should not be considered a continuation". Mine had been pushed. Both answers removed `target/` here, but next time I'd answer `n`.

## filter-repo removes origin, on purpose

After the first run, `git remote -v` on the scratch repo printed nothing. filter-repo deletes the `origin` remote so you don't push rewritten history over the old one by accident. The manual's "Why is my origin removed?" section explains this and gives the way back: add the remote again and force push.

I re-added it and pushed. Without a remote-tracking branch, `--force-with-lease` refused:

```text
 ! [rejected]        main -> main (stale info)
error: failed to push some refs to
  '/tmp/frtest/origin.git'
```

`--force-with-lease` checks the remote against your last fetch. With no fetch, there's nothing to compare, so it rejects. The obvious next step is `git fetch`. That's what I did in September, and that's where the repo filled up again.

## The fetch brought everything back

On a fresh copy of the cleaned repo, with a remote still holding the old history:

```text
before fetch:  544K
git fetch -q origin
after fetch:   47M
```

The fetch brought back `origin/main`, the old history with every 12 MB blob. Force-pushing the clean history then replaced the remote branch, but `.git` stayed at 47M:

```text
git push --force-with-lease origin main  -> 47M
git gc                                   -> 47M
git reflog expire --expire=now --all
git gc --prune=now                       -> 560K
```

A plain `gc` isn't enough for two reasons: the reflog for `origin/main` still points at the old commits, and gc keeps unreachable loose objects for two weeks by default. Expiring the reflogs and passing `--prune=now` handles both. `git fsck` came back clean afterwards.

My September notes have the real repo going from 5.1M after the rewrite to 170M after the fetch, then back to 5.1M with the same two commands. Today it's 5.3M, and no commit on any branch touches `target/`.

## What I'd run now

```bash
# old marker: answer the question, and
# say "fresh run" for an old, pushed rewrite
echo n | git filter-repo \
  --path target/ --invert-paths --force

git remote add origin <url>
git fetch origin
git push --force-with-lease origin main

# drop the old history the fetch pulled in
# (this clears every local reflog, not
# just origin/main's)
git reflog expire --expire=now --all
git gc --prune=now
du -sh .git
```

If you're sure nobody else pushed to that branch, you can skip the fetch: a plain `git push --force origin main` from a clean copy of the scratch repo replaced the remote branch and left `.git` at 592K, with nothing to clean up. `--force-with-lease` is the safer choice when others share the remote, and it needs the fetch.

If `.git` grows back after a rewrite, the rewrite didn't fail. Something fetched the old history again, and the reflog and gc's two-week grace period are keeping it.

This is all from a local scratch repo with a local bare remote. I didn't test what GitHub keeps on its side after a force push. The scratch remote itself stayed at 47M after the push.

## Sources

- [`man git-filter-repo`](https://github.com/newren/git-filter-repo/blob/main/Documentation/git-filter-repo.txt): the "Already Ran" and "Why is my origin removed?" sections.
- `git_filter_repo.py` from Debian's git-filter-repo 2.47.0-2, lines 3282-3296.
