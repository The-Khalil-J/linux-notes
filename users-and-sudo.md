## System accounts

They are used to run background services on my system such as web servers and databases.

## Regular users

They have access to their own files and directories. They can't perform administrative tasks or access other users' files without permission.

## Superuser (root)

The superuser has unrestricted access to the entire system. It can add and remove users, install software and change the configuration of the system.

## Elevating privileges

```bash
sudo ls /root
```

Using `sudo` temporarily elevates the privileges of an authorized user to perform certain tasks. Without `sudo`, the command `ls /root` is denied permission.

**IMPORTANT**: `sudo` is a very powerful command, and I should be certain about what a command does before I execute it. Some commands can seriously damage my system, such as the following one: 

**DO NOT EXECUTE!!!**

```bash
# sudo rm -rf /etc
```

## Limitations of `sudo`

```bash
sudo cd /root
```

The command above won't run, because `sudo` only runs programs, not things that exist only inside the shell, and `cd` is  built into the shell. By default, this also applies to aliases and functions.


