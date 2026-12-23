# Executing multiple commands

```bash
echo -n 'Hello '; echo 'World'
```

I can execute multiple commands using `;`. The output of the above command would be:

```
Hello World
```

```bash
cd Desktop; ls
```

The command above moves to Desktop and then lists the contents. It's important to note that the second command, which is `ls`, runs even if the first one fails. So if there's no `Desktop` folder in my current directory, `cd` shows an error and `ls` lists the current directory instead. To run `ls` only when `cd` succeeds, I can use `&&`:

```bash
cd Desktop && ls
```




