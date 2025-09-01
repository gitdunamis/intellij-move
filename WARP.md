# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Project Overview

This is the **Sui Move Language plugin** for IntelliJ-based IDEs, providing comprehensive language support for the Move programming language used in the Sui blockchain ecosystem. The plugin is built using Kotlin and the IntelliJ Platform SDK.

## Build and Development Commands

### Core Development Tasks
```bash
# Build the plugin
./gradlew build

# Run IDE with plugin for testing
./gradlew runIde

# Run IDE with additional performance plugins
./gradlew runIdeWithPlugins

# Generate parser and lexer from grammar files
./gradlew generateLexer generateParser

# Clean build artifacts
./gradlew clean

# Assemble plugin JAR without tests
./gradlew assemble

# Build test classes
./gradlew testClasses
```

### Testing and Quality Assurance
```bash
# Run all tests
./gradlew test

# Verify plugin configuration
./gradlew verifyPluginConfiguration

# Run plugin verifier (compatibility check)
./gradlew verifyPlugin

# Verify plugin structure
./gradlew verifyPluginStructure

# Build and package the plugin
./gradlew buildPlugin
```

### Publishing (CI/CD)
```bash
# Sign the plugin (requires signing key)
./gradlew signPlugin

# Publish to JetBrains marketplace (requires token)
./gradlew publishPlugin

# Build with specific platform version
ORG_GRADLE_PROJECT_shortPlatformVersion=243 ./gradlew build
```

## Architecture and Code Structure

### Core Language Implementation (`org.sui.lang`)
- **MoveLanguage.kt**: Defines the "Sui Move" language for IntelliJ
- **MoveFileType.kt**: Associates `.move` files with the language
- **MoveParserDefinition.kt**: Configures parsing, lexing, and PSI tree construction
- **Grammar files**: `MoveParser.bnf` (parser) and `MoveLexer.flex` (lexer) define language syntax

### PSI (Program Structure Interface) Layer (`org.sui.lang.core`)
- Generated PSI classes provide structured representation of Move source code
- **MvElementType.kt** and **MvTokenType.kt**: Define AST node and token types
- **psi/**: Contains PSI element implementations and extensions for semantic analysis

### IDE Features (`org.sui.ide`)
- **annotator/**: Error detection, syntax highlighting, and type checking
- **completion/**: Code completion for keywords, identifiers, and context-aware suggestions
- **formatter/**: Code formatting and style configuration
- **inspections/**: Code quality inspections (naming conventions, type checking, unused code)
- **navigation/**: Go-to-definition, find usages, symbol navigation
- **refactoring/**: Rename operations and import optimization
- **hints/**: Parameter hints, type inference display, inlay hints
- **typing/**: Smart typing assistance (brace matching, quote handling)

### Sui-Specific Integration (`org.sui.cli`)
- **settings/**: Project configuration for Sui CLI path and options
- **runConfigurations/**: Run configurations for Sui commands (`sui move test`, `sui move build`)
- **toolwindow/**: Dedicated UI panel for Sui operations (address management, network switching)

### Indexing and Search (`org.sui.lang.index`)
- **MvNamedElementIndex**: Indexes functions, structs, modules for fast lookup
- **MvModuleIndex**, **MvEntryFunctionIndex**: Specialized indexes for Move constructs

## Key Configuration Files

- **plugin.xml**: Plugin descriptor defining all extensions, services, and UI components
- **build.gradle.kts**: Build configuration with IntelliJ Platform dependencies
- **gradle.properties**: Platform version and memory settings (currently targets IDE version 243)

## Development Environment Setup

1. **Prerequisites**: JDK 17, Gradle 8.9
2. **Generate grammar**: Parser/lexer must be regenerated after grammar changes
3. **Target IDE**: Currently builds against PyCharm Community 2024.2.4
4. **Memory**: Increase heap size for development (`org.gradle.jvmargs=-Xms512m -Xmx4096m`)

## Testing Strategy

- **Unit tests**: Located in `src/test/kotlin` with JUnit 4
- **Integration tests**: Test IDE features like structure view, documentation, line markers
- **CI Pipeline**: GitHub Actions runs tests against multiple IDE versions (223, 231, 232)
- **Plugin verification**: Automated compatibility testing with IntelliJ Plugin Verifier

## Multi-Version Support

The plugin supports multiple IntelliJ Platform versions through:
- **shortPlatformVersion**: Environment variable controlling target IDE version
- **Version-specific code**: Platform-specific implementations in `src/{version}/main/kotlin`
- **CI matrix**: Tests against multiple platform versions

## Grammar and Language Parsing

- **BNF Grammar**: `MoveParser.bnf` defines Move language syntax rules
- **Flex Lexer**: `MoveLexer.flex` defines tokenization rules
- **Code generation**: IntelliJ Grammar-Kit generates parser and PSI classes
- **Language features**: Supports modules, functions, structs, expressions, type inference

## Debugging and Development Tools

```bash
# Enable debug mode
-Dorg.sui.debug.enabled=true

# Highlight unknown types as errors
-Dorg.sui.types.highlight.unknown.as.error=true

# Run with performance profiling
./gradlew runIdeWithPlugins  # includes com.google.ide-perf plugin
```

## Move Language Specifics

This plugin provides IDE support for Sui Move, including:
- **Syntax highlighting**: Keywords, literals, comments, operators
- **Code navigation**: Jump to definitions, find usages across modules
- **Type inference**: Display inferred types and parameter information
- **Error detection**: Compile-time error highlighting and quick fixes
- **Sui integration**: Direct interaction with `sui` CLI for building/testing
- **Address management**: Support for named addresses and account switching
