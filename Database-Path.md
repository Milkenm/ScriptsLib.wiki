
You need to give the class the database location, right?
For that, you need to insert that code line into your load event.

**Syntax:**
```csharp
SlDatabase._DatabasePath = <PATH>;
```
**Example:**
```csharp
using ScriptsLib.Database;

namespace DefineDatabase
{
	public partial class DefineDatabase
	{
		public MainLoad()
		{
			SlDatabase._DatabasePath = @"C:\Data\Database.mdf";
		}
	}
}
```

*If you don't have a database, you can create one using the [CreateDatabase]() thing.*
