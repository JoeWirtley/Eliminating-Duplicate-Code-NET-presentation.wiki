[AtomiQ](http://bit.ly/EDC-AtomiQ) is a free tool available to detect duplicate code.  It is free, easy to use, and very interactive.  Of the tools I have looked at, AtomiQ is my favorite and definitely the first one I would try out.

The following image is an example of the wheel view from AtomiQ:

[[/tools/images/AtomiQ%20Wheel.png]]

This displays duplicate code as connections between two files (or the same file).  The width of the connection is proportional to the number of duplicated lines of code.  You can click on any individual line to see more details about the duplication, including looking at ths files themselves.

AtomiQ also has a command line version that can be integrated with you automated build process.  The output of the command line service is an HTML file.  You can pass parameters to the command line app to set constraints on the largest block of duplicate code, number of blocks of duplicate code, and the total number of lines of duplicate code.  If you set these constraints and they fail, the console app will return a non-zero return code which can be detected to fail the build.