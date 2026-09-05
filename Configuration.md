## Command-Line Options

The NullAway checker takes multiple configuration flags, in the format of [Error Prone's Command-Line Flags](http://errorprone.info/docs/flags). Before version 0.12.3, NullAway throws an error immediately upon loading if the `-XepOpt:NullAway:AnnotatedPackages` flag is not specified.  In versions 0.12.3 and after, NullAway requires exactly one of either the `-XepOpt:NullAway:AnnotatedPackages` flag or the `-XepOpt:NullAway:OnlyNullMarked` flag (see below).

The following flags are supported.  A flag that takes a list accepts multiple values as a comma-separated list.  Two removed flags are listed too, for readers who still have them in a build file.

| Option | Documented under |
| --- | --- |
| `AcknowledgeAndroidRecent` | [Acknowledge Android "Recent" Nullability Annotations](#acknowledge-android-recent-nullability-annotations) |
| `AcknowledgeLibraryModelsOfAnnotatedCode` | [Acknowledge Library Models of Annotated Code (removed)](#acknowledge-library-models-of-annotated-code) |
| `AcknowledgeRestrictiveAnnotations` | [Acknowledge More Restrictive Annotations from Third-Party Jars](#acknowledge-more-restrictive-annotations-from-third-party-jars) |
| `AnnotatedPackages` | [Annotated Packages](#annotated-packages) |
| `AssertsEnabled` | [Acknowledge Assertions As Dynamic Checks](#acknowledge-assertions-as-dynamic-checks) |
| `AutoFixSuppressionComment` | [Suggest Suppressions](#suggest-suppressions) |
| `CastToNonNullMethod` | [Specify `castToNonNull` Method](#specify-casttononnull-method) |
| `CheckContracts` | [Contract Checking](#contract-checking) |
| `CheckOptionalEmptiness` | [Optional Emptiness Check](#optional-emptiness-check) |
| `CheckOptionalEmptinessCustomClasses` | [Optional Emptiness Check](#optional-emptiness-check) |
| `CustomContractAnnotations` | [Custom Contract Annotations](#custom-contract-annotations) |
| `CustomGeneratedCodeAnnotations` | [Custom Generated Code Annotations](#custom-generated-code-annotations) |
| `CustomInitializerAnnotations` | [Custom Initializer Annotations](#custom-initializer-annotations) |
| `CustomNonnullAnnotations` | [Custom Nullability Annotations](#custom-nullability-annotations) |
| `CustomNullableAnnotations` | [Custom Nullability Annotations](#custom-nullability-annotations) |
| `ErrorURL` | [Custom Error URL](#custom-error-url) |
| `ExcludedClassAnnotations` | [Excluded Class Annotations](#excluded-class-annotations) |
| `ExcludedClasses` | [Excluded Classes](#excluded-classes) |
| `ExcludedFieldAnnotations` | [Excluded Field Annotations](#excluded-field-annotations) |
| `ExhaustiveOverride` | [Perform Exhaustive Override Checks](#perform-exhaustive-override-checks) |
| `ExternalInitAnnotations` | [External Init Annotations](#external-init-annotations) |
| `ExtraFuturesClasses` | [Extra Futures Classes](#extra-futures-classes) |
| `FixSerializationConfigPath` | [Fix Serialization](#fix-serialization) |
| `HandleTestAssertionLibraries` | [Assertions in Test Libraries](#assertions-in-test-libraries) |
| `HandleWildcardGenerics` | [Handle Wildcard Generics](#handle-wildcard-generics) |
| `IgnoreLibraryModelsFor` | [Library Models](#library-models) |
| `JarInferEnabled` | [JarInfer Models](#jarinfer-models) |
| `JSpecifyExperimental` | [JSpecify Experimental Features](#jspecify-experimental-features) |
| `JSpecifyJDKModels` | [JSpecify JDK Models](#jspecify-jdk-models) |
| `JSpecifyMode` | [JSpecify mode](#jspecify-mode) |
| `KnownInitializers` | [Known Initializers](#known-initializers) |
| `LegacyAnnotationLocations` | [Legacy Annotation Locations (removed)](#legacy-annotation-locations) |
| `OnlyNullMarked` | [Only `@NullMarked` (Version 0.12.3 and after)](#only-nullmarked-version-0123-and-after) |
| `SerializeFixMetadata` | [Fix Serialization](#fix-serialization) |
| `SerializeFixMetadataVersion` | [Fix Serialization](#fix-serialization) |
| `SuggestSuppressions` | [Suggest Suppressions](#suggest-suppressions) |
| `SuppressionNameAliases` | [Suppression Name Aliases (Version 0.12.8 and after)](#suppression-name-aliases-version-0128-and-after) |
| `TreatGeneratedAsUnannotated` | [Treat Generated As Unannotated](#treat-generated-as-unannotated) |
| `UnannotatedClasses` | [Unannotated Classes](#unannotated-classes) |
| `UnannotatedSubPackages` | [Unannotated Sub-packages](#unannotated-sub-packages) |
| `WarnOnGenericInferenceFailure` | [Warn on Generic Inference Failures](#warn-on-generic-inference-failures) |

### Annotated Packages

  - `-XepOpt:NullAway:AnnotatedPackages=...`

**Type:** comma-separated list of package prefixes, in [restricted regexp syntax](#restricted-regexp-package-patterns).  **Default:** none; exactly one of this option and `OnlyNullMarked` must be passed.

The list of packages that should be considered properly annotated according to the NullAway convention (every possibly null parameter / return / field annotated `@Nullable`).  E.g., `-XepOpt:NullAway:AnnotatedPackages=com.foo,org.bar`.

Passing neither this option nor [`OnlyNullMarked`](#only-nullmarked-version-0123-and-after), or passing both, fails the build as NullAway loads:

```text
DO NOT report an issue to Error Prone for this crash!  NullAway configuration is incorrect.  Must either specify annotated packages, using the -XepOpt:NullAway:AnnotatedPackages=[...] flag, or pass -XepOpt:NullAway:OnlyNullMarked (but not both).  See https://github.com/uber/NullAway/wiki/Configuration for details. ...
```

### Only `@NullMarked` (Version 0.12.3 and after)

  - `-XepOpt:NullAway:OnlyNullMarked=true`

**Type:** boolean.  **Default:** `false`.

This option indicates that the `AnnotatedPackages` flag has been deliberately omitted, and that NullAway can proceed with only treating `@NullMarked` code as annotated, in accordance with the JSpecify specification.  If this option is passed, the `AnnotatedPackages` flag _cannot_ be passed; NullAway fails at startup when both or neither are passed, with the message quoted under [Annotated Packages](#annotated-packages).  Note that even if this flag is omitted (and `AnnotatedPackages` is passed), any `@NullMarked` code will still be treated as annotated.

As JSpecify annotations become more widely adopted, eventually NullAway may remove this flag as it may become unnecessary.

Note also that NullAway performs no checks in `@NullUnmarked` code.  To check that all code has some explicit `@NullMarked` or `@NullUnmarked` annotation, you can use the [`RequireExplicitNullMarking` checker](https://github.com/uber/NullAway/wiki/JSpecify-Support#requireexplicitnullmarking-checker).

### Unannotated Sub-packages

  - `-XepOpt:NullAway:UnannotatedSubPackages=...`

**Type:** comma-separated list of package prefixes, in [restricted regexp syntax](#restricted-regexp-package-patterns).  **Default:** empty.

A list of subpackages to be excluded from the AnnotatedPackages list.  E.g., if all code under `com.foo` packages is properly annotated _except_ for code under `com.foo.baz`, you could use the options `-XepOpt:NullAway:AnnotatedPackages=com.foo -XepOpt:NullAway:UnannotatedSubPackages=com.foo.baz`.

### Unannotated Classes

  - `-XepOpt:NullAway:UnannotatedClasses=...`

**Type:** comma-separated list of fully-qualified class-name prefixes.  **Default:** empty.

A list of classes within annotated packages that should be treated as unannotated.  E.g., if all code under `com.foo` should be treated as annotated except for the class `com.foo.UnAnnot`, you could use the options `-XepOpt:NullAway:AnnotatedPackages=com.foo -XepOpt:NullAway:UnannotatedClasses=com.foo.UnAnnot`.

### Known Initializers

  - `-XepOpt:NullAway:KnownInitializers=...`

**Type:** comma-separated list of fully-qualified method names, without argument types.  **Default:** 22 methods: 20 Android lifecycle methods, `javax.annotation.processing.Processor.init`, and `org.apache.flink.api.common.functions.RichFunction.open`.

The fully qualified name (without argument's, e.g. `android.app.Activity.onCreate`) of those methods from third-party libraries that NullAway should treat as initializers (equivalent to being annotated with an `@Initializer` annotation).

### Excluded Class Annotations

  - `-XepOpt:NullAway:ExcludedClassAnnotations=...`

**Type:** comma-separated list of fully-qualified annotation names.  **Default:** `lombok.Generated`.

A list of annotations that cause classes to be excluded from nullability analysis.  Note that while NullAway does not analyze the code of these classes, it still assumes the APIs are annotated correctly when analyzing callers into methods of the classes.

### Excluded Classes

  - `-XepOpt:NullAway:ExcludedClasses=...`

**Type:** comma-separated list of fully-qualified class-name prefixes.  **Default:** empty.

A list of classes to be excluded from the nullability analysis.  Note that while NullAway does not analyze the code of these classes, it still assumes the APIs are annotated correctly when analyzing callers into methods of the classes.

### Excluded Field Annotations

  - `-XepOpt:NullAway:ExcludedFieldAnnotations=...`

**Type:** comma-separated list of fully-qualified annotation names, in [restricted regexp syntax](#restricted-regexp-package-patterns).  **Default:** 15 annotations from dependency injection, mocking, and test frameworks, including `javax.inject.Inject`, `org.mockito.Mock`, `org.springframework.beans.factory.annotation.Autowired`, and `org.junit.jupiter.api.io.TempDir`.

A list of annotations that cause fields to be excluded from being checked for proper initialization (e.g. `javax.inject.Inject`).

### Custom Nullability Annotations
[Since 0.9.3]

Please note that NullAway requires no configuration to support any annotations with simple name `@Nullable` (such as `javax.annotation.Nullable` or `androidx.annotation.Nullable`) and natively supports a number of other common nullability annotations. The same is true for common variations of `@NonNull`, when relevant. See [Supported Annotations](https://github.com/uber/NullAway/wiki/Supported-Annotations). 

There is also specific optional support for [Android's "Recent" Nullability Annotations](#acknowledge-android-recent-nullability-annotations), which can be configured separately. 

However, if your project uses annotations with non-standard names for nullability, which aren't part of a library NullAway is aware of, you can still specify them by using the following two configuration options:

  - `-XepOpt:NullAway:CustomNullableAnnotations=...`

**Type:** comma-separated list of fully-qualified annotation names.  **Default:** empty; annotations whose simple name is `@Nullable` are recognized without configuration.

A list of annotations that should be considered equivalent to `@Nullable` annotations. Note that any annotation with the simple name `@Nullable`, from any package, will be considered a nullable annotation (and thus doesn't need to be explicitly configured), but names passed to this configuration option must be fully-qualified class names.

  - `-XepOpt:NullAway:CustomNonnullAnnotations=...`

**Type:** comma-separated list of fully-qualified annotation names.  **Default:** empty; annotations whose simple name is `@NonNull`, `@Nonnull`, or `@NotNull` are recognized without configuration.

A list of annotations that should be considered equivalent to `@NonNull` annotations, for the cases where NullAway cares about such annotations (see e.g. [AcknowledgeRestrictiveAnnotations](#acknowledge-more-restrictive-annotations-from-third-party-jars)). Note that any annotation with the simple name `@NonNull`, `@NotNull`, or `@Nonnull`, from any package, will be considered a non-null annotation (and thus doesn't need to be explicitly configured), but names passed to this configuration option must be fully-qualified class names.

### Custom Initializer Annotations

  - `-XepOpt:NullAway:CustomInitializerAnnotations=...`

**Type:** comma-separated list of fully-qualified annotation names.  **Default:** `jakarta.annotation.PostConstruct`, `javax.annotation.PostConstruct`, `org.junit.Before`, `org.junit.BeforeClass`, `org.junit.jupiter.api.BeforeAll`, `org.junit.jupiter.api.BeforeEach`, and `org.springframework.beans.factory.annotation.Autowired`.

A list of annotations that should be considered equivalent to `@Initializer` annotations, and thus mark methods as initializers. Note that any annotation with the simple name `@Initializer`, from any package, will be considered an initializer annotation, but names passed to this configuration option must be fully-qualified class names.

### External Init Annotations

  - `-XepOpt:NullAway:ExternalInitAnnotations=...`

**Type:** comma-separated list of fully-qualified annotation names.  **Default:** `lombok.Builder`.

A list of annotations for classes that are "externally initialized."  Tools like the [Cassandra Object Mapper](https://docs.datastax.com/en/developer/java-driver/3.2/manual/object_mapper/) do their own field initialization of objects with a certain annotation (like [`@Table`](https://docs.datastax.com/en/drivers/java/3.2/com/datastax/driver/mapping/annotations/Table.html)), after invoking the zero-argument constructor. 

For any class annotated with an external-init annotation, we don't check that the _zero-arg constructor_ initializes all non-null fields.

Additionally, these external-init annotations will also be acknowledged if they annotate a _zero-arg constructor_ directly, rather than the full class, with equivalent semantics to `@SuppressWarnings("NullAway.Init")` on that same constructor. Note, however, that external-init annotations will be ignored if they appear in non-zero arg constructors or non-constructor methods (e.g. initializers).

### Acknowledge Assertions As Dynamic Checks

  - `-XepOpt:NullAway:AssertsEnabled=...`

**Type:** boolean.  **Default:** `false`.

By default, NullAway ignores assertions in the analyzed code. The reason for this is that assertions are not guaranteed to be checked at runtime.

Thus, in the following code:

```java
T1 t1 = new T1();
assert t1.obj != null;
t1.obj.toString();
```

Whether `t1.obj` can or can't be `null` at the point `toString()` is called on it depends on the way the code is run and whether or not `assert` statements are being checked by the JVM (usually they are not in production runs). By default, NullAway assumes `assert` statements won't always be there at runtime, and thus it doesn't rely on nullness checks within assertions. 

Setting `AssertsEnabled=true` overrides this behavior and makes NullAway assume that assertions will always be enabled at runtime (e.g. that the code will always be run with `-enableassertions` being passed to the JVM).

### Treat Generated As Unannotated

  - `-XepOpt:NullAway:TreatGeneratedAsUnannotated=...`

**Type:** boolean.  **Default:** `false`.

If set to `true`, NullAway treats any class annotated with `@Generated` as if its APIs are unannotated when analyzing uses from other classes.  It also does not perform analysis on the code inside `@Generated` classes.  If you can modify the code generator such that at least the APIs of `@Generated` classes are annotated correctly, we recommend using the `-XepOpt:NullAway:ExcludedClassAnnotations` option instead.

### Custom Generated Code Annotations

  - `-XepOpt:NullAway:CustomGeneratedCodeAnnotations=...`

**Type:** comma-separated list of fully-qualified annotation names.  **Default:** empty; an annotation whose simple name is `Generated` is always matched.

A list of annotations that should be considered as marking code as generated.  Note that any annotation with the simple name `@Generated`, from any package, will be considered marking code as generated, but names passed to this configuration option must be fully-qualified class names.  Useful in conjunction with the `TreatGeneratedAsUnannotated` option.

### Acknowledge More Restrictive Annotations from Third-Party Jars

  - `-XepOpt:NullAway:AcknowledgeRestrictiveAnnotations=...`

**Type:** boolean.  **Default:** `false`, and always on in [JSpecify mode](#jspecify-mode) whatever this option is set to.

This option adds some extra safety when dealing with third-party code that includes potentially incomplete nullability annotations. If set to `true`, NullAway will acknowledge nullability annotations whenever they are available in _unannotated_ code and also more restrictive than it's optimistic defaults. 

For example, when this flag is turned on, a method `Object foo(Object o)` in an unannotated package will still be assumed to take a nullable argument and return non-null (an optimistic assumption, made for usability reasons). However, a method `Object bar(@NonNull Object o)` will be interpreted by NullAway as taking a non-null argument, and a method `@Nullable Object baz(Object o)` will be acknowledged as potentially returning `null`, even in code otherwise marked as unannotated. If this flag is turned off, which is the default, all three examples are treated as the first and optimistic defaults are assumed to reduce the number of warnings unless the package is marked as fully [annotated](#annotated-packages).

Note that e.g. an `@NonNull` annotation in [annotated](#annotated-packages) code is meaningless, whether or not this flag is set, as that's NullAway's default for that code. But this affects NullAway's handling of code marked as _unannotated_. 

Also, specific method annotations can always be overridden by explicit [Library Models](#library-models), which take precedence over both the optimistic defaults and any annotations in the code, whether marked as annotated or unannotated.

[`AcknowledgeAndroidRecent`](#acknowledge-android-recent-nullability-annotations) builds on this option and can only be passed alongside it.

### Acknowledge Android "Recent" Nullability Annotations

  - `-XepOpt:NullAway:AcknowledgeAndroidRecent=...`

**Type:** boolean.  **Default:** `false`.

Treats the Android `@RecentlyNullable` annotation as `@Nullable`, and `@RecentlyNonNull` as `@NonNull`.

This option builds on [`AcknowledgeRestrictiveAnnotations`](#acknowledge-more-restrictive-annotations-from-third-party-jars) and can only be passed alongside it.  Passing it on its own fails the build as NullAway loads:

```text
-XepOpt:NullAway:AcknowledgeAndroidRecent should only be set when -XepOpt:NullAway:AcknowledgeRestrictiveAnnotations is also set
```

### Specify `castToNonNull` Method

  - `-XepOpt:NullAway:CastToNonNullMethod=[...]`

**Type:** one fully-qualified method name.  **Default:** unset, so no method is treated as a cast.

Specifies the method being used for casting `@Nullable` expressions to `@NonNull`; see [downcasting docs](https://github.com/uber/NullAway/wiki/Suppressing-Warnings#downcasting).  When this option is passed, NullAway will emit a warning if a downcast is ever performed on an expression that is already `@NonNull`; see [passing known @NonNull parameter to CastToNonNullMethod](Error-Messages#passing-known-nonnull-parameter-to-casttononnullmethod).

With [`SuggestSuppressions`](#suggest-suppressions), NullAway inserts a call to this method in place of a `@SuppressWarnings` annotation where it can, which keeps the suppression down to one expression.

### Perform Exhaustive Override Checks

  - `-XepOpt:NullAway:ExhaustiveOverride=...`

**Type:** boolean.  **Default:** `false`.

By default, NullAway relies on the `@Override` annotation to know which methods override a super-type method and thus must be checked for consistency in the nullness of their return value and parameters. This is done for performance reasons.

In codebases where `@Override` is not used consistently, this flag should be set to `true`. It forces NullAway to check every method to see whether or not it overrides a method of a super-type. 

### Optional Emptiness Check

  - `-XepOpt:NullAway:CheckOptionalEmptiness=...`

**Type:** boolean.  **Default:** `false`.

If set to `true`, NullAway will check for `.get()` accesses to potentially empty `Optional` values, analogously to how it handles dereferences to `@Nullable` values. Calling `.get()` on an `Optional` value that hasn't been previously tested with `Optional.isPresent(...)` (or otherwise tested for non-emptiness in a way NullAway understands) will result in an error.

This works out of the box for `java.util.Optional`. Additionally, the following option can be used to tell NullAway of other `Optional` implementations (e.g. Guava's `com.google.common.base.Optional`).

  - `-XepOpt:NullAway:CheckOptionalEmptinessCustomClasses=...`

**Type:** comma-separated list of fully-qualified class names.  **Default:** empty; `java.util.Optional` is always included.
 
Optional handling, for both JDK and custom `Optional` classes, is under active development. Feel free to try it out and let us know what might still be missing.

### Assertions in Test Libraries

  - `-XepOpt:NullAway:HandleTestAssertionLibraries=...`

**Type:** boolean.  **Default:** `false`.

By default, NullAway does not handle assertions from test libraries. If set to `true`, NullAway will handle assertions from test libraries, like `assertThat(...).isNotNull()`, and use that to reason about the possibility of null dereferences in the code that follows these assertions.

### Contract Checking

  - `-XepOpt:NullAway:CheckContracts=...`

**Type:** boolean.  **Default:** `false`.

NullAway has [support for JetBrains `@Contract` annotations](https://github.com/uber/NullAway/wiki/Supported-Annotations#contracts).  By default, these annotations are trusted but not checked.  If this option is set to `true`, NullAway will check that `@Contract` annotations are valid (for the subset of `@Contract` annotations supported by NullAway).

### Custom Contract Annotations

  - `-XepOpt:NullAway:CustomContractAnnotations=...`

**Type:** comma-separated list of fully-qualified annotation names.  **Default:** `org.jetbrains.annotations.Contract`.

By default, NullAway recognizes `org.jetbrains.annotations.Contract` as a [contract annotation](https://github.com/uber/NullAway/wiki/Supported-Annotations#contracts).  This option allows for specifying an additional list of annotations that should be recognized as providing contracts (with the same contract syntax as `org.jetbrains.annotations.Contract`).

### Extra Futures Classes

  - `-XepOpt:NullAway:ExtraFuturesClasses=...`

**Type:** comma-separated list of fully-qualified class names.  **Default:** empty.

NullAway has temporary special support for reasoning about callbacks passed to Guava's `Futures` and `FluentFuture` classes; see https://github.com/uber/NullAway/pull/771.  This option allows for specifying an additional list of classes that should be recognized as equivalent to those two Guava classes.  This special support will likely be removed once NullAway's JSpecify support is more complete.

### JarInfer Models

  - `-XepOpt:NullAway:JarInferEnabled=true`

**Type:** boolean.  **Default:** `false`.

Enables loading library models generated by JarInfer. NullAway loads `.astubx` model files exposed by `JarInferStubxProvider` implementations on the annotation processor path, as well as models from a configured Android SDK JarInfer models artifact.

### JSpecify mode

  - `-XepOpt:NullAway:JSpecifyMode=...`

**Type:** boolean.  **Default:** `false`.

Enables support for fuller JSpecify checking. See [[JSpecify Support]] for more details.

Four further options apply only in this mode: [`HandleWildcardGenerics`](#handle-wildcard-generics), [`JSpecifyJDKModels`](#jspecify-jdk-models), [`WarnOnGenericInferenceFailure`](#warn-on-generic-inference-failures), and [`JSpecifyExperimental`](#jspecify-experimental-features), which turns on the first three at once.  This mode also turns on [`AcknowledgeRestrictiveAnnotations`](#acknowledge-more-restrictive-annotations-from-third-party-jars) whatever that option is set to, and requires a recent `javac`; see [[Compatibility]].

### Handle Wildcard Generics

  - `-XepOpt:NullAway:HandleWildcardGenerics=true`

**Type:** boolean.  **Default:** `false`, or `true` when [`JSpecifyExperimental`](#jspecify-experimental-features) is set to `true`.

Within JSpecify mode, enables improved support for nullability checking and type inference involving wildcard generic types.

### JSpecify JDK Models

[since 0.14.0]

  - `-XepOpt:NullAway:JSpecifyJDKModels=true`

**Type:** boolean.  **Default:** `false`, or `true` when [`JSpecifyExperimental`](#jspecify-experimental-features) is set to `true`.

Enables NullAway's built-in [JSpecify nullness models for JDK APIs](https://github.com/jspecify/jdk). This option may only be enabled in JSpecify mode; passing it without [`JSpecifyMode`](#jspecify-mode) fails the build as NullAway loads:

```text
-XepOpt:NullAway:JSpecifyJDKModels should only be set in JSpecify mode
```

### Warn on Generic Inference Failures

  - `-XepOpt:NullAway:WarnOnGenericInferenceFailure=...`

**Type:** boolean.  **Default:** `false`, or `true` when [`JSpecifyExperimental`](#jspecify-experimental-features) is set to `true`.

Within JSpecify mode, this flag enables NullAway warnings when inference fails for a generic method call.  This may help diagnose the root cause of certain failures or bugs in NullAway's JSpecify support.

### JSpecify Experimental Features

[since 0.14.0]

  - `-XepOpt:NullAway:JSpecifyExperimental=true`

**Type:** boolean.  **Default:** `false`.

Convenience option that enables the experimental `HandleWildcardGenerics`, `JSpecifyJDKModels`, and `WarnOnGenericInferenceFailure` features. This option must be used with `JSpecifyMode=true`. An explicit value for any of the individual feature flags overrides the value supplied by this option.

### Custom Error URL

  - `-XepOpt:NullAway:ErrorURL=...`

**Type:** one URL.  **Default:** `http://t.uber.com/nullaway`.

Sets the URL included with NullAway error messages. This can be used to point users to project-specific documentation for understanding or resolving NullAway errors.

### Suppression Name Aliases (Version 0.12.8 and after)

  - `-XepOpt:NullAway:SuppressionNameAliases=...`

**Type:** comma-separated list of suppression names.  **Default:** empty.

A list of names to suppress NullAway using a `@SuppressWarnings` annotation, similar to `@SuppressWarnings("NullAway")`.
This is useful when other warnings are already suppressed in the codebase and NullAway should be suppressed as well, such as with JetBrains' [`DataFlowIssue`](https://www.jetbrains.com/help/inspectopedia/DataFlowIssue.html) inspection.

### Suggest Suppressions

  - `-XepOpt:NullAway:SuggestSuppressions=true`

**Type:** boolean.  **Default:** `false`.

Makes NullAway emit an Error Prone suggested fix for the warnings it reports, adding `@SuppressWarnings("NullAway")` at that site, or `@SuppressWarnings("NullAway.Init")` for a field-initialization error.  Combined with Error Prone's [patch mode](https://errorprone.info/docs/patching), this suppresses everything an existing codebase reports in one pass, so the check can be promoted to error straight away.  Cannot be combined with `SerializeFixMetadata`.

Patch mode does not work with NullAway on Error Prone versions after 2.25.0 and before 2.37.0; see [[Compatibility]].  Where [`CastToNonNullMethod`](#specify-casttononnull-method) is also set, NullAway suggests a call to that method instead of a suppression wherever it can, which narrows the suppression to one expression.

  - `-XepOpt:NullAway:AutoFixSuppressionComment=...`

**Type:** single-line string.  **Default:** empty, so no comment is written.

A comment to write alongside each suppression that `SuggestSuppressions` inserts, rendered as `/* your comment */`.  Under Gradle a value containing spaces may not reach NullAway.  A value containing a newline fails the build as NullAway loads:

```text
Invalid -XepOpt:NullAway:AutoFixSuppressionComment value. Comment must be single line.
```

See [[Suppressing Warnings]] for the suppression mechanisms themselves, and [[Adopting NullAway]] for where this step belongs when switching a codebase on.

### Fix Serialization

  - `-XepOpt:NullAway:SerializeFixMetadata=true`
  - `-XepOpt:NullAway:FixSerializationConfigPath=...`
  - `-XepOpt:NullAway:SerializeFixMetadataVersion=...`

**Type:** `SerializeFixMetadata` is a boolean, `FixSerializationConfigPath` a file path, `SerializeFixMetadataVersion` an integer.  **Default:** `false`, unset, and `4`.

These options make NullAway write metadata about the errors it reports and the fixes it could apply, for consumption by [NullAwayAnnotator](https://github.com/ucr-riple/NullAwayAnnotator) rather than by a person.  `SerializeFixMetadata` turns serialization on and requires `FixSerializationConfigPath`, which names the configuration file.  `SerializeFixMetadataVersion` pins the serialization format; it defaults to the latest version NullAway supports, which is `4`.

Two configurations fail the build as NullAway loads.  Without the configuration path:

```text
DO NOT report an issue to Error Prone for this crash!  NullAway Fix Serialization configuration is incorrect.  Must specify AutoFixer Output Directory, using the -XepOpt:NullAway:FixSerializationConfigPath flag. ...
```

And alongside [`SuggestSuppressions`](#suggest-suppressions), which serializes nothing and rewrites the source instead:

```text
In order to activate Fix Serialization mode (NullAway:SerializeFixMetadata), Suggest Suppressions mode must be deactivated (NullAway:SuggestSuppressions)
```

### Restricted Regexp Package Patterns

A few options, marked above, support a restricted regular expression syntax to specify the package names they cover. The main difference between our syntax and standard Java regular expressions, is that the `.` character is interpreted as a literal dot, not as "any character", as dots are part of the standard package name syntax and treating them literally favors the common case.

It is still possible to cover patterns of package names, such as:

`-XepOpt:NullAway:UnannotatedSubPackages=[a-zA-Z0-9.]*.unannotated`

(Will consider any code inside any subpackage named `unannotated`, including subpackages thereof, as unannotated. E.g. `a.unanoted`, `x.y.z.unannotated.z`.)

`-XepOpt:NullAway:UnannotatedSubPackages=com.myorg.generated_[a-zA-Z0-9]*`

(Matches `com.myorg.generated_Foo.subpackage`, but not `com.myorg.source_Foo.subpackage` or `comxmyorg.generated_Foo`.)

## Library Models

In addition to these options, NullAway will look for any classes implementing the `com.uber.nullaway.LibraryModels` interface, in the annotation processor path, and consider those as plug-in models for third-party unannotated libraries. (We search for such classes using the [ServiceLoader](https://docs.oracle.com/javase/7/docs/api/java/util/ServiceLoader.html) facility.) Models defined in such classes will be loaded in addition to the default models for common Java and Android libraries included with the checker itself. For documentation on writing such custom models, refer to the javadoc documentation for [`com.uber.nullaway.LibraryModels`](https://github.com/uber/NullAway/blob/master/nullaway/src/main/java/com/uber/nullaway/LibraryModels.java) itself.  Also see our [sample library model](https://github.com/uber/NullAway/tree/master/sample-library-model) for an example; it is pulled in and used by our sample Java module (see [the `build.gradle` file](https://github.com/uber/NullAway/blob/ac6e3e1b63d357eec5f9e32fb02b024bf9cfb1f9/sample/build.gradle#L28)).  Note that if you can edit the source code of the library, you might be able to add [`@Contract` annotations](https://github.com/uber/NullAway/wiki/Supported-Annotations#contracts) instead of writing a library model.

Sometimes, it is useful to suppress some library models on a per-compilation target basis, without changing or adding custom library models classes. In these cases, it is possible to skip all Library Models (included with NullAway and custom) for a specific method, simply by passing it to the following option:

  - `-XepOpt:NullAway:IgnoreLibraryModelsFor=com.example.Foo.bar,com.example.Foo.baz`

**Type:** comma-separated list of fully-qualified class names plus a method simple name.  **Default:** empty.

This takes a list of comma-separated methods, given as their fully-qualified class name plus the method simple name. 

Note that, for simplicity of dealing with command-line escaped characters and the like, there is no way to give the full signature of the method (i.e. the argument types) when using this option. Thus, methods passed to `-XepOpt:NullAway:IgnoreLibraryModelsFor` will technically refer to all methods matching the given class and method name.

## Other Build Systems

### Maven

For configuring Error Prone with Maven, see [the docs](http://errorprone.info/docs/installation#maven).  It's also good to be familiar with how flags should be passed to Error Prone with Maven; see [these docs](http://errorprone.info/docs/flags#maven).
Here is an example Maven build configuration (based on [the Error Prone example](https://errorprone.info/docs/installation#maven)) that pulls in Error Prone and NullAway:

```xml
  <build>
    <plugins>
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-compiler-plugin</artifactId>
        <version>3.11.0</version>
        <configuration>
          <source>11</source>
          <target>11</target>
          <encoding>UTF-8</encoding>
          <compilerArgs>
            <arg>-XDcompilePolicy=simple</arg>
            <arg>-Xplugin:ErrorProne -XepOpt:NullAway:AnnotatedPackages=com.uber</arg>
          </compilerArgs>
          <annotationProcessorPaths>
            <path>
              <groupId>com.google.errorprone</groupId>
              <artifactId>error_prone_core</artifactId>
              <version>2.23.0</version>
            </path>
            <path>
              <groupId>com.uber.nullaway</groupId>
              <artifactId>nullaway</artifactId>
              <version>0.10.15</version>
            </path>
          </annotationProcessorPaths>
        </configuration>
      </plugin>
    </plugins>
  </build>
```

### Bazel

An example (based on [this](https://github.com/uber/NullAway/issues/119#issue-294049136)).

WORKSPACE:
```python
maven_jar(
	name='jsr305',
	artifact='com.google.code.findbugs:jsr305:3.0.2',
)

maven_jar(
	name="nullaway",
	artifact="com.uber.nullaway:nullaway:0.3.4"
)
```

BUILD:
```python
java_library(
	name='x',
	srcs=['X.java'],
	deps=['@jsr305//jar'],
	plugins=['nullaway'],
	javacopts=[
		'-Xep:NullAway:ERROR',
		'-XepOpt:NullAway:AnnotatedPackages=com.example',
	],
)

java_plugin(
	name='nullaway',
	deps=[
		'@nullaway//jar'
	],
)
```
### Other

The first step is to get Error Prone running on your build, as documented [here](http://errorprone.info/docs/installation).  Then, you need to get the NullAway jar on the annotation processor path for the Javac invocations where Error Prone is running.  Finally, you need to pass the appropriate compiler arguments to configure NullAway (at the least, the `-XepOpt:NullAway:AnnotatedPackages` option).

## Removed Command-Line Options

### Acknowledge Library Models of Annotated Code

[Only in version 0.9.9]

  - `-XepOpt:NullAway:AcknowledgeLibraryModelsOfAnnotatedCode=...`

This option allows [library models](#library-models) to override the annotations on methods within an annotated package.  This is useful, e.g., if you want to treat Guava's `com.google.common` packages as annotated, but also want the default library models of Guava APIs (e.g., of [`Strings.isNullOrEmpty()`](https://github.com/uber/NullAway/blob/a8051cd9672e88eabeec6d29ae58c142165fb9f1/nullaway/src/main/java/com/uber/nullaway/handlers/LibraryModelsHandler.java#L520)) to still apply.

In NullAway 0.9.10+, this option is removed, and library models always override annotations on methods within an annotated packaged (i.e., the option is always on).  

### Legacy Annotation Locations

  - `-XepOpt:NullAway:LegacyAnnotationLocations=...`

NullAway 0.12.0 changes the logic for how type-use annotations are interpreted to be consistent with the [JSpecify specification](https://jspecify.dev).  See [[JSpecify Support]] for more details.  Setting the `LegacyAnnotationLocations` flag re-enables NullAway's previous logic for interpreting these annotations, to ease migration.  This flag was removed in version 0.14.0.
