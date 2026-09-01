# Loading and Saving

OpenCodeList.NET supports streams, file paths and `FileInfo` objects for both synchronous and asynchronous I/O.

## Load a known document type

### Code list

```csharp
var document = CodeListDocument.Load("countries.json");
```
or:

```csharp
await using var stream = File.OpenRead("countries.json");
var document = await CodeListDocument.LoadAsync(stream, cancellationToken);
```

### Code list set

```csharp
var set = CodeListSetDocument.Load("sets.json");
```

## Load without knowing the document type

Use `CodeListLoader` when the JSON may contain either a code list or a code list set:

```c sharp
CodeListBase document = CodeListLoader.Load("document.json");
```

or:

``` csharp
CodeListBase document = await CodeListLoader.LoadAsync(
    "document.json",
    cancellationToken);
```

Then inspect the runtime type:

``` csharp
if (document is CodeListDocument codeList)
{
    // ...
}
else if (document is CodeListSetDocument codeListSet)
{
    // ...
}
```

## Save

``` csharp
document.Save("countries.json");
```

Control formatting explicitly:

``` csharp
document.Save("countries.json", indent: false);
```

Asynchronous version:

``` csharp
await document.SaveAsync("countries.json", cancellationToken);
```

Or write to a stream:

``` csharp
await using var stream = File.Create("countries.json");
await document.SaveAsync(stream, indent: true, cancellationToken);
```

## Save as a meta document

`SaveAsMetaOnly()` writes the metadata and structure while omitting document content.

For `CodeListDocument`, the `dataSet` is omitted:

``` csharp
document.SaveAsMetaOnly("countries.meta.json");
```

For `CodeListSetDocument`, the `referenceSet` is omitted:

``` csharp
set.SaveAsMetaOnly("sets.meta.json");
```

Asynchronous equivalents are also available:

``` csharp
await document.SaveAsMetaOnlyAsync(
    "countries.meta.json",
    cancellationToken);
```

## MetaOnly state

`MetaOnly` describes whether the in-memory document represents a meta document.

Loading a document without content sets the state accordingly:

``` csharp
var document = CodeListDocument.Load("countries.meta.json");
Console.WriteLine(document.MetaOnly);
```

Adding a row to a code list changes it to a full document:

``` csharp
document.Rows.Add();
Console.WriteLine(document.MetaOnly); // false
```

Adding a document reference to a code list set likewise turns it into a full document.

`ClearContent(true)` explicitly marks a document as meta-only. `Clear()` preserves the existing meta-only state rather than resetting it implicitly.

## Indentation defaults

The convenience overloads that save to files or streams use indented JSON by default. Use overloads with the `indent` argument when compact JSON is required.
