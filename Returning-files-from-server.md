Returning files from the server is too simple. Create an action on your controller by simply returning ActionResult.File (filePath), as in the example below.

```C#
return ActionResult.File("filePathHere");
``` 

At the client layer, using the MobileAppServer.Client library (available from Nuget), simply call the **GetResultFile()** method, available from the **Client** class.

```C#
byte[] fileBytes = client.GetResultFile();
```