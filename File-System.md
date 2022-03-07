# File System
> Added in v2.8

## Usage

When the file system is enabled from the config file, users on the website have the ability to upload, download, and view files on EZchat.

The host has the ability to determine how to moderate the files uploaded to EZchat, by choosing how the files are filtered and how/where they are stored. [All Config Options](https://github.com/nevadex/ezchat/wiki/Configuration#file-system)

By default, images and videos are rendered on the client, similar to other chat apps.  
It is possible to add a spoiler to images and videos as well.

## Host FS-DB Management

EZchat's file system uses LiteDB to store information about each file upload.  
The database contains additional information like upload time and UID of the uploader as information for the host.  
In order to open this database, you need the LiteDB Studio application, available standalone [here](https://github.com/mbdavid/LiteDB.Studio/releases/tag/v1.0.2)

Once the application is running, click connect. Set the file name to the location of the `fs.db` file.
![connection string image](https://github.com/nevadex/ezchat/blob/dev/repo/litedb-studio-fsdb-connection.png?raw=true)