## Info:
This is how I build `mysqlclient.lib` on `Windows 8.1` with `Microsoft Visual Studio 14.0 2015 Community Edition` in order to build `mysqlclient-python`, as the latested MySQL Connector/C 6.1.6 doesn't support VS14 at this time.

I used this `mysqlclient.lib` file to build `mysqlclient-python` under Python 3.5.2 successfully, but I have not fully test this compiled python module `mysqlclient-python` yet. Please test it and leave the comments. Thank you.

## Prerequisites:
1. Install [Microsoft Visual Studio 2015 Community](https://www.visualstudio.com/downloads/) (VS14)
1. Install [cmake](https://cmake.org/)
1. Install [bison](http://gnuwin32.sourceforge.net/packages/bison.htm) with m4.exe(included in bison). 
   * NOTE: Do not install this into your default path with spaces (e.g. under C:\Program Files\GnuWin32), the build will break due to [this bison bug](http://sourceforge.net/tracker/index.php?func=detail&aid=2788969&group_id=23617&atid=379173). Instead, install into  C:\GnuWin32 instead.
   * Add C:\GnuWin32\bin to your system PATH after installation.
1. [Strawberry perl](http://strawberryperl.com/)

### This is my software version infos
   * Windows 8.1 Pro x64
   * Microsoft Visual Studio 2015 Community
   * cmake 3.7.0-rc3 (64bit)
   * bison 2.4.1
   * Strawberry Perl 5.24.0.1 (64bit)

## Build Instructions:
1. Download MySQL 5.5.53 [Source Code](http://dev.mysql.com/downloads/file/?id=465789). 
   * The source code of `mysqlclient.lib ` is included in it.
   * MySQL 5.6 or 5.7 can not easily work for this building. I will fix it later.
1. Build:

## x86
  
cd mysql-5.5.53
```
> mkdir bld
> cd bld
> cmake ..
> devenv.com MySQL.sln /build Release /project mysqlclient /projectconfig Release
```
Then you can get 32bit `mysqlclient.lib` at `bld\libmysql\Release`.

## x64
```
> mkdir bld_x64
> cd bld_x64
> cmake .. -G "Visual Studio 14 2015 Win64"
> devenv.com MySQL.sln /build Release /project mysqlclient /projectconfig Release
```
Then you can get 64bit `mysqlclient.lib` at `bld\libmysql\Release`.

