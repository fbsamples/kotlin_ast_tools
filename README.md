# Kotlin AST Tools by Meta

These are various examples, tools and utilities extracted from Meta's Java to Kotlin migration effort. Some of these may be directly used, and some are supplied as examples and inspirations to encourage more automated editing of Kotlin code.

We are releasing this to provide examples of AST manipulation in Kotlin using Kotlin APIs in hope that this will encourage more people to use them.

Currently, there are three packages here:
1. `com.facebook.asttools` containing some utilities we use to simplify work with the Kotlin compiler API
2. `com.facebook.matching` containing a helper class to allow simple and readable refactors to a Kotlin file
3. `com.facebook.kotlin.postconversion` containing a few examples of common cleanups of newly converted Kotlin files, and a simple command line tool to run them.

## Resolving types across files

`KotlinParserUtil.parseAsFile` builds a syntax tree. Parsing another file or setting a project override with `ProjectHelper` does not, by itself, resolve symbols or infer expression types.

For cross-file types, analyze the sources together in a module with its classpath, using the analysis APIs for your Kotlin compiler version. Supply that analysis to `PsiAstTemplateParser` through a `Resolver`. The resolver must analyze the same PSI elements that the matcher receives. For a template constraint such as `#receiver{type=example.DownloadService}#.download()`, the parser calls `resolveToFullyQualifiedTypeAndSupertypes`, so the constraint also matches subtypes. Return `null` when a type cannot be resolved. See [`PsiAstTemplateParserTest`](core/src/test/java/com/facebook/matching/PsiAstTemplateParserTest.kt) for an example of passing a resolver to the parser. The standalone sample does not configure compiler analysis for you.

## Running the tool

Use JDK 11 or newer and the checked-in Gradle wrapper. To build and run the standalone tests:

```shell
./gradlew build
```

To run the example tool on a Kotlin file (the tool updates the file in place):

```shell
./gradlew :core:run --args='/absolute/path/to/Example.kt'
```

## Matching multiline Kotlin properties

Use `parseTemplateWithVariables<KtProperty>` for a property declaration, even when it spans multiple lines. Annotations written in the template must be present on the property. Use `#type#?` to require a nullable property type and capture the type without the trailing `?`.

```kotlin
val matcher = PsiAstTemplateParser().parseTemplateWithVariables<KtProperty>(
    """
    @JvmField
    @Inject
    var #property#: #type#? = null
    """.trimIndent(),
)
val updated = file.replaceAllWithVariables(matcher) { match ->
    "@Inject lateinit var ${match.psiElement.name}: ${match["type"]}"
}
```

## License

Apache License 2.0
