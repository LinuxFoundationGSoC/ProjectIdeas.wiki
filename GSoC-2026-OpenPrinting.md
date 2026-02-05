# Google Summer of Code 2026: OpenPrinting projects

[[Main GSoC Linux Foundation page: How to apply, deadlines, other workgroups, ...|Google-Summer-of-Code-2026]]

## Contact

**Important:** We protect the e-mail addresses of our mentors and mailing lists against spam bots. Please replace all occurrences of " at " and " dot " by "@" and "." resp.

Mailing list: [printing-architecture at lists dot linux dot dev](https://lore.kernel.org/printing-architecture/) ([Instructions](https://subspace.kernel.org/lists.linux.dev.html)

Telegram: [OpenPrinting Channel](https://t.me/+RizBbjXz4uU2ZWM1)

Mastodon/Fediverse: [#OpenPrinting](https://ubuntu.social/tags/OpenPrinting)

LinkedIn: [@OpenPrinting](https://www.linkedin.com/company/openprinting/posts/)

Our code repositories: [OpenPrinting GitHub](https://github.com/OpenPrinting)

[What is OpenPrinting?](https://openprinting.github.io/about-us/) [How did it all begin?](https://openprinting.github.io/history/) [What did we achieve?](https://openprinting.github.io/achievements/) [What are we currently doing?](https://openprinting.github.io/current/)

Keep in touch with [OpenPrinting's state of the art](https://openprinting.github.io/news/).

Code License: See project descriptions. Most of our own projects are Apache 2.0 (CUPS, libcupsfilters, libppd, PAPPL, pappl-retrofit, PDFio, ...) and some are MIT (CPDB), but we mentor also contributions to other projects, like GNOME, KDE, LibreOffice, ... which have their own licenses.

## Organization Administrators

The participation of the Linux Foundation in the Google Summer of Code is organized by Till Kamppeter (till at linux dot com) and Aveek Basu (basu dot aveek at gmail dot com).

## Introduction

### Videos/Podcasts

  * [The Tech’o’Space Podcast: Linux Leadership Without Borders: Global Open Source Impact, Part 1](https://www.youtube.com/watch?v=_hwDGmlnTCM)
  * [Tech over Tea: The Man Making Printers Work On Linux: Till Kamppeter](https://www.youtube.com/watch?v=X8NoAXgGIP8)
  * [Destination Linux: Till Kamppeter and Michael Sweet about the history of OpenPrinting](https://youtu.be/CLEMiM0L2Jk)
  * [Ubuntu Indaba: Till Kamppeter and Michael Sweet about the New Architecture](https://www.youtube.com/watch?v=P22DOu_ahBo)
  * [Ubuntu Office Hours: Till Kamppeter and Aveek Basu about the Google Summer of Code](https://www.youtube.com/watch?v=diB3wm4HB1Y)
  * [Ubuntu Summit 2022: Till Kamppeter hosting an OpenPrinting panel with Zdenek Dohnal, Johannes Meixner, Aveek Basu, and Deepak Patankar](https://www.youtube.com/watch?v=RbgXmDjxYa4)
  * [Ask Noah: Till Kamppeter on how OpenPrinting improved printing with Linux/Unix](https://podcast.asknoahshow.com/368?t=2837)
  * [Linux Saloon: Till Kamppeter about how he got Snap enthusiast](https://www.youtube.com/watch?v=m5QKJH9tDjQ)

### Talk about OpenPrinting

  * [OpenPrinting - We make printing just work! Till Kamppeter, FOSDEM 2024, Brussels, Belgium](https://fosdem.org/2024/schedule/event/fosdem-2024-1930-openprinting-we-make-printing-just-work-/)

### Introduction into deploying OSS/Fuzz

  * [Fuzzing in the open: Integrate your project in OSS-Fuzz for continuous fuzzing](https://www.youtube.com/watch?v=S0IyScIRzb8) ([Slides](https://events.canonical.com/event/51/contributions/540/attachments/230/529/Presentation.pdf), [Exercises](https://github.com/iosifache/fuzzingintheopen))

### Printer Drivers get Printer Applications

**OR  The New Architecture** ([What it is](https://openprinting.github.io/current/#the-new-architecture-for-printing-and-scanning), [Video](https://www.youtube.com/watch?v=P22DOu_ahBo))

[CUPS](https://github.com/OpenPrinting/cups/), printing environment used by Linux and most other non-Windows operating systems, supports the different printer models with the help of printer drivers, consisting of PPD (PostScript Printer Description) files to describe the printer's capabilities, filters to convert the incoming print jobs into the printer's native language, and sometimes also backends, to support non-standard communication protocols between the computer and the printer hardware.

Modern printers do not need printer drivers (printer-model specific software or data) as they use standard methods for everything: DNS-SD to advertise themselves in the network, IPP ([Internet Printing Protocol](https://www.pwg.org/ipp/), at least version 2.0) as a communication protocol with which the printer cannot only print and inform about its status but also provide a complete description of its capabilities, and known standard PDLs (Page Description Languages). These are driverless IPP printers following the [IPP Everywhere](https://pwg.org/ipp/everywhere.html), Apple AirPrint, Mopria, and/or Wi-Fi Direct Print standards. So printer drivers are only needed for specialty printers or legacy printers.

See also the [Debian documentation about driverless printing with CUPS](https://wiki.debian.org/CUPSDriverlessPrinting).

We are also moving to [sandboxed packaging](https://openprinting.github.io/current/#distribution-independent-packaging) in modern operating system distributions, where applications are completely isolated from each other, having their own file systems and well-defined paths and interfaces to communicate with other applications. 

And already several years ago [we moved from PostScript to PDF as standard data format](https://openprinting.github.io/achievements/#pdf-instead-of-postscript-as-standard-print-job-format) for print jobs.

All this made us rethink how printer drivers should look like. Michael Sweet has already deprecated PPD files more than a decade ago, when we switched to PDF-centric printing (and the PostScript format is also not developed any more by Adobe), but due to lack of a replacement we have continued using them. Some years ago Michael Sweet introduced the [concept of Printer Applications](https://openprinting.github.io/achievements/#all-free-drivers-in-a-ppd-less-world---or---all-free-drivers-in-snaps) as replacement for the classic CUPS printer drivers.

A Printer Application is nothing else than a daemon which emulates a driverless IPP (at least IPP Everywhere) network printer. It advertises itself, speaks IPP, and understands standard protocols as an actual network printer, and even has an administration web interface. Internally, it converts the incoming jobs to the printer's native, often proprietary PDL and sends them off to the physical, non-driverless printer on USB, parallel port or with any network protocol like LPD or raw socket (port 9100). The capabilities which the Printer Application reports on IPP requests or in its DNS-SD record are the capabilities of the printer.

This solves many problems:

- No use of the obsolete PPDs any more
- For CUPS (or any other printing environment) driverless IPP printers and Printer Applications behave the same, no printer driver support needed any more
- If CUPS is in a sandboxed package (like the [CUPS Snap](https://github.com/OpenPrinting/cups-snap)) it is not possible to install classic CUPS drivers, as an external program cannot access CUPS' directories for PPD files, filters, and backends. The Printer Application only communicates with CUPS via IP, as a network printer, so CUPS can be sandboxed.
- Printer Applications themselves can be sandboxed, so they can be distributed as OS-distribution-independent packages on a central download place (like the Snap Store). This reduces the development and testing cost for the printer manufacturers a lot.

Now we already have [retro-fitted practically all of the classic printer drivers](https://openprinting.github.io/achievements/#all-free-drivers-in-a-ppd-less-world---or---all-free-drivers-in-snaps), which are available as free software and come with typical distributions like Debian, into Printer Application Snaps which are available in the [Snap Store](https://snapcraft.io/search?q=OpenPrinting).

And for many label printers we have already a native (no retro-fit from classic driver) Printer Application: [LPrint](https://github.com/michaelrsweet/lprint/).

In less than 1 year from now, [CUPS 3.x](https://openprinting.github.io/current/#cups-3x) will be released and this is the first CUPS which has dropped PPD and printer driver support, requiring Printer Applications. See the [roadmap](https://ftp.pwg.org/pub/pwg/liaison/openprinting/presentations/cups-plenary-may-2025.pdf).

### Scanner Applications

Having multi-function printers in mind (printer, scanner, also often fax in one device) the [IPP Scan](https://ftp.pwg.org/pub/pwg/candidates/cs-ippscan10-20140918-5100.17.pdf) standard got created, which allows the use of IPP for both printing and scanning. Especially driverless scanning is possible using the same principles as with driverless printing. Manufacturers actually use eSCL and WSD for driverless scanning instead (also [supported in free software](https://github.com/alexpevzner/sane-airscan)), all these protocols help to get scanning working in environments of only sandboxed packages and to more easily distribute scanner drivers.

Currently, [SANE](http://www.sane-project.org/) is the standard platform for scanning. Here a frontend, for example a GUI user application, like simple-scan or X-SANE, looks for backends (scanner drivers) which are supplied as dynamically loadable shared libraries in a given directory, runs each backend so that it returns back which of its supported scanners are currently present, having the frontend end up with a list of all currently available scanners and through which backend they are available.

This architecture is not viable for sandboxed packaging, where the user applications are in separate sandboxed packages and one wants to be able to add scanner drivers, preferably each scanner driver also in a sandboxed package.

So as we create Printer Applications we create [Scanner Applications](https://openprinting.github.io/current/#scanner-applications) emulating a driverless IPP scanner using any of the above-mentioned driverless scanning standards. We have settled on eSCL for this currently, as it is the most-used standard by the scanner industry and its specification is publicly available. Now scanner drivers can be distributed in individual sandboxed packages, OS-distribution-independent, and for multi-function devices one can even distribute a combined Printer/Scanner Application. The sandboxed packages of user applications which scan only need a backend for IPP Scan and this discovers all Scanner Applications (and scanners in native network devices).

So we are going to replace SANE in the role of an interface between scanning user applications and scanner drivers by the sandboxing-ready eSCL. SANE will continue to exist, but to provide the legacy scanner drivers enclosed in a Scanner Application.

Work on extending the Printer Application framework [PAPPL](https://github.com/michaelrsweet/pappl/) has already been started in GSoC [2021](https://github.com/Bhavna2020/GSoC-2021) and continued in GSoC [2022](https://gist.github.com/Rishabh-792/b1a2960b7e0e3d2bd3a5f4db3d260fc0), [2023](https://dev.to/kappuccino111/sandboxing-scanners-a-leap-into-the-driverless-realm-gsoc-23-report-3eci), and [2024](https://dev.to/kappuccino111/pappl-scan-api-bridging-gsoc-2024-project-report-2hoc).

### Desktop Integration

Most print jobs are created from desktop applications. Users create printable documents with applications like LibreOffice or GIMP, they receive documents by e-mail, want to print web content which they see in their browsers, ... Therefore working support for printing in desktop environments is essentially important.

There are two types of user interfaces needed. One is the print dialog which pops up when printing out of an application. It allows to choose on which of the available printers to print and to control details of how the content gets printed, like paper type and size, print quality, double-sided printing, ... The second interface is the printer setup tool, for finding and configuring printers to make them available for printing, and to set useful defaults for the most common printing tasks.

This functionality is usually available for all desktop environments and applications, but with the New Architecture we need to change it, because print destinations are now defined differently.

Up to CUPS 2.x a print destination was defined by a CUPS queue, defined in the printers.conf configuration file of CUPS, consisting of a name under which the queue is identified, a device URI which defines the way how to access the printer hardware, and the PPD file telling about the driver to use and the capabilities of the printer.

This is not needed any more for modern, driverless IPP printers and CUPS has already started to support them explicitly in the 2.x generation. For the New Architecture a print destination is an IPP print service, advertised via DNS-SD and all needed information to print on it can be retrieved by IPP.

For print dialogs we separate the GUI and the communication with CUPS into separate frontend (print dialog) and backend (CUPS communication) using the [Common Print Dialog Backends](https://openprinting.github.io/achievements/#common-print-dialog-backends). So the CUPS backend is maintained by OpenPrinting, as CUPS itself, meaning that it will always keep pace with the development of CUPS, and changes in CUPS, like the New Architecture, will go into it right away. By this we only need to take care that all existing print dialogs (GNOME/GTK, KDE/Qt, Mozilla (Firefox/Thunderbird), Chromium Browser, LibreOffice) get CPDB support.

Printer setup tools (GNOME Control Center, KDE Settings, system-config-printer) need to list IPP print destinations on their main view, and give appropriate configuration options on them to the user, especially a button to quickly open the web admin interface, also the destinations should get listed in logical groups, to have printing and fax out of a multi-function device together, or the printers supported by the same Printer Application.

Also the "Add Printer" part of the printer setup tools still makes sense. It has to list non-driverless printers and assign Printer Applications instead of PPD files to them.

Actually we will not remove the old functionality from the printer setup tools and replace it by the new one. Instead, we add the new functionality so that the tool works with any CUPS version, and in the case of CUPS 2.x they will then handle both permanent CUPS queues with PPD files and IPP print destinations which CUPS can print on without needing to create a queue. This way distributions will be able to switch to CUPS 3.x at any time and no synchronous switch of both CUPS and the printer setup tool(s) is required.

Parts of this work got already done, especially most of the "Printers" module in GNOME Control Center by Mohit Verma during GSoC [2022](https://github.com/vermamohit13/GSOC_2022_Summary) and [2023](https://github.com/vermamohit13/GSOC-2023) and by Kaushik Vishwakarma in GSoC [2024](https://medium.com/@kaushik.vishwakarma2003/gsoc-2024-thelinuxfoundation-journey-07e24d7e9be9) and [2025](https://medium.com/@kaushik.vishwakarma2003/gsoc-2025-thelinuxfoundation-advancing-printer-management-in-gnome-control-center-c36a1ce8ae07), CPDB support in the GTK print dialog and most of the CPDB support in the Qt print dialog by Gaurav Guleria in GSoC [2022](https://github.com/TinyTrebuchet/gsoc22/), CPDB support for the print dialog of the Chromium Browser by Kushagra Sharma in GSoC [2023](https://github.com/kushagra20251/GSoC/), for the Mozilla (Thunderbird and Firefox) print dialog also by Kushagra Sharma in GSoC [2024](https://github.com/kushagra20251/GSoC24), and for the LibreOffice print dialog by Biswadeep Purkayastha in GSoC [2024](https://medium.com/@bpdps95/providing-cpdb-support-for-the-libreoffice-print-dialog-my-gsoc-journey-e46f72d5a61c). Biswadeep and his mentor, Michael Weghorn also contributed a lot to [CPDB itself](https://openprinting.github.io/OpenPrinting-News-July-2024/#pull-requests). In addition, Tarun Srivastava has worked on the KDE Print Manager, first [as a volunteer](https://openprinting.github.io/OpenPrinting-News-June-2024/#kde-print-manager), and later [as GSoC 2025 project](https://github.com/Lord-Morpheus/GSOC-2025?tab=readme-ov-file#google-summer-of-code-2025---project-summary).

For a smooth transition to CUPS 3.x in all distributions we need to add support for the New Architecture in **all** desktop environments and **all** applications. Especially if we want to switch Ubuntu to CUPS 3.x we cannot only take GNOME into account, as the core of the Ubuntu distribution is also used by the 10 official, community-maintained flavors which cover a wide range of desktops. Therefore we were [not able to switch Ubuntu 23.10 to use the CUPS Snap](https://openprinting.github.io/OpenPrinting-News-August-2023/#the-cups-snap-not-in-ubuntu-2310).

### What else we are currently doing at OpenPrinting

Besides the above-mentioned, most user-facing subject matters we are doing a lot of other, more internal but not less important tasks.

Naturally we are developing and maintaining CUPS and cups-filters, IPP-over-USB, and other parts of the printing stack.

We also provide support for various [packaging methods](https://openprinting.github.io/OpenPrinting-News-25-years-of-working-full-time-for-printing-with-free-open-source-software/#sandboxed-distribution-independent-packaging-and-immutable-distributions), especially for modern, immutable OS distributions, as Snap, OCI Containers (Docker, podman, ...) and also want to introduce packaging for cloud-native environments.

Especially important is [reliability and security](https://openprinting.github.io/OpenPrinting-News-25-years-of-working-full-time-for-printing-with-free-open-source-software/#testing-reliability-and-security). So we do automated, preventive measures to find bugs, first CI testing triggered by each commit or pull request, building on different hardware platforms, applying static analysis and running test programs, and second, fuzz testing, meaning applying randomized input to the software and looking for crashes, hangs, and errors. This way we find regressions, vulnerabilities, and other problems already before release.

We are also developing testing methods to analyze the output quality and printer compatibility, especially a simulation of a multi-function device, not only one fulfilling all standards perfectly but also with the quirks of given real hardware printers, and we develop visual analysis of print output. A long-term goal is also to add these methods to CI and fuzzing.

And last but not least, we do not stop in the comfort zone of Linux on PC hardware, but go beyond this. Currently we also work on [Linux on RISC-V and Zephyr on IoT platforms](https://openprinting.github.io/OpenPrinting-News-25-years-of-working-full-time-for-printing-with-free-open-source-software/#going-beyond-the-usual-pc-and-server-architecture).

See more in-depth information about this in our recent [25-years blog post](https://openprinting.github.io/OpenPrinting-News-25-years-of-working-full-time-for-printing-with-free-open-source-software/).

### Our projects and repositories

Our work principally happens in the following projects:

  * [CUPS](https://openprinting.github.io/cups/) - The standard printing environment for Linux and other POSIX-style operating systems
  * [CUPS 3.x](https://openprinting.github.io/cups/cups3.html) - The standard printing environment for Linux and other POSIX-style operating systems, third generation - The New Architecture
  * [libcupsfilters](https://github.com/OpenPrinting/libcupsfilters/) - Library with everything for converting, rendering, and formatting printable content, ... For Printer Applications and print filters (cups-filters)
  * [cups-filters](https://github.com/OpenPrinting/cups-filters/) - filters, backends, cups-browsed, ... - Everything which CUPS needs to be used on non-Mac systems
  * [CUPS Snap](https://github.com/OpenPrinting/cups-snap/) - Snap package of CUPS, for printing in all-Snap OS distributions ([in the Snap Store](https://snapcraft.io/cups))
  * [PAPPL](https://github.com/michaelrsweet/pappl/) - Printer Application Framework - Library for Printer/Scanner Applications
  * [pappl-retrofit](https://github.com/OpenPrinting/pappl-retrofit/) - PPD/Classic CUPS driver retro-fit Printer Application Library
  * [PostScript Printer Application](https://github.com/OpenPrinting/ps-printer-app/) - Printer Application for PostScript Printers ([in the Snap Store](https://snapcraft.io/ps-printer-app))
  * [Ghostscript Printer Application](https://github.com/OpenPrinting/ghostscript-printer-app/) - Printer Application for printers using Ghostscript (and many other) drivers ([in the Snap Store](https://snapcraft.io/ghostscript-printer-app))
  * [HPLIP Printer Application](https://github.com/OpenPrinting/hplip-printer-app/) - Printer Application for most HP Printers ([in the Snap Store](https://snapcraft.io/hplip-printer-app))
  * [Gutenprint Printer Application](https://github.com/OpenPrinting/gutenprint-printer-app/) - Printer Application for high-quality printing on Epson, Canon, and other inkjets and on many dye-sublimation printers ([in the Snap Store](https://snapcraft.io/gutenprint-printer-app))
  * [LPrint](https://github.com/michaelrsweet/lprint/) - Printer Application for label printers ([in the Snap Store](https://snapcraft.io/lprint))
  * [sane-airscan](https://github.com/alexpevzner/sane-airscan/) - The "airscan" SANE backend, supports driverless eSCL and WSD scanning, IPP Scan support is planned
  * [ipp-usb](https://github.com/OpenPrinting/ipp-usb/) - IPP-over-USB - Support for driverless printing via USB ([in the Snap Store](https://snapcraft.io/ipp-usb))
  * [Common Print Dialog Backends Libraries](https://github.com/OpenPrinting/cpdb-libs) - Libraries implementing the Common Print Dialog Backends (CPDB) concept
  * [Common Print Dialog Backends CUPS Backend](https://github.com/OpenPrinting/cpdb-backend-cups) - Backend to print with CUPS from all CPDB-supporting print dialogs

See also

  * [All about OpenPrinting](https://openprinting.github.io/about-us/) - How it started, what we achieved, and what we are doing
  * [OpenPrinting News and Events](https://openprinting.github.io/news/) - Monthly news post, software releases, ...
  * [OpenPrinting mailing list archive](https://lore.kernel.org/printing-architecture/) - Our recent discussions about the development of the printing architecture

## Project Ideas

NOTE: Further project ideas can get added at any time before the contributor application deadline. The already listed project ideas can get updated, like correcting mistakes and completing information, like the mentor lists.

So please have a look here from time to time ...

### system-config-printer vs. CUPS 3.x

1 contributor full-size (350 hours), Level of difficulty: Hard

As we have made the "Printers" module of the GNOME Control Center and the KDE Print Manager supporting CUPS 3.x in several GSoC projects we need to do the same for the [system-config-printer](https://github.com/OpenPrinting/system-config-printer). And this is what this project is about.

For the local server of CUPS 3.x the main view does not need to display CUPS queues as defined in `/etc/cups/printers.conf` with PPD files any more but instead, it has to display IPP print destinations (driverless network and IPP-over-USB printers, Printer Applications, shared remote CUPS queues) as on all these we can print, without a CUPS queue needing to be created, because CUPS creates a temporary one when needed. The destinations have to be grouped, when they come from the same device, server, or Printer Application, and the IPP destinations are configured by their admin web interfaces, so we have to add buttons to open these interfaces.

The "Add Printer" dialog will continue to exist, but to list non-driverless (legacy or specialty) printers and assign Printer Applications instead of PPD files to them.

Actually we will only add the new functionality and not remove the old one, meaning displaying both IPP destinations and classic CUPS queues, and in the "Add Printer" part allow for assigning both PPD files and Printer Applications (latter preferred), so that once the new Print Manager in place we can make a smooth transition from CUPS 2.x to CUPS 3.x at any time, and also, CUPS 2.x already supports IPP print destinations without permanent CUPS queue, so also for CUPS 2.x users modern, driverless printers will just appear and they do not try to unnecessarily create queues for them.

As system-config-printer is written in Python, we will use the new Python bindings for [libcups3](https://github.com/OpenPrinting/libcups), as [Soumyadeep Ghosh has created them in GSoC 2025](https://soumyadghosh.github.io/website/interns/gsoc-2025/gsoc-final-submission).

There was already some work on system-config-printer to bring it towards CUPS 3.x in [GSoC 2024](https://github.com/TheJayas/GSoC-2024-Final-Report). This work could perhaps give some inspirations, but here we want system-config-printer use the new pyCUPS now, for optimization and minimization of code duplication.

Mentors: Till Kamppeter, organization lead OpenPrinting (till at linux dot com), Soumyadeep Ghosh, creator of the Python bindings for libcups3 (soumyadeepghosh2004 at zohomail dot in), Zdenek Dohnal, Printing Maintainer at Red Hat (zdohnal at redhat dot com), TBD

Desired knowledge: Python, C, CUPS

Code License: GPL-2+ (GPL 2 or any later version)

### COSMIC Desktop: Printer setup tool and print dialog

2 (perhaps 3) contributors full-size (350 hours), Level of difficulty: Hard

[COSMIC](https://system76.com/cosmic) is a desktop environment completely written in Rust. Rust is memory-safe and with this we expect much more stability and robustness, and less potential security vulnerabilities.

COSMIC as the standard desktop of the [Pop!_OS](https://pop.system76.com/) operating system which comes on [System 76](https://system76.com/) laptops. It is meant as a complete, feature-rich desktop, like KDE and GNOME are. and its development is happening really quickly (but one needs to take into account that it gets the momentum of a hardware vendor).

As COSMIC seems to want to be the third "big player" with KDE and GNOME, it will also need solid printing support, and for this OpenPrinting is working together with the COSMIC developers at System 76.

First, we need a printer setup tool. as in GNOME and KDE it will most probably be embedded in the settings application, as one of its modules. It will need to support CUPS 3.x right from the beginning, as it does not take long any more to the first stable release of the new CUPS. This means, that we need to show IPP print destinations in the main view, grouped by the hardware device they come from, and with buttons to open the device's web admin interfaces. The "Add printer" part has to find non-driverless (legacy or specialty) printers and associate Printer Applications to them.

Second, we need a print dialog, to be used by desktop applications written in Rust, using libcosmic and also for the print dialog to be popped up by the desktop when an app prints through the XDG Desktop Portal. This dialog should use the Common Print Dialog Backends (CPDB), so that it does not need to be changed on future changes in CUPS or when some cloud printing service gets available.

One contributor will work on the print dialog and another on the printer setup tool. For the latter we can also have 2 contributors, one of the main view and the other on the "Add Printer" part.

The contributors will be guided by developers and designers from System 76 to get the correct, streamlined GUI for COSMIC and by mentors from OpenPrinting for the CUPS and CPDB end.

The whole software is to be written in Rust, to integrate in COSMIC which is by itself written in Rust.

Rust bindings for the needed OpenPrinting libraries are already in place, written in last year's GSoC: [libcups](https://github.com/Gmin2/cups-rs), [cpdb-libs](https://github.com/TitikshaBansal/cpdb-rs)

Mentors: Till Kamppeter, organization lead OpenPrinting (till at linux dot com), Michael Murphy, COSMIC developer at System 76 (michael at mmurphy dot dev), Mintu Gogoi, creator of the Rust bindings for libcups (mintugogoi567 at gmail dot com), Titiksha Bansal, creator of the Rust bindings for cpdb-libs (titikshabansal0209 at gmail dot com), COSMIC developers TBD

Desired knowledge: Rust, CUPS, desktop programming

Code License: GPL-3+ (GPL 3 or any later version)

### KDE Print Manager – Completing CUPS 3.x Support and Printer Application Integration

1 contributor full-size (350 hours), Level of difficulty: Hard

This project focuses on finishing the remaining CUPS 3.x–related work for KDE printer manager by refining IPP print destination handling, improving grouping and presentation of driverless printers, and completing integration of Printer Applications. The “Add Printer” workflow will be extended to prefer Printer Applications while still supporting legacy PPD-based printers where required. The project will also improve UI consistency for mixed environments with classic CUPS queues and IPP destinations. Finally, missing automated tests related to CUPS 3.x, IPP destinations, and Printer Applications will be added and integrated into CI to ensure long-term stability.

Mentors: Till Kamppeter, Project Leader OpenPrinting (till at linux dot com), Mike Noe (noeerover at gmail dot com), KDE developers, TBD

Desired knowledge: C/C++, KDE/Qt, UI Design

Code License: GPL 2.0 or later and LGPL 2.0 or later

### AI-Driven Printer Compatibility and Recommendation Portal - Printer Data Intelligence & ML Pipeline

**AI/ML-related project**

1 contributor, large-size (350 hours), Level of difficulty: Hard

OpenPrinting maintains large and continuously evolving datasets such as the [Foomatic printer database](https://www.openprinting.org/printers/) and [driverless printer support](https://openprinting.github.io/printers/) lists. While these datasets are rich in information, they are currently consumed as static listings, requiring users to manually reason about printer compatibility, feature equivalence, and suitable alternatives. As the number of supported printers continues to grow, this approach becomes increasingly difficult to maintain and use effectively.

The objective of this project is to design and implement an **offline, reproducible machine-learning pipeline** that transforms OpenPrinting’s printer metadata into structured, actionable intelligence suitable for downstream web applications.

The contributor will build a robust data ingestion and normalization layer that extracts and unifies printer attributes such as manufacturer, model family, supported protocols (IPP Everywhere, AirPrint, USB, etc.), color capability, duplex support, scanning features, and known limitations. Using this processed dataset, the contributor will implement machine-learning techniques—such as vectorization, similarity scoring, clustering, or lightweight embedding models—to identify relationships between printers and generate compatibility and equivalence recommendations.

All model training and inference will be performed **offline**, and the outputs will be exported as static, versioned artifacts (e.g., JSON). These artifacts will be designed for direct consumption by static web pages, eliminating the need for server-side infrastructure. The contributor will also automate the entire pipeline using GitHub Actions so that the data and recommendations are periodically refreshed as printer metadata changes.

Expected Outcomes & Deliverables
  * A unified and normalized printer metadata dataset derived from OpenPrinting sources  
  * A fully documented offline ML pipeline for printer similarity and compatibility analysis  
  * Static, versioned recommendation artifacts suitable for static-site consumption  
  * Automated GitHub Actions workflows for scheduled data refresh and retraining  
  * Developer documentation describing data formats, retraining procedures, and extensibility  

Mentors: Rudra Pratap Singh (rudransh dot iitm at gmail dot com)
Till Kamppeter, organization lead OpenPrinting (till at linux dot com)

Desired Knowledge: Python, Data Engineering (pandas, numpy), ML fundamentals, GitHub Actions.

Code License: Apache 2.0

### AI-Driven Printer Compatibility and Recommendation Portal - Intelligent Printer Discovery & Recommendation Web Interface

**AI/ML-related project**

1 contributor, large-size (350 hours), Level of difficulty: Intermediate–Hard

Although OpenPrinting hosts authoritative printer compatibility data, users currently interact with it through static tables and listings. This makes discovering compatible printers or identifying suitable alternatives unnecessarily difficult, especially for non-expert users or first-time Linux adopters.

The objective of this project is to design and implement a **feature-rich, client-side recommendation interface** on `openprinting.github.io` that enables intuitive exploration of printer compatibility data and ML-generated recommendations.

The contributor will build a modern, accessible web interface that consumes the static ML artifacts generated by Track A. The interface will allow users to search printers by name, filter by functional requirements (e.g., color, duplex, scanning), and explore recommended alternatives or equivalent models. The system should also present transparent explanations for recommendations, helping users understand why a printer is suggested.

All functionality must operate entirely in the browser using JavaScript and static assets, without relying on backend services. As a large project, this track includes advanced UX work, data visualization, performance optimization for large datasets, and optional enhancements such as client-side free-text queries using lightweight browser ML runtimes.

Expected Outcomes & Deliverables
  * A comprehensive printer discovery and recommendation interface integrated into `openprinting.github.io`  
  * Client-side logic for ranking, filtering, and visualizing recommendations  
  * Accessible, responsive UI design suitable for a wide range of users  
  * Performance optimizations for large static datasets  
  * Documentation for maintainers and contributors on extending the interface  

Mentors: Rudra Pratap Singh (rudransh dot iitm at gmail dot com)
Till Kamppeter, organization lead OpenPrinting (till at linux dot com)

Desired Knowledge: JavaScript, ReactJS/NextJS, static site development (GitHub Pages), data visualization, UX design principles.

Code License: Apache 2.0

### Automated and LLM-Assisted Fuzz Harness Generation for OpenPrinting Projects

**Security- and AI-related project**

1 contributor, large-size (350 hours), Level of difficulty: Hard

**Background**

OpenPrinting maintains a set of widely deployed printing-related open-source projects, most of which are written in C/C++ and therefore prone to memory safety vulnerabilities. Recent CVEs in OpenPrinting components highlight the need for systematic, scalable, and automated fuzz testing to improve software security and robustness.

OpenPrinting has actively collaborated with Google OSS-Fuzz, integrating multiple core projects (cups, libcups, cups-filters, libcupsfilters, cups-browsed) and fixing dozens of critical bugs. However, due to the size and complexity of the ecosystem, manual fuzz harness development does not scale, and coverage remains insufficient for many critical code paths.

Building on last year’s GSoC work, OpenPrinting now has an experimental LLM-assisted fuzz harness generation framework, light-fuzz-gen (<https://github.com/pushinl/light-fuzz-gen>), which demonstrates the feasibility of automatically generating and refining fuzz harnesses for complex C/C++ codebases.

Despite existing OSS-Fuzz integrations, OpenPrinting still faces several challenges:
  * Fuzz harness creation remains labor-intensive and expert-driven
  * Many code paths are hard to reach with traditional manually written harnesses
  * Existing fuzz setups lack automation for continuous harness generation, refinement, and coverage feedback
  * Scaling fuzz testing to more OpenPrinting projects is difficult without stronger automation

To address these challenges, OpenPrinting aims to further develop and apply automated, LLM-assisted fuzz testing techniques to systematically improve fuzz coverage and bug discovery across its ecosystem. For this year's GSoC, the primary goal of this project is to advance automated fuzz testing for OpenPrinting projects by extending light-fuzz-gen and related techniques.

Specific objectives include:

  * Extending light-fuzz-gen
    * Improve the robustness and generality of the existing framework
    * Support more complex C/C++ APIs and project layouts
    * Enhance prompt strategies and harness templates for better coverage
  * Automated Fuzz Harness Generation
    * Automatically generate new fuzz harnesses for additional OpenPrinting projects
    * Target high-risk, security-sensitive, and previously under-tested components
    * Reduce manual effort in harness creation
  * Coverage-Guided Improvement
    * Integrate coverage feedback to iteratively refine generated harnesses
    * Compare coverage and bug-finding effectiveness with existing manual harnesses
  * Bug Discovery and Fixing

Mentors: Till Kamppeter, organization lead OpenPrinting (till at linux dot com), Jiongchi Yu, PhD Candidate at Singapore Management University (jiongchiyu at gmail dot com), Zixuan Liu (pushinliu at gmail dot com)

Desired Knowledge: C/C++ programming, software testing (fuzzing), optional experience with AFL++, libFuzzer, or similar tools, familiarity with containerization (Docker), interest in software security and systems programming

Code License: Apache 2.0, MIT (depending on the OpenPrinting project)

### System-Level Fuzzing for Parsing Features in OpenPrinting Projects

**Security-related project**

1 contributor, large-size (350 hours), Level of difficulty: Hard

**Description**

OpenPrinting projects such as cups-filters and libcupsfilters contain extensive and complex media parsing code, responsible for handling diverse input formats (e.g., PDF, raster, images). While these components are critical for system stability and security, existing fuzzers currently exercise only a small subset of their functionality, leaving many parsing paths untested. Detailed issue can be referred here: <https://github.com/OpenPrinting/fuzzing/issues/47>.

This project proposes building a system-level fuzzing infrastructure that feeds raw media files directly into cups-filters tools or filter pipelines, instead of relying solely on narrow, function-level fuzz harnesses. Using modern coverage-guided fuzzers such as AFL++, the project aims to significantly expand code coverage, uncover new crashes and vulnerabilities, and improve the overall robustness of OpenPrinting’s media processing stack.

**Project Goals**

The primary goal of this project is to design, implement, and maintain a system fuzzing setup for OpenPrinting projects, with a strong focus on media parsing paths.

Specific objectives include:

  * System Fuzzing Infrastructure
    * Create a dedicated system fuzzing repository or branch for OpenPrinting projects
    * Enable fuzzing of cups-filters tools and pipelines using raw media files as input
    * Ensure reproducible and automated builds (e.g., container-based workflows)
  * Seed Corpus Design
    * Collect and curate high-quality seed inputs, including:
      * Valid media files
      * Regression inputs from past crashes and CVEs
      * Structure corpora to maximize reachable parsing paths
  * Coverage Expansion
    * Use coverage-guided fuzzing to exercise parsing logic that is currently untested
    * Analyze and document coverage improvements compared to existing fuzzers
  * Bug Discovery and Fixing

**Expected Outcomes**

By the end of the project, the contributor is expected to deliver: (1) A maintained system fuzzing setup for OpenPrinting projects, which should improve coverage of media parsing code (2) Newly discovered and responsibly fixed bugs (3) A reusable framework for future system-level fuzzing efforts in OpenPrinting. 

Mentors: Till Kamppeter, organization lead OpenPrinting (till at linux dot com), Jiongchi Yu, PhD Candidate, Singapore Management University (jiongchiyu at gmail dot com), Günther Noack (gnoack at google dot com)

Desired Knowledge: C/C++ programming, software testing (fuzzing), optional experience with AFL++, libFuzzer, or similar tools, familiarity with containerization (Docker), interest in software security and systems programming

Code License: Apache 2.0, MIT (depending on the OpenPrinting project)

### Fuzz/Test go-cpython

**Security-related project**

1 contributor, large-size (350 hours), Level of difficulty: Intermediate

The [go-mfp](https://github.com/OpenPrinting/go-mfp) project includes its own implementation of a CPython binding for Go, which enables Python scripting to be embedded into Go programs.

While other bindings exist, this implementation offers several unique features:

  * It utilizes the host Python installation and is highly tolerant to Python version upgrades, even for compiled binaries, greatly simplifying deployment.
  * It provides a simple API for using multiple independent, isolated virtual Python interpreters (known as sub-interpreters) within the same process.
  * Python objects (values) on the Go side are automatically garbage-collected, eliminating the need for manual memory management.

Currently, this package is part of the go-mfp project, but due to its independence and broader utility, it is planned to be moved into a separate repository — similar to what happened with go-avahi. Once this occurs, OpenPrinting will maintain its own official Go-to-CPython binding.

Should this package attract community interest after the move, it could be widely adopted as a generic embedded scripting engine across many applications, potentially becoming part of critical Linux infrastructure. At that stage, ensuring the absence of serious bugs and vulnerabilities will be essential.

The goal of this project is to fuzz and test the package, as has been done with go-avahi. Given that the CPython interpreter internals can change significantly even between minor versions, it is important to conduct this testing across a range of Python versions, from 3.8 up to the latest available.

Mentors: Till Kamppeter, organization lead OpenPrinting (till at linux dot com), Jiongchi Yu, PhD Candidate, Singapore Management University (jiongchiyu at gmail dot com), TBD

Desired Knowledge: Programming in C and Go, Fuzz testing

Code License: BSD 2-Clause "Simplified" License

### Porting OpenPrinting Software to Zephyr

1 contributor, large-size (350 hours), Level of difficulty: Intermediate

As printers move further toward driverless IPP Everywhere printing, OpenPrinting’s printing software stands at the forefront of this movement, enabling various driverless print servers. However, for such a print server to be integrated directly within and/or sold with a printer while keeping costs low, a suitable low-power, low-form-factor platform to run the server is needed. This places the system in the realm of embedded systems, where real-time operating systems (RTOSes) are preferred for their reliability for time-critical tasks. However, full-fledged print servers are currently only supported on general-purpose operating systems (GPOSes) such as Linux, which many embedded microcontroller and some system-on-chip (SoC)-based platforms do not support.

This project aims to address this issue by continuing the porting of the OpenPrinting printing stack, including libraries like libcups and parts of PAPPL, as well as applications such as PAPPL and CUPS, to Zephyr, a major open-source RTOS. Furthermore, details on hardware requirements, IPP-over-USB communication with printers, and software changes should be investigated.

This project is the continuation of [Hubert Guan's GSoC 2025 project](https://hubertyguan.github.io/GSoC-2025/posts/final/).

Mentors: Iuliana Prodan (iuliana dot prodan at gmail dot com), Hubert Guan (hubertyguan at gmail dot com), Till Kamppeter, organization lead OpenPrinting (till at linux dot com), Zephyr developers TBD

Desired Knowledge: C programming (Rust is also desirable), real-time operating systems (especially Zephyr) and embedded systems, familiarity with networking concepts, especially DNSSD and TLS, is recommended, familiarity with version control systems, including Git

Code License: Apache 2.0, MIT (licenses of the OpenPrinting projects)

### Build a Full Print System Testing Pipeline

1 contributor, large-size (350 hours), Level of difficulty: Hard

We currently have a [printer simulator](https://github.com/OpenPrinting/go-mfp) (still a work in progress, but already functional for many tests) and an [image evaluation framework](https://github.com/Sanskary2303/OpenPrinting-Image-Evaluation), both created as part of a GSoC 2025 project.

The missing piece is integrating them into a complete system.

The goal of this project is to build a tool capable of performing the following tasks:

  1. Load a simulation model of the printer
  2. Automatically create a CUPS print queue based on that model
  3. Instantiate a simulator
  4. Test printing in all modes supported by the printer (duplex/simplex, color/monochrome, various DPI settings, etc.)
  5. Capture printed documents from the simulator
  6. Use the image evaluation framework to verify that the resulting document matches expectations

The tool should be able to run tests in both single-test and batch modes to support automated regression testing.

An interesting aspect of this project is the choice of programming language for the main procedure.

The simulator itself is written in Go, and most of its functionality is available as Go libraries (packages), with some simple command-line utilities built on top of them—these mainly add a command-line interface. Therefore, creating and controlling an MFP simulator instance would likely be simpler if done directly in Go, using the same libraries, rather than by invoking external command-line tools.

However, the image evaluation framework is written in Python.

Fortunately, we already use an embedded Python interpreter, which means we can write a Go program that implements and controls the simulation directly while running image evaluation scripts within the embedded Python interpreter.

An alternative would be to write the main program in Python. In that case, we would need to design a method to instantiate and use the simulator from within the Python script.

Mentors: Till Kamppeter, organization lead OpenPrinting (till at linux dot com), TBD

Desired Knowledge: Programming in Go and Python

Code License: BSD 2-Clause "Simplified" License

### Validation of the IANA IPP Registrations Database

1 contributor, large-size (350 hours), Level of difficulty: Intermediate

IANA maintains the IPP protocol registrations database. This database contains formal definitions of all standard IPP attributes, including their groupings, names, syntax, and standard values for enumerations and keywords.

The database is available in a machine-readable format (a large XML file) and can be downloaded from the IANA website:

<https://www.iana.org/assignments/ipp-registrations/ipp-registrations.xml>

The go-mfp project uses this database as its source of knowledge about IPP attributes.

The database is very comprehensive (containing over 1,600 attributes) and largely accurate.

However, it still contains some errors. For example:

1. Job Template/stitching/stitching-method(extension): Broken syntax.

> Currently: type2 keyword] (note the stray ']' character at the end)
> Correct: type2 keyword

2. System Status/system-config-changes: Broken syntax.

> Currently: integer:0:MAX
> Correct: integer(0:MAX)

3. Operation/client-patches: Unnecessary apostrophes in syntax.

> Currently: text(255) | 'no-value'
> Correct: text(255) | no-value

4. Document Status/imposition-template-actual: Missing parentheses in syntax.

> Currently: 1setOf type2 keyword | name
> Correct: 1setOf type2 (keyword | name)

5. Job Status/force-front-side-actual: Duplicated 1setOf keyword.

> Currently: 1setOf (1setOf integer(1:MAX))
> Correct: 1setOf integer(1:MAX)

Note 1: 1setOf cannot be nested.

Note 2: The same error exists in the PWG-5100.8.pdf standard document.

6. Job Template/job-accounting-sheets(deprecated): Missing member definitions.

7. Ambiguous collection references: Many attributes use syntax like <Any "cover-back" member attribute>. This is a reference to another collection where these attributes are defined. However, the reference to the "cover-back" collection is ambiguous because it is defined in both the Job Template and Document Template groups. This needs to be fixed, or disambiguation rules must be specified. The same applies to references to "cover-front", "finishings-col", etc.

8. Missing collection references: Sometimes, a reference to another collection is missing entirely, which makes a collection appear to have no members. Examples: Document Status/document-format-details(deprecated), Job Status/document-format-details-supplied.

9. Obsolete collections: Some obsolete collections are present (without members) in the registration database, but due to their obsolescence, their specifications cannot be located. Example: Document Template/pdl-init-file(obsolete).

10. Job Template/finishings-col(extension) shadows Job Template/finishings-col and contains no member attributes.

This list is not exhaustive and is provided only as an example. A more comprehensive list can be found here:

<https://github.com/OpenPrinting/go-mfp/blob/master/proto/ipp/iana/errata.xml>

The goal of this project is to develop a tool that validates the IANA IPP registration database for formal consistency and to collaborate with the IETF PWG group (e.g., M. Sweet) on reporting and fixing the identified issues.

The full validation of the database against relevant specification is the giant work and out of scope of this project. However, sometimes this is still required to look to the specification, so ability to read standards and specifications is required.

An ideal side product of this project would be a generic parser for the IANA IPP registration database, implemented as a reusable library.

Mentors: Till Kamppeter, organization lead OpenPrinting (till at linux dot com), TBD

Desired Knowledge: Programming in at least one of C or Go, reading standards and specifications.

Code License: BSD 2-Clause "Simplified" License

### ​Cloud-Native Packaging for CUPS and Printer​ ​Applications​
​
1 contributor, large-size (350 hours), Level of difficulty: Intermediate

**Summary​**

Package OpenPrinting’s CUPS and Printer Applications for use on​​ **cloud-native and immutable Linux systems​** ​using​​ **OCI container technology​**. Evaluate existing container-based packaging and refine it where necessary to​ ensure compliance with cloud-native requirements.​

**Details​**

Modern Linux systems are increasingly adopting​​ **immutable and cloud-native designs**​, where traditional​ ​system-level package installation is not possible. In such environments, system services and daemons such as​ ​**CUPS and Printer Applications​​** must be deployed using​​ **container-based​​ approaches​**.​

For immutable desktop systems, system components are part of the immutable OS image and additional services​ ​must be provided as **​​OCI containers**​. On cloud-native servers, CUPS is often not installed at all and must be​ deployed as a containerized service.​

Previous GSoC work has produced OCI/Docker containers for CUPS and OpenPrinting Printer Applications. It is​ ​currently unclear whether these containers fully meet​​ **cloud-native criteria**​, or whether changes are required to their​ ​build process, configuration, or runtime behavior.​

This project will evaluate the existing containers, determine whether they already qualify as cloud-native, and improve​ ​them where necessary. Printing workflows on immutable desktop systems will also be validated, including printing​ ​from sandboxed desktop applications via the XDG Desktop Portal.​

**Deliverables​**

  * Cloud-native OCI container images for CUPS​
  * Cloud-native OCI container images for OpenPrinting Printer Applications​
  * Evaluation of existing container build approaches and identification of required changes​
  * Optional use of alternative build systems (e.g. Rockcraft) where beneficial​
  * Deployment examples for container-based and orchestrated environments​
  * Documentation for users and administrators​
  * Final project report​

Mentors: Till Kamppeter, organization lead OpenPrinting (till at linux dot com), CNCF/cloud-native developers TBD

Desired knowledge: Experience with containers and cloud-native technologies​, familiarity with Linux system services and daemons​​, basic understanding of CUPS/IPP (or willingness to learn)​, shell scripting and Git​, optional Kubernetes or container orchestration experience​, knowledge of immutable Linux distributions​, ​experience with container build tools​

Code License: Apache 2.0

### Build a Full Print System Testing Pipeline

We currently have a printer simulator (still a work in progress, but already functional for many tests) and an image evaluation framework, both created as part of a GSoC 2025 project.

The missing piece is integrating them into a complete system.

The goal of this project is to build a tool capable of performing the following tasks:

1. Load a simulation model of the printer
2. Automatically create a CUPS print queue based on that model
3. Instantiate a simulator
4. Test printing in all modes supported by the printer (duplex/simplex, color/monochrome, various DPI settings, etc.)
5. Capture printed documents from the simulator
6 Use the image evaluation framework to verify that the resulting document matches expectations

The tool should be able to run tests in both single-test and batch modes to support automated regression testing.

An interesting aspect of this project is the choice of programming language for the main procedure.

The simulator itself is written in Go, and most of its functionality is available as Go libraries (packages), with some simple command-line utilities built on top of them—these mainly add a command-line interface. Therefore, creating and controlling an MFP simulator instance would likely be simpler if done directly in Go, using the same libraries, rather than by invoking external command-line tools.

However, the image evaluation framework is written in Python.

Fortunately, we already use an embedded Python interpreter, which means we can write a Go program that implements and controls the simulation directly while running image evaluation scripts within the embedded Python interpreter.

An alternative would be to write the main program in Python. In that case, we would need to design a method to instantiate and use the simulator from within the Python script.

Complexity: Medium to High
Programming Languages: Go, Python

### CI Testing programs for libpappl-retrofit and libppd

1 contributor full-size (350 hours), Level of difficulty: Intermediate

To protect a free software project worked on by several contributors against regressions caused by a committed change, one needs frequent, automated testing of the code, base, ideally triggered by every commit into the repository. This is called Continuous Integration (CI).

What is triggered on each commit is usually some static analysis of the code using common, specialized tools and also build and execution tests, usually doing `./configure; make; make test` on different system platforms.

This naturally requires test scripts/programs which are compiled and run by the `make test` step. For CUPS for example the daemon is started (on an unprivileged port so that it does not need root), queues created and listed, jobs sent, the logs checked whether everything went OK, ... For Ghostscript a large collection of input files (gathered from bug reports) is processed and converted into raster formats.

The contributor's task here is to write test programs for the OpenPrinting projects libppd and pappl-retrofit so that `make test` does something useful, being efficient to catch regressions. They should exercise important functionality of the software with different parameters and analyse logs and output files to check whether the program did the expected work.

Test programs are also needed for the so-called 'autopkgtest' tests which are added to Debian packages and executed whenever the package is uploaded to Debian or Ubuntu.

In addition, instruction files and shell scripts are needed to build the software on different platforms/environments, run tests, create GitHub Actions (for the automatic triggering on each commit ...).

This subject got discussed on the OpenPrinting micro-conference on Linux Plumbers 2022: ([Summary](https://openprinting.github.io/OpenPrinting-News-September-2022/#openprinting-micro-conference-on-the-linux-plumbers-2022), [Slides](https://lpc.events/event/16/contributions/1161/attachments/942/1851/lpc-printing-ci-2022.pdf), [Video](https://www.youtube.com/watch?v=c--Uki7cvGE))

Here you can see what we already have in terms of CI, and what is missing ...

Mentors: Till Kamppeter, organization lead OpenPrinting (till at linux dot com), Michael Sweet, author of CUPS and PAPPL (msweet at msweet dot org), TBD

Desired knowledge: C, Shell, PAPPL, CUPS, CI

Code License: Apache 2.0

### cups-filters: Create OCR filter to deliver scans as searchable PDFs

1 contributor medium-size (175 hrs), Level of difficulty: Intermediate

Scanning with IPP Scan gives the user the possibility to request the scanned image in PDF format. If the IPP Scan server is a Scanner Application, a filter function from cups-filters would convert the the raster image coming from the scanner into PDF.

Now such PDF files are simply raster images in a PDF frame, not high-level graphics with text and fonts, as PDFs produced by office applications are. Especially one cannot search text in a PDF coming from a scanning process.

Ghostscript has a new "pdfocr8" device with which Ghostscript takes raster graphics PDFs (or PostScript files) as input, applies OCR (Optical Character Recognition) to the raster image, and creates a PDF which contains the raster image to visually show the scan but adds data about the contained text and where it is located, so that you can find text with the search facility of a PDF viewer.

Here the contributor's task is to write a filter function (or extend the `cfFilterGhostscript()` filter function) to make the "pdfocr8" output device of Ghostscript being used so that a searchable PDF is obtained. 

Mentors: Till Kamppeter, organization lead OpenPrinting (till at linux dot com), Sahil Arora (sahilarora dot 535 at gmail dot com), Dheeraj Yadav (dhirajyadav135 at gmail dot com), TBD

Desired knowledge: C/C++, CUPS

Code License: Apache 2.0
