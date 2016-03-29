We use git branches to define the dependencies between different samples. 

## Master
The `master` branch should be considered read-only and will contain the stable code to be consumed by the users. Only the core maintainers of the repo will commit to this branch.

## Dev branches
Each active and future sample has a development branch (`dev-todo-mvp`, `dev-todo-mvp-dagger`, etc.), where changes are pushed to before being released on the master branch.

### Dependencies
Except `todo-mvp`, every sample depends on another sample. This is done so that changes to a sample can be replicated across its dependants. 

Here's a dependency graph:

* todo-mvp
   * todo-mvp-loaders
     * todo-mvp-contentproviders
   * todo-databinding

A change to todo-mvp must be merged into `todo-mvp-loaders` and `todo-databinding` so when this happens, the project maintainers will do something similar to:

```
$ git checkout dev-todo-mvp-loaders
```

Make sure it's up-to-date:
```
$ git pull 
```

Merge:
```
$ git merge origin/dev-todo-mvp
```

This merge will probably contain conflicts. Remember that everything in `androidTest*/` will probably have to be merged in, whereas classes under `test/` are sample-specific.
```
$ git mergetool
# resolve, resolve, resolve
$ git commit
$ git push origin dev-todo-mvp-loaders
```

After this, `dev-todo-mvp-contentproviders` can be merged with `dev-todo-mvp-loaders`.




