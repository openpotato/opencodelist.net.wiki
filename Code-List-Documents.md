# Code List Documents

`CodeListDocument` represents an OpenCodeList document containing a tabular code list.

Its main parts are exposed directly as properties:

```csharp
CodeListDocument document = new();

Identification identification = document.Identification;
Columns columns = document.Columns;
Keys keys = document.Keys;
ForeignKeys foreignKeys = document.ForeignKeys;
Rows rows = document.Rows;
```

## Identification

Every document is initialized with an `Identification` instance. At minimum, OpenCodeList requires values such as `ShortName`, `CanonicalUri` and `CanonicalVersionUri`.

```csharp
document.Identification.ShortName = "FederalStates";
document.Identification.LongName = "German federal states";
document.Identification.CanonicalUri = new Uri("urn:example:federal-states");
document.Identification.CanonicalVersionUri = new Uri("urn:example:federal-states:2026");
```

See [[Metadata and Annotations]] for the complete metadata model.

## Columns

Columns describe the structure of each row:

```csharp
var code = document.Columns.Add<StringColumn>();
code.Id = "code";
code.Name = NonLocalizedString.Create("Code");
code.MinLength = 2;
code.MaxLength = 2;

var population = document.Columns.Add<IntegerColumn>();
population.Id = "population";
population.Name = NonLocalizedString.Create("Population");
```

Columns can be accessed by index or by ID:

```csharp
Column first = document.Columns[0];
Column populationColumn = document.Columns["population"];
```

## Keys

A code list must define one or more keys. Each key references columns from the same document:

```csharp
var key = document.Keys.Add();
key.Id = "codeKey";
key.Columns.Add(code);

document.DefaultKey = key;
```

See [[Keys and Foreign Keys]].

## Rows

Rows are added through `Rows.Add()` and values are assigned by column ID:

```csharp
var row = document.Rows.Add();
row["code"] = "BE";
row["population"] = 3_700_000;
```

See [[Columns and Rows]].

## Clearing content

`ClearContent()` removes data rows but keeps the document structure and metadata:

```csharp
document.ClearContent(convertToMetaOnly: true);
```

When `convertToMetaOnly` is `true`, the document is marked as a meta document. Calling `Clear()` later does not implicitly reset that state.

`Clear()` clears metadata and structural content as implemented by the document object while preserving the current `MetaOnly` state.
