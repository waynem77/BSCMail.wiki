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

The code has JUnit4 tests associated with it.  You may compile and run the tests with the command

    ant test

# Copyright and licensing

BSCMail is licensed under the (GNU General Public License version 3)[https://www.gnu.org/licenses/gpl-3.0.en.html].

If you contribute to this project, please add your name to the file AUTHORS.  You are working on version 3.  If you are a Vecna employee contributing during work time, please add "on behalf of Vecna" after your name.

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

