
**Syntax:**
```csharp
SlDatabase _Database = new SlDatabase();
_Database.CreateDatabase(<PATH>)
```
```markdown
# PATH: The location to save the database.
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
			SlDatabase _Database = new SlDatabase();
			_Database.CreateDatabase(@"C:\Data\Database.mdf")
		}
	}
}
```
