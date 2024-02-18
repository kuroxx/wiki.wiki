# Git tips & best practices

- ref: [Git Commit Best Practices](https://gist.github.com/luismts/495d982e8c5b1a0ced4a57cf3d93cf60)

## Basic rules

| Rule                           | Description                                                                                                            |
|--------------------------------|------------------------------------------------------------------------------------------------------------------------|
| Commit Related Changes          | Each commit should wrap related changes. Small commits aid comprehension and error recovery.                         |
| Commit Often                   | Frequent commits keep changes small, encourage collaboration, and reduce merge conflicts.                             |
| Don't Commit Half-Done Work    | Only commit when a logical component is completed. Use Git's "Stash" feature for clean working copies.               |
| Test Your Code Before You Commit| Thoroughly test code before committing to ensure it's complete and doesn't introduce issues.                        |
| Write Good Commit Messages     | Start with a concise summary (<50 characters) and provide detailed answers in the body. Use present tense and be clear. |
| Use Branches                   | Leverage Git's branching for separate lines of development, including features, bug fixes, and ideas.               |
| Agree on A Workflow            | Choose a workflow that fits your project, development, and team preferences, ensuring everyone follows it.           |


### Properly configure your ~/.gitconfig
- GitHub tracks changes by using the information provided by your ~/.gitconfig.
- If you work on more than one machine and your ~/.gitconfig is not properly configured, you will probably end up with duplicated commits and disorganized history. 
- Here are the lines you will have to modify according to your GitHub credentials.

```
[user]
	name = Guilherme M. Trein
	email = valid@email.com
```

### Use Git alias
- Create aliases for the most common used commands. 
- It can save precious minutes every day.

```
[alias]
	st = status
	ci = commit
	br = branch
	co = checkout
	ds = diff --staged
	changes = log -n1 -p --format=fuller
	amend = commit --amend -C HEAD
	undo = clean -f -d
	undoci = reset HEAD~1
	unstage = reset HEAD --
	lg = log --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit
	ls = log --pretty=format:\"%C(yellow)%h %C(blue)%ad%C(red)%d %C(reset)%s%C(green) [%cn]\" --decorate --date=short
	lg-full = log --name-status --pretty=fuller
```

---

## Cheat sheet


### Create

| Operation                                | Command                                      |
|------------------------------------------|----------------------------------------------|
| Clone an existing repository             | `$ git clone ssh://user@domain.com/repo.git` |
| Create a new local repository            | `$ git init`                                 |

### Local Changes

| Operation                                | Command                                        |
|------------------------------------------|------------------------------------------------|
| Changed files in your working directory  | `$ git status`                                |
| Changes to tracked files                 | `$ git diff`                                  |
| Add all current changes to the next commit | `$ git add .`                                |
| Add some changes into the next commit    | `$ git add -p <file>`                         |
| Commit all local changes in tracked files | `$ git commit -a`                             |
| Commit previously staged changes         | `$ git commit`                                |
| Change the last commit (Don't amend published commits!) | `$ git commit --amend`               |

### Commit History

| Operation                                | Command                                        |
|------------------------------------------|------------------------------------------------|
| Show all commits, starting with newest   | `$ git log`                                   |
| Show changes over time for a specific file | `$ git log -p <file>`                        |
| Who changed what and when in a file     | `$ git blame <file>`                          |

### Branches and Tags

| Operation                                | Command                                        |
|------------------------------------------|------------------------------------------------|
| List all existing branches               | `$ git branch`                                |
| Switch HEAD branch                       | `$ git checkout <branch>`                     |
| Create a new branch based on your current HEAD | `$ git branch <new-branch>`              |
| Create a new tracking branch based on a remote branch | `$ git checkout --track <remote/branch>` |
| Delete a local branch                    | `$ git branch -d <branch>`                    |
| Mark the current commit with a tag       | `$ git tag <tag-name>`                        |

### Update and Publish

| Operation                                | Command                                        |
|------------------------------------------|------------------------------------------------|
| List all currently configured remotes    | `$ git remote -v`                             |
| Show information about a remote          | `$ git remote show <remote>`                  |
| Add a new remote repository, named       | `$ git remote add <remote> <url>`             |
| Download all changes from a remote, but don't integrate into HEAD | `$ git fetch <remote>`     |
| Download changes and directly merge/integrate into HEAD | `$ git pull <remote> <branch>`         |
| Publish local changes on a remote        | `$ git push <remote> <branch>`                |
| Delete a branch on the remote            | `$ git branch -dr <remote/branch>`            |
| Publish your tags                        | `$ git push --tags`                            |

### Merge and Rebase

| Operation                                | Command                                        |
|------------------------------------------|------------------------------------------------|
| Merge into your current HEAD              | `$ git merge <branch>`                        |
| Rebase your current HEAD onto (Don't rebase published commits!) | `$ git rebase <branch>`            |
| Abort a rebase                           | `$ git rebase --abort`                        |
| Continue a rebase after resolving conflicts | `$ git rebase --continue`                  |
| Use your configured merge tool to solve conflicts | `$ git mergetool`                       |
| Use your editor to manually solve conflicts and (after resolving) mark the file as resolved | `$ git add <resolved-file>`<br>`$ git rm <resolved-file>` |

### Undo

| Operation                                | Command                                        |
|------------------------------------------|------------------------------------------------|
| Discard all local changes in your working directory | `$ git reset --hard HEAD`          |
| Discard local changes in a specific file  | `$ git checkout HEAD <file>`                 |
| Revert a commit (by producing a new commit with contrary changes) | `$ git revert <commit>`         |
| Reset your HEAD pointer to a previous commit and discard all changes since then | `$ git reset --hard <commit>`  |
| Reset your HEAD pointer to a previous commit and preserve all changes as unstaged changes | `$ git reset <commit>`     |
| Reset your HEAD pointer to a previous commit and preserve uncommitted local changes | `$ git reset --keep <commit>`  |
