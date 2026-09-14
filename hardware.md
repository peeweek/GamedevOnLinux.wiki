# Drivers and Hardware Compatibility

Linux's main difference from windows is that most of its hardware compatibility comes from its kernel. It is generally split into two parts: the linux `kernel` which is compiled from libre, open source code, and `linux-firmware` which is a bundle of firmware binary blobs shared by third-party vendors. These binaries are proprietary and necessary to ensure compatibility of hardware such as network cards, GPUs, and others. 

Generally, we can consider that most *consumer-grade* hardware is supported, at some slight exceptions for vendors that embed exotic hardware, such as PCI-Express webcams (for instance on some intel macbooks), Motherboard chipsets (such as on microsoft surface), or even some tech famously known not to work on anything besides windows (such as Intel Rapid Storage, which can be ignored and use kernel-based raid).

## Graphics Cards on Linux

One of the main HW components we want to use in game dev, is a Graphics Card, A GPU. Generally we have 3 main competitors:
- Intel (Xe, ARC, Graphics) : 🟢 Supported out of the box, good drivers, poor performance (at least same as windows).
- AMD (Radeon) : 🟢 Supported out of the box. Works Great.
- NVIDIA (GeForce, Quadro) : ⚠️ Supported out of the box using the `nouveau` driver. However requires proprietary driver for full performance.



### NVIDIA GPUs and Drivers

There are generally two drivers for NVIDIA : 
- 🟢 Official (closed-source) driver, provided by NVIDIA, generally distributed on non-free package repositories (such as RPMFusion for Fedora). It mainly supports whatever NVIDIA still supports (as of 2026, 20XX and newer)
- 🟠 `Nouveau` Free (open-source) Driver: developed by the free desktop foundation. Supports a ton of older hardware, but has limitations (no compute, poor power management)

> If you need to support recently dropped hardware (eg: 7XX, 9XX and 10XX series), there are still ways to roll back drivers and lock their update so It keeps being supported. However, as the old drivers can diverge from the new ABIs of the kernel, things could break (or not) in the future kernels, with no guarantee.

Generally speaking, for Game Development, unless developing really simple games, we will install the NVIDIA Driver

### AMD GPUs

AMD is a wise company that contributes their drivers directly as two open-source `amdgpu` and `radeon` drivers (radeon being used for older hardware). These drivers are part of the kernel and do not need to be installed separately.

They also develop [closed-source drivers](https://www.amd.com/en/support/download/linux-drivers.html) which enable more specific features. 

### Intel GPUs

Similarly to AMD GPUs, Intel provides open-source drivers in the kernel : `mesa` and `mesa-amber` (the latter being unmaintained as time of writing). It's generally plug-and play



# Verifying and troubleshooting

The main command you can use is `sudo lshw -c video` which executes `lshw` (LiSt HardWare) as a super user, querying the video cards.

It should return something like : 
```
 *-display                 
       description: VGA compatible controller
       product: AD104 [GeForce RTX 4070 SUPER]
       vendor: NVIDIA Corporation
       physical id: 0
       bus info: pci@0000:0e:00.0
       version: a1
       width: 64 bits
       clock: 33MHz
       capabilities: pm msi pciexpress vga_controller bus_master cap_list rom
       configuration: driver=nvidia latency=0
       resources: irq:159 memory:fb000000-fbffffff memory:d0000000-dfffffff memory:e0000000-e1ffffff ioport:e000(size=128) memory:c0000-dffff
```
something worth noting is the `configuration : driver=nvidia` part where we see that the graphics card is using the proprietary `nvidia` driver.

## nVIDIA drivers & compatibility.

As of 2026, nVIDIA drivers support cards from the _Turing_ (RTX 20XX) architecture, meaning that many cards from the _Pascal_ (GTX 10XX) and _Maxwell_ (GTX 9XX) generations are now out of support on the latest 9xx.xx driver and will fallback to the _nouveau_ driver.

As the _nouveau_ driver has not entire support for compute capability and degraded gaming performance, it is not advised to use it for game development, and is highly recommended to stay on the 860.xx driver, either by locking your package manager to this version.

### Locking to 860.xx version on Fedora/RHEL

Locking to this driver release track is achieved simply by not installing the generic package of `akmods-nvidia` which selects any newer package upon install/upgrade (ie: driver 860.xx got eventually replaced by a 9xx.xx when available), but instead stay with the `akmods-nvidia-860.xx` package.

As root:
```
# dnf remove akmod-nvidia
# dnf install akmod-nvidia-580xx
```

(Note: you will need to have activated the required nonfree package repositories for the nvidia driver (RPM Fusion))