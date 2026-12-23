# Bash basics

## Confirm you are using Bash

```bash
echo "${BASH_VERSION}"
```

Prints the version of Bash I'm currently running. If the output is empty, this shell is probably not Bash. This is worth checking because some systems use a different default shell. If this command doesn't output anything (or just an empty line) I can launch Bash with the following command.

```bash
bash
```

## Print text or the value of a variable

```bash
echo 'I am Khalil'
```

Prints the words wrapped inside the single quotes. In this case "I am Khalil".
 
```bash
name="Khalil"
echo "I am $name"
```

A variable stores a value, and `$name` inserts it. Double quotes allow this, but single quotes would print `$name` literally.

## Disable the default line break

```bash 
echo -n 'I am Khalil'
```

`echo` adds a line break by default. I can disable this by adding the `-n` after `echo`.

## Navigating through previous commands

I can use the up and down arrow keys to navigate through previous commands. Thus I can reuse my commands without typing them again.

## Clear the screen

```bash 
clear
```

Clears the terminal.

## Enable backslash escapes

```bash
echo -e 'I am\nKhalil'
```

`-e` enables backslash escapes. In this example, `\n` breaks the text into two lines. So the output would be:

``` 
I am
Khalil
```

## Combining options

```bash
echo -e -n 'I am\nKhalil'
```

```bash 
echo -ne 'I am\nKhalil'
```

```bash
echo -en 'I am\nKhalil'
```

I can combine multiple options in a bash command, thus enabling me to use all of them without having to type separate commands. The order of the options is irrelevant. 

