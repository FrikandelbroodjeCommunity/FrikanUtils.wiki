This goes into how to use the File System as a server owner.

## Setting up the file system

A file provider may require some setup steps before it works, an example of this is the `RemoteFileProvider`, which is included by default. Make sure to follow the setup steps carefully.

In order to use a file system, consult the provided documentation. For the `LocalFileProvider` and `RemoteFileProvider` setup and usage instructions are provided here.

## `LocalFileProvider`

The local file provider is always active and will always attempt to read file from the `FrikanUtils` config folder, regardless of which plugin calls the provider. This allows you to place all files in a single folder, making it easier to use the same files for multiple plugins.

### Setup

No setup required.

### Usage

The plugin which uses the file provider should specify a folder and file name that you should use. Most plugins will also have this as a configurable option, so you can change it.

When searching for a file with a given `folder` and `file_name`, it will look for the file at the path as shown below. Here the `{port|global}` is the folder with the port of the server, or the global folder, depending on where you installed the FrikanUtils plugin.

```
LabAPI/Configs/{port|global}/{folder}/{file_name}
```

Or when only a `file_name` is given:

```
LabAPI/Configs/{port|global}/{file_name}
```

## `RemoteFileProvider`

The remote file provider downloads files from a remote server. This is a very basic implementation that does not use caching and has no possibility for authentication, meaning all files you want to download using this provider need to be public.

### Setup

To enable the file provider set the `RemoteFileProviderUrl` in the config. Here you should use the following parameters to denote the folder and filename.

`{0}` -> folder

`{1}` -> file name

If no folder is provided, the value `default` will be used for `{0}`. Both the folder and file name will be url-encoded before inserting into the url.

A couple of example urls are shown below:

```
https://www.example.com/{0}/{1}
https://www.example.com/sl/files/{0}/{1}
https://www.example.com/sl/files?file={0}&folder={1}
```

### Usage

When using this, you should make sure the expected file is available at the generated url.