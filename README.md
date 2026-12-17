# Home Lab Workstation Build, Bench Testing & Data Recovery

## Overview

in this project test i built a Custom ATX workstation build, open-bench POST testing, hardware and electrical fault isolation, Linux Mint Cinnamon deployment on NVMe storage, cross-OS LAN/NAS sharing, Docker/USB cold-backup separation, and SMART-guided data recovery from a failing 2TB Buffalo NAS disk.

## Final Hardware Specification 

• Case: Lian Li LANCOOL 217 INF White Tempered Glass Mid-Tower (sourced from Scan.co.uk)
• CPU: AMD Ryzen 5 5500GT (AM4)
• Motherboard: ASUS B550 ATX (August 2026 production batch with current Ryzen 5000 BIOS out of the box; replaced a faulty MSI B550 with a defective M.2 / Gen 2 slot and missing front USB 3 header, returned under RMA)
• Assembly Notes: Fitted rear I/O shield prior to seating the ATX board; retained and aligned the factory AM4 backplate behind the motherboard
• Cooling: AMD Wraith Stealth air cooler (360mm AIO held back for a separate project)
• Memory: 16GB Corsair Vengeance RGB Pro DDR4
• GPU: Dedicated GeForce Ti card
• PSU: Corsair RM850x SHIFT (850W modular)
• Storage: 1TB NVMe SSD (Linux Mint Cinnamon OS drive) and 10TB Seagate IronWolf HDD

## Open-Bench POST Testing & Fault Isolation
• Breadboarded both motherboards on the motherboard box prior to case installation using a single 16GB DIMM in slot 2 (A2), the Ryzen 5 5500GT, and the AMD Wraith Stealth cooler with its rear AM4 backplate.
• Diagnosed no HDMI output to a large TV from the motherboard rear port (integrated graphics path inactive in BIOS); moved HDMI output to the dedicated GeForce Ti card to achieve clean POST and confirmed the August 2026 ASUS B550 shipped with up-to-date BIOS support without needing a manual flashback.
• Rejected an initial older R4 chassis after checking clearance for a 360mm AIO rather than modifying the frame.
• On a second chassis (FOIFKIN F1), cut power immediately after spotting a puff from the pre-installed fan bank and a burned-plastic smell. Inspection traced the fault to a piggybacked PSU cable contacting the case and a spare CPU lead catching the fan harness; returned the chassis and replaced the PSU with a Corsair RM850x SHIFT using only its matched modular cables.

## OS Setup, Storage Tiers & Data Recovery
• Installed Linux Mint Cinnamon (64-bit) on the 1TB NVMe SSD (alongside day-to-day use of Fedora, macOS, and Windows).
• Resolved Corsair Vengeance RGB Pro lighting detection by updating packages (sudo apt update && sudo apt upgrade), firmware, and kernel support, followed by a reboot.
• Ran SMART diagnostics on a legacy 2TB Buffalo NAS drive (non-mirrored JBOD volume), identifying 17,200 bad sectors, then mounted the disk in Linux Mint to copy music and user data safely onto healthy storage.
• Kept older SATA drives (2TB Samsung, 1TB external, and two 500GB drives) isolated in an external USB dock for cold backups and Docker storage mounts rather than mixing them into the main chassis.

## Networking & NAS Integration 
• Checked LAN IP addresses and network parameters from Linux Mint to locate local hosts.
• Configured file sharing across Linux Mint, macOS, and an 8TB Western Digital (WD) NAS.
