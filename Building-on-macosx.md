The process of building on mac is the same as on linux the only
differences are the way we configure wxWidgets build, as the applications
needed. We have tested with the php version available on mac ports.

### Requirements
    
1. [Xcode (for a working compiling environment)](https://developer.apple.com/technologies/tools/)
    
2. [Mac Ports (for PHP development environment and binaries)](http://www.macports.org/)

### Install PHP from Mac Ports

This process could take a long time since mac ports application
downloads php sources and dependency sources and compiles.

    sudo port install php5

### Get wxWidgets sources and build

    svn checkout http://svn.wxwidgets.org/svn/wx/wxWidgets/tags/WX_2_9_4 wxWidgets
    cd wxWidgets
    mkdir mybuild
    cd mybuild
    ../configure -with-osx_cocoa --disable-compat24 --with-macosx-version-min=10.6 --with-macosx-sdk=/Developer/SDKs/MacOSX10.6.sdk --prefix=/opt/wxWidgets CFLAGS="-arch x86_64" CXXFLAGS="-arch x86_64" CPPFLAGS="-arch x86_64" LDFLAGS="-arch x86_64" OBJCFLAGS="-arch x86_64" OBJCXXFLAGS="-arch x86_64"

*Note: if non 64 bit architecture just remove the x86_64 flags from the configure command*

    make
    sudo make install

### Compile wxPHP as usual

    cd wxphp
    phpize
    ./configure --with-wxwidgets=/opt/wxWidgets
    make
    sudo make install