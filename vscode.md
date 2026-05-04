# Visual Studio Code on Linux

VSCode (Visual Studio Code) is an IDE from Microsoft that is very popular from its modularity and plugin system, and makes it a good choice for Game devs, especially thanks to its good compatibility with Linux.

Historically, Unity did develop its own plugin to debug and attach to processes, but it was dropped, then reignited by microsoft that supports it now.


## The Flatpak Version

VSCode is generally installed using its [Flatpak](flatpak) version through GNOME Software, it is the easiest way to install, however it will require a bit of tweaking for it in order to access shells. As it's running inside a sandbox, its visibility to files, and also access to runtimes and sdk, such as mono and dotnet.

As such it requires installing other flatpaks to run with it:
```
flatpak install org.freedesktop.Sdk.Extension.dotnet5
flatpak install org.freedesktop.Sdk.Extension.mono6
```

And then set environment variables : 
```
flatpak override --env PATH=/app/bin:/usr/bin:/usr/lib/sdk/dotnet5/bin com.visualstudio.code
flatpak override --env DOTNET_ROOT=/usr/lib/sdk/dotnet5 com.visualstudio.code
``` 

## Compatibility with Unity

VSCode is generally well detected within unity. However the flatpak version requires SDK extensions to be able to attach the debugger to Visual Studio Code from Unity.
- `org.freedesktop.Sdk.Extension.dotnet` : branch 25.08 for Unity 6.0
- `org.freedesktop.Sdk.Extension.mono` : branch 25.08 for Unity 6.0

However the 25.08 branch is not available on Flathub, or Fedora flatpaks repo if you want to install them from a simple command line or GNOME software. Here's the command to get it to work

```
flatpak install flathub org.freedesktop.Sdk.Extension.dotnet8
```


