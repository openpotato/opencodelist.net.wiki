## Introduction

A [.NET](https://dotnet.microsoft.com/) library for parsing, validating, building and writing [OpenCodeList](https://openpotato.github.io/opencodelist/en/) documents. 

+ Supports `.NET 10`.
+ Supports OpenCodeList version `0.4.x`.
+ Includes document classes for code list and code list set documents.
+ Supports full documents as well as meta documents.
+ Supports synchronous and asynchronous loading and saving.
+ Parsing and serialization based on `System.Text.Json`.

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

``` csharp
using OpenCodeList;

var document = new CodeListDocument();

document.Identification.ShortName = "Countries";
document.Identification.CanonicalUri = new Uri("https://example.org/codelists/countries");
document.Identification.CanonicalVersionUri = new Uri("https://example.org/codelists/countries/2026");

var codeColumn = document.Columns.Add<StringColumn>();
codeColumn.Id = "code";
codeColumn.Name = NonLocalizedString.Create("Code");

var nameColumn = document.Columns.Add<StringColumn>();
nameColumn.Id = "name";
nameColumn.Name = NonLocalizedString.Create("Name");

var key = document.Keys.Add();
key.Id = "codeKey";
key.Columns.Add(codeColumn);

document.DefaultKey = key;

var row = document.Rows.Add();
row["code"] = "DE";
row["name"] = "Germany";

document.Validate();
document.Save("countries.json");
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

## Related projects

+ [OpenCodeList specification](https://openpotato.github.io/opencodelist/en/)
+ [OpenCodeList.NET repository](https://github.com/openpotato/opencodelist.net)
