## Introduction

**OpenCodeList.NET** is a .NET library for parsing, validating, building and writing [OpenCodeList](https://openpotato.github.io/opencodelist/en/) documents. 

+ Supports `.NET 10`.
+ Supports OpenCodeList version `0.4.x`.
+ Includes document classes for code list and code list set documents.
+ Supports full documents as well as meta documents.
+ Supports synchronous and asynchronous loading and saving.
+ Parsing and serialization based on `System.Text.Json`.
+ Semantic validation implemented with [FluentValidation](https://github.com/FluentValidation/FluentValidation).

## Installation

Install the package from [NuGet](https://www.nuget.org/packages/opencodelist.net/) using the .NET CLI:

``` bash
dotnet add package OpenCodeList.Net
```

Or using the Package Manager Console in Visual Studio:

``` powershell
Install-Package OpenCodeList.Net
```

Or add the package reference directly to your project file:

``` xml
<ItemGroup>
  <PackageReference Include="OpenCodeList.Net" Version="x.y.z" />
</ItemGroup>
```

Replace `x.y.z` with the desired package version.

## Quick start

### Load a document

If the expected document type is already known, use `CodeListDocument` or `CodeListSetDocument` directly:

```csharp
using OpenCodeList;

var document = CodeListDocument.Load("countries.json");
```

The asynchronous equivalent is:

```csharp
using OpenCodeList;

var document = await CodeListDocument.LoadAsync("countries.json");
```

If the document type is not known in advance, use `CodeListLoader`:

```csharp
using OpenCodeList;

CodeListBase document = CodeListLoader.Load("document.json");

switch (document)
{
    case CodeListDocument codeList:
        Console.WriteLine($"Code list with {codeList.Rows.Count} rows");
        break;

    case CodeListSetDocument codeListSet:
        Console.WriteLine($"Code list set with {codeListSet.DocumentRefs.Count} references");
        break;
}
```

### Build a code list

A `CodeListDocument` contains identification metadata, column definitions, keys, optional foreign keys and data rows.

```csharp
using OpenCodeList;

var document = new CodeListDocument();

document.Identification.ShortName = "Countries";
document.Identification.CanonicalUri = new Uri("urn:example:countries");
document.Identification.CanonicalVersionUri = new Uri("urn:example:countries:2026");

var code = document.Columns.Add<StringColumn>();
code.Id = "code";
code.Name = NonLocalizedString.Create("Code");

var name = document.Columns.Add<StringColumn>();
name.Id = "name";
name.Name = NonLocalizedString.Create("Name");

var key = document.Keys.Add();
key.Id = "codeKey";
key.Name = NonLocalizedString.Create("Code key");
key.Columns.Add(code);

document.DefaultKey = key;

var germany = document.Rows.Add();
germany["code"] = "DE";
germany["name"] = "Germany";

var france = document.Rows.Add();
france["code"] = "FR";
france["name"] = "France";
```

### Validate and save

Call `Validate()` before persisting a document you constructed or modified:

```csharp
var result = document.Validate(); 

if (!result.IsValid) 
{ 
    // Handle validation errors 
    return; 
}

document.Save("countries.json");
```

Indented output is enabled by default for file saves. To control indentation explicitly:

```csharp
document.Save("countries.json", indent: false);
```

Asynchronous saving is also available:

```csharp
await document.SaveAsync("countries.json", cancellationToken);
```

### Meta documents

OpenCodeList supports metadata-only variants of code list and code list set documents.

A code list meta document omits `dataSet`; a code list set meta document omits `referenceSet`.

To serialize an existing document as metadata only:

```csharp
document.SaveAsMetaOnly("countries.meta.json");
```

## Wiki contents

+ [[Code List Documents]]
+ [[Code List Set Documents]]
+ [[Columns and Rows]]
+ [[Keys and Foreign Keys]]
+ [[Localization]]
+ [[Metadata and Annotations]]
+ [[Loading and Saving]]
+ [[Validation and Errors]]

## Standards

+ [OpenCodeList](https://openpotato.github.io/opencodelist/en/) > The OpenCodeList specification

## Releases

+ [OpenCodeList.NET on NuGet](https://www.nuget.org/packages/OpenCodeList.Net/)
+ [Changelog](https://github.com/openpotato/opencodelist.net/blob/develop/CHANGELOG.md)
