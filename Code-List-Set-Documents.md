# Code List Set Documents

`CodeListSetDocument` represents an OpenCodeList code list set: a document containing references to external code lists and/or other code list sets.

## Create a set

``` sharp
var set = new CodeListSetDocument();

set.Identification.ShortName = "EducationCodeLists";
set.Identification.CanonicalUri = new Uri("urn:example:education-codelists");
set.Identification.CanonicalVersionUri = new Uri("urn:example:education-codelists:2026");
```

## Reference a code list

Use `DocumentRefs.Add<T>()` with `ExternalCodeListDocumentRef`:

``` csharp
var countries = set.DocumentRefs.Add<ExternalCodeListDocumentRef>();
countries.CanonicalUri = new Uri("urn:example:countries");
countries.CanonicalVersionUri = new Uri("urn:example:countries:2026");
countries.LocationUrls =
[
    new Uri("https://example.org/countries.json")
];
```

## Reference another code list set

``` csharp
var classifications = set.DocumentRefs.Add<ExternalCodeListSetDocumentRef>();
classifications.CanonicalUri = new Uri("urn:example:classifications");
classifications.LocationUrls =
[
    new Uri("https://example.org/classifications.json")
];
```

## Work with references

``` csharp
Console.WriteLine(set.DocumentRefs.Count);

foreach (var reference in set.DocumentRefs)
{
    Console.WriteLine(reference.CanonicalUri);
}
```

The runtime type tells you what kind of target is referenced:

``` csharp
foreach (var reference in set.DocumentRefs)
{
    switch (reference)
    {
        case ExternalCodeListDocumentRef codeListRef:
            Console.WriteLine($"Code list: {codeListRef.CanonicalUri}");
            break;

        case ExternalCodeListSetDocumentRef setRef:
            Console.WriteLine($"Code list set: {setRef.CanonicalUri}");
            break;
    }
}
```

## Meta documents

A loaded code list set without a `referenceSet` is represented as a meta document:

``` csharp
var set = CodeListSetDocument.Load("set.meta.json");

if (set.MetaOnly)
{
    Console.WriteLine("Metadata-only code list set");
}
```

`SaveAsMetaOnly()` can also serialize a populated set without its references.
