## Language and Configuration

### 1. Language Settings
- To change the language, use the command:
```
/corelang [vi|en]
```
To reload and update the language configuration, use:

```
/corelang reload
```
Language configuration files are located in the plugin's main folder:

```
CoreGuardian/lang/...
```
You can edit the files directly to customize messages.

Currently, the plugin supports two languages: Vietnamese (vi) and English (en).

### 2. Command Blacklist Configuration
To view the list of restricted commands for members, use:
```
/blacklistcmd
```
To add a command to the blacklist:

```
/blacklistcmd add [command]
```
The plugin comes with some predefined special commands stored in sqlite.db.

To view all blacklisted commands:

```
/blacklistcmd list
```
To remove a command from the blacklist:

```
/blacklistcmd remove [command]
```
To view banned IPs:

```
/blacklistcmd listip
```
To manually add an IP to the banned list:

```
/blacklistcmd addip [ip]
```
Example: **/blacklistcmd addip 103.164.0.1**

To remove an IP from the banned list:
```
/blacklistcmd removeip [ip]
```