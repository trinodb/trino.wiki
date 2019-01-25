# Update GitHub and local clone

### 1. Rename your existing fork of Presto
In the settings tab (e.g., `https://github.com/YOUR_GITHUB_ID/presto/settings`) of your existing of Presto fork, change the `Repository name` from `presto` to `facebook-presto` and click `Rename`.
[[/images/ChangeRepositoryName.png|Change Repository Name]]

### 2. Create a fork the new Presto repository
You can fork at https://github.com/prestosql/presto/fork.  Since you renamed your existing Presto fork, the new fork should be named `presto`.  This way you will not need to update the URL to your fork in Git client software.

### 3. Update `upstream` git remote URL
In the existing clone of your git repository, you should have two remote repositories.  You can see remotes by running the following:
```
git remote -v
```
```
origin	git@github.com:YOUR_GITHUB_ID/presto.git (fetch)
origin	git@github.com:YOUR_GITHUB_ID/presto.git (push)
upstream	git@github.com:prestodb/presto.git (fetch)
upstream	git@github.com:prestodb/presto.git (push)
```

The first is normally named `origin` and tracks your fork of Presto.  The second is normally named `upstream` and tracks the master Presto repository.  If you do not have an `upstream` remote, skip this section.

To update the URL for the master Presto repository run the following:
```
git remote set-url upstream git@github.com:prestosql/presto.git
```

Finally, verify the URL was successfully changed from `prestodb` to `prestosql`:
```
git remote -v
```
```
git remote -v
origin	git@github.com:YOUR_GITHUB_ID/presto.git (fetch)
origin	git@github.com:YOUR_GITHUB_ID/presto.git (push)
upstream	git@github.com:prestosql/presto.git (fetch)
upstream	git@github.com:prestosql/presto.git (push)
```

### 4. Push your existing branches to your new fork
Checkout your existing `feature_branch`.
```
git checkout feature_branch
```
Push the branch to your new fork.
```
git push --set-upstream origin feature_branch
```

### 5. Create pull requests
Once your branches have been pushed, you can create pull requests from the branches tab in your fork (e.g, `https://github.com/YOUR_GITHUB_ID/presto/branches`).


# Rebase Branch

## Overview

When Presto was moved from the `com.facebook.presto` Java package to the `io.prestosql` package, all files had to be moved, and all import statements updated.  When rebasing a change that was originally created against the `com.facebook.presto` package, the rebase will result in conflicts for all `import` declarations.  To simplify this process we recommend that you take a multi-step approach to rebasing your work.

High level summary:

1. First, rebase the change onto the last commit using the `com.facebook.presto` package (before the repackaging). This eliminates any conflicts that may have occurred before the code was repackaged.
2. Next, rebase the change onto the first commit using the `io.prestosql` package.  This ensures that conflicts are limited to only moved files and `import` changes.
3. Finally, rebase the change onto the current master commit.

### Git Configuration

Since Java package rename involved moving all the files, `git` will not detect cherry pick/rebase changes correctly by default.
Configure `git` to detect file renames when many files are changed within single commit:
```
git config merge.renameLimit 0
```

Once all of your work is rebased to `io.prestosql`, you should unset this property, to improve merge speed:
```
git config --unset merge.renameLimit
```

### Backup your branch

Always create a backup branch before starting this process.  That way if the rebase goes really wrong, or you type the wrong command you can always start over.

Create a backup branch:
```
git branch your_branch_backup your_branch
```
This will create a branch named `your_branch_backup` containing your existing work.


## Rebase simple branch

If you have a small change, or a change containing a single commit, we recommend you use the following simple three step approach.

### 1. Rebase on last `com.facebook.presto` commit

Rebase your existing branch on the last `com.facebook.presto` commit:
```
git rebase facebook-last
```

Build the branch to verify that there are no existing problems.  You may want to run the tests to verify that everything is working before continuing.

### 2. Rebase on first `io.prestosql` commit

Rebase your existing branch on the last `com.facebook.presto` commit:
```
git rebase prestosql-first
```

Build the branch to verify that there are no existing problems. Since there are only import changes, you should not need to run the tests:

```
./mvnw clean install -DskipTests
```

### 3. Rebase the branch onto current master

Rebase onto `master`, as usual:

```
git rebase master
```

Build the branch to verify that there are no existing problems.  Run the tests to verify everything is still working.


## Rebase complex branch

For large changes, with many commits, file renames, or import changes, rebasing the work one commit at a time will simplify the work.  Since each commit is moved one at a time,
if there is a problem you simply backup one commit and try again.  This also allows you to pause the rebase work to do something else.


### 1. Rebase on last `com.facebook.presto` commit

Rebase your existing branch on the last `com.facebook.presto` commit:
```
git rebase facebook-last
```

Build the branch to verify that there are no existing problems.  You may want to run the tests to verify that everything is working before continuing.

### 2. Rename existing branch

```
git branch -m your_branch fb_your_branch
```

### 3. Get list of commits to cherry pick

Record the list of commits that need to be migrated:

```
git log --oneline fb_your_branch...facebook-last
```

Save list somewhere. Note that they are in reverse order, so you will need to cherry pick starting from the last one.

### 4. Checkout a new branch

Create a new empty branch for your commits.
```
git checkout -b your_branch prestosql-first
```

### 5. Migrate commits to new branch one-at-a-time

We will move each commit one at a time to reduce conflicts. This will reduce conflicts and allows you to throw away and redo the rebase of a single commit, or stop in the middle of the process, if necessary.

Basic cherry pick performs a normal merge, which may work, but can result in many conflicts on import statements:
```
git cherry-pick commit_id
```

Alternatively, you can have Git automatically pick changes from `prestosql-first` on a conflict.  What typically happens is your changes to the imports are ignored, so you have to adjust them by hand. The easiest way is to open IntelliJ and build the project, which will find all the errors.

```
git cherry-pick --strategy-option ours commit_id
```

If you have deleted or renamed a file in the commit, the `cherry-pick` will stop with a conflict warning for these files.  Typically, this can simply resolved by use `git rm` to remove the deleted file, or the source of the file rename.

After migrating each commit, build on the command line using Maven. Since there are only import changes, you should not need to run the tests:

```
./mvnw clean install -DskipTests
```

Things that will cause problems:

* `pom.xml` changes that add dependencies on `com.facebook.presto` artifacts
* Renamed or deleted files

### 7. Rebase the branch onto master

Rebase onto `master`, as usual:

```
git rebase master
```

Build the branch to verify that there are no existing problems.  Run the tests to verify everything is still working.
