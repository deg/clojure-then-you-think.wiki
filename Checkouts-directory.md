# Checkouts

A technique for developing libraries

## Keywords

[[Development|key:development]], [[Libraries|key:libraries]], [[Leiningen|key:leiningen]]

## The problem

The Clojure ecosystem strongly encourages us to write single-purpose libraries, rather
than monolithic framemworks. This means that if you are working on a project of any real
size, you should probably split sections off into their own libraries.

Your main project will then depend on these new libraries. More precisely, it will
depend on a particular version of each library.

If you are simultaneously coding your main project and one or more libraries, this can
quickly get confusing.

## The solution

To make this work better, you can do a few things. Let's discuss [snapshot versions](#snapshot-versions), [lein install](#lein-install), and the [checkouts directory](#checkouts-directory).
 
### Snapshot versions

Clojure libraries usually have version numbers consisting of three integer fields,
separated by periods (`"3.0.47"`). Often, this numbering follows
[semantic versioning][semver] guidelines.

Library versions can also be suffixed with the `"-SNAPSHOT"`,
e.g. `"3.0.48-SNAPSHOT"`. This has a special meaning to [Leiningen](lein) and the other
build tools: It says that this version is still changinge. If your project depends on a
snapshot version of a library, Leiningen will check for new versions daily.

For loosely-coupled or slowly-changing libraries, this is often a sufficient solution.

_Important note:_ Snapshot dependencies are intrinsically unstable. A library snapshot
may point to a completely different version tomorrow, or next year. Any version of your
project that needs to remain unchanged (whether for deployment or repeatable testing)
must not depend on snapshot versions of any libraries.

### Lein install

Normally, Leiningen finds dependencies online, downloading them from [Clojars] or
[Maven]. But, if you are developing a library, you need to test it locally before you
deploy. You can install a project directly into your computer's local cache with the
command `lein install`.  You will then need to 

###Checkouts directory



#### ClojureScript


## Exploring further

You can help expand this article if you can write about:

- [[Workflows for reloading]]
- [[Better ways to deal with deployment?]]
- [[How is this done in Boot?]]
- [[How does Clojure use Maven? How can we leverage knowledge of this underlying tool?]]
- [[Are there other techniques for library authors?]]
- [[Is Semantic Versioning the best solution for small, interacting, libraries?]]

## References

[clojars]: https://clojars.org
[lein]: https://leiningen.org
[maven]: http://search.maven.org
[semver]: http://semver.org

