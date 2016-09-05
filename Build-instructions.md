# Requirements
- Windows 7 (these instructions were tested on Win7 64 bits - but might work on posterior versions. Won't work on WinXP because VS2012 cannot be installed there)
- StarCraft patched to 1.16.1
- BWAPI 3.7.4 (instalation instructions below)
- Visual C++2008 with SP 1 (dowload link: http://download.microsoft.com/download/E/8/E/E8EEB394-7F42-4963-A2D8-29559B738298/VS2008ExpressWithSP1ENUX1504728.iso)
- Visual C++2010 (download link: http://download.microsoft.com/download/1/D/9/1D9A6C0E-FC89-43EE-9658-B9F0E3A76983/vc_web.exe)
- Visual Studio 2012 (download link: https://www.microsoft.com/en-us/download/details.aspx?id=34673)
- Boost 1.60.0 (installation instructions below)

# Instructions
## BWAPI 
- Get `BWAPI.3.7.4.7z` file from: https://github.com/bwapi/bwapi/releases/tag/v3.7.4.
- (if you don't have 7zip to unpack .7z files, grab it here: http://www.7-zip.org/)
- Extract the contents of `BWAPI.3.7.4.7z` to `c:\software\BWAPI3.7.4`. Note that you cannot have empty spaces on path.
- Open a console with admin privileges, go to `c:\software\BWAPI3.7.4` and type `install.exe`. The setup will ask you for the location of Starcraft.exe and copy appropriated files there.
- If you get no errors, your BWAPI setup is finished and you can skip the remainder of this section
- If you get errors, you'll have to go the python way:
- Install a python distribution (I recommend Enthought Canopy: https://store.enthought.com/downloads/ because it already comes with easy_install)
- Open a console with admin privileges and type `easy_install winshell`
- Go to `c:\software\BWAPI3.7.4` and type `python install.py`. The setup will ask you for the location of Starcraft.exe and copy appropriated files there.

## Boost
- Download `boost_1_60_0-msvc-9.0-32.exe` from https://sourceforge.net/projects/boost/files/boost-binaries/1.60.0/boost_1_60_0-msvc-9.0-32.exe/download. This link goes directly to 32 bit, VC++2008 compatible version of Boost and should work. If, for some reason, you need another version, look into: https://sourceforge.net/projects/boost/files/boost-binaries/1.60.0/


