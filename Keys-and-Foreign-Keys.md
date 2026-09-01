# Keys and Foreign Keys

Keys define uniqueness inside a code list. Foreign keys reference a key in an external code list.

## Define a key

``` csharp
var codeColumn = document.Columns["code"];

var key = document.Keys.Add();
key.Id = "codeKey";
key.Name = NonLocalizedString.Create("Code key");
key.Columns.Add(codeColumn);
```

A compound key references more than one column:

``` csharp
var languageColumn = document.Columns["language"];

var key = document.Keys.Add();
key.Id = "codeLanguageKey";
key.Columns.Add(codeColumn);
key.Columns.Add(languageColumn);
```

Key columns must belong to the same `CodeListDocument`.

The OpenCodeList specification requires key columns to be non-optional and non-nullable. `Validate()` checks the corresponding constraints and also verifies uniqueness of key values across rows.

## Default key

When several keys exist, one can be selected as the preferred/default key:

``` csharp
document.DefaultKey = document.Keys["codeKey"];
```

The assigned key must belong to the document.

## Foreign keys

A foreign key consists of local columns plus an `ExternalKeyRef` that identifies the external code list and key.

``` csharp
var federalStateColumn = document.Columns["federalState"];

var foreignKey = document.ForeignKeys.Add();
foreignKey.Id = "federalStateForeignKey";
foreignKey.Name = NonLocalizedString.Create("Federal state");
foreignKey.Columns.Add(federalStateColumn);

foreignKey.KeyRef = new ExternalKeyRef
{
    KeyId = "codeKey",
    CodeListRef = new ExternalCodeListDocumentRef
    {
        CanonicalUri = new Uri("urn:example:federal-states"),
        CanonicalVersionUri = new Uri("urn:example:federal-states:2026"),
        LocationUrls =
        [
            new Uri("https://example.org/federal-states.json")
        ]
    }
};
```

The order of local columns matters for compound foreign keys and corresponds to the order of columns in the referenced external key.

## Lookup helpers

Collections expose helper methods for lookup:

``` csharp
Key key = document.Keys["codeKey"];
ForeignKey foreignKey = document.ForeignKeys["federalStateForeignKey"];

var maybeKey = document.Keys.FindOrDefault(x => x.Id == "otherKey");

if (document.Keys.TryFind(x => x.Id == "codeKey", out var found))
{
    Console.WriteLine(found.Id);
}
```
