### System.IO.SafeTraversal v2.0.0

What is **File Safety Checking Option**? and why is it so important? Well, this is so important if you're insisted on using result of traversal to do IO operations. By default, it does secure traversal by not allowing single exception being thrown when you hit unauthorized access folder. But, for files, the result is not guaranteed to be used safely for IO operations. You must handle them by yourself. By specifying *fileSafetyChecking* parameter to true, you'll get totally secure result that is ready for IO operations. Keep in mind that this mechanism only works for NTFS file system where there is a security feature called access control that allows you to set specific access level for certain users. This mechanism only be found at .NET Framework version, so you won't find it within **System.IO.SafeTraversal.Core** namespace.

So, that sounds great! But, wait.. What is the downside? Well, because it must do double checking than the others, this feature results in slower performance. But, the good news is the difference is minor and you can use the result directly without worrying deny-access error.

1. Reference all the required names.

```csharp
using System.IO;
//For .NET Framework only
using System.IO.SafeTraversal;
```

2. To use instance error logging functionality, instantiate SafeTraversal class inside a method or as a global variable and subscribe its event within method or constructor

```csharp
 SafeTraversal safeTraversal = new SafeTraversal();
 safeTraversal.LogError += (e, v) => WriteLine($"Error=`{v.ErrorMessage}`");
```

3. Let's define the path that we would like to traverse as a global variable.

```csharp
 private readonly static string PATH_ONE = @"E:\sample data";
```

4. Traverse top level files

```csharp
//files
foreach (string file in safeTraversal.TraverseFiles(PATH_ONE, true))
{
	//process result here
}
//or 
foreach (string file in safeTraversal.TraverseFiles(PATH_ONE, true, SearchOption.TopDirectoryOnly))
{
	//process result here
}
//or
foreach (FileInfo file in safeTraversal.TraverseFiles(new DirectoryInfo(PATH_ONE), true,  SearchOption.TopDirectoryOnly))
{
	//process result here
}
```

5. Traverse all level files

```csharp
foreach (string file in safeTraversal.TraverseFiles(PATH_ONE, true, SearchOption.AllDirectories))
{
	//process result here
}
```

The remainder of its use will be same. Just specifying false/true for fileSafetyChecking option.