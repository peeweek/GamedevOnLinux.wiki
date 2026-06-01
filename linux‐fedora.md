# Linux Distributions, and Fedora

For quite a time I've been using and testing different linux distributions for use on my PC as a *daily driver*. There are tons of different distributions, with different goals, approaches, and philosophies. From bleeding edge, nerdy, command-line-powered, distros, to general purpose, user-friendly, console-free ones. The choice can be rather difficult to choose a distro for something.

Except that here we're dealing with our own work, so I'd say nothing needing fanciness, but moreover a total requirement of **reliability**.

Thanks to the Linux community, in 2026 we have quite a lot of different distributions that are both reliable and modern. Generally speaking we have two big trends which distributions are based upon : Debian/Ubuntu and Enterprise Linux. 

## Debian/Ubuntu

Debian is one of the historical distributions, vastly adopted in the Server infrastructure world, and its nephew, Ubuntu, that democratized the world of Linux Desktop. Both of these are great distributions, with a slight preference for Ubuntu that is more user-friendly. Both of them use the APT [package manager](packages) for installing system-wide software and Ubuntu provides its own application distribution system, named **Snap** (a concurrent to [Flatpaks](flatpak))

Due to its non-open-source nature, the Snap system created some concerns in the linux user base, reducing a bit the popularity of ubuntu. However, it's still a viable option.

Ubuntu releases twice a year, in april and october, and every fourth release is declared a LTS (Long term support) with guaranteed updates for two years, without requiring to upgrade to a newer (with new features) version.

## Enterprise Linux (Fedora, RHEL, RockyLinux, ...)

Enterprise Linux, as its name says, is the world of Linux, stabilized for enterprise use. It's mainly driven by Red Hat, Inc. a big corporation, subsidiary of IBM, that develops and sells RHEL : Red Hat Enterprise Linux, a commercial distribution focused on stability and reliability for enterprise. It is backed by a paid customer support subscription and a lot of services. 

The **Fedora** project is a community-based, upstream project to RHEL, meaning that it implements, tests, and stabilizes the features that will come in the next versions of RHEL, making it a linux distribution that is already battle-tested by the Fedora project users.

Fedora releases a new version every 6 months which is a small gap, with frequent updates, and no long-term support.

## Long-term support vs Short-term support

From my experience, both have advantages and drawbacks. LTS provide stability for two years, without compromising security and app updates. The major OS improvements get delayed but end up arriving. Shorter term releases make the upgrade often easier, but require not missing the train of upgrading your OS. For instance, Fedora releases are supported for one year after the release, which leaves 6 months to upgrade after the new version is published.

My own take on that is that it's easier once you get used to upgrade every six months. From my own experience, I've been having few troubles upgrading my Ubuntu LTS versions back in the day, resulting in a totally failed operating system, and the need to reinstall.

(Rest assured, you can reinstall most linux distributions without losing your home directory)

# Trying out, then Installing Linux

Generally Speaking, you can test any linux distribution by copying a "live image" on a USB drive, then booting your PC to it. This way, you start on linux without altering your existing install on your PC, and if you're satisfied, you can install linux from the "live environment" you booted onto.

Installing Linux will require you to make a bit of room on your PC's SSD or hard drive. You can either:
- Replace your Windows partition with partitions where you will install linux
- Shrink your windows partition and make room to create partitions for linux : this is called **dual boot** as you will be able to select whether you want to boot on windows or linux at every startup.