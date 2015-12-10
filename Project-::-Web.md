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

* Multi-module source code repository: [github:projects/hpan-hml/hml-web-mngr-public][hml-gh-mngr]
* Content is developed in [github:projects/hpan-hml/hml-web-mngr-public][hml-gh-mngr] (i.e. `hml-mngr`)
* Content is published in [github:projects/hpan-hml/hpan-hml.github.io][hml-gh-site] (i.e. `hml-site`)
* Procedures that can be automated with Apache Ant:
    * _Publish_ files from `-mngr` to `-site` repository
    * _Update submodule_ for `-site` repository, within `-mngr` repository
    * _Publish_ files from _other HML source code repository_ (e.g. [github:projects/hpan-hml/hml-topics][hml-topics]) to `-site` repository, with or without intermediary `-mngr` repository



[hml-gh-web]: http://hpan-hml.github.io/
[hml-gh-site]: https://github.com/hpan-hml/hpan-hml.github.io
[hml-gh-mngr]: https://github.com/hpan-hml/hml-web-mngr-public
[hml-topics]: https://github.com/hpan-hml/hml-topics
[hml-grp]: https://github.com/hpan-hml/
