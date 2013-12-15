### Install C/C++ compilers and autoconf tools
	
Ubuntu and Debian based distros:
		
    sudo apt-get install build-essential

### Compile wxWidgets library and development packages

wxWebView, a web browser like control, was enabled on the wrapper, in 
order to compile wxWidgets with wxWebView support you will need to have
libwebkitgtk development files and library. On ubuntu and debian based 
distros this could be done with:
	
    sudo apt-get install libwebkitgtk-dev

Also wxMediaCtrl is binded so you need to install gconf and gstreamer 
development files on linux platforms:

    sudo apt-get install libgconf2-dev libgstreamer0.10-dev

Download wxWidgets tar file and uncompress it on your directory of 
choice or svn checkout with:

*NOTE: Remember to use tar.bz2 when downloading sources, using the zip 
file results on compilation errors under linux, since file line endings 
are formatted for windows.
	
    svn checkout http://svn.wxwidgets.org/svn/wx/wxWidgets/tags/WX_2_9_4 wxWidgets

*NOTE: Currently we have tested with wxWidgets 3.0.0 version.*
	
On the console change to the wxWidgets directory and:
	
    ./configure --prefix=/opt/wxWidgets
    make
    sudo make install
	
### Install php5 development packages 

Ubuntu and Debian based distros:
		
    apt-get install php5-dev
	
### Configure and build the extension
	
    cd wxphp
    phpize
    ./configure --with-wxwidgets=/opt/wxWidgets
    make
	
### Installing the extension
	
After make a file named wxwidgets.so will be generated on the modules
directory. You can reduce the file size by stripping debugging symbols
by using the strip utility:
	
    strip modules/wxwidgets.so
		
Then you can copy the resulting wxwidgets.so file on the modules 
directory to the php extensions directory. PHP extensions directory 
is usually found on /usr/lib/php5/ On Ubuntu 10.04 - 12.04 this 
directory is /usr/lib/php5/20090626/

To automate the installation process just use:

    sudo make install
	
If you want the wxWidget extension to be automatically loaded, add the
following lines to your php.ini:
	
    ; load php wxwidgets module
    extension=wxwidgets.so
		
If not, then enable dynamic loading on your php.ini usually on:
		
    /etc/php5/cli/php.ini
		
modify enable_dl = off to enable_dl = on


## Creating a DEB Package

First ensure you are able to build with the linux building instructions.
Then in order to create a debian package you would need to first
compile wxWidgets with configure as:
	
    ./configure --prefix=/opt/wxwidgets-php --enable-monolithic
    make 
    make install
		
After that, copy /opt/wxwidgets-php into the debian directory on the 
wxphp source tree, and at the wxphp source tree root execute:

    dpkg-buildpackage
		
That should take care of building and creating a deb package. We aren't
using upstream wxWidgets packages since they are sometimes compiled 
with less features and there aren't 2.9.4 packages of wxWidgets available
on ubuntu or debian repositories.