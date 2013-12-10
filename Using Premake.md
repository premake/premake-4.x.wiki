*(This page is a work in progress; the [official documentation is here][1]).*

The simplest Premake command is:

    premake4 [action]

Premake defines the following list of actions out of the box; projects may also add their own custom actions.


| Action     | Description                                                         |
|------------|---------------------------------------------------------------------|
| vs2013     | Generate Visual Studio 2013 project files (coming in Premake 4.4)   |
| vs2012     | Generate Visual Studio 2012 project files (coming in Premake 4.4)   |
| vs2010     | Generate Visual Studio 2010 project files                           |
| vs2008     | Generate Visual Studio 2008 project files                           |
| vs2005     | Generate Visual Studio 2005 project files                           |
| vs2003     | Generate Visual Studio 2003 project files                           |
| vs2002     | Generate Visual Studio 2002 project files                           |
| gmake      | Generate GNU Makefiles (including [Cygwin][2] and [MinGW][3])       |
| xcode3     | Generate Apple Xcode 3 project files                                |
| codeblocks | Generate [Code::Blocks][4] project files                            |
| codelite   | Generate [CodeLite][5] project files                                |

You can see a complete list of the actions and other options supported by a project with the command:

    premake4 --help


[1]: http://industriousone.com/premake-quick-start
[2]: http://www.cygwin.com/
[3]: http://www.mingw.org/
[4]: http://www.codeblocks.org/
[5]: http://codelite.org/