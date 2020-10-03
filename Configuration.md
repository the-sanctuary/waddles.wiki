# Intro
Waddles uses a config file written in TOML.  Currently, the config file is read in from the current working directory where the waddles executable is located.  Below is an example of what a config file may look like.

```
[wadl]
lglvl = "info"
prefx = "!"
token = "<bot-token>"

[db]
user = "waddles"
pass = "<db-pass>"
host = "localhost"
port = "5432"
name = "waddles"
```

# Config File Options
Below are explanations for what each option is, and why it's necessary.

## wadl

### log-level (Log Level)
This sets the log level of waddles.  There are 3 log levels in total:
* Info: Basic logging information, not very verbose.
* Debug: A bit more verbose, prints out actual runtime errors.
* Trace: Verbose, prints out just about any info you could want.

### prefix (Command Prefix)
This sets the global bot prefix for all the commands (i.e. this is what you prefix your command with when typing it into Discord).

### token (Discord Bot Token)
This is your bot token.  This is a secret string, and isn't something that should be made public.  You can create a bot token, by create a bot over at the Discord developer portal: [https://discord.com/developers](https://discord.com/developers).

## db
Waddles uses PostgreSQL to keep track of important server data, such as user reputations, and some chat and voice logs.  The following parameters are needed to login and query a PostgreSQL database.  Please be aware, waddles requires a database to function, and will not start without one.

### user (Database Username)
Username to login to the database with.

### pass (Database Password)
Corresponding password to login to the database with.

### host (Database Host Address)
The address of the computer which is running the database.  May be an IP address, or an actual hostname.

### port (Database Port)
The port that the database is running on.

### name (Database Name)
The name of the specific database to connect to and use.