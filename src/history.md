# History

## BIOS

[BIOS](https://en.wikipedia.org/wiki/BIOS) is the good old, inscrutable way of
initializing a hardware platform in the pre-UEFI days. It's a binary blob with
no standardized structure, that is responsible for initializing CPU and memory,
and jumping to a hard-coded position on the MBR of the first disk drive.

Starting around 2000, BIOS has been largely replaced by the standardized
[UEFI](https://en.wikipedia.org/wiki/UEFI).
Many UEFI implementations still offer a BIOS compatibility mode called CSM
(Compatibility Support Module), which makes it behave like an old BIOS.

Note that the term "BIOS" is sometimes misused to refer to the general concept
of _system firmware_, such as UEFI or even LinuxBoot. However, as "BIOS" refers
to firmware with specific functionality, UEFI is definitely _not_ a BIOS, nor is
LinuxBoot a BIOS in the original sense.

## LinuxBIOS

The [LinuxBIOS](
https://web.archive.org/web/20070430170020/http://www.linuxbios.org/Welcome_to_LinuxBIOS)
project was created in 1999 by Ron Minnich, Stefan Reinauer and others. It is
not much younger than UEFI, but they were already experimenting the idea of
running Linux as firmware. Like many great ideas, it was way ahead of its time.
At that time Linux was not mature enough to be used in a hardware initialization
project, and while LinuxBIOS was successful in several
performance-and-reliability critical environments, it didn't see mass adoption.

In 2008 LinuxBIOS became [coreboot](https://www.coreboot.org/).

## LinuxBoot

### NERF

This is the original name for the stripped UEFI, plus Linux, plus u-root. The
name stands for Non-Extensible Reduced Firmware, as opposed to UEFI's Unified
Extensible Firmware Interface. Basically, saying that NERF is an UEFI
replacement that prefers to be more compact, less extensible, and a bit more
opinionated. While extensibility is nice and often desirable, too much
extensibility and too many "yes" can make a complex project very hard to
maintain and keep secure.

NERF was created by Ron Minnich while at Google in 2017. The project grew and
was maintained by Google's "NERF team".

NERF eventually became the [linuxboot](https://github.com/linuxboot/linuxboot/)
build system.

### Heads

[Heads](https://github.com/linuxboot/heads) is an open source firmware for
laptops and servers created by  Trammell Hudson (a.k.a. osresearch), aimed at
strong platform security. It is currently maintained by Thierry Laurion.

### Hardware

[Horizon Computing Solutions](https://web.archive.org/web/20160912124237/http://www.horizon-computing.com/)
([acquired by IT Renew](https://web.archive.org/web/20180626024709/https://www.businesswire.com/news/home/20180611005362/en/ITRenew-Acquires-Splitted-Desktop-Systems-SDS/)
(in turn [acquired by Iron Mountain](https://www.ironmountain.com/about-us/newsroom/press-releases/2022/january/iron-mountain-closes-acquisition-of-itrenew)
([archived](https://web.archive.org/web/20230604043313/https://www.ironmountain.com/about-us/newsroom/press-releases/2022/january/iron-mountain-closes-acquisition-of-itrenew))))
planned to ship Open Compute Platform
[Winterfell](https://web.archive.org/web/20180317191835/http://www.horizon-computing.com/?project=winterfell)
nodes with LinuxBoot/NERF in Q2 2018.

[Facebook](https://engineering.fb.com/data-center-engineering/f16-minipack/) and
[Arista Networks](https://www.arista.com/en/company/news/press-release/6785-pr-20190314)
have implemented LinuxBoot in 2018 with coreboot in a joint effort for the
[Arista 7368X4 network switch](https://www.arista.com/en/products/arista-7368x4-series-datasheet-quick-look).

The [Equus R1560](https://web.archive.org/web/20230528162507/https://www.equuscs.com/products/servers/whitebox-open/r1560/)
server board [supports LinuxBoot, as introduced in 2018](https://www.equuscs.com/introducing-the-whitebox-open-r1560-servers/).

### See also

* [osresearch.net](https://osresearch.net/)
* [trmm.net/NERF](https://trmm.net/NERF/)
* [NERF-Projekt statt UEFI](https://www.golem.de/news/freie-linux-firmware-google-will-server-ohne-intel-me-und-uefi-1710-130840-2.html)
* [Bringing Linux back to the Server BIOS with LinuxBoot](https://www.twosigma.com/articles/bringing-linux-back-to-the-server-bios-with-linuxboot/)
* [LinuxBoot: A Fast, Reliable Open Source Firmware for Linux Servers](https://www.twosigma.com/articles/linuxboot-a-fast-reliable-open-source-firmware-for-linux-servers/)
* [safeboot: Improving the Safety of Booting Linux on Normal Laptops](https://www.twosigma.com/articles/safeboot-improving-the-safety-of-booting-linux-on-normal-laptops/)

## Open Platform Firmware

[Open Platform
Firmware](https://www.opencompute.org/projects/open-system-firmware) (OPF),
formerly Open System Firmware (OSF), is an official subproject of the [Open
Compute Project](https://www.opencompute.org) (OCP). OPF has been developed in
the open, by various members of OCP that were interested in having open source
system firmware. OPF defines a set of guidelines with contributions from
Microsoft, Google, Facebook, Intel, 9elements, Two Sigma, and several other
companies.

The important thing to keep in mind is that **Open Platform Firmware is a project
name**, not an implementation, nor an idea. An implementation (like LinuxBoot
or OpenEDK2) can be OPF-compliant if it follows the aforementioned guidelines.

Currently, Open Platform Firmware has two work streams:

* LinuxBoot, led by Google, Facebook, 9elements, ITRenew, TwoSigma, and others
* OpenEDK II, led by Microsoft and Intel
