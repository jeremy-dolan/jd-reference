# Git revision syntax & some personal notes

## Commit Selectors
> Single commit selection syntax and symbolic refs.

```sh
git rev-parse HEAD                # Resolve HEAD to the current commit ID.
git rev-parse @                   # @ is shorthand for HEAD.
git rev-parse HEAD^               # Resolve the first parent.
git rev-parse HEAD~2              # Walk first-parent ancestry twice.
git rev-parse HEAD^2              # Select second parent of a merge commit.
git rev-parse main                # Resolve branch ref to commit ID.
git rev-parse v1.2.0^{}           # Dereference annotated tag to underlying object.
git rev-parse "HEAD@{yesterday}"  # Resolve HEAD reflog entry by date expression.
git rev-parse @{u}                # Resolve current branch upstream.
git rev-parse @{push}             # Resolve push destination ref for current branch.
git rev-parse '@{-1}'             # Resolve the previous branch or commit you had checked out.
```

When merging a feature into `main` creates a merge commit, its first parent is the old tip of `main` and its second parent is the feature tip. `~` follows the same chain as `git log --first-parent main`, skipping the commits brought in through second parents. A fast-forward creates no merge commit, so feature commits on that chain count individually.

## Revision Ranges
> Compare sets of commits using dots, exclusions, and ancestry operators.

```sh
git log main..feature             # Show commits in feature not in main.
git log main..                    # Omitted endpoint defaults to HEAD (main..HEAD).
git log main...feature            # Show commits unique to either side.
git log --left-right main...HEAD  # Mark commits unique to main with `<` and HEAD with `>`.
git diff main..feature            # Compare the tip of main to the tip of feature.
git diff main...feature           # Compare the merge base of main and feature to the tip of feature.
git log HEAD ^origin/main         # Commits reachable from HEAD but not origin/main.
git log --ancestry-path A..B      # Show only commits on ancestry chain between two points.
git log --first-parent main       # Follow merge history on the mainline.
git log --oneline 'HEAD^-'        # If HEAD is a merge, show it and the commits it brought in.
```

With `git diff A...B`, the right-hand ref supplies the tip. Swap the arguments to compare the merge base to the other tip.

## Path and Object Selection
> Address blobs, trees, and paths inside specific revisions.

```sh
git show HEAD:README.md                  # Print file content from a revision.
git show feature:src/app.ts              # Read file content from another branch.
git ls-tree HEAD src/                    # List files in a tree path.
git cat-file -t HEAD^{tree}              # Inspect object type after rev resolution.
git cat-file -p HEAD^{tree}              # Display the entries in HEAD’s root tree.
git rev-parse --verify feature^{commit}  # Require object to resolve to a commit.
```

### :/ ambiguity (both commit-message search and repository root)

`:/` has two meanings depending on whether Git expects a revision or a path.
* Revision: `git rev-parse ':/fix login'` finds the youngest reachable commit whose message matches the regex fix login.
* Path: `git restore -SW :/` uses `:/` as a pathspec anchored at the repository root. With nothing after the slash, it selects the whole tree.

Commands like `git log` that can match both a revision and a path can reject an
ambiguous use: In a repo with a root file called needle *and* a commit message
containing needle, `git log ':/needle'` errors with `fatal: ambiguous argument
':/needle': both revision and filename`. Moving `--` from one side to the other
changes which meaning Git uses:

```sh
git log ':/needle' --  # Start at the most recent reachable commit whose message matches needle.
git log -- ':/needle'  # Show history for the root-level file needle.
```

## Special Selectors and Search
> Commit selectors using message, path, and regex helpers.

```sh
git rev-parse ":/fix login"             # Find youngest reachable commit with matching message text.
git log --all --grep="security fix"     # Find commits across all refs matching message text.
git log --follow -- path/to/file        # Continue file history across renames.
git log --topo-order --graph --oneline  # Display commit graph respecting topology.
git rev-list --parents -n 5 HEAD        # Include parent IDs in output.
```

## Other notes

### Reflog

A reflog is Git’s local record of where `HEAD` or a branch has pointed over
time. `HEAD`’s reflog records activity across branches, including switches,
commits, and resets. A branch’s reflog records updates to that branch’s tip.

For a given ref, `<ref>@{0}` is its latest recorded value and `<ref>@{1}` is
its previous value. Reflogs are per-branch, so if `main` moved from commit A to
commit B, `main@{1}` names A even after you make commits on another branch.

```sh
git reflog           # List recent updates to HEAD.
git reflog show main # List recent updates to main.
git show 'HEAD@{1}'  # Show the commit HEAD pointed to before its last update.
git show 'main@{1}'  # Show the commit main pointed to before its last update.
```

### Compare changes and stashes

```sh
git diff HEAD                    # Compare HEAD to the working tree (staged and unstaged changes).
git stash show -p 'stash@{0}'    # Show the patch recorded in the latest stash.
git diff 'stash@{0}'             # Compare the latest stash snapshot to the current working tree.
```

### reset: move the branch tip

Use `git reset <revision specifier>` to move the current branch tip to the target
commit. With a detached `HEAD`, it moves `HEAD` itself.

```sh
git reset --soft HEAD~1    # Move the tip only. Keep the index and working tree as they are.
git reset HEAD~1           # Default --mixed. Move tip, make index match new HEAD, keep worktree.
                           # effectively: move HEAD and "clear" the index
git reset --hard HEAD~1    # Move the tip and reset the index and tracked working files.
git reset --hard HEAD      # Discard staged and unstaged tracked changes without moving the tip.
```

`--hard` can also overwrite untracked files in the way. Commits removed from the branch can still be reachable from another ref. To recover a previous tip, find its hash with `git reflog` and give it a branch with `git branch rescue <hash>`.

### restore: make a file match a source

```sh
git restore foo.py                                    # Restore worktree copy from the index.
git restore --staged foo.py                           # Restore index from HEAD (worktree untouched)
                                                      # (effectively: "unstage" a file or path)
git restore --staged --worktree --source=main foo.py  # Restore both copies from main.
git restore -SW foo.py                                # Restore both copies from HEAD. (short form)
git restore -SW :/                                    # Restore index and all tracked work files from HEAD
```

### Switch branches

```sh
git switch -                  # Switch back to the previous branch.
git switch -c feature main    # Create feature at the tip of main and switch to it.
git switch --detach HEAD~2    # Inspect an older commit with HEAD detached.
```

### Reading older-style (ambiguous) Git commands

`git checkout` can take a branch or commit to change what is checked out, or a
path to restore a file. A path on its own restores the working copy from the
index.
> Unambiguous new style: Use `git switch` to switch branches, `git switch
> --detach` to check out a commit directly, and `git restore` to restore files.

`git reset` can take a revision to move the current branch tip, or a path to
restore a file's index entry. The path form reads from `HEAD` by default and
leaves the working copy alone.
> Unambiguous new style: Use `git reset` to move the tip and `git restore
> --staged` to unstage files. Add `--source` if the older command named a
> different revision to restore from.
