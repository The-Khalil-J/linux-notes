# Navigating the filesystem

## Show the current directory

```bash
pwd
```

Prints the full path of the directory I'm in.

## Change directory

```bash
cd linux-notes
```

Moves into the `linux-notes` folder in the current directory.

## Go to the root directory

```bash
cd /
```

Moves to the root directory from wherever I am. This works because `/` is an absolute path to the root directory.

## Move to the parent directory

```bash
cd ..
```

Moves to the parent directory of the current folder.

```bash
cd ../..
```

Navigates two levels up.

## Move to the home directory

```bash
cd
```

```bash
cd ~
```

Both commands lead me to the home directory.

## Move to the previous directory

```bash
cd -
```

Takes me back to the previous directory.

## List the contents of a directory

```bash
ls
```

Lists the files and folders inside the current directory.

```bash
ls -a
```

Lists all entries including hidden files starting with '.'.

```bash
ls -r
```

Reverses the sort order. By default, this lists names in reverse alphabetical order.

```bash
ls -t
```

Sorts and lists files by modification time, newest first.

```bash 
ls ~/Desktop
```

Lists the contents of the 'Desktop' folder. I can use this to list the contents of a directory other than my current directory.


