Merge conflicts happen when `main` currently has a different version of the file than the version it had when the branch was made.

For example 

- You created a branch off of `main` 

- You are working on your branch, modifying `example.ts`, since it's a fresh branch off of `main` lets call this is `example.ts[v1]`

- While you work on your branch, some other branches have been merged to main, also modifying `example.ts`, since the changes have been merged, that pushes the version of the file forward, so now what's on main is `example.ts[v2]`

- When you're done with your branch, you put a PR up, but then git notices that you are trying to merge `example.ts[v1] <-> example.ts[v2]`. Since the files don't have the same version it throws a conflict error, not knowing which one is the true source (after the merge should it have bump the version to v3 or v2 ??).

## How to resolve it

- Lets say you've been working on `branch1` when you notice that the PR throws a merge conflict warning 

- Now we know that `branch1` is behind main (the main we used when creating the branch has changed) 

- First we switch to main and pull to get the latest changes `git checkout main && git pull origin main`

- Then we go back to our branch `git checkout -` (adding an empty `-` will take you back to the previous working branch)

- Then we [rebase](https://www.atlassian.com/git/tutorials/rewriting-history/git-rebase#:~:text=What%20is%20git%20rebase%3F,of%20a%20feature%20branching%20workflow.) (move our branch forward to now be a branch that branches off of the current main) `git rebase main`

- VSCode will throw a warning pointing out exactly where the merge conflicts are 
  >🚨🚨**IMPORTANT:** only resolve the merge conflicts, don't fix any other things while rebasing🚨🚨
   <img width="649" alt="image" src="https://user-images.githubusercontent.com/52969178/233794764-ffc93016-4ff3-43a0-a82d-669bae19c86b.png">

- Once you navigate to the files with conflicts, they will be highlighted and you will get different options <br/>
  (**current** = what is currently on main, **incoming** = the changes you are trying to merge)

  <img width="507" alt="Screen Shot 2023-04-22 at 12 05 29 PM" src="https://user-images.githubusercontent.com/52969178/233794851-f62a7f7c-cd9e-4600-b0df-b57a6836ff82.png">

- Parse through the changes, identify what you need the file to look like after the changes

- After resolving all the conflicts in all files, do `git add . && git rebase --continue`

- If there are any more merge conflicts, repeat the steps above

- Once done, it will ask you if you want to modify your commit message, you can type `:wq` to `write` the commit history as it is and `quit` out of the editor

- Once the rebase completes, do `git push -f` (force is needed since we moved all the changes from one point in time to the current version of  main)

### Summary

```bash
git checkout main && git pull origin main
git checkout -
git rebase main # resolve merge conflicts if there are any
git push -f
```
