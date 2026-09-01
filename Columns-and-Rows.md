# Columns and Rows

A code list is modeled as a collection of typed columns plus a collection of rows.

## Common column properties

All column classes derive from `Column` and share these properties:

``` csharp
column.Id
column.Name
column.Description
column.Nullable
column.Optional
```

`Name` and `Description` are `LocalizableString` values. See [[Localization]].

`Nullable` controls whether a present row property may contain JSON `null`. `Optional` controls whether the row property may be omitted completely.

## Column types

### StringColumn

``` csharp
var column = document.Columns.Add<StringColumn>();
column.Id = "name";
column.Name = NonLocalizedString.Create("Name");
column.MinLength = 1;
column.MaxLength = 100;
column.Pattern = "^[A-Z].*$";
column.Language = "en";
```

String values can be plain strings or localized string objects.

### EnumColumn

``` csharp
var column = document.Columns.Add<EnumColumn>();
column.Id = "status";
column.Name = NonLocalizedString.Create("Status");
column.Language = "en";

column.Members.Add(new EnumMember
{
    Value = "active",
    Description = NonLocalizedString.Create("Active")
});

column.Members.Add(new EnumMember
{
    Value = "inactive",
    Description = NonLocalizedString.Create("Inactive")
});
```

A row value is a single string matching one of the declared member values.

### EnumSetColumn

``` csharp
var column = document.Columns.Add<EnumSetColumn>();
column.Id = "roles";
column.Name = NonLocalizedString.Create("Roles");

column.Members.Add(new EnumMember { Value = "student" });
column.Members.Add(new EnumMember { Value = "teacher" });
```

A row value is an enumerable set of strings:

``` csharp
row["roles"] = new[] { "student", "teacher" };
```

### IntegerColumn

``` csharp
var column = document.Columns.Add<IntegerColumn>();
column.Id = "sortOrder";
column.Name = NonLocalizedString.Create("Sort order");
column.MinValue = 0;
column.MaxValue = 100;
```

### NumberColumn

``` csharp
var column = document.Columns.Add<NumberColumn>();
column.Id = "factor";
column.Name = NonLocalizedString.Create("Factor");
column.MinValue = 0m;
column.MaxValue = 100m;
column.ExclusiveMinValue = null;
column.ExclusiveMaxValue = null;
```

The current object model represents number bounds with `decimal`.

### BooleanColumn

``` csharp
var column = document.Columns.Add<BooleanColumn>();
column.Id = "active";
column.Name = NonLocalizedString.Create("Active");
```

### DateOnlyColumn

``` csharp
var column = document.Columns.Add<DateOnlyColumn>();
column.Id = "validDate";
column.Name = NonLocalizedString.Create("Valid date");
column.MinValue = new DateOnly(2026, 1, 1);
column.MaxValue = new DateOnly(2026, 12, 31);
```

### TimeOnlyColumn

``` csharp
var column = document.Columns.Add<TimeOnlyColumn>();
column.Id = "startTime";
column.Name = NonLocalizedString.Create("Start time");
column.MinValue = new TimeOnly(8, 0);
column.MaxValue = new TimeOnly(18, 0);
```

### DateTimeColumn

``` csharp
var column = document.Columns.Add<DateTimeColumn>();
column.Id = "publishedAt";
column.Name = NonLocalizedString.Create("Published at");
column.MinValue = new DateTimeOffset(2026, 1, 1, 0, 0, 0, TimeSpan.Zero);
```

### JsonColumn

``` csharp
var column = document.Columns.Add<JsonColumn>();
column.Id = "data";
column.Name = NonLocalizedString.Create("Data");
column.SchemaUri = new Uri("https://example.org/schema.json");
```

A JSON column can contain a `JsonObject` or `JsonArray`:

``` csharp
row["data"] = new JsonObject
{
    ["value"] = 42
};
```

## Add rows

``` csharp
var row = document.Rows.Add();
row["code"] = "A";
row["name"] = "Example";
```

Read values using the same indexer:

``` csharp
var code = row["code"] as string;
```

The row object checks the target column type during assignment and throws `FormatException` for incompatible values.

## Optional and nullable values

``` csharp
var comment = document.Columns.Add<StringColumn>();
comment.Id = "comment";
comment.Name = NonLocalizedString.Create("Comment");
comment.Optional = true;
comment.Nullable = true;
```

The following are different:

``` csharp
// Property omitted completely
var row1 = document.Rows.Add();
row1["code"] = "A";

// Property explicitly present with null
var row2 = document.Rows.Add();
row2["code"] = "B";
row2["comment"] = null;
```

## Collection behavior

Columns can only be removed while the code list contains no rows. This protects the document from structural changes that would invalidate already populated data.
