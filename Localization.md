# Localization

OpenCodeList.NET supports localized metadata and localized string values using BCP 47 language tags.

The object model distinguishes between language-neutral and localized text through the abstract `LocalizableString` type.

## Non-localized text

Use `NonLocalizedString` when a name or description consists of one plain string:

``` csharp
column.Name = NonLocalizedString.Create("Name");
column.Description = NonLocalizedString.Create("Display name");
```

The equivalent JSON representation is:

``` json
{
  "name": "Name",
  "description": "Display name"
}
```

## Localized text

Use `LocalizedString` for language-specific values:

``` csharp
column.Name = new LocalizedString(new Dictionary<string, string>
{
    ["de"] = "Name",
    ["en"] = "Name",
    ["fr"] = "Nom"
});
```

Or build it incrementally:

``` csharp
column.Description = LocalizedString
    .Create()
    .AddValue("de", "Beschreibung")
    .AddValue("en", "Description");
```

Read a localized value with `GetValue()`:

``` csharp
var name = (LocalizedString)column.Name;
Console.WriteLine(name.GetValue("de"));
```

The equivalent JSON representation is:

``` json
{
  "name": {
    "de": "Name",
    "en": "Name",
    "fr": "Nom"
  }
}
```

## Where LocalizableString is used

Localized text is supported for:

+ column `Name` and `Description`
+ key `Name` and `Description`
+ foreign key `Name` and `Description`
+ enum member `Description`

## Localized row values

A `StringColumn` can also contain a localized row value.

``` csharp
var name = document.Columns.Add<StringColumn>();
name.Id = "name";
name.Name = NonLocalizedString.Create("Name");

var row = document.Rows.Add();
row["name"] = new Dictionary<string, string>
{
    ["de"] = "Deutschland",
    ["en"] = "Germany",
    ["fr"] = "Allemagne"
};
```

When loaded from JSON, localized string values are exposed as `Dictionary<string, string>`.

## Default language

The document-wide default language is set through identification metadata:

``` csharp
document.Identification.Language = "en";
```

String, enum and enum-set columns can override it:

``` csharp
var column = document.Columns.Add<StringColumn>();
column.Language = "de";
```

## Validation of language tags

The current library uses the [Enbrea.Bcp47](https://github.com/enbrea/enbrea.bcp47) and [Enbrea.Bcp47.Iana](https://github.com/enbrea/enbrea.bcp47) libraries for language-tag validation. Invalid language tags are reported when `Validate()` is called.
