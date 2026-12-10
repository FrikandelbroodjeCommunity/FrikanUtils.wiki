You can use the backup file system in order to make setting up your plugin easier for server hosts that use your plugin.

It will automatically download a file you have provided with your release on GitHub (or from another webserver). Keep in mind that you should not distribute copyrighted content (such as copyrighted music), instead have server owners download these files manually.

## Registering a backup file URL

Start by determining the name of the file and the folder it should be placed in (if a server owner were to manually install it).

The file name should be unique to prevent conflicts with other plugins, a recommended format is `{developer}.{filename}.{extension}`.

Once you have this, you can create your URL.

### Creating a URL

The URL should point to a specific file on the web. 
Each time the version number of the plugin gets updated, it will attempt to retrieve the file again.

When registering the URL in the next step, it will be formatted using the version with the following arguments. (This is possible since we always require the version when registering the backup).

 - `{0}` - Major version
 - `{1}` - Minor version
 - `{2}` - Build version
 - `{3}` - Revision version
 - `{file_name}` - File name can be filled in later to use holiday files

When generating a URL for GitHub, the `BackupFileProvider.GetGithubUrl(string username, string repository, string versionFormat = "{0}.{1}.{2}")` helper function can be used.

The `username` and `repository` must match the username and repository values in the URL. The filename will be entered into the URL later by replacing`{file_name}` in the generated URL. 

By default, a format of `{0}.{1}.{2}` will be used (e.g. 1.0.0). If you use a different versioning on GitHub for your releases, make sure this matches your format.

### Registering

After creating the URL, we can actually register the desire for a backup URL using `BackupFileProvider.RegisterBackup(Version version, string filename, string folder, string url, HolidayType[] holidayTypes = null)` or `BackupFileProvider.RegisterBackup(Plugin plugin, string filename, string folder, string url, HolidayType[] holidayTypes = null)`.

The version will automatically be placed in the URL and used to determine whether the file should be downloaded again.

The filename and folder must match precisely what is later given to the `FileHandler`. When a duplicate folder and file combination is registered, the previous value will be overwritten.

There is an optional parameter for `holidayTypes`. By default, it will not try to download holiday specific files to reduce web request. However, if you host a file specifically for a certain holiday, you can give an array with the holidays that have specific files. In those cases, it will also attempt to download a holiday file.

When a holiday is active in-game it will first try to download `{holiday}-{filename}` from the URL before attempting `{filename}`. (Only works if `{file_name}` was used as part of the URL!)
