# Visual Studio Code on Linux

VSCode (Visual Studio Code) is an IDE from Microsoft that is very popular from its modularity and plugin system, and makes it a good choice for Game devs, especially thanks to its good compatibility with Linux.

Historically, Unity did develop its own plugin to debug and attach to processes, but it was dropped, then reignited by microsoft that supports it now.


<html><head></head><body><h2>Flatpak Version</h2>
<p>VSCode is generally installed using its <a href="https://github.com/peeweek/GamedevOnLinux/wiki/flatpak">Flatpak</a> version through GNOME Software. It is the easiest way to install, but it runs inside a sandbox: it can't see the dotnet or mono installed on your system (e.g. <code>/usr/lib64/dotnet</code>), so it needs its own SDKs, provided as Flatpak SDK extensions.</p>
<h3>1. Find the runtime branch you need</h3>
<p>SDK extensions only get mounted into the app if their <strong>branch matches the runtime VSCode uses</strong>. Check it with:</p>
<pre><code>flatpak info com.visualstudio.code | grep -i runtime
</code></pre>
<p>Example output: <code>Runtime: org.freedesktop.Sdk/x86_64/25.08</code> -&gt; you need the <code>25.08</code> branch of every extension below.</p>
<p>⚠️ When the VSCode flatpak updates to a new runtime branch, extensions installed on the old branch silently stop working. If dotnet "disappears" after an update, this is the first thing to check.</p>
<h3>2. Install the SDK extensions (matching branch)</h3>
<pre><code>flatpak install flathub org.freedesktop.Sdk.Extension.dotnet10//25.08
flatpak install flathub org.freedesktop.Sdk.Extension.dotnet8//25.08
flatpak install flathub org.freedesktop.Sdk.Extension.mono6//25.08
</code></pre>
<p>(Install <code>dotnet9</code> too if you need it. Check what is installed with <code>flatpak list --runtime | grep Sdk.Extension</code>.)</p>
<h3>3. Enable the extensions</h3>
<p>Remove any old manual <code>PATH</code> / <code>DOTNET_ROOT</code> overrides first (older versions of this page used <code>dotnet5</code> paths, which are obsolete):</p>
<pre><code>flatpak override --user --reset com.visualstudio.code
</code></pre>
<p>Then enable the SDK extensions with the variable the VSCode flatpak understands:</p>
<pre><code>flatpak override --user --env=FLATPAK_ENABLE_SDK_EXT=dotnet10,mono6 com.visualstudio.code
flatpak kill com.visualstudio.code
</code></pre>
<p>Notes:</p>
<ul>
<li>Enable <strong>only the SDK you want VSCode to use</strong> (here <code>dotnet10</code>). With several dotnet extensions enabled at once, the C# extension picked the .NET 8 SDK and complained that no .NET 10 SDK was installed.</li>
<li>Run <code>flatpak kill</code> and relaunch: reloading the VSCode window is not enough, the environment only changes on a fresh launch.</li>
</ul>
<h3>4. Point the C# extensions at the SDK</h3>
<p>If VSCode still doesn't find the SDK, add this to your VSCode <code>settings.json</code>:</p>
<pre><code class="language-json">"dotnetAcquisitionExtension.existingDotnetPath": [
  { "extensionId": "ms-dotnettools.csharp", "path": "/usr/lib/sdk/dotnet10/bin/dotnet" },
  { "extensionId": "ms-dotnettools.csdevkit", "path": "/usr/lib/sdk/dotnet10/bin/dotnet" },
  { "extensionId": "ms-dotnettools.vscode-dotnet-runtime", "path": "/usr/lib/sdk/dotnet10/bin/dotnet" }
]
</code></pre>
<p>You can check that the extension works inside the sandbox with:</p>
<pre><code>flatpak run --command=/usr/lib/sdk/dotnet10/bin/dotnet com.visualstudio.code --list-sdks
</code></pre>
<h3>5. Missing .NET 8 runtime (Unity projects)</h3>
<p>Unity projects often target .NET 8 while the SDK is .NET 10. A single dotnet install only sees its own runtimes, so the C# extension will report <strong>"Missing runtimes for .NET 8"</strong>. In the <em>C# Workspace Requirements</em> page, click <strong>Resolve Requirements</strong>: it installs only the .NET 8 <em>runtime</em> into VSCode's own storage and keeps using your .NET 10 SDK. Then reload VSCode.</p>
<p>(If the button instead offers to install an <em>SDK</em>, don't click it: that means the .NET 10 SDK itself isn't detected yet, go back to steps 1-4.)</p>
<h3>Troubleshooting</h3>

Symptom | Check
-- | --
dotnet --list-sdks in a terminal shows /usr/lib64/dotnet/... | That is the host's dotnet, not the sandbox's. Test with the flatpak run --command=... line from step 4.
flatpak run --command=sh ... -c 'echo $PATH' shows no SDK paths | Expected: --command=sh bypasses the VSCode launcher that applies FLATPAK_ENABLE_SDK_EXT. Test inside VSCode or with the full dotnet path instead.
Everything worked, then stopped after an update | Runtime branch changed: redo step 1 and install the extensions on the new branch.
"No .NET 10.x SDK installed" but 8 is detected | Too many SDK extensions enabled at once: enable only dotnet10 (step 3).
"Missing runtimes for .NET 8" | Click Resolve Requirements (step 5).

</body></html>## Flatpak Version

VSCode is generally installed using its [[Flatpak](https://github.com/peeweek/GamedevOnLinux/wiki/flatpak)](https://github.com/peeweek/GamedevOnLinux/wiki/flatpak) version through GNOME Software. It is the easiest way to install, but it runs inside a sandbox: it can't see the dotnet or mono installed on your system (e.g. `/usr/lib64/dotnet`), so it needs its own SDKs, provided as Flatpak SDK extensions.

### 1. Find the runtime branch you need

SDK extensions only get mounted into the app if their **branch matches the runtime VSCode uses**. Check it with:

```
flatpak info com.visualstudio.code | grep -i runtime
```

Example output: `Runtime: org.freedesktop.Sdk/x86_64/25.08` -> you need the `25.08` branch of every extension below.

⚠️ When the VSCode flatpak updates to a new runtime branch, extensions installed on the old branch silently stop working. If dotnet "disappears" after an update, this is the first thing to check.

### 2. Install the SDK extensions (matching branch)

```
flatpak install flathub org.freedesktop.Sdk.Extension.dotnet10//25.08
flatpak install flathub org.freedesktop.Sdk.Extension.dotnet8//25.08
flatpak install flathub org.freedesktop.Sdk.Extension.mono6//25.08
```

(Install `dotnet9` too if you need it. Check what is installed with `flatpak list --runtime | grep Sdk.Extension`.)

### 3. Enable the extensions

Remove any old manual `PATH` / `DOTNET_ROOT` overrides first (older versions of this page used `dotnet5` paths, which are obsolete):

```
flatpak override --user --reset com.visualstudio.code
```

Then enable the SDK extensions with the variable the VSCode flatpak understands:

```
flatpak override --user --env=FLATPAK_ENABLE_SDK_EXT=dotnet10,mono6 com.visualstudio.code
flatpak kill com.visualstudio.code
```

Notes:

- Enable **only the SDK you want VSCode to use** (here `dotnet10`). With several dotnet extensions enabled at once, the C# extension picked the .NET 8 SDK and complained that no .NET 10 SDK was installed.
- Run `flatpak kill` and relaunch: reloading the VSCode window is not enough, the environment only changes on a fresh launch.

### 4. Point the C# extensions at the SDK

If VSCode still doesn't find the SDK, add this to your VSCode `settings.json`:

```json
"dotnetAcquisitionExtension.existingDotnetPath": [
  { "extensionId": "ms-dotnettools.csharp", "path": "/usr/lib/sdk/dotnet10/bin/dotnet" },
  { "extensionId": "ms-dotnettools.csdevkit", "path": "/usr/lib/sdk/dotnet10/bin/dotnet" },
  { "extensionId": "ms-dotnettools.vscode-dotnet-runtime", "path": "/usr/lib/sdk/dotnet10/bin/dotnet" }
]
```

You can check that the extension works inside the sandbox with:

```
flatpak run --command=/usr/lib/sdk/dotnet10/bin/dotnet com.visualstudio.code --list-sdks
```

### 5. Missing .NET 8 runtime (Unity projects)

Unity projects often target .NET 8 while the SDK is .NET 10. A single dotnet install only sees its own runtimes, so the C# extension will report **"Missing runtimes for .NET 8"**. In the *C# Workspace Requirements* page, click **Resolve Requirements**: it installs only the .NET 8 *runtime* into VSCode's own storage and keeps using your .NET 10 SDK. Then reload VSCode.

(If the button instead offers to install an *SDK*, don't click it: that means the .NET 10 SDK itself isn't detected yet, go back to steps 1-4.)

### Troubleshooting

| Symptom | Check |
|---|---|
| `dotnet --list-sdks` in a terminal shows `/usr/lib64/dotnet/...` | That is the host's dotnet, not the sandbox's. Test with the `flatpak run --command=...` line from step 4. |
| `flatpak run --command=sh ... -c 'echo $PATH'` shows no SDK paths | Expected: `--command=sh` bypasses the VSCode launcher that applies `FLATPAK_ENABLE_SDK_EXT`. Test inside VSCode or with the full `dotnet` path instead. |
| Everything worked, then stopped after an update | Runtime branch changed: redo step 1 and install the extensions on the new branch. |
| "No .NET 10.x SDK installed" but 8 is detected | Too many SDK extensions enabled at once: enable only `dotnet10` (step 3). |
| "Missing runtimes for .NET 8" | Click *Resolve Requirements* (step 5). |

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

