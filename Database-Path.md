
You need to give the class the database location, right?
For that, you need to insert that code line into your load event.

**Syntax:**
```csharp
SlDatabase._DatabasePath = <PATH>;
```
```markdown
# PATH: The location where the database is located, including the database name.
```
**Example:**
```csharp
using ScriptsLib.Database;

namespace Scripts
{
	public partial class Main : Form
	{
		public Main()
		{
			SlDatabase._DatabasePath = @"C:\Data\Database.mdf";
		}
	}
}
```

*If you don't have a database, you can create one using the [CreateDatabase](https://github.com/Milkenm/ScriptsLib/wiki/SlDatabase:-Create-Database) thing.*
