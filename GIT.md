# GIT

- [GIT](#git)
  - [Some Useful Links](#some-useful-links)
  - [Basics of GIT](#basics-of-git)
    - [Objects in GIT](#objects-in-git)
    - [References in GIT](#references-in-git)
    - [Main 3 areas in GIT](#main-3-areas-in-git)
    - [Tracking of files in GIT](#tracking-of-files-in-git)
    - [Initializing GIT](#initializing-git)
    - [Low-level GIT commands](#low-level-git-commands)
      - [`git hash-object`](#git-hash-object)
        - [How GIT hashes the objects](#how-git-hashes-the-objects)
        - [Example of using `git hash-object` on an existing file](#example-of-using-git-hash-object-on-an-existing-file)
      - [`git cat-file`](#git-cat-file)
      - [`git mktree`](#git-mktree)
  - [Working with the working directory and staging area](#working-with-the-working-directory-and-staging-area)
    - [`git add`](#git-add)
    - [`git rm --cached`](#git-rm---cached)
    - [`git ls-files`](#git-ls-files)
    - [`git checkout-index -a`](#git-checkout-index--a)
  - [Working with commits](#working-with-commits)
    - [More about commit messages](#more-about-commit-messages)
  - [Checking the current state in Git](#checking-the-current-state-in-git)
    - [`git status`](#git-status)
  - [Checking the history of a git repository](#checking-the-history-of-a-git-repository)
    - [`git log`](#git-log)
    - [`gitk`](#gitk)
    - [`git reflog`](#git-reflog)
    - [`git blame`](#git-blame)
    - [`git bisect`](#git-bisect)
  - [Working with branches](#working-with-branches)
    - [Detached HEAD](#detached-head)
    - [`git switch` vs `git checkout`](#git-switch-vs-git-checkout)
    - [Some commonly used commands for the branch management](#some-commonly-used-commands-for-the-branch-management)
    - [Tracking changes in Branches](#tracking-changes-in-branches)
    - [Merging Branches](#merging-branches)
    - [Rebase](#rebase)
      - [Standard Rebase](#standard-rebase)
      - [Interactive Rebase](#interactive-rebase)
      - [`-onto`](#-onto)
    - [`git cherry-pick`](#git-cherry-pick)
  - [Remote git repositories](#remote-git-repositories)
    - [`git clone`](#git-clone)
    - [Adding a remote repository](#adding-a-remote-repository)
    - [Frequent commands used to work with remote repositories](#frequent-commands-used-to-work-with-remote-repositories)
      - [`git push`](#git-push)
      - [`git fetch`](#git-fetch)
      - [`git pull`](#git-pull)
      - [`git remote`](#git-remote)
    - [Deleting the branch of a remote repository remotely, and locally](#deleting-the-branch-of-a-remote-repository-remotely-and-locally)
    - [Removing a remote repository](#removing-a-remote-repository)
  - [Tags](#tags)
    - [Lightweight tags](#lightweight-tags)
    - [Annotated tags](#annotated-tags)
    - [Pushing tags to a remote repository](#pushing-tags-to-a-remote-repository)
    - [Deleting tags](#deleting-tags)
  - [Undoing or redoing work in Git](#undoing-or-redoing-work-in-git)
    - [`git restore`](#git-restore)
    - [`git revert`](#git-revert)
    - [`git reset`](#git-reset)
    - [`git clean`](#git-clean)
  - [Commands helpful for quick changes](#commands-helpful-for-quick-changes)
    - [`git stash`](#git-stash)
    - [`git worktree`](#git-worktree)
  - [Renaming things in GIT](#renaming-things-in-git)
    - [Renaming a repository](#renaming-a-repository)
    - [Renaming a file in GIT](#renaming-a-file-in-git)
  - [Removing files from a GIT repository](#removing-files-from-a-git-repository)
  - [.gitignore](#gitignore)
  - [.gitkeep](#gitkeep)
  - [Forking](#forking)
  - [Submodules](#submodules)
    - [Adding submodule locally](#adding-submodule-locally)
    - [Making one remote repository a submodule of another repository](#making-one-remote-repository-a-submodule-of-another-repository)
      - [Pushing to a remote repository and its submodule](#pushing-to-a-remote-repository-and-its-submodule)
    - [Cloning a remote repository with its submodule](#cloning-a-remote-repository-with-its-submodule)
    - [How to update a submodule to pull the changes in the submodule](#how-to-update-a-submodule-to-pull-the-changes-in-the-submodule)
    - [Deleting a submodule](#deleting-a-submodule)
  - [Subtrees](#subtrees)
  - [Some more GIT commands](#some-more-git-commands)
    - [`git rev-parse`](#git-rev-parse)
    - [`git ls-tree`](#git-ls-tree)
  - [Configurations](#configurations)
    - [Checking the configurations](#checking-the-configurations)
    - [Changing the default branch name](#changing-the-default-branch-name)
  - [Aliases](#aliases)
  - [Getting help about git commands](#getting-help-about-git-commands)

---

## Some Useful Links

- https://www.youtube.com/watch?v=3FKrszHcIsA
- https://git-scm.com/doc
- https://goalkicker.com/GitBook
- https://link.springer.com/book/10.1007/978-1-4842-6270-2
- https://www.atlassian.com/git/glossary#terminology

---

## Basics of GIT

Git has two types of things, **objects** and **references**.

### Objects in GIT

There are 4 object types in GIT:

- Blob
- Tree
- Commit
- Annotated Tag

GIT stores files (video, pictures, others) in a Blob object type. A single file in GIT is a Blob.  
GIT stores the information about directories in a Tree object type. A directory in GIT is a Tree.  
The Commit object type helps to store different versions of files.  
An Annotated Tag is a persistent text pointer to a specific Commit.

Git stores objects in the **".git/objects"** folder.

When you initialize a repo, the object folder is empty except for the **info** and **pack** folders. These are folders used for Git’s compression. They are empty in a newly initialized repository.

### References in GIT

In Git, we have three reference types: branches, tags, and remotes.

- Branches live in **.git/refs/heads**,
- while tags reside in **.git/refs/tags**.
- Remotes are present in **.git/refs/remotes** and from our perspective can be seen as read-only branches.

### Main 3 areas in GIT

There are three core areas to Git. These are

- the Working Tree,
- the Staging Area (also known as Index), and
- the Local Repository.

When working in a Git repository files and modifications will travel from the Working Tree to the Staging Area and finish at the Local Repository.

When we create or change files, we do this in a working directory. If we want to move a file from our working directory to a git repository or take a file from a git repository and bring it to a working directory, then the moved file first needs to be in the staging area. After the staging area, we can move it to the local git repository (there are commands that we can use to directly add files from the working directory to the local repository, but generally these 3 are the areas that we need to consider while working with Git).

### Tracking of files in GIT

In Git there are 4 different tracking statuses for files:

- Untracked
- Modified
- Staged
- Unmodified
- Deleted
  - Similar to modified.

### Initializing GIT

`git init` initializes a new GIT repository. This command creates a new hidden folder called **".git"**. It's not recommended to make changes in this folder. It is better to be managed by GIT itself.

If you run the `git init` command again on the same project directory, it will not overwrite the existing **.git** configuration. We can run this command with various flags:

- `git init -q` or `git init --quiet` - it will only print error and warning messages; all other output will be suppressed.
- `git init --bare` - Repository created using `–bare` flag does not have a working directory, which is the reason why committing or making changes to the repository is not possible. Most commonly, bare repositories are used to create a remote central repository, where people push to or pull from, but don't actually work on a working tree and make changes or commits.
- `git init <directory> --template=<template_directory>` specifies the directory from which the git templates will be used. Git Templates enable you to create a new repository with a predefined **.git** subdirectory. A template can be configured to have default directories and files that will be copied to a new repository's **.git** subdirectory.

### Low-level GIT commands

There are a few low-level commands that we need to get familiar to understand the internal working of GIT. However, these commands are not heavily used:

- `git hash-object` helps to create a new object in a GIT structure.
- `git cat-file` helps to read the content, size or type of GIT objects.
- `git mktree` creates a new tree object.

#### `git hash-object`

Let's run the below command to understand the usage of `git hash-object`.

```bash
echo "Hello, Git" | git hash-object --stdin -w
# b7aec520dec0a7516c18eb4c68b64ae1eb9b5a5e
```

Here we are telling Git to take the input from standard input (`stdin`), and with `-w` we are indicating that we don't just want to see the output but we want the output to be saved/written in a folder.

Running the above command will create a new folder called **"b7"** (the first 2 letters of the output of the command) in **".git/objects"**. This command will create a file in the mentioned folder, and the name of the file will be **"aec520dec0a7516c18eb4c68b64ae1eb9b5a5e"** (the output of the command after the first 2 letters). GIT stores data in hashes. The output `b7aec520dec0a7516c18eb4c68b64ae1eb9b5a5e` is the hash of the saved data in GIT, and we can use this hash to refer to the file.

##### How GIT hashes the objects

GIT utilizes SHA1 as a hash function. This is a function that outputs 160 bit output (40 hexadecimal characters).

Hex is a base-16 format of data. It has 16 different characters - 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, A, B, C, D, E, F. For example, binary is base-2 format of data. It consists of 0 and 1.

We noted that GIT stores files in hashes. We can use the `shasum` command to get a hash of an item. So, if we take the content of a file in the above example and feed that to `shasum`, can we get exactly the same hash as the `git hash-object`? No. It's because `git hash-object` takes more than the content of a file into account while creating a hashed GIT object. More precisely, the hashing with `git hash-object` involves

- the content,
- the type of a file, and
- the size of a file.
- Also, it includes the delimiter (in the below example, `\0`)

If we run the below command (which now includes the type - "blob", size - "11", delimiter - "\0", and the content - "Hello, Git"), we will get the same hash as above:

```bash
echo -e "blob 11\0Hello, Git" | shasum
# b7aec520dec0a7516c18eb4c68b64ae1eb9b5a5e
```

Please be aware that the hash function of SHA1 outputs the base-16 data. However, this doesn't mean that the content of the hashed file is base-16. Git stores the contents of the objects in the binary (base-2) format. This is why when you use `cat <hash>` bash command, it doesn't output anything.

##### Example of using `git hash-object` on an existing file

Here is one more example of using `git hash-object`. In this case, we'll use the existing file to create a hash object. We will first create a file in a parent directory (outside of the Git folder), then we'll write this:

```bash
git hash-object ../new-file.txt -w
```

This will create a git object for this file.

Please note that even if you delete the file in the parent directory, after running the `git hash-object <filename> -w` on it, git will still have the file in its repository. Git's repository is independent of your file system. Also, note that even if we create a git object based on an existing file with a name, the created blob doesn't contain a file name. File names are stored in tree objects.

#### `git cat-file`

`git cat-file` helps to read the content of a file and details about the file. Here are various flags that we can use with it:

- `git cat-file -p <hash>` outputs the content of a file.
- `git cat-file -s <hash>` outputs the size of the file.
- `git cat-file -t <hash>` outputs the type of the file.

#### `git mktree`

We can create a tree object with `git mktree` command. This command needs the data in a specific order, to create a tree object. Therefore, we'll create a file, add the data into it and then feed the content of that file to the `git mktree` command. The file needs to contain the data in this structure:

```txt
<permissions> <object type> <hash>  <file name>
```

There are 6 permissions that we can use:

- 040000 - Directory
- 100644 - Regular non-executable file
- 100664 - Regular non-executable group-writeable file
- 100755 - Regular executable file
- 120000 - Symbolic link
- 160000 - Git link

Please note that TAB is used before the `<file name>`.

Here is the file that we will feed to the `git mktree` command:

```txt
<!-- file-tree.txt -->
100644 blob b7aec520dec0a7516c18eb4c68b64ae1eb9b5a5e	hello-git.txt
100644 blob 030db67937b66a3a26b211145c0c2c2e846c6401	file2.txt

```

Now, we can pipe the content of the file to the `git mktree` command:

```bash
cat ../file-tree.txt | git mktree
```

The output of the command will be the hash of the tree object created using the data from the **new-file.txt** file in the parent directory outside of a git repository.

---

## Working with the working directory and staging area

### `git add`

`git add <file>` - takes a file from the working directory and adds them to the staging area.

We can use `git add` to add more than one file:

```bash
git add <file1> <file2>
```

Using `got add .` would add all the untracked, modified, and deleted files to the staging area

When we stage a directory, all subpaths are staged.

### `git rm --cached`

To remove the files from the staging area, we use the `git rm --cached` command.

### `git ls-files`

The `git ls-files` command outputs a simple list of file names and paths that are currently part of the index. The `-s` or `--stage` option displays additional metadata for the files in the Staging Index. This metadata is the staged contents' permission, hash, file name, and stage number.

### `git checkout-index -a`

To take files from the staging area, and put them back into the working directory, we can use `git checkout-index -a`.

---

## Working with commits

Commit is a wrapper around a tree object. By moving to different commits you are able to check out different versions of a project.

Every commit has the following information inside it

- ID (hash of a commit)
- Pointer to a tree object
- Hash of the parent commit
- Author name and email
- Commit message
- Timestamp

Remember, before doing the first commit, we need to setup the author name and email in global (user) configurations.

To set the Git Author name and email globally, we can use the below commands (this could be done locally as well, instead of globally):

- `git config --global user.name <Name>`
- `git config --global user.email <Email>`

If you have a Github account, it's a good practice to have a name and email that match the name and email on Github. Git will take the author name and email information and attach it to every commit.

If you want to commit, then you must have some changes in files, and those files should be in the staging area. To commit, we use the command `git commit -m "<commit_message>"`. The `-m` part makes sure that we can add a description for the changes that we are committing.

For the first commit, the output will say `root-commit`. This commit doesn't have any parent commits, as this is the root-commit, the first commit.

Usually, we need to use `git add` to add the files in the working directory to the staging area, and then use `git commit`. However, there is a single command that we can use to automatically put files into the staging area and then commit: `git commit -m "<commit_message>" -a`. This command doesn't work on untracked files. But if you have a committed a file, and then made changes to it, the status of the file becomes modified. You can use `-a` flag on this file to directly commit it.

Commits are immutable. That also means that commit messages are permanent, and thus it is important to invest some amount of thought in writing them to maximize the value of the message to our collaborators and future self.

The command `git commit` has a flag called `amend`. On the surface it might seem like it allows us to edit the most recent commit. However, what it actually does is create a new almost identical commit, and point to that instead. The old commit does not disappear immediately, but will be garbage collected after some time. This is how we use it:

```bash
git commit --amend -m "<new_commit_message>"
```

### More about commit messages

If we leave out the `-m` flag from the commit command, Git will open a text editor in which you can write a commit message. This also opens up for using both the subject and body of the commit message. In most corporations, only the subject is used, as additional information is persisted outside of version control. In these situations, put any issue references in the body and leave them out of the subject. The following bullet list is some examples on what could be covered in such body:

- The reasoning for introducing this changeset
- Any architectural decisions
- Design choices
- Trade-offs that are not necessarily obvious in the code
- Descriptions of alternative solutions that could be considered
- A slightly more verbose description of the content of the changeset

Note that if there are only empty lines and comments when we save and quit the editor, the commit process will be aborted.

Some use emojies in their commit messages. They are also called Gitmoji. Use the Gitmoji as the very first character in the header if you are using them. Please limit the use of emojis in the commit messages. Emojis that are used for flavor should be added at the end of the commit message, such that they do not interfere with the messaging of the used Gitmoji.

Out of the box, Git will default to whatever editor your shell is using, defined in the environment variables `EDITOR` or `VISUAL`. If Git cannot determine which editor to use, it will fall back to vi. The previously described behavior can be overridden with the configuration `core.editor`.

Here are some example of setting `core.editor`:

- `git config --global core.editor nano`
- `git config --global core.editor notepad`
- `git config --global core.editor "atom --wait"`
- `git config --global core.editor "code --wait"`
- `git config --global core.editor "'C:/Program Files/Notepad++/notepad++.exe' -multiInst"`

---

## Checking the current state in Git

### `git status`

`git status` - shows the current state of a GIT repository.

Git also has a `short` status flag so you can see your changes in a more compact way. If you run `git status -s` or `git status --short` you get a far more simplified output from the command

---

## Checking the history of a git repository

### `git log`

`git log` shows the history of commits.

`git log` provides a verbose output. We can shorten it using `git log --oneline` command. The `--oneline` flag truncates the commit message to only the subject and the hash.

To restrict the number of commits that we get in the log output, we can use the flag `git log -n <number>` to limit the number of entries in the log output to `<number>`.

You can use `git log -p`, `git show` or `git show <hash>` to inspect the contents of commits and file changes that were added to the commits.

We can use `git log` with `--all` and `--graph` flags as well, to see the log of all commits with a simple graph.

We might need to know more about a specific line in a file, at some point. We can use `git log -S"<line from a file>"` to get more info about a specific line within a file.

### `gitk`

You can use `gitk` instead of `git log` to get a prettier GUI-based output without installing any GUI Git tool.

### `git reflog`

The `git reflog` (short for "reference log") keeps a record of all reference updates in your Git repository.

In the case where we want to see what is really stored in Git, we can use `git ls-tree` to find what the blob is for a given path at a given point in time. The reflog is a record that maintains a chronological history of commits, checkouts, merges, rebases made to the HEAD, branches, and tags.

Whenever a reference is updated (e.g., a new commit is added to a branch, or you switch to a different branch), Git records this change in the reflog. It will output the reflog of the HEAD reference by default. You can view the reflog entries for a specific reference, such as a branch, by using the `git reflog <ref>` command. For example, if you run `git reflog main`, it will show the reflog for the main branch.

One of the most common use cases for the reflog is to recover lost commits or branches. If you accidentally delete a branch or reset it to an unintended commit, you can use the reflog to find the commit hash associated with the branch before the change and then recreate the branch or restore it to the desired state.

Git automatically prunes older entries in the reflog over time to prevent it from growing indefinitely and consuming too much disk space. You can manually clean up the reflog using the `git reflog expire <ref/time>` and `git reflog delete <ref>` commands if necessary, but it is not recommended, as there is a potential risk of data loss with both commands.

The expire subcommand is used for removing old or inaccessible reflog entries. You can perform a dry run by adding the `--dry-run` option to see which reflog entries are marked to be pruned.

We can easily determine whether or not a reference has its own reflog by using `git reflog exists <ref>`.

### `git blame`

The high-level function of `git blame` is the display of author metadata attached to specific committed lines in a file. `git blame <file name>` only operates on individual files. A file-path is required for any useful output.

The output of the command includes:

1. Id (hash)
2. Author
3. Timestamp
4. Line Number
5. Line Content

There are various flags that we can use with `git blame <file name>`.

The `-L` flag will restrict the output to the requested line range. Here we have restricted the output to lines 1 through 5. For example,

```bash
git blame -L 1,5 README.md
```

The `-e` flag shows the authors email address instead of username.

```bash
git blame -e README.md
```

The `-w` flag ignores whitespace changes.

```bash
git blame -w README.md
```

The `-M` flag detects moved or copied lines within in the same file. This will report the original author of the lines instead of the last author that moved or copied the lines.

```bash
git blame -M README.md
```

The `-C` flag detects lines that were moved or copied from other files. This will report the original author of the lines instead of the last author that moved or copied the lines.

```bash
git blame -C README.md
```

### `git bisect`

`git bisect` helps to find where in our history, we introduced a bug to our code. We run `git bisect start`, first. Then, we need to tell Git which of our commits is bad by running `git bisect bad <commit_hash>`. If we run `git bisect bad`, then HEAD is assumed to be bad. After telling which commit is bad, we need to tell git which commit is good by running `git bisect good <commit_hash>`. After telling which of our commits is bad and which is good, `git bisect` finds a commit in the middle of these 2 commits and checks it out. At this point, we can check our code and see if we have a problem at that point in our history. If the code is in a good state, we run `git bisect good` to tell Git that "this is not the point in the history of the repository where we have a bug". Then, Git continues to run `git bisect` and finds another commit between the commit which we stated to be bad, and the last commit where we ran `git bisect good`. This continues until we find which commit caused a bug. After finding which commit was problematic and what issue was introduced by that commit, we can run `git bisect rest` to end running the `git bisect`. We can now work on fixing the bug by inspecting that commit where the bug was introduced.

---

## Working with branches

Branch is just a text reference to a commit. As we do development and create commits, the currently active branch moves along and points to the new commits that we create. The currently active branch is also said to be the branch that we have checked out.

A few notes about branches:

- Multiple branches can exist in the same repository.
- Pointers for all branches are located in **.git/refs/heads** folder.
- Current branch tracks new commits.
- Branch names can't have spaces.
- When you check out something other than a branch, you will end up in the so-called detached head state.

The default branch is called **master** or **main**. It contains a pointer to the latest commit. Your working directory may contain only a single version of the project at any moment of time. But we can create more than one branch. Then how does git know which branch we are on, and which version of the git repository we have in our working directory. When we run the `git log` command to see all the commits, we see something that looks like `(HEAD -> master)`. This tells that our current working directory reflects the master branch. This is how git knows which branch we have in our working directory. **HEAD** is the reference to the currently checked-out branch or commit.

- Git stores the **HEAD** pointer in the **.git/HEAD** file.
- Default pointer is **ref: refs/heads/master**.

We can easily make the HEAD point to either specific branch using the `git checkout <branch>` command or specific commit using the `git checkout <hash>` command. There is also `git switch <branch>` or `git switch --detach <hash>` command.

Git checkout is a two-step process. First, it moves the HEAD pointer to the specific revision. Then, it takes what content is in that revision and moves it into the workspace. If Git is unable to do this in a safe manner, it will abort the checkout. That means that if you have work that would be overwritten by the checkout, Git will not complete the operation. Git will also not clean up any files lying around untracked.

### Detached HEAD

If we use a tag or a commit hash as the target for the checkout command, we will end up in a detached HEAD state. Detached head simply means that HEAD is pointing to a commit rather than a branch. The consequence of this is that commits created while in a detached head situation do not have any references pointing to them. This can make them disappear from `git log`, become garbage collected, or simply be unnecessarily difficult to get back to.

If the purpose of ending up in a detached head situation is to simply look at code, to see what the state of the repository was at that point in time, there are no problems, and we can stay in the detached head state until we are ready to return to the branch we are working on. If we want to make changes, we are better off creating a branch.

Let's say you are in a 'detached HEAD' state. You can look around, make experimental changes and commit them, and you can discard any commits you make in this state without impacting any branches by performing another checkout. If you want to create a new branch to retain commits you create, you may do so by using `-b` with the `checkout` command. For example, `git checkout -b <new-branch-name>`.

Another way is using `git checkout -b <branch-name> <target>`. If we want to create a branch called **bugfix** at the tag **v1.2.7**, we use the command `git checkout -b bugfix v1.2.7`.

If you want to create a new branch to retain commits you created while in the detached HEAD state, in addition to using `git checkout`, you may also use the `git switch` command with the `-c` flag: `git switch -c <new-branch-name>`

`git branch <branchName>` creates a new branch, but you won't be able to preserve your commits if you are in a detached head state, do some changes and then use this command.

### `git switch` vs `git checkout`

From Git version 2.23 onwards you can use `git switch` instead of `git checkout` to:

- Switch to an existing branch: `git switch <branch>`.
- Create a new branch and switch to it: `git switch -c new-branch`. The `-c` flag stands for create, you can also use the full flag: `--create`.
- Return to your previously checked out branch: `git switch -`.

### Some commonly used commands for the branch management

`git branch` lists all local branches.

`git branch` by default lists only the local branches. If we want to see all the local and remote branches, we use `git branch -a` command. `git branch -r` lists only the remote branches.

`git branch -vv` shows the hash and the message of the last commit in the branch. For a tracking branch, it will show the tracking branch and the remote branch that it tracks.

To see all the references that branches point to, we can use `git show-ref` command. To see references for a specific branch, we can use `git show-ref <branchName>` command.

`git branch <branchName>` creates a new branch.

We can also call `git branch` with two arguments: `git branch <branch-name> <commit>`. As an example: `git branch my-branch master` will create a branch in the repository. It will be called `my-branch` and point to the same commit as `master`.

There is a shortcut command, which creates a branch and automatically checks it out: `git checkout -b <branchName>` (The same as `git switch -c new-branch`).

`git branch -d <branchName>` deletes specific branch. This option will delete only merged branch. To delete the non-merged branch use `-D` flag.

`git branch -m <oldName> <newName>` renames a specific branch.

To see which branches are already merged into the branch you’re on, you can run `git branch --merged`.

To see all the branches that contain work you haven’t yet merged in, you can run `git branch --no-merged`.

### Tracking changes in Branches

We use the `git diff` command to see the changes. By default, `git diff` will display any changes that have not been staged since the last commit. When there are no changes in a working directory, it returns nothing.

If you want to see what is different in the staged area vs the git repository, you can use `git diff --staged` (`--staged` and `--cached` are synonyms). This command compares your staged changes to your last commit.

To get the difference between 2 commits, we can use `git diff <hash_of_one_commit> <hash_of_another_commit>`. The command takes two commits, or references to commits as arguments. If only one argument is given, HEAD is assumed for the first argument.

### Merging Branches

At some point we will need to merge certain branches together. There are 2 types of merges in Git: Fast-forward merge, and 3-way merge. To merge branches, we first checkout the receiving branch (the branch that will be merged into). Usually, this is the main branch. Then, we use the `git merge <another-branch>` command. Git will automatically choose which merging type it will need to use.

Fast-forward merge is possible when there are no further commits in the receiving branch after the commit where the merged branch was split. Doing a fast-forward merge does not result in any new commits. Some workflows use a Git feature where a new commit is created to mark the merge of a branch. This creates a merge commit, without a changeset, to mark that at this point the branches were merged. This is done with the command `git merge --no-ff <branch>`.

To abort the merging, we can use `git merge --abort`.

### Rebase

#### Standard Rebase

When we rebase our branch on top of another branch, intuitively we move the commits on our branch and apply them on top of the target branch. We use the `git rebase <target>` command to rebase HEAD on top of `<target>`. Assuming the feature branch is checked out, we would write `git rebase master` to rebase the feature branch on top of the master branch.

#### Interactive Rebase

Git rebase in standard mode will automatically take the commits in your current working branch and apply them to the head of the passed branch. Running `git rebase -i <base>` (or `git rebase --interactive <base>`) begins an interactive rebasing session. We can run something like `git rebase -i HEAD~2` which tells git that we want to interactively rebase on the last 2 commits from HEAD. Instead of blindly moving all of the commits to the new base, interactive rebasing gives you the opportunity to alter individual commits in the process. This lets you clean up history by removing, splitting, and altering an existing series of commits.

This opens an editor where you can enter commands (described below) for each commit to be rebased. These commands determine how individual commits will be transferred to the new base. You can also reorder the commit listing to change the order of the commits themselves.

The rebasing edit commands are as follows:

```bash
pick <hash1> some old commit
pick <hash2> Adds new feature


# Rebase <hash3>..<hash2> onto <hash3> (2 commands)
#
# Commands:
# p, pick = use commit
# r, reword = use commit, but edit the commit message
# e, edit = use commit, but stop for amending
# s, squash = use commit, but meld into previous commit
# f, fixup = like "squash", but discard this commit's log message
# x, exec = run command (the rest of the line) using shell
# d, drop = remove commit
```

#### `-onto`

The `--onto` flag enables a more powerful form of rebase.

```bash
git rebase --onto <newbase> <oldbase>
```

Imagine we have 3 branches: **main**, **br-1A**, and **br-1B**. **br-1A** branched off the **main** branch, but **br-1B** branched off from some commit in **br-1A**. So, if we try to rebase **br-1b** on **main**, there would be some missing commits that remain within **br-1A**. But we can use the below command:

```bash
git rebase --onto main br-1A br-1B
```

### `git cherry-pick`

With the "cherry-pick" command, Git allows you to integrate selected, individual commits from any branch into your current HEAD branch.

Let's say you are on one branch, and you want to bring changes from a commit in another branch into your current branch. But you don't want to bring all the changes from another branch. In other words, you don't want to merge branches, you just want a single or a few commits from another branch. We can use `git cherry-pick <hash>` to bring in changes from a commit in another branch. Running this code automatically, creates a new commit in the existing branch which includes the changes from the commit in another branch.

Whenever you can use a traditional Merge or Rebase to integrate, you should do so. Cherry-pick should be reserved for cases where this is not possible. The reason why you should use cherry-pick rarely is that it easily creates "duplicate" commits: when you integrate a commit into your HEAD branch using cherry-pick, Git has to create a new commit with the exact same contents. It is, however, a completely new commit object with its own, new SHA identifier.

In its most basic form, you only need to provide the SHA identifier of the commit you want to integrate into your current HEAD branch. This way, the specified revision will directly be committed to your currently checked-out branch.

```bash
git cherry-pick <hash>
```

If you would like to make some further modifications, you can also instruct Git to only add the commit's changes to your Working Copy - without directly committing them:

```bash
git cherry-pick <hash> --no-commit
```

or

```bash
git cherry-pick <hash> -n
```

Passing the `-edit` option will cause git to prompt for a commit message before applying the cherry-pick operation

```bash
git cherry-pick <hash> -edit
```

---

## Remote git repositories

Git is said to be a distributed version control system, and Git implements this distribution through the concept of remotes. Commonly, we work with a single remote in our repository, and by default, it has the name `origin`.

### `git clone`

We can add a remote repository to our working directory using `git clone` command. There are many variants of the clone command, but in its basic form, it looks like this: `git clone <remote-repository> <local-path>`. This instantiates a local copy of the original repository on your computer and saves a reference to the original repository as the remote `origin`. If we omit the `<local-path>`, git will use the name given in the remote repository to name the local folder.

When a repository is cloned, Git creates a local repository with only one branch which has the same name as the default branch in the remote repository. This is also called a **tracking branch**. Tracking branch is the local copy of a branch in a remote repository.

We can use `git clone` with various flags. For example, `git clone -depth=<number_of_latest_commits> <repo>` makes a shallow clone with a history limited to the number of commits specified. Shallow cloning is used or becomes necessary for the Git repository which has an extensive history, that might sometimes result in scaling issue or disk space limit issue.

When we clone a remote repository, only the default branch is copied locally. If we want to clone another remote branch, after using the `git clone`, we use `git fetch` and then `git checkout <branchName>` command. This way we clone the remote branch locally, and check it out.

The remote repository is by default called `origin` in Git. So, when you see `origin` in various outputs related to commands for working with a remote repository, then it refers to the remote repository. To get more details about the remote repository, we use the `git remote show origin` command.

### Adding a remote repository

We might initiate a repository locally, and at some point want to connect it to a remote repository. To connect the existing local repository to a remote one, we can run `git remote add origin <link_to_remote_repo>` command.

### Frequent commands used to work with remote repositories

To work with the remote git repositories, we use below commands:

- `git pull`,
- `git push`,
- `git fetch`

There could be a question of how git knows from which remote repository to fetch, and pull or to which remote repository to push the files to. When you clone a remote repository, git automatically creates a connection between the remote repository and the local one.

#### `git push`

`git push` takes the committed files in the working directory and puts them into a remote git repository.

When we push, we send the references and objects, that we have, to the remote repository – and if the remote is unable to do a fast-forward merge on the references, then it will reject the change.

If we have created a branch locally, and want to push that branch to a remote repository, we need to run the `git push` command with certain flags:

```bash
git push -u origin <branchName>
```

We can also add `-v` flag for a verbose output.

```bash
git push -v -u origin <branchName>
```

#### `git fetch`

`git fetch` takes the files in the remote repository and adds them into the local git repository (not to the staging area or a working directory). After using `get fetch`, we need to merge the received files to have them in the staging area and the working directory.

`git fetch -v` is a more verbose version of fetching from remote git repositories.

#### `git pull`

`git pull` is the combination of `git fetch` and `git merge`. It takes the data from the remote repository, adds it to the local git repository and the working directory.

`git pull -v` is a more verbose version of fetching and pulling from remote git repositories.

#### `git remote`

You can connect your local repository to several remote repositories. `git remote` lists all the remote repositories connected to your local repository.

`git remote -v` provides more details about the connected remote repositories. It provides links to remote repositories that are used for fetching and pushing data.

`git branch` by default lists only the local branch. If we want to see all the local and remote branches, we use `git branch -a` command. `git branch -r` lists only the remote branches.

`git branch -vv` will show the tracking branch and the remote branch that it tracks. It will also show the hash and the message of the last commit in the remote branch.

### Deleting the branch of a remote repository remotely, and locally

If we want to delete a remote branch, we can use `git push origin -d <branchName>` command.

Let's say we have a tracking branch and the remote branch, that this branch is tracking, gets deleted. This doesn't mean that the tracking branch gets deleted automatically in the local git repository. First, we run `git remote prune origin` to receive the latest info from the remote repository (we could also use `git remote update origin --prune`). Then, we run this command `git branch -d <branchName>` to get rid of the local tracking branch.

Another command that we can use to delete the local tracking branch, whose remote counterpart was deleted is `git remote update origin --prune`.

Also, `git remote prune` and `git fetch --prune` do the same thing: delete the refs to branches that don't exist on the remote.` git fetch --prune` is the best utility for cleaning outdated branches. It will connect to a shared remote repository and fetch all remote branch refs. It will then delete remote refs that are no longer in use on the remote repository.

### Removing a remote repository

If you want to remove a remote for some reason — you’ve moved the server or are no longer using a particular mirror, or perhaps a contributor isn’t contributing anymore — you can either use `git remote remove <remote>` or `git remote rm <remote>`.

---

## Tags

The tag is the simplest reference in Git. It is simply a reference to a commit. A tag is never changing. That means that we at any time can go back to a commit through a name.

`git tag` will list the tags in the Git repository.

`git tag --list <pattern>` provides the list of tags matching a specific pattern. The `<pattern>` part is optional. For example, `git tag --list 'v-*'` lists the tags that start with **v-**.

Just like we could see more details of a commit using `git show <hash>`, to see more details of a tag, we can use `git show <tag>`.

There are two types of tags, lightweight and annotated.

### Lightweight tags

Lightweight tags are simply a reference to a commit with no additional information.

The tag command looks like this: `git tag <target>` for lightweight tags. For example, `git tag v1.6.2 a233b` will create a lightweight tag pointing at the commit with the prefix a233b.

The `<target>` can also be a reference rather than a hash. For example, `git tag v2.0 master`.

If we omit the target, the tag will be created at HEAD.

### Annotated tags

Annotated tags are full objects in the Git object database. They take a message, and provide additional information. Annotated commits are created by adding `-a`, `-s`, or `-m` to the `git tag` command.

We can create full tag objects by, for instance, attaching a message to the tag. For example, `git tag v3.0 featureBranch -m "pre-release"`.

### Pushing tags to a remote repository

By default, the `git push` command doesn’t transfer tags to remote servers. You will have to explicitly push tags to a shared server after you have created them. This process is just like sharing remote branches — you can run `git push origin <tagname>`.

If you have a lot of tags that you want to push up at once, you can also use the `--tags` option with the `git push` command; `git push origin --tags`. This will transfer all of your tags to the remote server.

`git push <remote> --tags` will push both lightweight and annotated tags. There is currently no option to push only lightweight tags, but if you use `git push <remote> --follow-tags` only annotated tags will be pushed to the remote.

### Deleting tags

`git tag -d <tag>` is used to delete a tag in a local repository.

There are two common variations for deleting a tag from a remote server.

The more intuitive way to delete a remote tag is with this command:

```bash
$ git push origin --delete <tagname>
```

The other option of deleting tags in the remore repository is `git push <remote> :refs/tags/<tagname>`. For example, `git push origin :refs/tags/v1.4-lw`. The way to interpret this is to read it as the null value before the colon is being pushed to the remote tag name, effectively deleting it.

---

## Undoing or redoing work in Git

### `git restore`

If you have modified a file, and want to get rid of that modification, you can use `git restore <fileName>`.

We can use `git restore --staged <fileName>` to remove a file from the staged area and put it into the working directory.

If you use `git restore --staged <fileName>` to remove a file from the staged area to the working directory, be sure that you have at least one commit. This command throws an error, when you try to remove a file from the staging area and there hasn't been any commits.

### `git revert`

If we have a specific commit that introduces a change that we would like to remove, we can use `git revert <hash>`. `git revert <hash>` creates a commit that is the reverse of the past commit. We can also use `git revert HEAD~1`.

### `git reset`

At a surface level, `git reset` is similar in behavior to `git checkout`. Where `git checkout` solely operates on the HEAD ref pointer, `git reset` will move the HEAD ref pointer and the current branch ref pointer.

Git reset has three modes: soft, mixed, and hard.

When the `--soft` argument is passed, the ref pointers are updated and the reset stops there. The Staging Index and the Working Directory are left untouched. As with all `git reset` invocations, in the soft mode, the first action reset takes is to reset the commit tree. So, we just move in time in the commits, but the rest of the areas are left untouched. This is how to use it, `git reset --soft HEAD~1`

The mixed reset is the default behavior when you do not pass a mode to `git reset`. Mixed reset, besides updating HEAD, as soft does, also updates the stage to the targeted place. The most common use case for `reset --mixed` is unstaging files. That is if you have at some point used `git add` to stage a path, and you no longer want that path to be staged, you can use the command `git reset <path>`. You can use `git reset HEAD~1` or `git reset --mix HEAD~1`

The mixed reset updates the commit and the stage areas, with the content of the target ref. Hard reset updates the commit, the stage, and the working directory. This means that not only unsaved work but also work that is not a part of a commit will be lost. This is one of the few ways that Git can overwrite your work in an unrecoverable way. You can use `git reset --hard HEAD~1`, to do this.

One important thing to remember is that no matter what, if you put your data in a commit, you can restore it, even after a hard reset.

### `git clean`

The `git clean` command removes all untracked files from the Git working directory.

The `-n` flag will perform a “dry run” of `git clean`. This will show you which files are going to be removed without actually removing them. It is a best practice to always first perform a dry run of `git clean`.

By default, Git is globally configured to require that `git clean` be passed a "force" flag to initiate. So, we might need to use `git clean -f` or `git clean -force`.

The `-d` flag tells `git clean` that you also want to remove any untracked directories, by default it will ignore directories.

By default git clean `-f` will operate on all the current directory untracked files. Additionally, we can use `git clean -f <path>` which will remove a specific file.

`git clean` has an "interactive" mode that you can initiate by passing the `-i` flag.

---

## Commands helpful for quick changes

### `git stash`

The `git stash` command takes your uncommitted changes (both staged and unstaged) and saves them away for later use.

You can reapply previously stashed changes with `git stash pop`. Popping your stash removes the changes from your stash and reapplies them to your working copy.

Note that by default Git won't stash changes made to untracked or ignored files. Adding the `-u` flag (or `--include-untracked`) tells `git stash` to also stash your untracked files. If you include `-a` flag (or `--all`), `git stash` will consider both untracked and ignored files.

You aren't limited to a single stash. You can run `git stash` several times to create multiple stashes, and then use `git stash list` to view them. By default, stashes are identified simply as a "WIP" – work in progress – on top of the branch and commit that you created the stash from. After a while it can be difficult to remember what each stash contains. To provide a bit more context, it's good practice to annotate your stashes with a description, using `git stash save "message"`.

By default, git stash pop will re-apply the most recently created stash: `stash@{0}`. You can choose which stash to re-apply by passing its identifier as the last argument, for example:

```bash
git stash pop stash@{2}
```

You can view a summary of a stash with `git stash show`. Or pass the `-p` flag (or `--patch`) to view the full diff of a stash. You can also choose to stash just a single file, a collection of files, or individual changes from within files. If you pass the `-p` flag (or `--patch`) to `git stash`, it will iterate through each changed "hunk" in your working copy and ask whether you wish to stash it. You can answer

- `y` - yes, stash it
- `no` - no, don't stash it
- `?` - help
- `q` - quit
- `/` - search for a hunk by regex
- `s` - split this hunk into smaller hunks

If the changes on your branch diverge from the changes in your stash, you may run into conflicts when popping or applying your stash. Instead, you can use `git stash branch <branchName> stash@{<number>}` to create a new branch to apply your stashed changes to. This checks out a new branch based on the commit that you created your stash from, and then pops your stashed changes onto it.

If you decide you no longer need a particular stash, you can delete it with `git stash drop stash@{<number>}`.

Or you can delete all of your stashes with `git stash clear`.

Note that the stash is local to your Git repository; stashes are not transferred to the server when you push.

### `git worktree`

A Git worktree is a linked copy of your Git repository, allowing you to have multiple branches checked out at a time. A worktree has a separate path from your main working copy, but it can be in a different state and on a different branch. The advantage of a new worktree in Git is that you can make a change unrelated to your current task, commit the change, and then merge it at a later date, all without disturbing your current work environment.

In its simplest form, `git worktree add <path>` automatically creates a new branch whose name is the final component of `<path>`, which is convenient if you plan to work on a new topic. For instance, `git worktree add ../hotfix` creates new branch **hotfix** and checks it out at **path ../hotfix**. To instead work on an existing branch in a new worktree, use `git worktree add <path> <branch>`.

It's best practice to add the new worktree outside of your main repository.

If you want to give your branch a different name, then you can use the `-b` flag with the `add` command:

```bash
git worktree add -b customName ../new-worktree-folder
```

View the list of worktrees with `git worktree list`.

Another thing to be aware of is that you can't checkout the same branch in more than one working tree.

The command used to remove the worktree is `git worktree remove ../new-worktree-folder`. If you have uncommitted changes in the linked working tree, git will block you from removing it. You can use `--force` to force the removal, if you're sure you want to lose the uncommitted changes.

---

## Renaming things in GIT

### Renaming a repository

To rename a remote repository we can use `git remote rename <old-name> <new-name>`. For example, to change the remote name from "origin" to "destination", we use `git remote rename origin destination`

### Renaming a file in GIT

If you want to rename a file in Git, you can run something like:

```bash
git mv file_from file_to
```

This is equivalent to running something like this:

```bash
$ mv README.md README
$ git rm README.md
$ git add README
```

---

## Removing files from a GIT repository

To remove a file from a GIT repository, you have to remove it from your tracked files (more accurately, remove it from your staging area) and commit after the removal of the file. The `git rm <file>` command removes a file from the working directory and the staged area. After this command, you can commit the changes and the file will be removed from the git repository.

If you want to remove a file only from the staging area, and make it untracked, use the `git rm --cached <file>` command.

---

## .gitignore

Git comes with a solution that can help us avoid accidentally cluttering up our repositories. Git comes with a feature that allows us to put paths into a file called **.gitignore**, and files contained in here will be ignored when we stage items for committing. The **.gitignore** file only prevents untracked files from being added to the repository - it doesn't stop tracking files that are already being tracked.

A git ignore file contains a list of patterns that are applied from top to bottom. For example, this would ignore all the png files:

```bash
# .gitignore
# Exclude all pngs
*.png
```

We can prefix lines with a `!` to make them an inclusion rather than an exclusion.

```bash
# .gitignore
# Exclude all pngs
*.png

# Include pngs in the "images/" directory
!images/*.png
```

This could also have been achieved with a separate **.gitignore** file inside of the **images** folder containing only the line `!*.png`. This would have the effect of saying "in this folder and the following, png files are allowed no matter what the repository otherwise believes". Thus, we can have an arbitrary amount of git ignore files placed around in our directory structure. As with many other aspects of Git, this adds complexity, and we should be disciplined around adding ignore files outside of the root.

Here is another example `.gitignore` file:

```bash
# ignore all .a files
*.a

# but do track lib.a, even though you're ignoring .a files above
!lib.a

# only ignore the TODO file in the current directory, not "subdir/TODO"
/TODO

# ignore all files in any directory named "build"
build/

# ignore doc/notes.txt, but not "doc/server/arch.txt"
doc/*.txt

# ignore all .pdf files in the "doc/" directory and any of its subdirectories
doc/**/*.pdf
```

Let's say you have committed a file named "file1.txt", and then added `*.txt` to the **.gitignore** file. Even though the txt files that you'll create in your working directory will be ignored, Git will still track the file1.txt file, as it was committed and is now a tracked file. If you want the file1.txt file to be ignored, just like other txt files, then you need to run `git rm --cached` to remove it from the staging area.

GitHub maintains a fairly comprehensive list of good `.gitignore` file examples for dozens of projects and languages at https://github.com/github/gitignore if you want a starting point for your project.

---

## .gitkeep

Git by default ignores empty folders in a repository. If you try to push an empty folder, although it will exist in your local machine, nothing will go into your branch. If we want to override this behavior, we can create an empty **.gitkeep** file in that empty directory. This makes sure that the otherwise empty directory is pushed to the remote Git repository. Please be aware that this is not a GIT feature. It is just a common practice to name a file, which is created for the sake of pushing an empty folder to a remote git repository, as **.gitkeep**.

---

## Forking

Forking is usually in open source projects. It lets independent developers to work on and contribute to an open source project. The way it works is

- we find a project and fork it, which means we get the copy of the project on our remote repository server.
- Then, we use `git clone <link_to_copy_on_our_remote_repo>`. This creates a local copy which is linked to the remote repository where we have the fork (copy) of the project.
- Then, we create a branch to add our feature.
- After adding the feature, we make a commit and push our branch to the remote repository.
- Then, we make a pull request (on the website, for example Github) to the original repository, so that our addition could be pulled into the project.
- After our pull request is accepted, the added branch gets added to the original repository. Then, the maintainer of the original repository could check our code, and if everything is OK, could merge our branch with the main branch of the original repository.

When we clone the remote repository (which is the copy, not the original) to our local working space, our local repository doesn't get linked with the original repository. It only has the link with our remote repository. However, we might want to pull from the original repository. So, it's better to have a link to the original repository, as well. Thus, forking requires two remotes—one for the original repository, and one for the developer’s personal server-side repository. While you can call these remotes anything you want, a common convention is to use `origin` as the remote for your forked repository (this will be created automatically when you run `git clone`) and `upstream` for the original repository.

```bash
git remote add upstream <link_to_the_original_remote_repo>
```

This will let you easily keep your local repository up-to-date as the official project progresses. Note that if your upstream repository has authentication enabled (i.e., it's not open source), you'll need to supply a username, like so:

```bash
git remote add upstream <user@link_to_the_original_remote_repo>
```

---

## Submodules

Git submodules allow you to keep a Git repository as a subdirectory of another Git repository. A Git submodule is a record within a host Git repository that points to a specific commit in another external repository. Submodules are very static and only track specific commits. Submodules do not track Git refs or branches and are not automatically updated when the host repository is updated. When adding a submodule to a repository a new **.gitmodules** file will be created. The **.gitmodules** file contains metadata about the mapping between the submodule project's URL and local directory.

### Adding submodule locally

We might have to deal with submodules in various cases. Let's say we initialize a repository and inside it we want to have a submodule. Let's assume that we don't want to link this to an external repo. We just want to start this submodule from scratch. So, first, we can `git init` to initialize the repository. Then, create a folder in this repository, `cd` into it and `git init` here again. At this point, we just have 2 repositories, one inside the other. The second one is not really a submodule yet. To make it a submodule, we `cd` back into the parent repo, and run `git submodule add <path_to_folder>`. This turns the second git repository into a git submodule. Now, we commit in the parent repository, and this finalizes the addition of submodules into our repository.

### Making one remote repository a submodule of another repository

In the above case, we just created 2 repositories locally, and made one the submodule of the other one. However, we might want to clone some remote repositories, and make one the submodule of the other one. To do this, we first run `git clone <link_to_a_repo>` for one repository. Then, while we are inside this newly added git repository, we run `git submodule add <link_to_the_other_repo>`. This, adds the second repository as a submodule into the first repository. Now, we commit in the parent repository, and this finalizes making one remote repository as a submodule of another repository.

#### Pushing to a remote repository and its submodule

Now, if make changes in the submodule, and in the parent repository, we have to push these changes separately. If we navigate to the parent repository, and run `git push origin`, we only push updates to the parent repository. If we want to push the changes to the submodule, we need to navigate locally into the submodule repository, and run `git push`. We need to remember that even if one repository is inside of the other repository, they are still different repositories.

### Cloning a remote repository with its submodule

We can use 2 ways to clone a remote repository with its submodule:

- One way is to first use the link to the repository, and run the usual `git clone <link>` command. This copies the remote repository with the folder for the submodule. However, the folder of the submodule will be empty. To populate the folder for the submodule, we run `git submodule init` and `git submodule update` commands in the parent repository.

- The other way is to use `git clone --recurse-submodules <link>` command. This clones the parent repository, and automatically initializes and populates the folders for submodules.

### How to update a submodule to pull the changes in the submodule

Let's say we have a parent repository and a submodule. Both are linked to remote repositories. What if there are some changes in a remote repository linked to the submodule, and we want our submodule to represent that latest state of a remote repository. We need to run `git submodule update --remote` in the parent repository to pull in the changes in the submodule.

Remember, we can also navigate into the submodule repository and use `git fetch` or `git merge`, but to do it in one command from a parent repository, the above option is how we do it.

### Deleting a submodule

To delete a submodule

- first, we get rid of the submodule repository, using `git rm <submodule_repo>`,
- second, we get rid of the folder for the deleted submodule in the **modules** folder,
- third, we delete the relevant parts from the **.git/config** file (usually, the config file has a part for a submodule with the link to a remote repository).

---

## Subtrees

Git sub­trees are an alter­na­tive to sub­mod­ules. Some devel­op­ers pre­fer them because it’s faster to clone a project and get the shared code. Sub­trees allow you to include anoth­er repos­i­to­ry as a sub­di­rec­to­ry in a project. Unlike Sub­mod­ules, Sub­trees don’t cre­ate con­fig­u­ra­tion files or require mul­ti­ple steps to ini­tial­ize and fetch the includ­ed repository’s contents.

To add a subtree, we navigate to a folder where we want to have the git repository, and we use `git subtree add <link_to_remote_repo> <branch_from_remote_repo>`.

Instead of navigating to a sub-folder, we can run this command with `--prefix` in the parent repository: `git subtree add --prefix <folder_for_subtree_repo> <link_to_remote_repo> <branch_from_remote_repo>`

The above command adds the remote repository as a subtree, and when we run `git log`, we see all the commits from the subtree repository. However, we might not want to see all the commits from the subtree repository. If we want to squash all the commits into one commit, we can use `git subtree add --prefix <folder_for_subtree_repo> --squash <link_to_remote_repo> <branch_from_remote_repo>` command. If we dis­play the log of the project, we’ll see the addi­tion of this repos­i­to­ry and its squashed com­mits as a merge commit.

To update the sub­tree repos­i­to­ry we need to run `git subtree pull --prefix <folder_for_subtree_repo> --squash <link_to_remote_repo> <branch_from_remote_repo>`.

Unlike git submodules, when you make a commit in a subtree repository, that commit will appear in the history of the parent repository. To push new commits to a subtree, we need to run `git subtree push --prefix <folder_for_subtree_repo> <link_to_remote_repo> <branch_from_remote_repo>`.

---

## Some more GIT commands

### `git rev-parse`

If we want to see the hash value of a branch or tag, we can use the `git rev-parse` command. For example, `git rev-parse master`.

`git rev-parse` could also tell us the topmost GIT directory. Git stores all its information in a **.git** file and only uses it to know about all the tracked files. The `--show-top` level gives the root directory of your current Git repository.

If you are present in a nested directory and want to know the number of levels you want to get to the top level then you can use the option `--show-cdup`.

### `git ls-tree`

`git ls-tree` command lists the contents of a given tree object. For example, `git ls-tree HEAD`, `git ls-tree main`, `git ls-tree <hash_of_a_tree_object>`.

To recursively show the contents of a tree object (in other words, to also see the files in the subdirectory), we can use `-r` flag with `git ls-tree`.

To see the sizes of blob object, we can use `-l` flag.

To see the sizes of blob and tree objects, we use `-l` and `-r` together. For example, `git ls-tree -rl HEAD`.

---

## Configurations

Git supports three levels of configurations: system, user, and repository local. Each grouping overwrites any duplicate entries from the previous.

Using the flags `--global` and `--system`, we can set or read user or system configurations, rather than the default repository local configurations.

To read the local configuration for the email of an author of a git repository, we can use below commands:

```bash
git config user.email
```

or

```bash
git config --local user.email
```

We can also obtain the same information with the flag `--show-origin`.

```bash
git config --show-origin user.email
```

The first thing you should do when you install Git is to set your user name and email address. This is important because every Git commit uses this information, and it’s immutably baked into the commits you start creating:

```bash
git config --global user.name "John Doe"
git config --global user.email johndoe@example.com
```

Or:

```bash
git config user.name <someName>
git config user.email <someEmail@email.com>
```

### Checking the configurations

To check what configurations you have locally, you can use the command `cat .git/config`. `.git/config` is the directory and file where git stores configurations, and `cat` is the bash command to output the content of a file.

Another command to use, to see all the configurations is this:

```bash
git config --list
```

You can view all of your settings and where they are coming from using:

```bash
git config --list --show-origin
```

### Changing the default branch name

By default Git will create a branch called _master_ when you create a new repository with `git init`. From Git version 2.28 onwards, you can set a different name for the initial branch.
To set _main_ as the default branch name do:

```bash
git config --global init.defaultBranch main
```

---

## Aliases

In Git, we can use aliases to construct shortcuts or extend Git’s functionality. We can either use commands that are native to Git or invoke external commands. There is no direct alias command, but we can use `git config` to set aliases. Note that this also means that we can have differently scoped aliases.

Here is how to make an alias:

```bash
# This allows us to use `git l` as a shortcut to this long command
git config --local alias.l "log --oneline --decorate --graph --all"
```

We can add a shortcut to running an external command. We add an exclamation mark at the beginning of the alias to signal that it is not a Git command we are running.

```bash
git config --local alias.ll '!ls -al'
```

This is useful if you write your own tools that work with a Git repository. We can demonstrate by aliasing `git visual` to run `gitk`:

```bash
$ git config --global alias.visual '!gitk'
```

Here is another example:

```bash
git config --local alias.helloworld '!f() { echo "Hello World"; }; f'
```

And we can make our scripts take arguments.

```bash
$ git config --local alias.helloperson '!f() { echo "Hello, ${1}"; }; f'
$ git helloperson Phillip
# Hello, Phillip
```

Here are a couple more examples you may want to set up:

```bash
$ git config --global alias.co checkout
$ git config --global alias.br branch
$ git config --global alias.ci commit
$ git config --global alias.st status
```

This means that, for example, instead of typing `git commit`, you just need to type `git ci`.

If we want to delete an alias, we can use `git config --local --edit` command to edit the configurations. Another option is to use this command:

```bash
git config --local --unset alias.<some_alias>
```

---

## Getting help about git commands

If you ever need help while using Git, there are three equivalent ways to get the comprehensive manual page (manpage) help for any of the Git commands:

```bash
git help <command>
git <command> --help

# for shorter help page
git <command> -help
git <command> -h
```

For example, you can get the manpage help for the `git config` command by running this:

```bash
git config -help
git config -h
```
