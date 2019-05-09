**Syntax:**
```csharp
SlDatabase _Database = new SlDatabase();
_Database.InsertInto(<TABLE>, <FIELD/S>, <VALUE/S>)
```
```markdown
# TABLE: The table to insert the data into.
# FIELD/S: The name of the fields to insert data.
# VALUE/S: The data.
```
\
\
**Example:**
```csharp
SlDatabase _Database = new SlDatabase();
_Database.InsertInto("Users", "ID, Name, Password", "1, 'User1', 'Pass1'").GetAwaiter();
```
