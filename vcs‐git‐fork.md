# WARNING : Currently Broken !

Currently, recent versions of Fork seem not to work anymore on wine builds (seems related to lacking support on WinRT). Issue happens with `Fork-2.23.0.exe`

# General Info

Git fork works well under wine on linux at the expense of being aware of some limitations

# Installing

Under your wine 10+ prefix, make sure you have the following winetricks:
- remove_mono
- allfonts
- dotnet48
- d3dcompiler_47
- win10

Also, you need to add a registry key to ensure that the application is not rendered with GPU acceleration (does not really impact performance though)

```
winetricks --force remove_mono

winetricks allfonts dotnet48 d3dcompiler_47 win10

wine reg add "HKCU\\SOFTWARE\\Microsoft\\Avalon.Graphics" /v DisableHWAcceleration /t REG_DWORD /d 1 /f
```

Finally, acquire a legit copy of wldap32.dll and logoncli.dll from a windows installation and copy them to the /Windows/System32 folder of your wine prefix.

# Use of SSH Keys

Similarly to windows, you can create a ssh key, but it will be stored in the prefix instead of your home ~/.ssh. I've tried using my own key already stored in my home's .ssh but it seems that it wouldn't work. Instead I generated a new one for git fork.

# Limitations

Sometimes, some files are marked as changed but only display a change of permissions. I've not found a solution for that.


# Code Snippet for running commands into Bottles

```
#!/usr/bin/env bash
BOTTLES=~/.var/app/com.usebottles.bottles/data/bottles
RUNNER=kron4ek-wine-11.21-staging-amd64
export WINEPREFIX=~/Applications/Fork/Fork/
export PATH="$BOTTLES/runners/$RUNNER/bin:$PATH"
export WINE="$BOTTLES/runners/$RUNNER/bin/wine"
export WINESERVER="$BOTTLES/runners/$RUNNER/bin/wineserver"
export PS1="(bottle:Fork) $"
echo "Running into Bottle :"
exec "${SHELL:-bash}" -i
```