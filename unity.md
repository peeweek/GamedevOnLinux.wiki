# Unity Editor on Linux

Unity runs quite well on Linux, especially Editor. Even though it's not as battletested as its windows or macos version, it runs quite well with a few caveats.

The unity linux editor discussion board is here : https://discussions.unity.com/tag/linux-editor/

Generally speaking, most caveats came from transitioning from X11 compositor to the more modern Wayland Compositor. 

## Installing Unity

In order to install unity, you need to install Unity Hub. There are many ways to do that:
- The [Official Unity Method](https://docs.unity.com/en-us/hub/install-hub-linux) requires either Ubuntu/debian or a RHEL/CentOS distribution. It installs the Hub as a system package. If you follow this route, you will require to install Visual Studio Code or other IDEs the same way to ease your workflow
- Another way is to install the [Flatpak](flatpak) version of the Unity Hub : it is hosted at [FlatHub](https://flathub.org/en/apps/com.unity.UnityHub), and will be available out-of-the box in Fedora. Using the flatpak version of Unity Hub will require you to use a Flatpak version of Visual Studio Code (or Jetbrains Rider)

## Flatpak install

Flathub mostly hosts all packages needed, both Unity and Visual Studio Code can be installed using flatpaks.

However the following packages are also needed for debugging (the editor states that we need generic dotnet/mono packages but instead we need precisely these :
- org.freedesktop.Sdk.Extension.dotnet9 (branch 25.08)
- org.freedesktop.Sdk.Extension.dotnet8 (branch 25.08)
- org.freedesktop.Sdk.Extension.mono6 (branch 25.08)

They can be installed using:
```
flatpak install org.freedesktop.Sdk.Extension.dotnet9
flatpak install org.freedesktop.Sdk.Extension.dotnet8
flatpak install org.freedesktop.Sdk.Extension.mono6
```

for each install, you need to select the correct branch (25.08)