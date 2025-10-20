Custom file providers are useful for servers that want to have full control over where their files are located. When hosting multiple servers it can also be used to synchronise files between multiple servers, by getting them from a central server.

For an example of an implementation, you can take a look at the [`LocalFileProvider`](../blob/master/FrikanUtils/FileSystem/LocalFileProvider.cs).

## Creating a File Provider
To create a file provider we need to create a new class which extends `BaseFileProvider`, as shown below. Because this example is not asynchronous, we need to use `Task.FromResult` to get a task which contains the result. You can add your own implementation on how to search for the path and the file. When using a remote storage location, when getting a path the file might first need to be downloaded. The name of the provider functions as a way of ensuring the same provider cannot be registered twice, preventing unnecessary searches.

```cs
public class ExampleProvider : BaseFileProvider
{
    public override string Name => "Example provider";

    public override Task<string> SearchFullPath(string filename, string folder)
    {
        return Task.FromResult<string>(null);
    }

    public override Task<T> SearchFile<T>(string filename, string folder, bool json)
    {
        return Task.FromResult<T>(null);
    }
}
```

## Add Holiday files

The system allows server owners to have files be picked based on whether there is a holiday (e.g. Halloween or Christmas) active on the server. To implement this for your file provider, you can use the helper method `GetHolidayFilenames`, which takes the filename given to the provider and will return an enumerable over all possible holliday filenames. You will have to go over this resulting enumerable in your own code to check if any files exist.

This is not done automatically to allow for custom implementations. For example, if you request the files from a webserver, you could have the webserver check the holidays and give it as a query parameter, this way you reduce the request amount a little bit. In reality this is probably an unnecessary optimisation as at most 2 request will be sent for each search job, 1 for the active event and 1 without the active event.

## Registering

After creating the provider, you will need to let the file system know to use your file provider when searching. This can be done by passing an instance to `FileHandler.RegisterProvider(BaseFileProvider provider)`.

> [!Warning]
> When registering a provider with the same name as a module which is already registered, the new provider will override the old provider. A warning is shown in the console to indicate a provider was overwritten.