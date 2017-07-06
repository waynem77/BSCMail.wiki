# How do I get the code?

The code is located at https://github.com/waynem77/BSCMail .  You can download the code as a zip or clone the git repository.  You will need a Github account to properly push the code.

# How do I build the code?

## Netbeans
The code was originally built with [Netbeans](https://netbeans.org/).  If you have Netbeans on your system, you may ue it to develop and build.

## Ant
Alternately, you can use [Apache Ant](http://ant.apache.org/) to build the code.

Build the code with the command

    ant jar

and then run it with the command

    java -jar dist/BSCMail3.jar

The code has javadoc associated with it.  You can compile the javadoc with the command

    ant javadoc

and view it by loading the file `dist/javadoc/index.html` in your web browser.

The code has [JUnit4](http://junit.org/junit4/) tests associated with it.  You may compile and run the tests with the command

    ant test

## Obtaining software

Netbeans can be downloaded for different platforms at https://netbeans.org/downloads/.

Ant can be downloaded for different platforms at http://ant.apache.org/bindownload.cgi.  Users of Ubuntu Linux can install Ant with the command `sudo apt-get install ant`.

JUnit4 can be downloaded for different platforms at https://github.com/junit-team/junit4/wiki/Download-and-Install.  Users of Ubuntu Linux can install JUnit4 with the command `sudo apt-get install junit4`.

Users of Windows can use [Cygwin](https://www.cygwin.com/) for development, which can automatically install Java, Ant, and JUnit4.  Cygwin can be downloaded for Windows systems at https://cygwin.com/install.html.

# What version of Java should I use?

BSCMail is currently written in Java 7.  A future version will be written in Java 8.

BSCMail's primary (only) customer uses it on a Windows 8 machine.  Unfortunately, Swing rendering on Java 8 is sometimes buggy.  (See https://stackoverflow.com/questions/22737535/swing-rendering-appears-broken-in-jdk-1-8-correct-in-jdk-1-7 for a good description.)  However, a workaround has been discovered: running the application with the jvm argument -Dsun.java2d.d3d=false appears to fix the problem.  Thus, conversion of BSCMail to Java 8 may proceed.

# Copyright and licensing

BSCMail is licensed under the (GNU General Public License version 3)[https://www.gnu.org/licenses/gpl-3.0.en.html].

If you contribute to this project, please add your name to the file AUTHORS.  If you are a working on behalf of an organization that contributes to open-source software as community service, please add "on behalf of (organization name)" after your name.

Please add the following copyright and licensing notice to the top of any new files.

    /*
     * Copyright © 2017 its authors.  See the file "AUTHORS" for details.
     *
     * This file is part of BSCMail.
     *
     * BSCMail is free software: you can redistribute it and/or modify
     * it under the terms of the GNU General Public License as published by
     * the Free Software Foundation, either version 3 of the License, or
     * (at your option) any later version.
     *
     * BSCMail is distributed in the hope that it will be useful,
     * but WITHOUT ANY WARRANTY; without even the implied warranty of
     * MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
     * GNU General Public License for more details.
     *
     * You should have received a copy of the GNU General Public License
     * along with BSCMail.  If not, see <http://www.gnu.org/licenses/>.
     */
