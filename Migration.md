### 1. Rename your existing fork of Presto
In the settings tab (e.g., `https://github.com/YOUR_GITHUB_ID/facebook-presto/settings`) of your existing of Presto fork, change the `Repository name` from `presto` to `facebook-presto` and click `Rename`.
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