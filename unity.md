# Unity Editor on Linux

Unity runs quite well on Linux, especially Editor. Even though it's not as battletested as its windows or macos version, it runs quite well with a few caveats.

The unity linux editor discussion board is here : https://discussions.unity.com/tag/linux-editor/

Generally speaking, most caveats came from transitioning from X11 compositor to the more modern Wayland Compositor. 

## Installing Unity

In order to install unity, you need to install Unity Hub. There are many ways to do that:
- The [Official Unity Method](https://docs.unity.com/en-us/hub/install-hub-linux) requires either Ubuntu/debian or a RHEL/CentOS distribution. It installs the Hub as a system package. If you follow this route, you will require to install Visual Studio Code or other IDEs the same way to ease your workflow
- Another way is to install the [Flatpak](flatpak) version of the Unity Hub : it is hosted at [FlatHub](https://flathub.org/en/apps/com.unity.UnityHub), and will be available out-of-the box in Fedora. Using the flatpak version of Unity Hub will require you to use a Flatpak version of Visual Studio Code (or Jetbrains Rider)

## Connecting an IDE

There are mainly 2 IDEs you can run on linux for use with Unity:
- [Visual Studio Code](ide-vscode) : Free and partly open source (has telemetry), some alternatives do provide the IDE without the telemetry, but I haven't tested them.
- [Jetbrains Rider](ide-jetbrains-rider) : Paid for Commercial use.

## Drivers & GPUs

Unity works on linux generally well on most graphics cards, however on some Intel iGPUs many graphic features can be absent or display poor performance. Generally speaking it is advised to use a "proper" GPU such as a NVIDIA or AMD graphics card.

In order to provide all graphics features, NVIDIA Driver must be used, the `nouveau` driver lacks mostly all compute capabilities, which can be troublesome for many projects.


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


## Quirks & Oddities

- Vulkan shader compilation is synchronous, so it will stall your GPU until the shader is compiled. This can be quite annoying at project load, but provides a smoother experience in the end.
- Editor Windows tend to dock weirdly, showing a larger preview of the docking than it actually occupies. This doesn't seem to be related to any window manager, but more the way unity handles docking.
- OpenGL 4.5 is OLD. It lacks a ton of rendering features and as such advanced rendering and computation (HDRP/VFXGraph) are out of the question. It is generally a better idea to switch to Vulkan if they are required. OpenGL 4.5 can stay for compatibility on older hardware.