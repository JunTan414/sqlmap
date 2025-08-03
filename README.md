# sqlmap ![](https://i.imgur.com/fe85aVR.png)

[![.github/workflows/tests.yml](https://github.com/sqlmapproject/sqlmap/actions/workflows/tests.yml/badge.svg)](https://github.com/sqlmapproject/sqlmap/actions/workflows/tests.yml) [![Python 2.6|2.7|3.x](https://img.shields.io/badge/python-2.6|2.7|3.x-yellow.svg)](https://www.python.org/) [![License](https://img.shields.io/badge/license-GPLv2-red.svg)](https://raw.githubusercontent.com/sqlmapproject/sqlmap/master/LICENSE) [![x](https://img.shields.io/badge/x-@sqlmap-blue.svg)](https://x.com/sqlmap)

sqlmap is an open source penetration(渗透) testing tool that automates the process of detecting and exploiting SQL injection flaws and taking over of database servers. It comes with a powerful detection engine, many niche(小众) features for the ultimate penetration tester, and a broad range of switches including database fingerprinting, over data fetching from the database, accessing the underlying file system, and executing commands on the operating system via out-of-band connections.

Installation
----

You can download the latest <u>tarball</u> by clicking [here](https://github.com/sqlmapproject/sqlmap/tarball/master) or latest <u>zipball</u> by clicking [here](https://github.com/sqlmapproject/sqlmap/zipball/master).

Preferably, you can download sqlmap by cloning the [Git](https://github.com/sqlmapproject/sqlmap) repository:

    git clone --depth 1 https://github.com/sqlmapproject/sqlmap.git sqlmap-dev

国内一般这样联网github远程拉取都会有点问题哈（网络中断）：![1754186205730](D:\Code\Attack\sqlmap-project\README.assets\1754186205730.png)

sqlmap works out of the box with [Python](https://www.python.org/download/) version **2.6**, **2.7** and **3.x** on any platform.

最好是3.6以上版本，是从1.4版本正式支持3.x但存在较多的兼容性问题，直到1.7以上

Usage
----

To get a list of basic options and switches use:

    python sqlmap.py -h

To get a list of all options and switches use:

    python sqlmap.py -hh

以上命令的图景如下![1754186358656](D:\Code\Attack\sqlmap-project\README.assets\1754186358656.png)To get an overview of sqlmap capabilities, a list of supported features, and a description of all options and switches, along with examples, you are advised to consult the [user's manual](https://github.com/sqlmapproject/sqlmap/wiki/Usage).——其实就是hh的回显，一摸一样

You can find a sample run [here](https://asciinema.org/a/46601).
这个sample展示的是一个标准的sqlmap渗透测试的流程，也是sql注入的标准测试流程：

1. 找到可以注入的url网址，通过这个url爆破数据库密码：输出系统版本、编程语言版本、数据库版本（一般的手动sql注入是没有这一步的，或者说这一步是通过其他工具来收集，但收集不全）

2. 再爆破出数据库密码（参数修改为passwords）
3. 再爆破出dbs（参数修改为dbs）
4. 然后是具体的数据库（--tables  -D testdb）、具体的数据表的数据
5. 提权

Links
----

* Homepage: https://sqlmap.org
* https://github.com/sqlmapproject/sqlmap/zipball/master)
* Commits RSS feed: https://github.com/sqlmapproject/sqlmap/commits/master.atom
* Issue tracker: https://github.com/sqlmapproject/sqlmap/issues
* User's manual: https://github.com/sqlmapproject/sqlmap/wiki
* Frequently Asked Questions (FAQ): https://github.com/sqlmapproject/sqlmap/wiki/FAQ
* X: [@sqlmap](https://x.com/sqlmap)
* Demos: [https://www.youtube.com/user/inquisb/videos](https://www.youtube.com/user/inquisb/videos)
* Screenshots: https://github.com/sqlmapproject/sqlmap/wiki/Screenshots
