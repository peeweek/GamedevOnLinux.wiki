# Visual Studio Code on Linux

VSCode (Visual Studio Code) is an IDE from Microsoft that is very popular from its modularity and plugin system, and makes it a good choice for Game devs, especially thanks to its good compatibility with Linux.

Historically, Unity did develop its own plugin to debug and attach to processes, but it was dropped, then reignited by microsoft that supports it now.


## Flatpak Version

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

## Unity VSCode Workflow

First things first: if you have unity installed via flatpak unity Hub, you will need the Flatpak VSCode. For other (non-flatpak) versions, use the RPM install of VSCode (https://code.visualstudio.com/docs/setup/linux).

⚠️ I recommend the Flatpak Version of Unity Hub and VSCode.

In order to run with unity, VSCode must have the Unity debugger extension installed, and all its dependencies sorted out. Also, the unity project must include the Visual Studio Code package, so the solution and C# files can be opened correctly in VSCode.

### Unity VSCode Package

1) in unity's package manager, ensure that "Visual Studio Editor" package is installed.
2) in Edit/Preferences > External Tools, ensure that `Visual Studio Code` is selected. If the Visual Studio Code app is detected, you should see the version of VSCode as a label below the drop down. 
3) Check all .csproj types and Click Regenerate Project files.

You can then try to run `Assets/Open C# Project`

### Dependencies

VSCode is generally well detected within unity. However the flatpak version requires SDK extensions to be able to attach the debugger to Visual Studio Code from Unity.
- `org.freedesktop.Sdk.Extension.dotnet` : branch 25.08 for Unity 6.0
- `org.freedesktop.Sdk.Extension.mono` : branch 25.08 for Unity 6.0

However the 25.08 branch is not available on Flathub, or Fedora flatpaks repo if you want to install them from a simple command line or GNOME software. Here's the command to get it to work

```
flatpak install flathub org.freedesktop.Sdk.Extension.dotnet8
flatpak install flathub org.freedesktop.Sdk.Extension.mono6
```

If required you will need to select the 25.08 branches to install the correct versions.

## Intellisense Requirements

While opening unity C# files in VSCode, you will often miss syntax coloring and intellisense, displaying that the SLN (or SLNX) can't be opened as it was unable to open C# 9 SDK or later. As we installed dotnet8, it will work for unity, but not for VSCode. As a precaution I also installed dotnet9 and dotnet10, branch 25.08

```
flatpak install flathub org.freedesktop.Sdk.Extension.dotnet9
flatpak install flathub org.freedesktop.Sdk.Extension.dotnet10
```

After a restart of VSCode it did intellisense correctly.



