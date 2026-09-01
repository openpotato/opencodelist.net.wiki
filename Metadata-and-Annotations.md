# Metadata and Annotations

Both `CodeListDocument` and `CodeListSetDocument` derive from `CodeListBase` and therefore share common document metadata.

## Identification

The `Identification` object contains the primary metadata for an OpenCodeList document:

``` csharp
var identification = document.Identification;

identification.Language = "en";
identification.ShortName = "Countries";
identification.LongName = "Country codes";
identification.Description = "Example country code list";
identification.Version = "2026";
identification.CanonicalUri = new Uri("urn:example:countries");
identification.CanonicalVersionUri = new Uri("urn:example:countries:2026");
identification.PublishedAt = DateTimeOffset.UtcNow;
```

Other available metadata includes:

+ `Tags`
+ `ChangeLog`
+ `Publisher`
+ `ValidFrom`
+ `ValidTo`
+ `LocationUrls`
+ `AlternateLanguageLocations`
+ `AlternateFormatLocations`
+ `Extensions`

## Publisher

``` csharp
identification.Publisher = new Publisher
{
    ShortName = "Example",
    LongName = "Example Organization",
    Url = new Uri("https://example.org/")
};
```

A publisher can also contain an external identifier:

``` csharp
identification.Publisher.Identifier = new Identifier
{
    Value = "42",
    Source = new IdentifierSource
    {
        ShortName = "ExampleRegistry",
        Url = new Uri("https://example.org/registry")
    }
};
```

## Custom extensions

OpenCodeList allows `x-` extension properties for identification and publisher objects. OpenCodeList.NET exposes them as `IDictionary<string, JsonElement>`.

``` csharp
identification.Extensions = new Dictionary<string, JsonElement>
{
    ["x-internal-id"] = JsonSerializer.SerializeToElement("ABC-42")
};

identification.Publisher.Extensions = new Dictionary<string, JsonElement>
{
    ["x-contact-email"] = JsonSerializer.SerializeToElement("info@example.org")
};
```

## Annotations

Annotations can contain human-readable descriptions and/or application-specific JSON information.

``` csharp
document.Annotation = new Annotation
{
    Descriptions =
    [
        new Description
        {
            Language = "en",
            Format = "markdown",
            Content = "This is an **annotation**."
        }
    ]
};
```

Application information can be stored as arbitrary JSON:

``` csharp
document.Annotation = new Annotation
{
    AppInfo = new JsonObject
    {
        ["application"] = "example",
        ["revision"] = 3
    }
};
```

## Comments

Top-level OpenCodeList comments are exposed through `Comments`:

``` csharp
document.Comments.Add("Generated automatically.");
```

## Alternate language locations

``` csharp
identification.AlternateLanguageLocations =
[
    new LanguageLocation
    {
        Language = "de",
        Url = new Uri("https://example.org/countries.de.json")
    }
];
```

## Alternate format locations

``` csharp
identification.AlternateFormatLocations =
[
    new MimeTypedUri
    {
        MimeType = "text/csv",
        Url = new Uri("https://example.org/countries.csv")
    }
];
```
