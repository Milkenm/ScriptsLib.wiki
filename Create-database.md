**Syntax:**
```csharp
SlDatabase _Database = new SlDatabase

_Database.CreateDatabase(<PATH>)
```
```markdown
# Path: The location to save the database.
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
			_Database.CreateDatabase(@"C:\Data\Database.mdf")
		}
	}
}
```
