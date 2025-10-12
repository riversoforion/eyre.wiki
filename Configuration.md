This page describes the persistent configuration that Eyre supports.

> [!WARNING]
> This page describes the expected behavior of Eyre in the 1.0 release. The configuration described below is under heavy development and is subject to change at
> any time.

Eyre conforms to the [freedesktop.org Base Directory Specification](https://specifications.freedesktop.org/basedir-spec/latest/) for its configuration and data
directories.

By default, configuration is stored at `$XDG_CONFIG_HOME/eyre/config.yaml`. This location can be overridden with the `--config-path`/`-c` command argument

| Configuration Variable  | Default Value         | Allowed Values                                                      |
|-------------------------|-----------------------|---------------------------------------------------------------------|
| `dataDir`               | `$XDG_DATA_HOME/eyre` | Any valid directory where Eyre's data files will be stored          |
| `secrets.store`         | `file`                | `file`, `secureFile`, `macKeychain`, `linuxPass`, `1password`, etc. |
| `secrets.file...`       | -                     | Configuration for plaintext file storage                            |
| `secrets.secureFile...` | -                     | Configuration for secure file storage                               |

# About secret stores

_TBD_
