
**Syntax:**
```csharp
SlDatabase _Database = new SlDatabase();
_Database.CreateDatabase(<PATH>)
```
```markdown
# PATH: Output location.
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
