The install and uninstall commands allow you to install additional features.

### Usage

```
z1 install [options] <feature>
z1 uninstall <feature>
```

### Options

```
-h, --help     output usage information
-m, --minimal  minimalistic list (easy to parse)
```

### Features

- zsh - completion for zsh (needs root permissions)
- cron - cron job that triggers [resurrect](resurrect-command) after rebooting you system

### Example

```
user@server ~ $ sudo z1 install zsh
```