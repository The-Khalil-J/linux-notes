# Getting help

## Show a command's help summary

```bash
ls --help
```

Shows how to use `ls` and lists its possible options.

## Read long output page by page

```bash
ls --help | less
```

Lets me scroll through the help text. I press `q` to quit.

## Get help for Bash built-in commands

```bash
help cd
help echo
```

Built-in commands such as `cd` are documented with `help`. In Bash, `echo --help` just prints `--help`.

## Read the manual

```bash
man ls
```

Opens the full manual page. I can search it by typing `/` followed by a word and pressing Enter. I press  `n` for the next match and `q` to quit.

## Check what kind of command it is

```bash
type cd
type ls
```

Shows whether a command is built into Bash, an alias or a program on disk.
