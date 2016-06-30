# Command line interface usage
`sg` command allows you to access SendGrid via command line interface.

## Installation

See [Installation](Installation).

### Common options

|Option      |Alias |Description              |
|:-----------|:-----|:------------------------|
|--api-key   |-k    |API Key for API Key Auth.|
|--user      |-u    |Username for Basic Auth. |
|--pass      |-p    |Password for Basic Auth. |
|--envkey    |-e    |Load API Key from environment variable "SG_API_KEY"|

List API Key with API Key Auth.
```
$ sg api_key list -k=%API KEY%
```

List API Key with Basic Auth.
```
$ sg api_key list -u=%USERNAME% -p=%PASSWORD%
```

List API Key with API Key Auth which is loaded from environment variable.
```
$ sg api_key list -e
```

### Show help

```
$ sg help
Commands:
  sg --version, -v                       # print the version
  sg api_key SUBCOMMAND ...ARGS          # Manage API keys
  sg campaign SUBCOMMAND ...ARGS         # Manage Marketing Campaigns
  sg cancel_schedule SUBCOMMAND ...ARGS  # Manage canceling schedule send
  sg category SUBCOMMAND ...ARGS         # Manage categories
  sg help [COMMAND]                      # Describe available commands or one specific command
  sg ip SUBCOMMAND ...ARGS               # Manage ips
  sg ipam SUBCOMMAND ...ARGS             # Manage ip access
  sg mail SUBCOMMAND ...ARGS             # Send mail
  sg settings SUBCOMMAND ...ARGS         # Manage settings
  sg subuser SUBCOMMAND ...ARGS          # Manage subuser
  sg suppression SUBCOMMAND ...ARGS      # Manage suppressions
  sg template SUBCOMMAND ...ARGS         # Manage templates
  sg user SUBCOMMAND ...ARGS             # Manage user
  sg webhook SUBCOMMAND ...ARGS          # Manage webhook settings
  sg whitelabel SUBCOMMAND ...ARGS       # Manage whitelabel settings
```

```
$ sg ip help
Commands:
  sg ip address SUBCOMMAND ...ARGS  # Manage IP addresses
  sg ip help [COMMAND]              # Describe subcommands or one specific subcommand
  sg ip pool SUBCOMMAND ...ARGS     # Manage IP pools
  sg ip warmup SUBCOMMAND ...ARGS   # Manage IP warmup

Options:
  -k, [--api-key=API_KEY]  # API Key for APIKey Auth
  -u, [--user=USER]        # Username for Basic Auth
  -p, [--pass=PASS]        # Password for Basic Auth
  -e, [--envkey]           # Load API Key from environment variable "SG_API_KEY"
```

```
$ sg ip address help list
Usage:
  sg list

Options:
  -k, [--api-key=API_KEY]  # API Key for APIKey Auth
  -u, [--user=USER]        # Username for Basic Auth
  -p, [--pass=PASS]        # Password for Basic Auth
  -e, [--envkey]           # Load API Key from environment variable "SG_API_KEY"
```

### Show version

```
$ sg -v
```
