# Bitlang Language Specification

This document defines the Bitlang language specification.

## Design principle: write it your way

Bitlang's slogan is:

```text
好きなコードを 好きな書き方で
```

The slogan is a language-design requirement.

Bitlang itself should be reasonably writable while remaining explicit and strongly safety-oriented. However, Bitlang must also be a practical semantic target for other programming languages and source styles.

Therefore, when a source-language difference can be represented safely and deterministically, Bitlang should prefer to preserve that difference through explicit properties, preprocessing configuration, language adapters, scoped defaults, namespace/project mapping, or other normalization mechanisms rather than require the foreign language to imitate ordinary Bitlang source style manually.

This principle does not weaken safety. Source syntax, adapters, defaults, and preprocessing may vary, but after normalization the resolved program must satisfy the same Bitlang semantic rules. A transformation that produces an unsafe final operation remains an error.

Conceptually:

```text
many source styles / languages
        -> translation + preprocessing
        -> Bitlang
        -> fully explicit Bitlang Explicit
        -> safety validation + lowering
        -> Bitlang Low
```

The goal is not "any code is accepted". The goal is that code may be expressed in many convenient ways **when its meaning can be mapped deterministically into valid Bitlang semantics**.

## Shift-free source notation

Every Bitlang language feature must have an equivalent source notation that can be entered without pressing Shift on both standard JIS and US keyboard layouts, using ordinary text input without editor-specific completion, macros, or key remapping.

Existing symbolic notation remains supported. Shift-free and symbolic forms may be mixed within the same source file and must normalize deterministically to the same semantic representation, with identical safety requirements and runtime behavior and no notation-dependent runtime overhead.

The Shift-free notation must use lowercase ASCII letters, digits, whitespace, and punctuation directly available without Shift on both layouts. Arbitrary literal values must remain representable through Shift-free notation or encoding; user-selected literal contents and identifier spellings are not themselves restricted by this requirement.

Every new source-language feature must satisfy this requirement. Alternative spellings must be specified unambiguously, including their interaction with identifiers, lexical boundaries, and the version-neutral preprocessing envelope. Concrete alternative spellings are defined by the relevant grammar specifications, not by this design principle alone.

Implementation and grammar coverage are tracked in [issue #130](https://github.com/tomiya7688/Bitlang/issues/130).

## Modal-editor-friendly source notation

Bitlang should favor source notation that is easy to edit in modal editors such as Vim and Neovim, without requiring an editor-specific dialect, plugin, or custom key mapping. This is a grammar-design criterion alongside the mandatory Shift-free source notation requirement.

When choosing equivalent source forms, prefer low total keystroke counts, straightforward word- and line-oriented editing, minimal cursor movement, explicit block boundaries, and compatibility with ordinary matching-delimiter motions and text objects where practical. Avoid unnecessary modifier chords and unnecessarily long alternative keywords. Evaluate editing effort as well as initial typing effort.

These preferences must not compromise deterministic parsing, readability, semantic equivalence, or mandatory safety validation. Existing notation remains available. No particular delimiter or alternative spelling is mandated by this principle alone; candidates must be checked for grammatical ambiguity and conflicts with existing syntax.

## Role of Bitlang in the Bitlang family

Bitlang is the common semantic target of the Bitlang language family.

Languages in the Bitlang family may use different syntax, convenience features, or domain-specific notation, but they are expected to transform into ordinary Bitlang before the Bitlang preprocessing stage.

Conceptually:

```text
Bitlang family language
    -> transform
    -> Bitlang
    -> preprocess + normalize
    -> Bitlang Explicit
    -> Bitlang Lowerer
    -> Bitlang Low
```

This allows family languages to focus on their own syntax and usability while Bitlang remains the shared language for expressing the meaning of the program.

## Foreign-language memory normalization

Cross-language conversion should preserve source-language semantics where they can be represented safely and deterministically in Bitlang.

Memory ownership, lifetime, release, destruction, and related safety behavior are a deliberate exception: converted programs are normalized to Bitlang's memory-safety model.

A language adapter must map foreign allocation and lifetime behavior into explicit Bitlang ownership, borrow, lifetime, release, initialization, and finalization semantics before Bitlang Explicit is produced.

Conceptually:

```text
foreign-language allocation/lifetime behavior
    -> adapter + preprocessing
    -> Bitlang ownership/lifetime/release model
    -> mandatory safety validation
    -> explicit cleanup
```

The adapter should preserve observable source behavior where doing so remains compatible with Bitlang safety. It must not preserve a foreign memory-management rule merely because the original language allowed it when that rule would violate Bitlang's mandatory memory-safety invariants.

If safe ownership or release behavior cannot be established deterministically, conversion fails with an error or requires additional explicit source/adapter information. It must not guess.

A source language that normally relies on a tracing GC may still be translated into explicit Bitlang lifetimes and releases where those can be proven. The optional residual runtime collector remains a secondary safety layer and does not replace this normalization.

This policy makes memory management one of the few areas where converted source is expected to conform to Bitlang rather than Bitlang weakening its own safety model to imitate the source language.

## Memory safety as a language trust boundary

Because foreign-language memory behavior is normalized into Bitlang, Bitlang's own memory model is treated as a language-level trust boundary.

The language must therefore make accidental lifetime escape, dangling access, double destruction, and ownership ambiguity difficult or impossible to express through ordinary safe constructs.

In particular:

- a reference or borrow must not outlive the value on which it depends;
- a local/scope-bound value must not escape its valid lifetime implicitly;
- ownership transfer must be explicit and statically traceable;
- extending a lifetime requires an explicit operation or representation whose safety can be proven;
- converting through aliases, imports, generics, preprocessing, or generated code must not bypass lifetime restrictions;
- if the compiler/preprocessor cannot prove a required memory-safety condition, the operation is rejected rather than accepted optimistically.

Ordinary safe Bitlang should therefore make scope escape possible only when the programmer deliberately selects a valid mechanism that establishes a longer lifetime, transfers ownership, or otherwise proves the required safety relation.

Low-level raw-pointer facilities may express operations that the ordinary safe model cannot prove, but they remain explicit exceptions and do not weaken the default memory-safety rules.

## Source and Explicit are the same language

Bitlang source and Bitlang Explicit use the same underlying semantic property system.

Every canonical property that may appear in Bitlang Explicit may also be written explicitly in ordinary Bitlang source when that property applies to the declaration.

The difference is normalization strictness:

```text
Bitlang source
    -> properties may be explicit or omitted
    -> source sugar and preprocessing-only constructs may exist

Bitlang Explicit
    -> the same applicable properties are all resolved and explicit
    -> source sugar and preprocessing-only constructs have been consumed
```

Therefore Bitlang Explicit is the fully explicit normalized form/profile of Bitlang, not a separate semantic language with a property system unavailable to source authors.

A programmer is allowed to write source that is already highly explicit. If all applicable properties are supplied and no source-only constructs remain, preprocessing may have very little semantic information left to add.

The repositories are separated to keep stage-specific specifications and implementations manageable; repository separation does not imply language-semantic separation.

## Language versioning and backward compatibility

Bitlang language specifications do not guarantee backward compatibility with earlier language versions.

Backward compatibility is provided by the compiler/toolchain through explicit language-version selection and version-specific compatibility frontends.

Conceptually:

```text
old Bitlang source
    -> selected historical language compatibility frontend
    -> current canonical Bitlang semantics
    -> normal preprocessing
    -> Bitlang Explicit
```

This allows the current language specification to remain clean instead of permanently carrying old syntax and historical semantic exceptions.

A compiler may support multiple historical language versions, but the current Bitlang language itself has only its current specification.

Compatibility mode never weakens mandatory safety validation. Historical source that cannot be represented safely and deterministically in the current semantic model is rejected rather than silently reinterpreted.

See [VERSIONING.md](VERSIONING.md) for the complete versioning and compiler compatibility policy.

### Scoped language versions

A Bitlang file, class/type, or function may declare the language version used to interpret that scope.

The declaration is written using Bitlang syntax and is directed to the `@preprocesser` domain. It is not a separate markup/header language and it is not runtime/compiler state.

Language semantics change only at the major/minor level. Patch releases such as 1.0.1 must preserve the same language specification as 1.0.0.

Version values are hierarchical selectors:

- `ver1` selects the newest available installed/supported 1.x version;
- `ver1.0` selects the newest available installed/supported 1.0.x version;
- `ver1.0.1` may pin one exact patch implementation when required.

Exact historical patch implementations are not required to be bundled with every compiler. If a project requests one that is missing, the corresponding version/compatibility package must be installed explicitly.

Version declarations are scope-local and use innermost-scope precedence:

```text
function
> class/type
> file
> file-targeted header
> project
> compiler default
```

A scope without its own declaration inherits the nearest enclosing effective version.

Version metadata is read before the version-specific body grammar is parsed. This allows different supported language versions to coexist inside one source tree, or even inside one file, while each scope is normalized through its compatibility frontend into current canonical Bitlang semantics.

Standard preprocessing/tooling may probe supported versions from newest to oldest and select the newest version under which a target scope parses, normalizes, and validates successfully. The selected version must be visible in diagnostics/build metadata and can be pinned into source or an associated header for reproducible future builds.

## Compile-time cost is intentional

Bitlang's compilation pipeline is allowed to be slow when that cost comes from semantic normalization, transformation, optimization, or safety validation required to produce better native output.

The compiler/preprocessor may spend substantial time on:

- language-adapter translation;
- multi-pass preprocessing and normalization;
- canonical property resolution;
- whole-program or cross-module static analysis where required;
- ownership, borrow, lifetime, release, finalization, initialization, and destruction-safety validation;
- deterministic dependency/order analysis;
- lowering of high-level constructs before native backend emission;
- native optimization work delegated to downstream C/assembly/toolchain backends.

Compile-time performance is therefore subordinate to semantic correctness, safety, and native output quality.

The compiler must not intentionally drop required safety checks or semantic validation merely to reduce compilation time.

For native builds, work that can be resolved at compile time should generally not survive as avoidable runtime overhead. The intended pipeline lowers the validated program through Bitlang Explicit and Bitlang Low into C, target assembly, or another native backend form.

The design target is a program that may take longer to build, but whose resulting native application is fast and safety-validated.

This principle applies to native output. Bitlang VM has separate goals because portability, inspection, testing, and debugging are also primary concerns for the VM.

## Standard library reachability

The Bitlang standard library is available to source code, but it is not automatically lowered as one monolithic runtime library.

Only standard-library declarations and support code that are semantically reachable from the program are carried into lower compilation stages. Reachability includes transitive dependencies required by a used feature.

Merely installing, importing, or making a standard-library module visible does not make all of its contents part of Bitlang Explicit, Bitlang Low, or the final application.

Type-only and preprocessing-only standard-library facilities may disappear entirely before runtime when their work is complete.

Standard-library generics follow the ordinary demand-driven generic rule: only referenced concrete specializations are generated.

Compiler/runtime helper code that is required to implement a used operation counts as reachable even when it is not named directly by source.

This is a pipeline rule rather than only a final linker optimization. Unused standard-library code should not be sent to lower stages once it is known to be unreachable.

See [STANDARD_LIBRARY.md](STANDARD_LIBRARY.md) for the detailed policy.

### Residual garbage collection

Bitlang does not use garbage collection as its primary memory-management model.

Ordinary ownership/lifetime analysis and generated explicit release remain responsible for deterministic cleanup. An optional standard-library residual collector may be used as a final safety net for heap allocations that remain after normal lowering, especially for C-backend/native integration cases.

The collector does not make missing required releases valid and does not replace deterministic finalization. If it is unused or unnecessary, its code and metadata do not descend into lower stages.

## Discouraged language features

Bitlang may support a feature without recommending that ordinary source code use it heavily.

### Generics

Native Bitlang generics are supported, but their direct use is discouraged when a simpler concrete type or ordinary function can express the same program clearly.

Generics increase source-level indirection and can make concrete type relationships harder to see. Bitlang therefore prefers explicit concrete types where practical.

This is a style/design recommendation, not a validity restriction:

- generic declarations remain valid language features;
- standard-library and reusable infrastructure code may use generics when they materially reduce duplication or express a genuine reusable type relationship;
- language adapters may generate generic source when needed before preprocessing;
- generic type arguments remain explicit in ordinary Bitlang source;
- all generics are fully resolved during preprocessing and leave no runtime generic machinery.

A generic should normally be introduced because the abstraction is genuinely useful, not merely because the language permits it.

## Modules and naming hierarchy

Bitlang does not provide a separate `namespace` construct.

`module` is the canonical logical naming/ownership scope. A source file is a physical source boundary; it is not itself the module identity.

### File module

Every Bitlang source file resolves to an outer module.

A file may explicitly select its outer module by placing a module declaration at the top of the file:

```bitlang
module Game;

class Player {
}
```

The file-level `module Game;` declaration applies to the remainder of that file. Only one file-level module declaration may determine the outer module of one source file.

Comments and preprocessing/version metadata that must be read before the body do not change the requirement that the module declaration is the first ordinary language declaration.

If the file does not contain an explicit file-level module declaration, the preprocessor derives the outer module name from the source file's base name with the extension removed.

For example:

```text
player.bit
    -> module player
```

The derived name is subject to the ordinary Bitlang identifier rules. The preprocessor must not silently sanitize an invalid file name into another module identifier. A file whose base name cannot form a valid module identifier must use an explicit module declaration or another explicitly defined mapping mechanism.

### Module scopes

A module declaration owns a logical scope and carries the applicable canonical scope-visibility state. Source `Public / Private` is normalized before Bitlang Explicit; for modules, source `Private` becomes `File_visible` and source `Public` normally becomes `Global_visible`. See `VISIBILITY.md`.

A module may be introduced for a lexical range by enclosing that range in a module scope:

```bitlang
module Combat {
    class Damage {
    }
}
```

Declarations inside the block belong to that module scope. Module scopes may nest, and an inner module extends the current module hierarchy.

Conceptually:

```bitlang
module Game;

module Combat {
    class Damage {
    }
}
```

resolves to ownership equivalent to:

```text
Game.Combat.Damage
```

A module scope affects only declarations inside its braces. Leaving the scope restores the enclosing module.

### Preprocessor normalization

The preprocessor canonicalizes file-module selection into the same scoped representation used by explicit module blocks.

Conceptually, a file:

```bitlang
module Game;

class Player {
}
```

is normalized as though its body were enclosed by:

```bitlang
module Game {
    class Player {
    }
}
```

If no file-level module declaration exists, the same transformation uses the file base name:

```text
player.bit
```

conceptually becomes:

```bitlang
module player {
    // original file body
}
```

Therefore later preprocessing/static-analysis stages do not need a separate hidden "file module" mechanism. They operate on explicit module ownership/scopes.

A file default-property scope remains distinct from a module default-property scope even when the whole file is normalized into one outer module block: file scope refers to the physical source file, while module scope refers to logical ownership and may span or nest independently.

### Interaction with namespace mounts

Namespace mounts are preprocessing configuration that add an outer naming prefix. They do not replace the file module.

For example, a tree mount that maps `src/combat` to `Game.Combat` combined with:

```text
src/combat/damage.bit
```

and no explicit file module produces:

```text
Game.Combat.damage
```

If that file instead begins with:

```bitlang
module Effects;
```

the effective outer ownership becomes:

```text
Game.Combat.Effects
```

Explicit scoped modules inside the file are nested beneath that effective outer module.

By the Bitlang Explicit boundary, namespace mounts, implicit filename-derived modules, and the file-level module-header form have been normalized into canonical module/name ownership.


### Module visibility

Modules participate in the ordinary `scope_visibility` axis defined in `VISIBILITY.md`.

Conceptually:

```bitlang
Private module Internal {
    class Helper {
    }
}
```

A source `Private` module normalizes to `File_visible` and is file-private:

- it may be resolved and used only from declarations whose source origin is the same physical source file;
- a different source file must exclude that module from import discovery and ordinary qualified-name resolution;
- attempting to import it from another file behaves as though no matching module were available;
- using a fully qualified name from another file does not bypass the restriction;
- nesting the private module inside a public module does not make it externally discoverable.

This is deliberately stronger than producing an "access denied but found" import result. External import/name lookup must not expose a private module as a usable or discoverable candidate.

Code elsewhere in the same physical file may refer to the private module according to ordinary lexical/qualified-name rules, even when it is in another module scope in that file.

A source `Public` module normally normalizes to `Global_visible` and may participate in cross-file module resolution, but that does not automatically expose every declaration inside it. Member declarations still obey their own `Public / Private`, `Exported / Unexported`, import-capability, and other applicable restrictions.

Therefore module visibility and member export remain separate:

```text
Global_visible module
    + Exported member
        -> potentially importable, subject to other access rules

Global_visible module
    + Unexported member
        -> module can be found, member is not exported

File_visible module (for example source Private module)
    + any member visibility/export state
        -> module is not discoverable from another file
```

The same rule applies to the file-level module-header form and to scoped/nested modules. Preprocessing must preserve the physical source-file origin needed to validate file-private module access before later stages discard source-only lookup state.

### Qualified names

A module may contain nested modules or named declarations so that fully qualified names can be expressed hierarchically.

Conceptually:

```text
Game.Combat.Player.attack
```

may identify `attack` as a member reached through the `Game` and `Combat` module hierarchy and the `Player` type.

Bitlang Explicit should use fully qualified references wherever practical so that the referenced declaration is explicit and unambiguous. Source-level aliases or shortened forms may be provided through preprocessing rules, but they must normalize to the canonical fully qualified representation.

## Import capabilities

Bitlang imports may restrict what operations are allowed through the imported binding.

Variable imports use the ordinary write-capability states:

```text
Writeable
Unwriteable
```

Function imports use the call-capability states:

```text
Callable
Uncallable
```

These restrictions apply to the imported access path and do not rewrite the original declaration.

Import permissions are capability-reducing only: an import may remove a capability, but it cannot grant a capability that the source/export declaration itself does not permit.

An `Uncallable` function import remains uncallable even if the function value is copied or passed through another value derived from that import; the restriction must not be bypassed indirectly.

Write capability, reassignment capability, read capability, ownership transfer, and call capability remain independent semantic axes.

The detailed rules are defined in [IMPORT_CAPABILITIES.md](IMPORT_CAPABILITIES.md).

## Namespace mounts and project inheritance

Bitlang source supports preprocessing-time namespace assignment by file and directory path.

The canonical preprocessing operations are:

```text
mount_namespace_file(file_path, namespace_path)
mount_namespace_tree(directory_path, namespace_path)
set_parent_project(parent_project)
```

A file mount applies an outer namespace to exactly one file. A tree mount applies a namespace root to a directory tree, with child directory segments extending the namespace hierarchy deterministically.

Bitlang itself continues to use `module` as the canonical naming hierarchy. Namespace mounts are consumed during preprocessing and become ordinary module/name ownership before Bitlang Explicit.

Path resolution follows deterministic precedence:

```text
exact file mount
> most-specific matching tree mount
> inherited ancestor tree mount
```

Conflicting equally specific mounts without an explicit override relation are errors.

Projects may form a single-parent inheritance chain for preprocessing configuration. A child project inherits applicable project defaults, namespace mounts, language-adapter configuration, and other explicitly inheritable preprocessing settings.

A parent project is not the same as a dependency: parenthood does not automatically include or compile the parent's source files.

A project may have at most one direct parent. Cycles are errors. Child configuration overrides inherited parent configuration.

Project-level property-default precedence therefore includes the parent chain:

```text
current project default
> nearest parent project default
> next ancestor project default
> ...
> language-adapter default
> Bitlang built-in default
```

The complete rules are defined in [NAMESPACE_MOUNTS_AND_PROJECT_INHERITANCE.md](NAMESPACE_MOUNTS_AND_PROJECT_INHERITANCE.md).

## English and Japanese source lexicon

Bitlang source is first-class writable in both English and Japanese.

Japanese support is not limited to user-defined Unicode identifiers. Source-facing language vocabulary such as declaration keywords, common properties, built-in source names, and other ordinary reserved words may have Japanese spellings that normalize to the same canonical language token as their English spellings.

English and Japanese spellings may be mixed in one source file. This is a style choice, not a semantic mode switch. Before Bitlang Explicit is emitted, all language-vocabulary spellings are normalized to the canonical English Explicit vocabulary.

Conceptually:

```text
class / クラス       -> same class-declaration token
function / 関数     -> same function-declaration token
module / モジュール -> same module token
```

A new source-facing canonical language token should define its Japanese spelling as part of the same language-versioned specification unless it is language-neutral punctuation/symbol syntax or explicitly documented as intentionally untranslated.

Bitlang Explicit vocabulary is English-only: Japanese keywords/properties/built-in source aliases are consumed by preprocessing and emitted using their canonical English spelling. User-defined Unicode identifiers are not automatically translated. The machine-readable source lexicon is `spec/source/lexicon.json`; detailed rules are in [SOURCE_LEXICON.md](SOURCE_LEXICON.md).

### Two user-visible normalization routes

Multilingual Bitlang has two distinct normalization operations:

```text
multilingual Bitlang -> English Bitlang source
multilingual Bitlang -> Bitlang Explicit
```

The English-source operation performs source-lexicon normalization only and remains ordinary Bitlang. It does not imply Explicit property/default expansion.

The Explicit operation performs full preprocessing. It may normalize the source lexicon internally without first writing an English Bitlang file.

Both routes share the same lexicon mapping, and converting through English Bitlang before Explicit must be semantically equivalent to direct Explicit conversion.

## Unicode identifiers and declaration aliases

Bitlang supports Unicode identifiers, including Japanese names for variables, functions, types/classes, modules, fields, parameters, and other named declarations.

Ordinary identifiers are UTF-8 and use the Unicode identifier profile defined in [IDENTIFIERS_AND_ALIASES.md](IDENTIFIERS_AND_ALIASES.md). Identifier comparison uses the language-version-pinned Unicode canonicalization rules rather than host-library-dependent byte processing.

Every named declaration may also have zero or more aliases. A primary name and all of its aliases resolve to one semantic symbol identity.

Conceptually:

```text
primary: 実行
aliases: execute, run

実行()
execute()
run()

-> same function symbol
```

Aliases inherit the declaration's visibility, export, import capability, call-site policy, ownership/access restrictions, and all other semantics. An alias never creates a wrapper/copy or a separate backend symbol.

Alias collisions are checked after the same Unicode canonicalization used for primary identifiers.

Complete rules are defined in [IDENTIFIERS_AND_ALIASES.md](IDENTIFIERS_AND_ALIASES.md).

## Naming style

Bitlang does not force source-code authors to use snake_case, camelCase, PascalCase, or another naming style. Source-facing code may use whichever naming style is convenient, subject to the language's normal identifier rules.

Bitlang's own internal and canonical naming follows a stricter convention. Internal functions, class names, and property names formed by joining two or more words use `snake_case`.

Examples of canonical internal-style names include:

```text
memory_manager
current_scope
read_access
```

This convention is intended for Bitlang's own internal functions, generated/internal class names, and multi-word property names. It is not a mandatory coding-style rule imposed on user-written source.

The reason for preferring `snake_case` internally is that Bitlang identifiers are semantically case-insensitive. A naming scheme that relies on capitalization alone to mark word boundaries would lose information during canonical case normalization. Underscores preserve those word boundaries explicitly and therefore remain easy to read after normalization.

Preprocessor-generated canonical names are normally normalized so that the first character is uppercase and the remaining letters of each word are lowercase. Multi-word canonical names preserve `_` as the word separator.

Case differences do not create distinct identifiers, but underscores are significant characters and are preserved as part of identifier identity.

Conceptually:

```text
currentScope == CurrentScope
current_scope == CURRENT_SCOPE
currentScope != current_scope
```

Canonical case formatting may normalize capitalization, but generic identifier normalization must not insert, remove, or ignore `_`.

Bitlang-defined standard-library names and built-in instructions formed from two or more words use `snake_case`. User-defined identifiers remain free to use other naming styles, but a differently placed underscore still denotes a different identifier.

## Property declaration and preprocessing

Bitlang source may explicitly declare **any canonical Bitlang property** that can appear in Bitlang Explicit when that property applies to the declaration. Source authors are never required to rely on inference merely because a property is normally filled by preprocessing.

When an applicable property is omitted in source code, the preprocessor determines and fills in the appropriate property from the declaration kind, lexical context, module configuration, defaults, static analysis, or explicit preprocessor rules.

An explicitly written source property takes precedence over an ordinary inferred/default value unless another explicit language rule makes that combination invalid.

This means source-facing Bitlang may remain comparatively compact while still producing a fully explicit canonical representation.

Conceptually:

```text
int a = 4
```

may omit visibility, readability, writability, reassignment, initialization, nullability, optionality, lifetime, and other applicable properties. Preprocessing resolves those omitted properties before Bitlang Explicit is produced.

The same source declaration may instead explicitly specify one or more of those properties when desired. Preprocessor functions may also inspect, add, remove, or change properties before canonical output is finalized.

Bitlang Explicit must contain the resolved final property set and must not require later compiler stages to reconstruct omitted property semantics.

### Scoped default property configuration

Property defaults may be changed by preprocessing for a file, class/type, namespace/module, project, or language-adapter scope.

This is intended to let large Bitlang projects and foreign-language converters express source-language defaults once instead of repeating canonical properties on every declaration.

Defaults only fill omitted property axes. They do not silently override properties written directly on a declaration.

For the same unresolved axis, precedence is:

```text
explicit declaration
> declaration-targeted preprocessing rule
> innermost class/type default
> file default
> innermost namespace/module default
> project default
> language-adapter default
> Bitlang built-in default
```

Rules at the same precedence level that conflict without an explicit ordering/override relation are errors.

Bitlang has no separate native `namespace` construct; `module` is the native naming hierarchy. A language adapter may nevertheless expose a foreign namespace as preprocessing scope and normalize it into the appropriate Bitlang module/name hierarchy.

These default-setting directives exist only during preprocessing. Bitlang Explicit contains the resulting resolved properties, not the default directives themselves.

### Safety is checked after default resolution

Scoped defaults are preprocessing conveniences only. They do not relax Bitlang's safety model.

After default resolution, the program is checked as though every resolved property had been written explicitly.

If the final resolved operation or semantic state is provably unsafe or invalid, preprocessing/static analysis/compiler must report an error regardless of whether the relevant property originated from a file, class/type, namespace/module, project, language-adapter, or built-in default.

A default can change which property value is selected for an omitted axis, but cannot turn an unsafe operation into a valid one or suppress a required safety error.

## Value-by-default transfer semantics

Bitlang uses value semantics for plain types regardless of whether a declaration is a struct or class/type.

```text
T       -> value
Ref<T>  -> explicit safe reference
Ptr<T>  -> explicit raw pointer
```

The compiler must not silently turn an uncopyable or large `T` into a reference. Copy/move capability determines whether the value transfer itself is legal; indirection must remain explicit in the type.

Foreign-language adapters must materialize source-language reference semantics as explicit Bitlang reference/pointer/handle forms.

See [VALUE_SEMANTICS.md](VALUE_SEMANTICS.md).

## Functional-language support

Bitlang must be able to represent functional-programming semantics even though Bitlang itself does not need to be primarily written as a functional language.

The Bitlang family may provide a dedicated **Bit Function lang** front end. Bit Function lang is intended to be written naturally in a functional style and then transform into ordinary Bitlang.

Bitlang should therefore be able to represent concepts such as:

- first-class functions
- functions stored in variables
- functions passed as arguments
- functions returned as values
- lambdas
- closures
- higher-order functions
- immutable values
- recursion
- pattern matching
- sum/variant-like data representations
- Option/Result-like values
- partial application and currying semantics where required by a family language

These features may have multiple convenient source-level notations in Bitlang or in Bitlang-family languages, but they must be normalized before reaching Bitlang Explicit.

The intended functional pipeline is:

```text
Bit Function lang
    -> transform
    -> Bitlang functional-semantic representation
    -> preprocess + normalize
    -> Bitlang Explicit canonical representation
    -> Bitlang Lowerer
    -> Bitlang Low procedural representation
```

## Assignment and increment syntax

Bitlang source may provide compound-assignment convenience syntax such as `+=`, `-=`, `*=`, and `/=`. These forms are source-level sugar only and must be expanded during preprocessing into explicit assignment plus the corresponding operation.

For example:

```text
a += b
```

normalizes to the equivalent of:

```text
a = a + b
```

Prefix increment and decrement forms such as `++a` and `--a` are not part of Bitlang. They are intentionally unsupported because they combine mutation and expression evaluation in a way that is easy to misuse.

Postfix increment and decrement forms such as `a++` and `a--` are also not part of the canonical language. If convenience syntax of this kind is ever accepted by a source-facing Bitlang mode or family language, it must be restricted to a standalone mutation statement and normalized before Bitlang Explicit. It must not be usable as a value-producing expression.

The preferred explicit forms are:

```text
a = a + 1
a = a - 1
```

This keeps mutation and value evaluation separate and removes increment/decrement side-effect semantics from the core language.

## Access and reassignment qualifiers

Bitlang separates read access, write access, and reassignment into independent semantic properties.

The access qualifiers are:

```text
Readable
Unreadable
Writeable
Unwriteable
```

`Readable` means the value may be read through the declaration or reference.

`Unreadable` means reading the value through that declaration or reference is prohibited.

`Writeable` means the value or reachable mutable state may be modified through the declaration or reference.

`Unwriteable` means modification through that declaration or reference is prohibited.

Readability and writability are independent axes.

Reassignment is expressed separately:

```text
Reassignable
Unreassignable
```

`Reassignable` means the declaration may later be assigned another value or binding of the same compatible type.

`Unreassignable` means the declaration cannot be rebound or assigned a replacement value after initialization. This does not by itself make the contained or referenced object immutable.

For example, an `Unreassignable Writeable` reference may remain bound to the same object while still allowing that object's writable state to be changed.

These qualifiers describe individual capabilities. Bitlang should prefer combinations of these explicit properties rather than broad source-language-style categories such as `mutable` or `flexible` when those categories can be represented more precisely by the independent qualifiers. `Dynamic` is reserved for the explicit opposite of `Static` on the retention axis and does not mean general dynamism or mutability.

## Static retention and instance access

Bitlang separates static retention from whether an instance is required for access.

The retention axis is:

```text
Static
Dynamic
```

`Static` means the target is statically retained. `Dynamic` is its explicit opposite and means the target is not statically retained, instead following the applicable ordinary non-static retention/lifetime relationship.

This use of `Dynamic` does not mean dynamic typing, dynamic dispatch, or general runtime mutability.

The instance-access axis is:

```text
Instance_required
Instance_unrequired
```

`Instance_required` means access to an applicable type member requires an instance. `Instance_unrequired` means the member can be accessed without an instance.

These axes are independent:

```text
Static  + Instance_required
Static  + Instance_unrequired
Dynamic + Instance_required
Dynamic + Instance_unrequired
```

A combination is only valid when the declaration kind can meaningfully support it.

Bitlang source provides the convenience modifier:

```text
Direct
```

which normalizes to:

```text
Instance_unrequired
```

`Direct` does not imply `Static`. It changes only the instance-access requirement.

Retention and lifetime also remain distinct. `Static / Dynamic` is not a replacement for lifetime properties such as `Static_lifetime`; preprocessing and static analysis must ensure that the resolved retention and lifetime states are consistent.

### Retention domain

Static retention and the execution domain in which retained state is shared are separate semantic axes.

The retention-domain axis is:

```text
Process_retention
Thread_retention
Task_retention
```

- `Process_retention`: one retained state is shared across the process/program.
- `Thread_retention`: each thread owns an independent retained state.
- `Task_retention`: each task/coroutine-like execution unit owns an independent retained state.

This axis applies to variables, fields, and functions. For functions it applies to the same function-associated state governed by `Static / Dynamic`.

`Static / Dynamic`, lifetime, and retention domain are independent properties. A source-language adapter may therefore preserve thread-local or task-local static semantics without redefining `Static`.

When omitted in ordinary Bitlang source:

```text
retention domain -> Process_retention
```

Bitlang Explicit must always contain the resolved retention-domain state where the axis applies.

### Static initialization and finalization order

Retained state uses deterministic initialization and finalization ordering.

Initialization order is derived from a dependency graph. The graph includes:

- explicit initialization-order constraints supplied by source, a language adapter, or preprocessing;
- statically known dependencies used by an initializer;
- owner/module initialization dependencies required by the declaration.

Dependencies are initialized before dependents.

When multiple declarations are otherwise unordered, Bitlang uses deterministic tie-breaking:

1. declarations in the same declaration field use lexical declaration order;
2. declarations in unrelated fields/modules use canonical fully qualified declaration-name order.

A language adapter may supply explicit ordering constraints when preserving another language's initialization semantics. Exact source syntax for those constraints is defined separately; the semantic relation itself must survive into Bitlang Explicit when required.

Lazy triggers remain lazy:

- `First_reach_initialization` and `First_use_initialization` are not eagerly initialized merely to establish global order;
- when triggered, any unresolved dependencies required by that state are initialized first using the same dependency rules;
- `Manual_initialization` is excluded from automatic initialization ordering.

Initialization cycles that are provable statically are compile errors. If a lazy/dynamic initialization cycle can only be discovered by runtime re-entry into a state whose initialization is already in progress, the runtime must fail explicitly rather than observe a partially initialized value.

Finalization defaults to the reverse of the **actual successful initialization order** within each retention-domain instance. This rule naturally handles lazy initialization and means a dependency normally remains alive while its dependent is finalized.

Only states whose initialization completed successfully participate in automatic finalization.

If explicit finalization-order constraints are supplied, they may refine the default order but must not contradict required dependency safety. A contradictory order is an error.

For `Thread_retention` and `Task_retention`, each thread/task instance maintains its own actual initialization order and therefore its own reverse finalization order. `Process_retention` uses the process-wide retained-state order.

The finalization trigger determines **when** a state becomes eligible for finalization; this ordering rule determines the relative order among states being finalized. Cross-trigger combinations must still satisfy lifetime and destruction-safety rules.

### Function retention semantics

For a function declaration, `Static / Dynamic` governs function-associated semantic state rather than executable-code lifetime.

Function-associated state may include closure environments, captured storage, first-class function-object state, or other state owned by the function representation.

```text
Static function
    -> function-associated state uses static retention

Dynamic function
    -> function-associated state follows its ordinary owner/lifetime
```

The function's executable code is not considered to be created and destroyed on each invocation merely because the function is `Dynamic`.

For an ordinary stateless named function, the retention property may have no observable runtime storage effect. It still remains explicit in Bitlang Explicit because it is part of the declaration's semantic contract.

`Instance_required / Instance_unrequired` remains independent. Therefore all meaningful combinations of function retention and instance access remain representable.

Initialization and finalization of function-associated state are controlled by their own properties/rules; `Static` does not imply a specific initialization or destruction time.

### Source default resolution

When omitted in ordinary Bitlang source:

```text
retention       -> Dynamic
instance access -> Instance_required
```

Initialization-trigger defaults are context-sensitive:

```text
dynamic local variable      -> Declaration_initialization
static local variable       -> First_reach_initialization
dynamic instance field      -> Owner_initialization
static field                -> Owner_initialization
module/file-level variable  -> Owner_initialization
```

`First_use_initialization` and `Manual_initialization` require explicit selection unless a language adapter or explicit preprocessing rule supplies them.

These defaults belong to Bitlang source normalization. Bitlang Explicit never relies on them implicitly; it contains the resolved property explicitly.

## Ownership qualifiers

Ownership is represented independently from pointer/reference type and independently from read, write, and reassignment capability.

The ownership qualifiers are:

```text
Owned
Borrowed
```

`Owned` means the declaration owns the lifetime responsibility for the represented resource or object. The owning declaration is responsible for ensuring that the resource is released or otherwise finalized according to the applicable storage model.

`Borrowed` means the declaration does not own the resource. It may use the resource only while the actual owner keeps it valid, and it must not independently release or finalize that resource.

Ownership qualifiers are attributes, not type wrappers. Therefore forms such as:

```text
Owned Ptr<MyType>
Borrowed Ref<MyType>
```

express ownership separately from `Ptr<T>` and `Ref<T>` themselves.

The compiler and static-analysis stages should use these qualifiers when checking lifetime and release responsibility, while preserving the distinction between ownership and access capability.

## Borrow state

Borrow state is represented independently from ownership.

The canonical borrow-state properties are:

```text
Unborrowed
Shared_borrowed
Exclusive_borrowed
```

`Unborrowed` means there is no active borrow that restricts ordinary access through the owning declaration.

`Shared_borrowed` means one or more shared borrows are active. Shared borrows may coexist when the applicable access rules allow it, but operations that would invalidate those borrows are restricted.

`Exclusive_borrowed` means an exclusive borrow is active. While it remains active, conflicting borrows or direct operations through other access paths are prohibited.

Borrow state is distinct from the `Borrowed` ownership qualifier. `Borrowed` answers whether a declaration owns a resource, while borrow state describes the current borrowing condition of a resource or declaration.

Source-facing Bitlang may write a borrow-state property explicitly or omit it. When omitted, preprocessing resolves the state from context and emits the final state in Bitlang Explicit.

Preprocessor rules may deliberately change borrow state. Because forcing a state such as `Exclusive_borrowed -> Unborrowed` can re-enable access while a real borrow may still exist, such a rewrite is a semantic override and must be explicit. Unsafe overrides may produce warnings or errors.

Typical invalid or suspicious states include releasing a resource while it is borrowed, creating a conflicting borrow during `Exclusive_borrowed`, or allowing a borrow to outlive its source.

## Copy and move properties

Copyability and movability are represented as independent semantic properties.

The canonical property pairs are:

```text
Copyable
Uncopyable
Movable
Unmovable
```

`Copyable` means a value may be duplicated as another value with equivalent state according to the type's copy semantics.

`Uncopyable` means duplication is not permitted.

`Movable` means a value or owned resource may be transferred to another declaration according to the applicable move semantics.

`Unmovable` means such transfer is prohibited.

Copyability and movability are independent from ownership. A common owned-resource form may therefore be `Owned Uncopyable Movable`, while ordinary scalar values may be `Copyable Movable`.

Source-facing Bitlang may specify these properties explicitly or omit them. When omitted, preprocessing resolves them from the type, declaration kind, ownership state, context, and explicit preprocessor rules. The final resolved properties must be emitted in Bitlang Explicit.

## Move state

Move state is represented by:

```text
Unmoved
Moved
```

A normal move changes the source declaration from `Unmoved` to `Moved`. A `Moved` declaration cannot ordinarily be read, released again, or moved again until a valid reinitialization or explicit preprocessing rule changes its state.

Preprocessor rules may deliberately change move state, including `Moved -> Unmoved`, but such a semantic override must be explicit and may produce warnings or errors when unsafe.

## Release state

Release state is represented independently from release capability and release policy.

The state properties are:

```text
Unreleased
Released
```

`Unreleased` means the resource represented by the declaration has not yet been released.

`Released` means that resource has already been released or otherwise destroyed and is no longer a valid live resource.

Releasing an `Unreleased` resource transitions it to `Released`.

After `Released`, ordinary access to the released resource, creation of new references to it, or a second release is invalid unless a later explicit operation establishes a new live resource for the declaration.

The declaration or handle itself may remain in scope after the underlying resource is released. This is intentional: the language can retain `Released` as a semantic state so static analysis can detect use-after-release and double-release. At runtime the underlying resource may already be gone, while the variable slot or handle may still exist until normal scope end or optimization removes it.

A valid reallocation or reinitialization may transition a declaration from `Released` to `Unreleased`. Preprocessor rules may also explicitly rewrite this state, but an override that claims a resource is live without establishing a valid resource is unsafe and should be diagnosed.

## Lifetime properties

Lifetime is represented independently from ownership, access capability, and pointer/reference type.

Canonical lifetime properties include:

```text
Local_lifetime
Function_lifetime
Object_lifetime
Module_lifetime
Static_lifetime
```

These properties describe the lifetime region in which a declaration or resource remains valid.

`Local_lifetime` describes a value whose lifetime is limited to its local lexical region.

`Function_lifetime` describes a value valid for the lifetime of the containing function invocation.

`Object_lifetime` describes state whose lifetime follows the lifetime of an owning object or instance.

`Module_lifetime` describes state retained for the lifetime of the active module.

`Static_lifetime` describes state retained for the applicable static-retention lifetime.

Lifetime properties do not by themselves define ownership. For example, a `Borrowed Ref<T>` may have a shorter lifetime than the `Owned` value it refers to.

The compiler and static-analysis stages must reject uses where a borrowed reference or other dependent value can outlive the value on which it depends.

Source-facing Bitlang may explicitly specify a lifetime property. When omitted, preprocessing resolves the applicable lifetime from context and emits it explicitly in Bitlang Explicit.

## Initialization state

Initialization state is represented as an explicit property of a declaration.

The initialization properties are:

```text
Initialized
Uninitialized
```

`Initialized` means the declaration currently has a valid initialized value.

`Uninitialized` means the declaration exists but does not yet contain a valid initialized value.

An `Uninitialized` declaration must not be read as a value. It may transition to `Initialized` only through a valid initialization operation.

Initialization state is independent from readability, writability, reassignment, ownership, and other declaration properties. Preprocessor functions may inspect and transform this property under the same explicit-property rules used elsewhere in Bitlang.

Bitlang source may omit some initialization-state detail when it is directly inferable from the declaration syntax, but preprocessing must resolve that state explicitly.

## Initialization trigger

Bitlang represents the timing of automatic initialization independently from both retention and current initialization state.

The canonical initialization-trigger states are:

```text
Declaration_initialization
Owner_initialization
First_reach_initialization
First_use_initialization
Manual_initialization
```

Their meanings are:

- `Declaration_initialization`: initialize at the ordinary declaration-initialization point for each storage instance.
- `Owner_initialization`: initialize when the owning object, type, module, or corresponding owner is initialized.
- `First_reach_initialization`: initialize once when execution first reaches the declaration for that storage instance.
- `First_use_initialization`: initialize once when that storage instance is first validly used.
- `Manual_initialization`: perform no automatic initialization; a valid explicit initialization operation is required before use.

This axis applies to variables and fields.

The trigger is independent from `Static / Dynamic`. In particular, `Static` does not imply eager initialization, first-use initialization, or first-reach initialization.

This separation exists so Bitlang-family language adapters can preserve different source-language initialization semantics without overloading the meaning of `Static`.

The trigger is also independent from `Initialized / Uninitialized`: the trigger describes the policy/timing, while the initialization-state axis describes the current semantic state.

## Finalization trigger

Bitlang represents destruction/finalization timing independently from lifetime, retention, and release policy.

The canonical finalization-trigger states are:

```text
Scope_end_finalization
Owner_end_finalization
Module_end_finalization
Program_end_finalization
Manual_finalization
```

Their meanings are:

- `Scope_end_finalization`: finalize automatically when the owning lexical/function scope ends.
- `Owner_end_finalization`: finalize automatically when the owning object/type/storage owner ends.
- `Module_end_finalization`: finalize automatically when the owning module is finalized or unloaded.
- `Program_end_finalization`: finalize automatically during program/process termination.
- `Manual_finalization`: no automatic finalization trigger; explicit finalization is required when applicable.

The canonical axis applies to variables, fields, and parameters.

Finalization is distinct from `Auto_release / Manual_release`. Finalization may run destructor/finalizer logic without necessarily performing memory/resource release, and release policy may generate release independently when valid.

When omitted in Bitlang source, the default is derived from resolved lifetime:

```text
Local_lifetime    -> Scope_end_finalization
Function_lifetime -> Scope_end_finalization
Object_lifetime   -> Owner_end_finalization
Module_lifetime   -> Module_end_finalization
Static_lifetime   -> Program_end_finalization
```

`Manual_finalization` requires explicit selection unless supplied by an explicit language-adapter or preprocessing rule.

## Const

`Const` is separate from `Readable`, `Unreadable`, `Writeable`, `Unwriteable`, `Reassignable`, and `Unreassignable`.

`Const` represents a strongly fixed value.

A `Const` declaration cannot be reassigned, and the value represented by it must remain semantically unchanged after initialization. For aggregate or object values, this strong fixed-value rule also applies to the state that forms part of that value rather than only to the outer variable binding.

Therefore `Const` is stronger than merely combining `Unreassignable` and `Unwriteable` as access restrictions: it states that the value itself is fixed, not only that one particular access path lacks permission to modify it.

Preprocessing and compilation must preserve this strong fixed-value meaning.

## Preprocessor functions

Bitlang provides preprocessor functions as a language-specific mechanism for reducing repetitive or inconvenient source code without weakening the strict Bitlang language model.

A preprocessor function is executed before ordinary compilation and does not remain as a runtime function.

Its role combines ideas similar to:

- Go-style code generation (`go generate`)
- C-style definitions/macros (`#define`)
- source-text transformation tools

Preprocessor functions may be used for three broad purposes:

1. **Define** - declarations, aliases, constants, abbreviations, or reusable definitions.
2. **Generate** - generate Bitlang declarations, functions, types, or other source structures.
3. **Transform** - transform existing source or another supported representation into Bitlang.

The output of preprocessing must be valid **Bitlang Explicit** input.

Preprocessor functions are intended both to make strict Bitlang somewhat easier to write and to remove transformation/code-generation bottlenecks. They are also part of the infrastructure that can be used by Bitlang-family language transformers.

Detailed syntax and semantic rules will be added as the language design is finalized.
