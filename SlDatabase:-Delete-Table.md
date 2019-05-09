**Syntax:**
```csharp
SlDatabase _Database = new SlDatabase();
_Database.DeleteTable(<TABLE>);
```
```markdown
# TABLE: The table to delete (WARNING: all data is lost and cannot be recovered!).
```
\
\
**Example:**
```csharp
SlDatabase _Database = new SlDatabase();
_Database.DeleteTable("Users");
```
