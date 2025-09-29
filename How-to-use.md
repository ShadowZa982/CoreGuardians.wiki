# Plugin Usage Guide

## 1. Download and Install
Download the plugin from the [Spigot website](https://www.spigotmc.org/resources/coreguardian.129096/) or [GitHub](https://github.com/ShadowZa982/CoreGuardians).  
Install it on your server and start the server.

_**Before using, you must make sure to delete the server's default ops.yml file, otherwise the plugin will notify you to check spawn op.**_

## 2. Check Available Commands
After the server starts, log in to the server console and run:

```
core
```

This will display all commands available in the plugin.

## 3. Create an OP Password

In the server (while standing still, do not perform any actions), run:
```
/core opnew [password]
```
This creates a new OP password.

## 4. Grant OP Permission to a Player

On the console, run:
```
/core op [player] [password]
```

This grants OP privileges to the specified player.

The player will be kicked and must log in again to verify their identity.

## 5. Approve OP Status in Server

The player should run in-game:
```
/oppass [password]
```

Important: You have 60 seconds for the console or Discord bot to approve the request.
If not approved within 60 seconds, the player will be kicked and must start the process again.

## 6. Finalize OP Status via Console

Once approved, run on the console:
```
/core accept [player] [password]
```

The player officially gains OP privileges.

If not approved within 60 seconds, the player will be kicked and revert to the non-OP state.

## 7. Subsequent Logins

Every time the player logs in, the OP status process needs to be repeated in the same manner.