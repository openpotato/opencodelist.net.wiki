# Validation and Errors

OpenCodeList.NET distinguishes between **JSON parsing errors**, **semantic document validation errors**, and **assignment errors** in the object model.

Semantic validation is implemented with [FluentValidation](https://github.com/FluentValidation/FluentValidation).

## Validate a document

Both OpenCodeList document types provide semantic validation through `Validate()`:

```csharp
using OpenCodeList;

CodeListDocument document = ...;

var result = document.Validate();
```

The returned `ValidationResult` contains all detected validation failures:

```csharp
if (!result.IsValid)
{
    foreach (var error in result.Errors)
    {
        Console.WriteLine($"{error.PropertyName}: {error.ErrorMessage}");
    }
}
```

For a code list set, it works the same way:

```csharp
CodeListSetDocument document = ...;

var result = document.Validate();
```

Validation is implemented with FluentValidation and checks the object model against the semantic rules defined by the OpenCodeList specification, including metadata, column definitions, rows, keys, and references.

## Typical validation rules

For code list documents, validation includes rules such as:

+ required identification metadata is present
+ column IDs are usable and unique
+ required column properties are present
+ enum and enum-set definitions contain valid members
+ BCP 47 language tags are valid
+ row values match their column types and restrictions
+ localized string values satisfy the restrictions of their column
+ non-optional columns are present in rows
+ null values are only used when permitted
+ keys reference existing columns
+ keys reference at least one column
+ key columns are non-optional and non-nullable
+ key values are unique across rows
+ a default key references an existing key
+ foreign-key column references are structurally valid

Code list set validation checks identification metadata and external document references.

Validation errors contain property paths that identify the affected part of the OpenCodeList document. For example:

``` text
columnSet.columns[1].id
columnSet.keys[0].columnIds[0]
dataSet.rows[2].code
dataSet.rows[3].name[en]
```

For localized values, the language tag is included in the property path so that the individual translation causing the error can be identified.

## Parser errors

Malformed or structurally unsupported JSON causes `CodeListParserException`.

``` csharp
try
{
    var document = CodeListDocument.Load("invalid.json");
}
catch (CodeListParserException ex)
{
    Console.WriteLine(ex.Message);
}
```

Parser errors concern problems that prevent the JSON representation from being mapped correctly to the OpenCodeList.NET object model.

Examples include:

+ malformed JSON
+ missing `$opencodelist`
+ unsupported OpenCodeList version
+ missing or invalid document root objects
+ unsupported JSON value kinds

Successful parsing does **not** necessarily mean that the document is semantically valid. Semantic constraints are checked separately during document validation.

## Validation errors

Semantic validation does not normally throw an exception. Instead, `Validate()` returns a `ValidationResult`:

``` csharp
var result = document.Validate();

if (!result.IsValid)
{
    foreach (var error in result.Errors)
    {
        Console.WriteLine(error.PropertyName);
        Console.WriteLine(error.ErrorMessage);
    }
}
```

Each validation failure contains, among other information:

+ `PropertyName` — the path to the invalid value
+ `ErrorMessage` — a human-readable description of the problem
+ `AttemptedValue` — the value that was validated, where applicable

For example:

``` text
columnSet.keys[0].columnIds[0]: Column ID 'unknown' does not exist.
```

## Assignment errors

The row indexer validates CLR value types at assignment time and throws `FormatException` for incompatible values:

``` csharp
var active = document.Columns.Add<BooleanColumn>();
active.Id = "active";
active.Name = NonLocalizedString.Create("Active");

var row = document.Rows.Add();

row["active"] = true;       // valid
row["active"] = "true";     // FormatException
```

This early check prevents obviously incompatible CLR values from being stored in a row.

Constraints that depend on the complete document, such as required values, length restrictions, enumeration membership, key definitions, or uniqueness, are checked during document validation.

## Recommended workflow

For documents built or modified in code:

``` csharp
// 1. Build or modify the object model

// 2. Validate semantic rules
var result = document.Validate();

if (!result.IsValid)
{
    // Handle validation errors
    return;
}

// 3. Save only after successful validation
document.Save("document.json");
```

When loading external data, parsing and validation serve different purposes:

``` csharp
var document = CodeListDocument.Load("document.json");

var result = document.Validate();

if (!result.IsValid)
{
    // The JSON was successfully parsed,
    // but the document violates semantic OpenCodeList rules.
}
```

Successful parsing means that the JSON could be mapped to the OpenCodeList.NET object model. Successful validation means that the resulting object model also satisfies the semantic rules checked by OpenCodeList.NET.