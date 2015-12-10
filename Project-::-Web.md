# Project Synopsis: Hardpan Media Library - Web Presence

## Hardpan Media Library [GitHub Group]

**See also:** _[Hardpan Media Library - Source Code][hml-grp]_ ([github:groups/hpan-hml][hml-grp])

## Hardpan Media Library @ GitHub [Site]

The *[Hardpan Media Library @ GitHub][hml-gh-web]* web site is developed from a _baseline working set_ comprised of two distinct _source code repositories_.

* _[Hardpan Media Library - Web Presence - GitHub Project Group Hosting][hml-gh-site]_ ([github:projects/hpan-hml/hpan-hml.github.io][hml-gh-site])
* _[Web Presence Management for Hardpan Media Library - GitHub Public Site][hml-gh-mngr]_ ([github:projects/hpan-hml/hml-web-mngr-public][hml-gh-mngr])

Furthermore, the following _source code repositories_ publish content to the *[Hardpan Media Library @ GitHub][hml-gh-web]* web site

* _[Topic Repository for the Hardpan Media Library][hml-topics]_ ([github:projects/hpan-hml/hml-topics][hml-topics])

# Notes - Hardpan Media Library - Web Presence

## How To: Building the HML@GH Group Web Site with Ant

* **Source Structure - HML@GH - Overview**
    * Multi-module source code repository: [github:projects/hpan-hml/hml-web-mngr-public][hml-gh-mngr]
    * Content is developed in [github:projects/hpan-hml/hml-web-mngr-public][hml-gh-mngr] (i.e. `hml-mngr`)
    * Content is published in [github:projects/hpan-hml/hpan-hml.github.io][hml-gh-site] (i.e. `hml-site`)
* **Procedures Manually Actuated**
    * Customizing _[HTML5 UP!](http://html5up.net/) theme for application within primary project group web site
    * Developing content at project group _topics repository_ wiki, i.e. _[hml-topics wiki][hml-topics.wiki]_
* **Procedures that can be automated with Ant**
    * _Publish_ files from `-mngr` to `-site` repository
    * _Update submodule_ for `-site` repository, within `-mngr` repository
    * _Publish_ files from _other HML source code repository_ (e.g. [github:projects/hpan-hml/hml-topics][hml-topics]) to `-site` repository, with or without intermediary `-mngr` repository
* **Considerations for Re-Use of Ant Build Automation Tools**
    * Considerations - Content Distribution
        * **_Static web site contents_** can be published to web servers - as well as _server-side software programs_ -- via compressed archive files, with or without additional features such as available of a Java `JAR` (PkZip) archive format or the [FreeBSD](./FreeBD) `pkgng` package archive format -- juxtaposed to the _publish by `git-push`_ methodology utilized in _[GitHub Pages][gh-pages]_ web sites
        * **_Content Distribution Services_** can be automated onto distinct _Web APIs_, furthermore -- such as available in a REST API for WordPress web logs, or as available with the Evernote web API, or as avaialble with the Modeshpe JCR implementation. With these respective content management system (CMS) services, _content distribution services_ may be provided as not only _**publish** content_ to the respective _third party service_ but moreover as to _**consume** content_ from the respective _third party service_
* **Considerations - Modular Redistribution of Build Tools**
    * Goal: Platform-agnostic ports structure, referring to the _FreeBSD ports_ reference model
    * Goal: Distribution of modular build system components as CORBA components, to be installed and activated  using [Cadena](http://cadena.projects.cis.ksu.edu/) (language-agnostic components, juxtaposed to OSGi _bundles_)
    * Goal: Develop _Thesis Concept_, **Automation for Component Dependency Management, Component Package Compilation, and Component Package Distribution**, contexts: Maven and Ant as integrated _build automation tools_; Maven as a _dependency management_ tool, realized in Java; logical model for software _ports_ components, referring to the _FreeBSD ports_ reference model; extension onto ASDF (Common Lisp); extension onto site-local issue tracking systems; application of TI Labs JADE (FIPA Agents architecture); integration onto RDF (Granite MIS); extension for automation of profiling-mode software distribution and automated activation of profiling tools, cf. Eclipse TPTP ([TPTP projects][tptp.p], [TPTP source code][tptp.src]), Eclipse LTP ([LTP projects][ltp.p], [LTP source code][ltp.src]), [Crochet][crochet.src] (Kernel, OS Build automation - FreeBSD as an embedded computing OS - cf. also OS image distribution, image files and PXE/Netboot services), BSD DTrace ([DTrace on FreeBSD][dtrace.freebsd] - cf. also FTDI, JTAG debugging channels for installatiopns of FreeBSD onto embedded digital microcircuit boards, OpenSPARC microcontroller design and licensing)

[hml-gh-web]: http://hpan-hml.github.io/
[hml-gh-site]: https://github.com/hpan-hml/hpan-hml.github.io
[hml-gh-mngr]: https://github.com/hpan-hml/hml-web-mngr-public
[hml-topics]: https://github.com/hpan-hml/hml-topics
[hml-grp]: https://github.com/hpan-hml/
[gh-pages]: https://pages.github.com/
[html-topics.wiki]: https://github.com/hpan-hml/hml-topics/wiki/
[tptp.p]: http://wiki.eclipse.org/index.php/TPTP
[tptp.src]: http://git.eclipse.org/c/tptp/org.eclipse.tptp.platform.git/tree/
[ltp.p]: http://wiki.eclipse.org/Linux_Tools_Project/User_Guides
[ltp.src]: http://git.eclipse.org/c/linuxtools/org.eclipse.linuxtools.eclipse-build.git/tree/
[crochet.src]: https://github.com/freebsd/crochet
[dtrace.freebsd]: https://wiki.freebsd.org/DTrace