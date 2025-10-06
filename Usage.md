> [!WARNING]
> This page describes the expected behavior of Eyre in the 1.0 release.
> The commands and arguments outlined here are in various states of development.

The general usage is:
```
eyre [global flags]
```
or
```
eyre <command> [flags] [args]
```

> [!IMPORTANT]
> Arguments are required unless otherwise indicated. Flags are optional, except:
> - ❗ items marked with an exclamation point are required
> - ❓ items marked with a question mark are conditional, based on some other flag or argument

# Commands

## Global/common flags and arguments
- `--version`: _Print the program version and exit_
  - `-V`
- `--help`: _Print the top-level help and exit_
  - `-h`
- `--help <command>`: _Print help for the given command and exit_
  - `-h <command>`
- `--help --type <type>`: _Print required and optional values for the given type and exit_
  - `-h -t <type>`
- `--verbose`: _Verbose output (for debugging)_
  - `-v`
- `--quiet`: _Quiet output (none, exit code only)_
  - `-q`
- `--config-path <file>`: _Alternate path to an [Eyre config file](Configuration)_
  - `-c`
- `--[no-]color`: _Force color output on or off. In general, color support will be enabled automatically if the terminal supports it. This flag can be used to force one mode or the other._
- `--output <mode>`: _Output mode -- `text` (default), `json`, `yaml`_
  - `-o`

### Credential types

The available types will depend on which features the binary was compiled with (or are dynamically included. Each type will define its own name. Use the "[list types](#list-types)" command to discover which ones are available.

### Duration specifications
`[amount][unit]`, where `[amount]` is an integer greater than 0, and `[unit]` is one of:
- `s`: seconds
- `m`: minutes
- `h`: hours
- `d`: days

## List types

Lists the credential types that are available to Eyre.

```
list-types [flags]
```

_Aliases:_ `types`, `lt`

## List credentials

Lists all or a subset of credentials managed by Eyre. In "text" mode, common values among all credentials (name, type, expiration) will be displayed, unless "extended" output is requested. In JSON or YAML output, all non-sensitive values will be printed.

```
list [flags]
```

_Aliases:_ `ls`, `l`

- `--extended`: _Show extra columns in "text" mode -- created time, last rotated time_
  - `-X`
- `--type <type>`: _List credentials of the given type_
  - `-t <type>`
- `--expired`: _List credentials that are expired_
  - `-x`
- `--expires-in <duration>`: _List credentials that will expire within the given duration specification_
  - `-i`
- `--expires-before <timestamp>`: _List credentials that will expire before the given timestamp, which must be in a [parseable ISO 8601](https://kotlinlang.org/api/kotlinx-datetime/kotlinx-datetime/kotlinx.datetime/-local-date-time/-formats/-i-s-o.html) format_
  - `-b`

## Add credential

Adds a new credential to be managed by Eyre.

```
add <name> [flags]
```

_Aliases:_ `a`

- ❗`--type <type>`: _The new credential will be of the given type_
  - `-t <type>`
- `--expires <timestamp>`: _The credential will be saved with the given expiration date/time, which must be in a [parseable ISO 8601](https://kotlinlang.org/api/kotlinx-datetime/kotlinx-datetime/kotlinx.datetime/-local-date-time/-formats/-i-s-o.html) format_
  - `-x <timestamp>`

### Type-dependent arguments

These arguments are required or optional, depending on the type of the credential
- `--token`: _The API token_
- `--client`: _The client ID_
- `--secret`: _The client secret_

For the sake of security, any of the flags can be omitted, and Eyre will prompt for the necessary information. Values entered as input will be hidden/masked.

Also, a single flag can use the special `--` value, which will cause Eyre to read the value from standard input.

## Update credential

Updates a credential that is managed by Eyre.

```
update <name> [flags]
```

_Aliases:_ `up`, `u`

> [!NOTE]
> Update supports all the same flags as the "[add credential](#add-credential)" command, including type-specific flags. Any flags omitted (or input prompts skipped) will leave the existing value unchanged.

## Rename credential

Renames the existing credential. Other values associated with it will be left unchanged.

```
rename <current name> <new name>
```

_Aliases:_ `ren`, `r`

## Replace credential

Replaces the existing credential with new values. It operates identically to a [delete credential](#delete-credential), followed by an [add credential](#add-credential) with the same name. It is the functional complement of `rename`

```
replace <name> [flags]
```

_Aliases:_ `repl`, `e`

> [!NOTE]
> Replace behaves similarly to the `add` command, and supports all the same flags as the [add credential](#add-credential) command, including type-specific flags.
> As with `add`, omitting any flags will cause Eyre to prompt for the value. Supplying the special `--` value for one of the flags will cause Eyre to read it from standard input.

## Delete credential

Deletes the credential with the given name from Eyre. All secrets associated with the credential will be removed.

```
delete <name> [flags]
```

_Aliases:_ `del`, `rm`, `d`

- `--keep-secrets`: _Keep any secrets that are stored outside of Eyre_
  - `-k`

## View credential

Show the details of the named credential. In "text" output mode, any values that are considered sensitive will be masked, unless otherwise specified. In JSON or YAML output mode, all values will be printed, unless otherwise specified.

```
view <name> [flags]
```

_Aliases:_ `show`, `v`

- `--show-secrets`: _Show full secret values (default for JSON & YAML output)_
  - `-s`
- `--mask-secrets`: _Mask full secret values (default for text output)_
  - `-m`

# Exit codes

| Code  | Condition                                                                |
|-------|--------------------------------------------------------------------------|
| `0`   | Success                                                                  |
| `1`   | Requested secret was not found                                           |
| `11`  | Bad argument (e.g. invalid name)                                         |
| `12`  | Bad flags, such as missing a required flag or supplying a bad flag value |
| `127` | Operation cancelled                                                      |