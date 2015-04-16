# Mini-WDSServer wiki!

This Project should help to Install Windows from a linux or Windows box over the Network.
It can also run on OpenWRT Devices which has the ability to provide USB Storage

Where can i use it?

- Windows
- Linux / OpenWRT
- MacOS
- BSD should also work

What does i need?

- An TFTP, DHCP, and Samba-Server wdsnbp.0 (wdsnbp.n12) to the BOOTP Client.
- wdsnbp.n12

What can i "Install over the Network"?

- Windows Vista - Windows 10 (TP)
- Windows XP (by bypassing all the RIS stuff)

Features
- WDS services
- System Architecture detection (WDS behavor)

There are 2 branches:
"WithoutRIS" - contains only WDS and NCQ-Stuff (NIC Query)
"Master" - Contains all, WDS, and the other features