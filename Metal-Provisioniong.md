# Objective

The objective is to be able to deploy the whole cluster with a one click action. At this level, there is a first question that is

> How to deploy operating systems (or T1 hypervisors) on my machines without having to do an action on every machine ?

# Research

This is a conversation about PXE possibilities on ARM H6

> I'm not sure if the U-Boot version for the H6 actually supports BOOTP. But one after the other. What you will need in either case is a way to ship the boot loader. You can do that either by SD card or by SPI. SPI would require you to connect an SPI NOR Flash to the GPIO, and for "many hundred" machines that seems rather impractical. So you will need an SD card for the boot loader, period. IF BOOTP is supported in the U-Boot version for H6, you can go from there and get your kernel and init.rd from an NFS server. IF BOOTP is NOT properly supported, or the network hardware doesn't work at the bootloader level, you can always ship a minimal linux that then load the kernel and init.rd from network and then kexec's into the new system. Basically using Linux as a second-stage bootloader for itself. Igor Pečovnik can probably tell you more about the distinct capabilities of the U-Boot version used by Armbian. I'm not really sure if you are aware of this, but many people new to ARM boards are not. There is no EFI or BIOS for those machines. Every piece of software except the very, very, VERY basic stuff has to come from somewhere. All on their own these boards cannot even initialize their own DRAM.

Igor Pečovnik answered

>H6 boards are not on this (production) level yet. That's why I don't know/recall about the state of its u-boot support. Currently we have troubles with network driver in Linux (Opi One+). It crashes the board if enabled, but we got it working at one point ... I would not setup any data center or anything serious on H6. On H3/H5 boot from SPI and network boot can be done but we don't pay much attention to this. Some boards came with a flash, other you have to attach via GPIO ... which is a bit impractical.

The bottom line is that those cards are not adapted (if even capable) of booting from network. It means that the OS installation on metal servers is going one by one.

In practice, the seven MicroSD cards have been burnt with Armbian (Ubuntu) using Etcher.

# Solution

After SD cards have been burnt with Armbian Bionic using Etcher, the OPis are connected to the switch. Behind a Freebox as a router, it seemed they couldn't obtain an IPv4, thus preventing the SSH connection on initial boot. Activating `DHCPv6` on the router seems to have fixed the problem, and now cards are attributed an IP when booting with freshly burnt SD cards.