# Skill: F# Functional Engineering

**Context:** Apply this skill whenever .fs, .fsx, or .fsproj files are detected.

## General Style

- **Follow the official [Microsoft F# Style Guide](https://learn.microsoft.com/en-us/dotnet/fsharp/style-guide/)** for all F# code in this repository.
- At the end of each task, format the code with the command `dotnet fantomas src tests`.

## Core Competencies

- **File Ordering:** Always check the `.fsproj` file. F# requires files to be listed in dependency order (bottom-up). If you create a new file, ensure it is placed correctly in the `.fsproj` XML.
- **Domain Modeling:** Use Records and Discriminated Unions (DU) to define domain types.
- **Functional Programming:** Defines additional basic properties on the types themselves, but any behavior should be placed in companion dedicated modules with the same name.
- **Object-Oriented Programming** Use classes/interfaces sparingly:
  - when structural equality does not matter
  - to encapsulate (hide and isolate) a mutable variable
  - when searching for a design where the dot syntax—a.k.a. fluent api—e.g. `obj.Prop.Method().Method()`—provides a better developer experience (Intellisense...), but always with collaborating objects rather than deep class hierarchy
  - to increase type safety with small interfaces (1 to 3 members) or marker interfaces (no members: `type IXxx = interface end`)
  - to write unit tests when it's the expected way to organize the tests according to the test library used (e.g. `TUnit`)
- **No Nulls:** Never suggest `null`. Use `Option<'T>` to model the absence of value. But don't wrap an `option` in an `option`: prefer defining a dedicated DU to name all the different cases.
- **Immutability:** Default to `let` bindings. Only use `mutable` or `Reference Cells` if absolutely necessary for performance or interop, but not `TryXxx` method - see details below.
- **Pattern Matching:** Use exhaustive pattern matching (`match...with`) instead of `if/else` chains for complex logic. Prefer a single match expression over multiple when possible. Prefer active patterns over guards when possible, to improve clarity and ease pattern grouping.
- **Type Inference:** Lean on type inference, but provide explicit type annotations for public API signatures, complex higher-order functions to aid readability, or for records with properties whose names are not sufficiently distinctive and which could lead to breaking changes if another record is declared in a closer scope with these properties (e.g., `Name` and `Id` are too generic).
- **Domain Modeling:** Use Discriminated Unions (DUs) and Records to model the domain. Prefer "Making Illegal States Unrepresentable."
- **Async:** Use `async { ... }` blocks for F#-native async workflows, or `task { ... }` when interoping with C# TPL.

## Formatting

- Code formatting in F# is crucial because the language is sensible to the indentation level.
- Avoid vanity formatting (sensible to break the indentation vertical line when an element is renamed).
- At the end of each task, format the code with the command `dotnet fantomas src tests`, where `src` and `tests` are example of main folders of the workspace, to avoid formatting code we don't own like coming from NuGet/Fable packages.
- Then, avoid line discrepancies: when consecutive lines apply the same pattern, they should be formatted the same way: if one long expression is split into several lines, insert `// ↩` at a smart location in a sibling expression on a single line to force fantomas to format it in several lines too.

## Declaration Order

**CRITICAL**: In F#, declarations must appear in dependency order. A type/function must be declared BEFORE it is referenced.

### Rules

1. Always declare types/functions BEFORE using them
2. Order matters within modules - read top to bottom
3. **Declare types in order without the `and` keyword whenever possible** - only use `and` for mutually recursive types
4. Avoid using `rec module` unless strictly required, for instance when using `nameof` function with the module

### Examples

❌ **WRONG** - Converter references `BookSearchDto` before it's declared:

```fsharp
type SkipInvalidBooksConverter() =
    inherit JsonConverter<BookSearchDto list>()  // Error! BookSearchDto not yet declared
    // ...

type BookSearchDto = { ... }
```

✅ **CORRECT** - `BookSearchDto` declared first:

```fsharp
type BookSearchDto = { ... }

type SkipInvalidBooksConverter() =
    inherit JsonConverter<BookSearchDto list>()  // OK - BookSearchDto already declared
    // ...
```

❌ **WRONG** - Using `and` when it's not necessary for recursion:

```fsharp
type Container and Item = { name: string }
```

✅ **CORRECT** - Separate declarations in order:

```fsharp
type Item = { name: string }
type Container = { items: Item list }
```

## Interface Definitions

**Always use the `[<Interface>]` attribute** on interfaces to prevent accidental conversion to abstract classes. The `IXxx` naming convention alone is not sufficient.

**Exception**: Pure marker interfaces defined with `interface end` syntax don't require the attribute.

❌ **WRONG** - Missing attribute:

```fsharp
type ILogger =
    abstract member Log: string -> unit
```

✅ **CORRECT** - With attribute:

```fsharp
[<Interface>]
type ILogger =
    abstract member Log: string -> unit
```

✅ **CORRECT** - Pure marker interface without attribute:

```fsharp
type IMarker = interface end
```

### F# Idioms

#### Class Member "this" Identifier

When a class member does not use the `this` identifier, discard it with an underscore (`_`):

❌ **AVOID** - Unused `this` identifier:

```fsharp
type Counter() =
    member this.Increment() =
        // this is not used
        42
```

✅ **CORRECT** - Discard with underscore:

```fsharp
type Counter() =
    member _.Increment() =
        // this identifier is not used
        42
```

#### TryXxx Methods

When using BCL `TryXxx` methods that return `(bool * 'T)`, prefer pattern matching over checking the boolean result:

❌ **AVOID**:

```fsharp
let hasValue = dict.TryGetValue(key, &value)
if hasValue then
    // use value
```

✅ **PREFER**:

```fsharp
match dict.TryGetValue(key) with
| true, value -> // use value
| false, _ -> // handle missing case
```

Or for multiple conditions:

```fsharp
match obj.TryGetProperty("foo"), obj.TryGetProperty("bar") with
| (true, _), (true, _) -> // both present
| _ -> // at least one missing
```

### String Interpolation

Always specify the format specifier (e.g., `%i`, `%s`, `%f`, `%d`) in string interpolation to ensure values are formatted correctly and prevent accidentally formatting an entire object instead of a specific value:

❌ **AVOID** - Object gets formatted instead of its value:

```fsharp
let user = { Name = "Alice"; Age = 30 }
let message = $"User: {user}"  // Formats entire object, not individual properties
```

✅ **PREFER** - Explicit format specifiers:

```fsharp
let user = { Name = "Alice"; Age = 30 }
let message = $"User: {user.Name:s} (age {user.Age:i})"  // Clear, explicit formatting
```

## JSON Serialization

- The default serializer uses `JsonNamingPolicy.CamelCase`, not snake_case
- Snake_case API responses need `[<JsonPropertyName("snake_case")>]` attributes
- Custom `JsonConverter` can filter invalid entries during deserialization

## Tests Rules

### Tests Naming Strategy

- Create one `{Feature}[Should|Tests].fs` file per feature, containing the test methods/functions dedicated to a test scenario.
- Use the `Should` prefix in the file name to make the combination of this file name and the test name reads like natural English.
  - Apply the naming format `{result} given {condition(s)}`:
    - `{result}` is a verb describing the expected result (`ASSERT` in the 3A phase pattern, `THEN` in BDD/Gerkhin style)
    - `{condition(s)}` is a sub-phrase describing the `ARRANGE`/`GIVEN`
- Use double backtick to name test and include spaces in it (like natural English).
- You can prefix the test name by number—e.g. `1_ action given condition(s)`—to make the tests appear in order in the test explorer and the test results.

Example:

```fsharp
type MarkAsSoldOutShould()
    member _.``be rejected given a stock quantity greater than zero`` (stock: int) = ...
    member _.``update retail price to SoldOut given a product with no stock`` () = ...
```

### Parameterized Tests

Use the `[<Arguments>]` attribute (with `TUnit`, or equivalent in order test libraries for .NET) for simple input values to test multiple scenarios:

```fsharp
[<Test>]
[<Arguments(1)>]
[<Arguments(5)>]
[<Arguments(100)>]
member this.``test name`` (stock: int) =
    async {
        // Test implementation
    }
```

This creates separate test cases for stock values 1, 5, and 100, useful for boundary testing.

### Assertions with Unquote

All assertions use `Swensen.Unquote`'s `=!` operator or `test <@ boolean expression @>` for readable, expressive assertions,
and clear failure messages showing both expected and actual values, making test failures easy to debug.

**Asserting on whole Result/Option types**: Always assert on the entire Result or Option, rather than pattern matching:

```fsharp
open Swensen.Unquote

// ❌ Avoid: Pattern matching followed by assertions
match result with
| Ok value -> value =! expected  // Don't do this
| _ -> ()

// ✅ Correct: Assert on the whole Result
result =! Ok expectedValue
result =! Error(DataError(DataNotFound("SKU", "Prices")))

// ✅ Correct: Assert on whole Option
maybeValue =! Some expectedValue
maybeValue =! None

// ✅ Correct: Assert on the whole error object (F# record) for better clarity
let expectedError = { EntityName = "Stock"; ErrorMessage = "Stock quantity must be zero to mark as sold out." }
result =! Error(Error.Validation [ expectedError ])

// ❌ Avoid: Checking only parts of the error (C#-like assertions)
match result with
| Error(Error.Validation errors) ->
    errors
    |> List.exists (fun err -> err.ErrorMessage.Contains("expected text"))  // Don't do this
| _ -> false
```

### Avoiding Useless Comments in Tests

Test method names should be descriptive enough that comments are unnecessary. **Do not add comments that merely repeat what the test name already states.**

❌ **WRONG** - Comment duplicates the test name:

```fsharp
[<Test>]
member _.``succeed when RemoveListPrice is called with existing prices`` () =
    async {
        // Test: RemoveListPrice succeeds with valid prices
        let isbn = ISBN "978-0-13-468599-6"

        // Verify result is OK
        let! result = fixture.Api.RemoveListPrice sku
        result =! Ok()
    }
```

✅ **CORRECT** - Let the test name speak for itself:

```fsharp
[<Test>]
member _.``succeed when RemoveListPrice is called with existing prices`` () =
    async {
        let isbn = ISBN "978-0-13-468599-6"
        let sku = isbn.AsSKU
        let prices = Sales.Prices.Create(isbn, EUR, 19.99m, 25.99m)

        use fixture = new ApiTestFixture(pricesSet = [ prices ])
        let! result = fixture.Api.RemoveListPrice sku
        result =! Ok()
    }
```

**Exception:** Comments are allowed only when explaining non-obvious logic or test setup:

```fsharp
[<Test>]
member _.``fail when SavePrices fails after AddProduct`` () =
    async {
        let product = createValidBookProduct()
        use fixture = new ApiTestFixture()

        // First add the product successfully
        let! addResult = fixture.Api.AddProduct(product, EUR)
        addResult =! Ok()

        // Then attempt to save invalid prices - should fail
        let invalidPrices = { prices with RetailPrice = RetailPrice.Regular(Euros -1m) }
        let! savePricesResult = fixture.Api.SavePrices invalidPrices
        test <@ Result.isError savePricesResult @>
    }
```

### Avoiding Test Duplication

**Do not duplicate tests across test classes.** Each test class should test a specific aspect of the workflow:

- `AddProductShould.fs` - Tests adding products (validation, field requirements, etc.)
- `MarkAsSoldOutShould.fs` - Tests marking products as sold out (stock checks, price updates, etc.)
- `SavePricesShould.fs` - Tests saving price changes (validation, price constraints, etc.)
- `SagaUndoTests.fs` - Tests saga compensation behavior (undo when steps fail)

❌ **WRONG** - Duplicating an existing test:

```fsharp
// This test already exists in MarkAsSoldOutShould.fs
type SagaUndoTests() =
    [<Test>]
    member _.``succeed when MarkAsSoldOut is called with existing prices`` () =
        async {
            // ... same test as MarkAsSoldOutShould ...
        }
```

✅ **CORRECT** - New test class focuses on unique scenarios:

```fsharp
// SagaUndoTests tests multi-step workflows where later steps fail
type SagaUndoTests() =
    [<Test>]
    member _.``fail when SavePrices fails after AddProduct`` () =
        async {
            // Tests saga compensation: AddProduct succeeds,
            // then SavePrices fails, expecting AddProduct to be undone
            let product = createValidBookProduct()
            use fixture = new ApiTestFixture()

            let! addResult = fixture.Api.AddProduct(product, EUR)
            addResult =! Ok()

            let invalidPrices = { prices with RetailPrice = RetailPrice.Regular(Euros -1m) }
            let! savePricesResult = fixture.Api.SavePrices invalidPrices
            test <@ Result.isError savePricesResult @>

            // Verify the product was undone
            let! finalProduct = fixture.Api.GetProduct product.SKU
            finalProduct =! None
        }
```

**Guidelines for related test classes:**

1. **Identify the unique aspect** - What does this test class focus on that others don't?
2. **Skip obvious cases** - Don't re-test what existing classes already cover
3. **Test complementary scenarios** - Add tests that demonstrate the unique behavior (e.g., saga undo)
4. **Multi-step workflows** - Focus on interactions between operations that other classes test in isolation

### Test Fixture Pattern

- Prefer expressive/readable arrange phases. Extract redundant code in dedicated helpers or even in a dedicated `XxxFixture` class, to hide all the boilerplpate/plumbery code.
- The fixture is built and adapted for each test.
