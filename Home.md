NullAway is a tool to help eliminate `NullPointerException`s in Java code, built as a plugin to [Error Prone](https://errorprone.info) so that it runs on every build.  [The README](https://github.com/uber/NullAway/blob/master/README.md) covers what NullAway is and how to add it to a Gradle build.  These pages cover what comes after that first build.

### Getting NullAway running

* [Installation](https://github.com/uber/NullAway/blob/master/README.md#installation) covers the Gradle setup and the annotations to depend on.
* [[Compatibility]] states which JDK and Error Prone versions each NullAway version needs, and the combinations that do not work.
* [[Adopting NullAway]] gives the order to switch an existing codebase on, and the two migrations that come later.
* [[Configuration]] lists every command-line flag, and shows how to wire NullAway into Maven, Bazel, and other build systems.
* [[Suppressing Warnings]] covers `@SuppressWarnings`, `castToNonNull`, and auto-suppressing the warnings an existing codebase starts with.

### Writing the annotations

* [[Supported Annotations]] lists the `@Nullable`, `@Initializer`, `@Contract`, and field-contract annotations NullAway reads.
* [[JSpecify Support]] covers JSpecify annotations, JSpecify mode for generics, and the two optional Error Prone checks NullAway ships.

### When NullAway reports something

* [[Error Messages]] explains every message NullAway emits, what causes it, and how to fix it.
* [[Deliberate Unsoundness]] lists the null dereferences NullAway knowingly does not catch, and why.
* [[Maps]] explains what NullAway concludes from `containsKey`, `get`, and `put`.
* [[Stream Handling]] covers nullness through `filter`, and through callbacks in `java.util.stream` and RxJava.

### Internals

* [[How NullAway Works]] describes the dataflow analysis, the handler mechanism, and the JSpecify implementation.
