This guid covers how to use the file systems as a server owner or administrator.

## Setting up the file system

A file provider may require some setup steps before it works, an example of this is the `RemoteFileProvider`, which is included by default. Make sure to follow the setup steps carefully.

In order to use a file system, consult the provided documentation. For the `LocalFileProvider` and `RemoteFileProvider` setup and usage instructions are provided here.

If you use a custom file provider, review their documentation.

> [!NOTE]
> It is recommended to pick 1 file provider to use, as this will keep all files together in the same place, making it easier to add, replace or remove files.

### `LocalFileProvider`

The local file provider is always active and will always attempt to read file from the `FrikanUtils` config folder, regardless of which plugin calls the provider. This allows you to place all files in a single folder, making it easier to use the same files for multiple plugins.

#### Setup

No setup required.

#### Usage

The plugin which uses the file provider should specify a folder and file name that you should use. Most plugins will also have this as a configurable option, so you can change it.

When searching for a file with a given `folder` and `file_name`, it will look for the file at the path as shown below. Here the `{port|global}` is the folder with the port of the server, or the global folder, depending on where you installed the FrikanUtils plugin.

```
LabAPI/Configs/{port|global}/{folder}/{file_name}
```

Or when only a `file_name` is given:

```
LabAPI/Configs/{port|global}/{file_name}
```

### `RemoteFileProvider`

The remote file provider downloads files from a remote server. This is a very basic implementation that does not use caching and has no possibility for authentication, meaning all files you want to download using this provider need to be public.

#### Setup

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

> [!WARNING]
> No path traversal or other protection is provided by the plugin, the destination should make sure it handles the requests in a secure manner.

#### Usage

When using this, you should make sure the expected file is available at the generated url.

### `BackupFileProvider`

The backup file provider can download files according to instructions set out by the developer of a plugin you installed. 

This is intended to make setting up plugins easier, as the file will automatically be placed in a spot the plugin is able to find it and updated when the plugin updates.

#### Setup

No setup required.

#### Usage

Developers will need to specify from where to download the backup file. For server owners it will work automatically.

## Adding different types of files

Most plugins will provide the required files and instructions on how to install those files

### Audio files

For the Audio API to use an audio file, it needs to be in a <code>.ogg</code> file with <code>mono</code> audio and a refresh rate of <code>48000hz</code>.

When using the `LocalFileProvider`, you can add your audio files in the `/LabAPI/configs/{port|global}/FrikanUtils/Audio` folder.
