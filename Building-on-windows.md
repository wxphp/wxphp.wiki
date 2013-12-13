## Building on Windows

### Requirements
	
* Windows SDK 6.1
* Visual C++ 2010 Express Edition
* wxWidgets 2.9.4
* PHP5 Sources
* wxPHP source code
* Read the README_MSW
	
### Install Windows SDK 6.1 and Visual C++ 2008 Express Edition

1. Windows SDK 6.1 download links:

        [Web Setup](http://www.microsoft.com/download/en/details.aspx?displaylang=en&id=11310)			
    or
    [DVD ISO](http://www.microsoft.com/downloads/details.aspx?FamilyId=F26B1AA4-741A-433A-9BE5-FA919850BDBF&displaylang=en)
		
2. Visual Studio download link:
	
  [2008 Express Edition](http://www.microsoft.com/visualstudio/en-us/products/2008-editions/express)
	
### Download and install wxWidgets 2.9.4

1. Checkout svn sources:
	
        svn checkout http://svn.wxwidgets.org/svn/wx/wxWidgets/tags/WX_2_9_4 wxWidgets
	
2. Open Windows SDK 6.1 CMD Shell:
		
        setenv /release /x86 /xp
        cd wxWidgets_Installation_Path
        cd build\msw
        nmake -f makefile.vc BUILD=release

### Download and Install PHP sources

*NOTE: Compilation has been tested against PHP 5.3 and 5.4 it should 
work with any 5.3.x - 5.4.x version of php*

1. Download PHP 5:
	
  To check available versions for download:
		
   [http://windows.php.net/download/](http://windows.php.net/download/)
			
  Direct download link for 5.3.17:
		
   [http://windows.php.net/downloads/releases/php-5.3.17-src.zip](http://windows.php.net/downloads/releases/php-5.3.17-src.zip)
			
2. Create the directory:
		
        c:\php-sdk
	
3. Download PHP 5 binary tools:
		
  [http://windows.php.net/downloads/php-sdk/](http://windows.php.net/downloads/php-sdk/)
	
4. Extract the binary tools inside the directory c:\php-sdk leaving you with:
	
        c:\php-sdk\bin
        c:\php-sdk\script
		
5. Open the Windows SDK 6.1 CMD Shell and do the following:
		
        setenv /release /x86 /xp
        cd c:\php-sdk\
        bin\phpsdk_setvars.bat
        bin\phpsdk_buildtree.bat php53dev
		
6. Extract the php source files and place them on:
	
  c:\php-sdk\php53dev\vc9\x86\php5.3.x
		
7. Then compile the sources to see if everything is working:
	
        cd c:\php-sdk\php53dev\vc9\x86\php5.3.x
        buildconf
        configure --disable-all --disable-zts --enable-cli
        nmake

### Compile wxPHP

1. Get wxPHP sources:
		
        git clone git@github.com:wxphp/wxphp.git wxphp
	
2. Put the source code in the ext folder of your php build folder:
	
  c:\php-sdk\php53dev\vc9\x86\php5.3.x\ext\wxphp
		
*Note: Make sure to read the README_MSW for some compilation and linking fixes*
		
3. Open the Windows SDK 6.1 CMD Shell and do the following:
	
        setenv /release /x86 /xp
        cd c:\php-sdk\
        bin\phpsdk_setvars.bat
        cd c:\php-sdk\php53dev\vc9\x86\php5.3.x
        buildconf
        configure --disable-all --disable-zts --enable-cli --with-wxwidgets=C:\wxWidgets_installation_path
        nmake
		
Copy the resulting php_wxwidgets.dll file on the Release directory 
to the php extensions directory of your current PHP 5 VC9 X86 Non 
Thread Safety setup.

If you want the wxWidget extension to be automatically loaded, 
add the following lines to the end of your php.ini:
	
        [PHP_WXWIDGETS]
        extension=php_wxwidgets.dll