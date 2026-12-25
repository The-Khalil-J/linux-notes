## Update the list of available packages

```bash
sudo apt update
```

Refreshes the list of available packages from the configured repositories. It doesn't install or upgrade anything.

## Upgrade packages

```bash
sudo apt upgrade
```

Upgrades installed packages and installs new dependencies if needed. It never removes packages.

## Run a full upgrade

```bash
sudo apt full-upgrade
```

Upgrades installed packages, and removes packages if that's necessary to complete the upgrade.

## Install a package

```bash
sudo apt install [package]
```

Installs a package and its dependencies.

## Remove a package

```bash
sudo apt remove [package]
```

Removes a package, but usually keeps its system-wide configuration files.

## Remove unused packages

```bash
sudo apt autoremove
```

Removes packages that were installed as dependencies and are no longer needed.

**IMPORTANT:** Always read the list of changes before confirming, especially the packages that will be removed.
