# Validation and Errors

OpenCodeList.NET distinguishes between JSON/parser errors and semantic document validation.

## Validate a document

``` csharp
document.Validate();
```

Both document types provide their own implementation:

``` csharp
CodeListDocument codeList = ...;
codeList.Validate();

CodeListSetDocument codeListSet = ...;
codeListSet.Validate();
```

Validation checks the object model against OpenCodeList rules, including metadata, column definitions, rows, keys and references.

## Typical validation rules

For code list documents, validation includes rules such as:

+ required identification metadata is present
+ column IDs are usable and unique
+ required column properties are present
+ enum and enum-set definitions contain valid members
+ BCP 47 language tags are valid
+ row values match their column types and restrictions
+ non-optional columns are present in rows
+ null values are only used when permitted
+ key columns are non-optional and non-nullable
+ key values are unique across rows
+ a default key belongs to the document
+ foreign-key column references are structurally valid

Code list set validation checks identification metadata and external document references.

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

Examples include:

- missing `$opencodelist`
- unsupported OpenCodeList version
- missing required document root object
- invalid JSON value kind for a row value
- references to undefined columns during parsing

## Validation errors

Semantic validation failures are reported with `CodeListValidatorException`.

``` csharp
try
{
    document.Validate();
}
catch (CodeListValidatorException ex)
{
    Console.WriteLine(ex.Message);
}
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

This early check prevents obviously incompatible values from being stored in the row before document-level validation.

## Recommended workflow

For documents built or modified in code:

``` csharp
// 1. Build or modify the object model
// 2. Validate semantic rules
document.Validate();

// 3. Save only after successful validation
document.Save("document.json");
```

When loading external data, parsing and validation serve different purposes. Successful parsing means the JSON could be mapped to the OpenCodeList.NET object model; call `Validate()` when you also need semantic conformance checking.
