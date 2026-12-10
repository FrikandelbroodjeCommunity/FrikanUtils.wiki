The File System makes it easier for server owners to re-use files by placing all files in the same folder. Additionally, it allows developers to create their own file providers, this way it can add the functionality to search on a server for a file.

## Default file provider

By default, only the `LocalFileProvider` is included. This will search for files in the `LabAPI/configs/{port or global}/FrikanUtils` if no folder is included in the search. If a folder is included in the search will look in the folder `LabAPI/configs/{port or global}/FrikanUtils/{folder}` where `{folder}` is the folder defined in the search.

> [!WARNING]
> It is not recommended to include sub-folders within the `folder` parameter, the `LocalFileProvider` will be able to handle it, but custom file providers may not. (So, `audio` will be fine but `audio/stingers` may cause issues with custom file providers)

## Getting files

There are 3 ways of getting a files, depending on how you want to receive the information. The 3 different ways of getting a file are described below.

### Path

Using `FileHandler.SearchFullPath(string filename, string folder = null, Action<string> onResult = null)` it is possible to search for the path to a file on the drive.

The `filename` should be the full name of the file that needs to be searched for, including the file extension. The `folder` is an optional argument, if a folder is given, it will direct the search to look in that folder.

Because the result is returned within a `Task`, to allow asynchronous file providers, this should be awaited to get the result. However, in some cases you may want to execute code on the main thread using the gathered information. In these cases the `onResult` can be used as this action will be executed on the main thread and given the result.

If the file could not be found, a `null` value is returned.

### String contents

Using `FileHandler.SearchFileContents(string filename, string folder = null, Action<string> onResult = null)` it is possible to search for the string of contents of a file.

The `filename` should be the full name of the file that needs to be searched for, including the file extension. The `folder` is an optional argument, if a folder is given, it will direct the search to look in that folder.

Because the result is returned within a `Task`, to allow asynchronous file providers, this should be awaited to get the result. However, in some cases you may want to execute code on the main thread using the gathered information. In these cases the `onResult` can be used as this action will be executed on the main thread and given the result.

If the file could not be found, a `null` value is returned.

### Contents

Using `FileHandler.SearchFile<T>(string filename, string folder = null, Action<string> onResult = null)` it is possible to search for file contents. The contents will be automatically read and converted to the given type `T`, which must be a nullable (`class`) type. 

> [!TIP]
> If you want to read the stream yourself, you should get the path to the file and from there create the stream.

The `filename` should be the full name of the file that needs to be searched for, including the file extension. The `folder` is an optional argument, if a folder is given, it will direct the search to look in that folder. The `json` arguments determines the formatting that will be used to read the file, if set to `true` the file needs to be JSON formatted, otherwise it is expected to use the YAML format.

Because the result is returned within a `Task`, to allow asynchronous file providers, this should be awaited to get the result. However, in some cases you may want to execute code on the main thread using the gathered information. In these cases the `onResult` can be used as this action will be executed on the main thread and given the result.

If the file could not be found, a `null` value is returned.

## Recommendations for parameters

Make the folder and filename configurable for files that may be used by other plugins as well. As an example, making the folder and filename configurable for an audio file will make it easy for server hosts to re-use the same audio file for different plugins.

Files that may also be retrieved using the [backup file provider]() should be unique to prevent conflicts, unless you know such a conflict is unlikely or does not matter (such as for audio files).

## Examples

The example below show a few code snippets with explanations.

```cs
// Example loading a word blacklist and storing it, as this doesn't interact with the game world it does not need to execute on the main thread.
// The file is formatted in json as denoted by the .json extension, so we need to pass true for JSON formatting.
internal static async Task Load()
{
    var current = await FileHandler.SearchFile<string[]>("blacklisted_words.json", null, true);

    // Do nothing as we don't have a current list
    if (current == null)
    {
        return;
    }

    _blacklistedWords = current;
}

// Same as above, however this time the function does not need to be marked as asynchronous.
internal static void AltLoad()
{
    current = await FileHandler.SearchFile<string[]>("blacklisted_words.json", null, true).ContinueWith(task =>
    {
        if (task.Result != null)
        {
            _blacklistedWords = current;
        }
    });
}

// Example where running on the main thread matters as it needs to spawn multiple GameObjects.
// Takes the file from a folder named "objects".
internal static void Spawn()
{
    FileHandler.SearchFile<string[]>("object_names.yaml", "objects", false, result =>
    {
        foreach (var name in result)
        {
            var obj = new GameObject(name);
            obj.AddComponent<ExampleComponent>();
        }
    });
}
```