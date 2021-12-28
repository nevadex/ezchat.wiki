# Guide to the Configuration File

The configuration file is at `publish/admin/config.toml`
This file controls most aspects of EZchat and allows you to customize them.
This guide shows what each item is and what it does.

---

## Basic

For the `[basic]` section of the file.

| Item       | Description                                                                      | Valid Data Type |
|------------|----------------------------------------------------------------------------------|-----------------|
| siteName   | Sets the name at the top of the website.                                         | String          |
| siteTitle  | Sets the title of the website in the tab                                         | String          |
| motd       | Sets the message of the day, under the name.<br>Leave empty to remove.           | String          |
| escapeLink | Sets the link of the Escape button next to the name.<br>Leave empty to remove.   | String (link)   |
| recentMsgs | Sets how many recent messages to load on connection.<br>Leave empty to load none.| Integer         |

## Admin

For the `[admin]` section of the file.

| Item              | Description                                                                                    | Valid Data Type |
|-------------------|------------------------------------------------------------------------------------------------|-----------------|
| adminUids         | Sets the UIDs of admins on EZchat.                                                             | String Array    |
| useAdminAttribute | Decides if using the `?admin=true` attribute to provide admin.<br>**SECURITY VULNERABILITY!!** | Boolean         |

## Advanced

For the `[advanced]` section of the file

> It is **NOT** recommended to change these settings unless you know **exactly** what you are doing.

| Item    | Description                         | Valid Data Type |
|---------|-------------------------------------|-----------------|
| ports   | Sets the hosting ports of EZchat.   | Integer Array   |
| addr    | Sets the hosting address of EZchat. | String          |
| msglog  | Message log file location           | String          |
| banlist | Banlist file location               | String          |