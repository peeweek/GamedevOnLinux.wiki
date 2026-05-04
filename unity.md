# Unity Editor on Linux

Unity runs quite well on Linux, especially Editor. Even though it's not as battletested as its windows or macos version, it runs quite well with a few caveats.

The unity linux editor discussion board is here : https://discussions.unity.com/tag/linux-editor/

Generally speaking, most caveats came from transitioning from X11 compositor to the more modern Wayland Compositor. 

## Installing Unity

In order to install unity, you need to install Unity Hub. There are many ways to do that:
- The [Official Unity Method](https://docs.unity.com/en-us/hub/install-hub-linux) requires either Ubuntu/debian or a RHEL/CentOS distribution. It installs the Hub as a system package. If you follow this route, you will require to install Visual Studio Code or other IDEs the same way to ease your workflow
- Another way is to install the [Flatpak](flatpak) version of the Unity Hub : it is hosted at [FlatHub](https://flathub.org/en/apps/com.unity.UnityHub), and will be available out-of-the box in Fedora. Using the flatpak version of Unity Hub will require you to use a Flatpak version of Visual Studio Code (or Jetbrains Rider)

