# On GitHub
Use GitHub to [compare code between branches](https://github.com/googlesamples/android-architecture/compare/master).

# From command line
Use git to show differences between branches. For example:


```
$ git checkout todo-mvp
$ git difftool -d todo-mvp-clean
```

If your `difftool` can handle directory diffs, which is what the `-d` parameter does, comparing samples is simple. Here's a screenshot using <code>[meld](http://meldmerge.org/)</code> showing `todo-mvp-clean` on the left, and `todo-mvp` on the right.


![Meld in directory diff mode](https://raw.githubusercontent.com/wiki/googlesamples/android-architecture/images/dirdiff.png "Meld")

Double-clicking on a file opens a file diff view:

![Meld in file diff mode](https://raw.githubusercontent.com/wiki/googlesamples/android-architecture/images/filediff.png "Meld")
