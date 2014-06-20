## System Requirements
- Windows XP or higher
- .NET Framework 4.0 or higher
- Microsoft Visual Studio
  - 2010 Premium or better (with [NuGet](http://visualstudiogallery.msdn.microsoft.com/27077b70-9dad-4c64-adcf-c7cf6bc9970c) extension installed)
  - 2012 Express or better
  - 2013 Express or better

## Creating a new plugin project
### Step 1: Creating a class library project
1. Open Visual Studio.
2. On the **File** menu, click **New** and then click **Project**.
3. In the left pane, select **Installed**, and select **Visual C#** from the expanded list.
4. Select **Class Library** Template from the middle pane.
5. In the **Name** box, type a name for the new plugin.
6. In the **Location** box, select a save location.
7. Click **OK**.

### Step 2: Getting CupCake from NuGet package manager
1. NuGet is automatically included in Visual Studio 2012 and higher. If you still need to download it, you can do so from [here](http://docs.nuget.org/docs/start-here/installing-nuget).
2. Navigate to **Tools** -> **NuGet Package Manager** -> **Package Manager Console**
3. Run the following command in the console:  
**`PM> Install-Package CupCake`**
4. **IMPORTANT:** Restart Visual Studio for changes to take effect.

### Step 3: Adding a new CupCakeMuffin to the project
1. In Solution Explorer, right-click the project name and click **Add**, and then click **Add Class**.
The **Add New Item** dialog box appears with the **C# Class** icon already selected.
2. In the dialog box, enter a class name in the **Name** field and click **Add**. The new class is added to your project.
3. Replace the code with the following.

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using CupCake;
using CupCake.Core.Events;
using CupCake.Core.Log;
using CupCake.Messages.Receive;

namespace $NamespaceName$
{
    public class $PluginName$ : CupCakeMuffin
    {
        protected override void Enable()
        {
            // This code is run once your bot is started
        }
    }
}
```

You are now ready to start programming your bot for CupCake.