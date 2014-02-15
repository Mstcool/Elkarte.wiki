ElkArte uses the release system provided by github.

Few days before the release [start a draft](https://github.com/elkarte/Elkarte/releases/new) of the release announcement.<br />
In order to have a formatted result in the news section of the admin panel, remember to use html in the text of the release announcement.<br />
Each release has at least two attachments: a zip and a tar.gz version of the install package.

Packages creation check list:
 * Do a fresh clone of the repository
 * From the install directory, move the following files to the base directory:
   * Settings.php
   * Settings_bak.php
   * install.php
   * install_1-0_mysql.sql
   * install_1-0_postgresql.sql
 * remove the following files and directories:
   * .git
   * .gitattributes
   * .gitignore
   * .scrutinizer.yml
   * .travis.yml
   * CONTRIBUTING.md
   * DCO.txt
   * README.md
   * docs
   * install
   * tests
 * create a package with the remaining files