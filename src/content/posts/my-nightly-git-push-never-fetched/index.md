---
title: "My daily git push never fetched, and hid why it failed"
description: "A cron job's push check read origin/develop, which only fetch or push moves. Separately, one project logged a bare \"push failed\" 49 runs in a row, and git's reason went to /dev/null."
date: 2026-12-09
category: tech
tags: ["git", "cron", "bash", "raspberry-pi"]
draft: false
---

My daily git sync job on this Pi logged the same line for one project on 49 runs, from 16 July to 2 September:

```
[08:00:26] <project>: ERROR — push failed
```

That was the whole message. It didn't say which branch, and it didn't give git's reason. I still don't know why that project failed, because the script threw the reason away. Its failures began on the run that first set up its repo, so the stale-ref bug below wasn't even involved. The same script had a quieter second bug, and this post is about both.

## The old loop trusted a ref it never refreshed

The job runs from cron at 08:00. For each project in its config it commits any changes, then pushes the configured branches. This is the push loop from the backup I took before fixing it (trimmed):

```bash
if git -C "$dir" rev-parse --verify \
     "refs/remotes/origin/$b" >/dev/null 2>&1 \
   && ! git -C "$dir" log "origin/$b..$b" \
        --oneline 2>/dev/null | grep -q .; then
  continue   # nothing new on this branch
fi

if git -C "$dir" push origin "$b" -q 2>/dev/null; then
  log "$name: pushed to origin/$b"
else
  log "$name: ERROR — push failed on $b"
fi
```

The first block is the "is there anything to push?" check. The second pushes and, on failure, logs one fixed line. The older version behind the logs from July to early September didn't even include the branch name, and it pushed to an HTTPS URL rather than to `origin`.

There is no `git fetch` or `git pull` anywhere in that script. That turns out to matter for both blocks.

## The check reads a ref only fetch or push moves

`origin/develop` in a local repo is a remote-tracking ref. It's the repo's memory of where the remote branch was, and it only changes when you fetch, or when one of your own pushes succeeds. It does not follow the real remote.

So `git log origin/develop..develop` doesn't answer "what does GitHub not have yet?". It answers "what's new since the last time this repo talked to GitHub?". If someone else updates the branch, for example by merging something on GitHub, the job doesn't see it.

I rebuilt that situation in a scratch folder (git 2.47.3): a bare repo as the remote, one clone as the Pi, and a second clone standing in for a merge on GitHub. The second clone pushes a commit, then the Pi makes its daily commit:

```
$ git log origin/develop..develop --oneline
b7ed14a nightly change
$ git rev-parse --short origin/develop
771f0ac
$ git -C ../remote.git rev-parse --short develop
5e8d468
```

The check says there's something to push, which is true. But the Pi thinks the remote is at `771f0ac`, and it's actually at `5e8d468`. The push can only fail.

## The rejection doesn't fix the stale ref

With the old push line, this is all the log got:

```
ERROR — push failed
```

A rejected push doesn't update `origin/develop` either. After the failure the Pi still had `771f0ac`, so the next morning the check found the same commit and the push failed in the same way. Nothing in the loop could ever get the job out of that state. Only a manual pull would, and the log gave no hint that a pull was needed.

## What /dev/null was hiding

Running the same push without `-q 2>/dev/null` shows what git had been saying all along (trimmed and wrapped to fit):

```
 ! [rejected]        develop -> develop (fetch first)
error: failed to push some refs to
  '/tmp/gsynctest/remote.git'
hint: Updates were rejected because the remote
hint: contains work that you do not have locally.
...
hint: 'git pull' before pushing again.
```

That's a full diagnosis with the fix included. `-q` alone would still have printed it, because quiet mode keeps errors. It was `2>/dev/null` that threw it away, since git writes both the error and the hint to stderr.

## The fix: fetch, commit, rebase, push

I added an optional sixth field to each config line:

```
name | path | account | origin_url | branches | pull
```

`pull` can be `rebase`, `ff-only` or empty. Empty keeps the old behaviour. For a project with a pull mode, the job now does this:

1. `git fetch origin`. If that fails, log it and skip the project.
2. Commit local changes.
3. If the branch is behind `origin/<branch>`, rebase onto it (or fast-forward, for `ff-only`).
4. Push.

The commit has to come before the rebase, because git won't rebase a dirty tree. In the sandbox:

```
$ git rebase origin/develop
error: cannot rebase: You have unstaged changes.
error: Please commit or stash them.
```

After committing, the same sandbox fetched, found it was 1 commit behind, rebased, and pushed `5e8d468..fcdfd88`.

A real conflict has to stop the job, not leave the repo half-rebased for the next run to trip over. So on a failed rebase the job runs `git rebase --abort` and reports it. In the sandbox, with both clones adding the same file:

```
CONFLICT (add/add): Merge conflict in c.txt
$ git rebase --abort
$ git status --short --branch
## develop...origin/develop [ahead 1, behind 1]
```

The repo goes back exactly as it was, and the log says `rebase conflict on develop, aborted`, so I know to pull by hand.

The push now keeps git's output and logs the first line that explains it (trimmed and wrapped to fit):

```bash
if push_err=$(git -C "$dir" push origin "$b" 2>&1)
then
  log "$name: pushed to origin/$b"
else
  reason=$(echo "$push_err" \
    | grep -iE 'rejected|denied|error:|fatal:' \
    | head -1)
  log "$name: ERROR — push failed on $b: ${reason:-unknown}"
fi
```

## The log now says why a push failed

The first `fetched origin` line is in the 1 October log. Since then, the job has logged `fetched origin` 185 times.

The failures now come with a reason. This blog's repo was still pushing `main` from the job in early October, with no pull mode (log lines wrapped):

```
push failed on main:  ! [rejected]
  main -> main (fetch first)
```

That came on 7 and 8 October, then `(non-fast-forward)` on 9 October. That repo didn't fetch until 10 October, so those three mornings were the stale-ref problem happening for real, not just in the sandbox. On 3 November another project logged:

```
push failed on develop: fatal: Could not read
  from remote repository.
```

Those need different fixes. The first means "pull first". The second means the job couldn't reach or authenticate to the remote at all. Before the change, both would have been the same reasonless `push failed on <branch>`.

## Most projects still never fetch

Only 3 of the 15 projects in the config have a pull mode. The other 12 still never fetch, so the stale check is still there for them. That's only safe while nothing else pushes to those branches. A project that starts getting commits from anywhere else needs a pull mode.

## Sources

- [`git push` documentation](https://git-scm.com/docs/git-push): "Note about fast-forwards".
- [`git rebase` documentation](https://git-scm.com/docs/git-rebase): `--abort`.
- My sync script, its 30 September backup, and its daily logs from June to December.
