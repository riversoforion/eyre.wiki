> [!WARNING]
> This page describes the expected behavior of Eyre in the 1.0 release.
> The commands and arguments outlined here are in various states of development.

The general usage is:
```
eyre [global flags]
eyre <command> [flags] [args]
```

# Commands

## Global/common flags and arguments
- `--version`: Print the program version and exit
  - `-V`
- `--help`: Print the top-level help and exit
  - `-h`
- `--help <command>`: Print help for the given command and exit
  - `-h <command>`
- `--list-types`: Lists the credential types supported by `eyre` and exit
- `--verbose`: Verbose output (for debugging)
  - `-v`
- `--quiet`: Quiet output (none, except for requested info)
  - `-q`
- `--output <mode>`: Output mode -- `text` (default), `json`, `yaml`
  - `-o`

### Credential types

The available types will depend on which features the binary was compiled with (or are dynamically included. Each type will define its own name.

### Duration specifications
`[amount][unit]`, where `[amount]` is an integer greater than 0, and `[unit]` is one of:
- `s`: seconds
- `m`: minutes
- `h`: hours
- `d`: days

## List credentials
`list [flags]`
- `--type <type>`: _List credentials of the given type_
  - `-t <type>`
- `--expired`: _List credentials that are expired_
  - `-x`
- `--expire-in <duration>`: _List credentials that will expire within the given duration specification_

_Aliases:_ `ls`, `l`

## Add credential
`add <name> [flags]`
- `--type <type>`: _The new credential will be of the given type_
  - `-t <type>`

### Type-dependent arguments
- `--token`: _The token to save as the credential_

_Aliases:_ `a`
