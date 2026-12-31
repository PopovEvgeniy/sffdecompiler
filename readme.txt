                              SFF DECOMPILER

                 Mugen image extractor by Popov Evgeniy Alekseyevich

            Some code taken from Sffextract by Osuna Richert Christophe

                             Version 2.2.5

The program description.

This program lets you extract the images from games that are built on the MUGEN game engine.
This program takes a target file name as the command-line argument. 

Exit codes.

0: The operation was successfully completed.
1: The input file name is empty.
2: The output file name is empty.
3: Can't open the input file.
4: Can't create the output file.
5: Can't close the output file correctly.
6: Can't read data!
7: Can't write data!
8: Can't get the current position.
9: Can't jump to the target offset.
10: Can't allocate memory.
11: The invalid format.
12: Can't get the file size!
13: Can't rewind the file!
14: The file is too big.
15: The command-line arguments are invalid!

License.

This program is distributed under the GNU GENERAL PUBLIC LICENSE (version 2 or later) terms.

The supported operating system list.

This program can be built under one of the following operating systems:

Unix-like system.
Haiku.
Microsoft Windows 2000 or higher.

The source code.

The code was compiled under Open Watcom.
But you can compile it under any modern C compiler.
The source code can be compiled for a wide range of operating systems, but you need to create a makefile or a build script by yourself.
I provide only two things: the binary file for Windows and the makefile for Linux.

Install and uninstall under Linux.

Follow these steps:

1. Extract the content of the source code archive.
2. Open a terminal and go to the source code directory.
3.
Run as root to install: make install
Run as root to uninstall: make uninstall

Version history.

1.0: The initial version.
1.0.1-1.5.9: The old builds.
1.6-1.6.8: The small changes.
1.6.9: The source code has been improved. Linux support has been added.
1.6.9.0.1: The documentation has been updated.
1.7-1.7.6: The small changes.
1.7.6.1: The makefile has been updated.
1.7.7-1.8: The small changes.
1.8.1: The small bug has been fixed.
1.8.2-1.8.8: The small changes.
1.8.8.1-1.8.8.2: The makefile has been updated.
1.8.9-1.9.6: The small changes.
1.9.7: Visual C++ support has been improved.
1.9.7.1: The documentation has been updated.
1.9.8: The small changes.
1.9.8.1-1.9.8.3: The documentation has been updated.
1.9.9: The source code was recompiled under Tiny C Compiler.
2.0: The extraction process has been improved.
2.0.0.1: The makefile has been updated.
2.0.1-2.0.3: The small changes.
2.0.3.1: The documentation has been updated.
2.0.4: The small changes.
2.0.4.1: The documentation has been updated.
2.0.5: The extraction process has been improved.
2.0.6-2.1.1: The small changes.
2.1.2: The file processing has been improved.
2.1.3: The small changes.
2.1.4-2.1.5: The small bug has been fixed.
2.1.6-2.1.7: The small changes.
2.1.8-2.1.9: The file processing has been improved.
2.2-2.2.1: The small changes.
2.2.2: The file processing has been improved.
2.2.2.1: The documentation has been updated.
2.2.3: The file processing has been improved.
2.2.4: The small changes.
2.2.5: The path processing has been improved.