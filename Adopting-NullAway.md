Switching a codebase on is the part of NullAway that the reference pages do not cover: an existing codebase has no `@Nullable` annotations, so the first build reports every place one is missing.  This page is the order that keeps that manageable, and the two migrations that come later.  [The README](https://github.com/uber/NullAway/blob/master/README.md#installation) has the build setup each step assumes.

## Turning NullAway on for the first time

1. **Get Error Prone running on its own**, and confirm the build is still green.  NullAway is a plugin; a problem at this stage is an Error Prone problem.  See [the Error Prone installation docs](https://errorprone.info/docs/installation), and [[Configuration]] for Maven, Bazel, and other build systems.
2. **Tell NullAway which code is annotated.**  Exactly one of two options must be passed.  For a codebase adopting JSpecify, pass [`-XepOpt:NullAway:OnlyNullMarked=true`](Configuration#only-nullmarked-version-0123-and-after) and mark packages `@NullMarked` as you go.  Otherwise pass [`-XepOpt:NullAway:AnnotatedPackages`](Configuration#annotated-packages) with your own package prefixes.  Without one of them NullAway refuses to run.
3. **Leave the severity at warning.**  NullAway reports warnings by default; `-Xep:NullAway:ERROR` promotes them.  Build once and read the count before promoting anything.
4. **Fix or annotate what the first build reports.**  Most reports are a missing `@Nullable` on a field, parameter, or return.  [[Error Messages]] explains each one.  Where a value genuinely cannot be null but NullAway cannot prove it, [[Suppressing Warnings]] describes `castToNonNull`, which keeps the suppression down to one expression.
5. **Suppress the remainder in bulk, if the count is large.**  See the next section.
6. **Promote to error** so that new code cannot add reports, and work the suppressions down from there.

## Suppressing an existing codebase's warnings in one pass

For a codebase too large to annotate in one sitting, NullAway can insert a `@SuppressWarnings("NullAway")` at every existing report, so that the check can be promoted to error immediately and the backlog shrinks over time.

Pass [`-XepOpt:NullAway:SuggestSuppressions=true`](Configuration#suggest-suppressions) together with Error Prone's [patch mode](https://errorprone.info/docs/patching):

```bash
-XepOpt:NullAway:SuggestSuppressions=true -XepPatchChecks:NullAway -XepPatchLocation:IN_PLACE
```

Two things to know before running it:

* Patch mode does not work with NullAway in Error Prone versions after 2.25.0 and before 2.37.0; see [[Compatibility]].
* [`-XepOpt:NullAway:AutoFixSuppressionComment`](Configuration#suggest-suppressions) adds a comment beside each inserted suppression, which is how a later reader tells this batch apart from a deliberate one.  Under Gradle the value cannot contain spaces.

[[Suppressing Warnings]] covers the suppression mechanisms themselves, including how to narrow one to a single expression.

## Moving from AnnotatedPackages to OnlyNullMarked

`AnnotatedPackages` decides what is checked by package prefix; `@NullMarked` decides it in the source, which is what JSpecify tools and other checkers read.  Moving over means the decision travels with the code.

1. Add `@NullMarked` to every package or class that the `AnnotatedPackages` prefixes covered.  A `package-info.java` per package is the usual form.  While both are configured, `@NullMarked` code is treated as annotated regardless, so this step changes nothing on its own.
2. Turn on the [`RequireExplicitNullMarking` checker](JSpecify-Support#requireexplicitnullmarking-checker) at warning level.  It reports every top-level class that no `@NullMarked` or `@NullUnmarked` annotation reaches, which is the list of places step 1 missed.
3. Replace `AnnotatedPackages` with [`-XepOpt:NullAway:OnlyNullMarked=true`](Configuration#only-nullmarked-version-0123-and-after).  The two cannot both be passed.  Requires NullAway 0.12.3 or later.

The risk in step 3 is silence rather than errors: a class that ends up neither `@NullMarked` nor covered by a prefix is simply not checked, which is what step 2 exists to catch.

## Moving to JSpecify mode

[JSpecify mode](JSpecify-Support#jspecify-mode) adds checking of nullability inside generic types and arrays.  It is a larger step than the previous two, because it reports errors that no earlier configuration could report.

1. Check the `javac` requirement first: JDK 22 or later, or `-XDaddTypeAnnotationsToSymbol=true`.  NullAway fails the build rather than checking silently; see [Supported JDK versions](JSpecify-Support#supported-jdk-versions).
2. Turn on `-XepOpt:NullAway:JSpecifyMode=true` at warning level and read the count.  Expect new reports, especially at calls into Guava and into generic APIs; [[Error Messages]] covers the JSpecify-mode errors, and [JSpecify and Guava](JSpecify-Support#jspecify-and-guava) covers what an upgraded Guava adds.
3. Annotate type arguments where the reports call for it, using [`@Nullable` in type-use position](JSpecify-Support#type-use-annotation-placement).
4. Add [`-XepOpt:NullAway:JSpecifyExperimental=true`](Configuration#jspecify-experimental-features) once the previous step settles.  It turns on the JDK nullness models and wildcard support, and it is expected to become the default, so the errors it reports are ones a future release will report anyway.
