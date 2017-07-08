**WARNING: 32-Bit support is deprecated!**
# Linux Installation:
(HAS ONLY BEEN TESTED ON UBUNTU)  
There are no guarantees of this method to be working on other distros or even MacOS.  
if it does work, Do tell us. ;)  
Access your VPS via SSH (or Open a Terminal window), and Paste these commands in:
```
mkdir LeverylServer
cd LeverylServer
wget --no-check-certificate https://raw.githubusercontent.com/LeverylTeam/Leveryl-LinuxIntallScript/master/install.sh
chmod +x install.sh
./install.sh
chmod +x start.sh
./start.sh
```
And it's that Easy. ;)

# Windows Installation
1. Click [Here](https://github.com/LeverylTeam/Leveryl/archive/master.zip) to download the Leveryl Source folder.
2. Extract it to anywhere you want (e.g. Desktop\LeverylServer\).
2. Click [Here](https://bintray.com/artifact/download/pocketmine/PocketMine/PHP_7.0.3_x64_Windows.tar.gz) to download the x64 PHP Binaries.
4. Extract the "bin" folder inside into your "LeverylServer" folder.
5. Install Visual C++ Redistributable 2015 (If you haven't already) by clicking [here](https://www.microsoft.com/en-us/download/details.aspx?id=48145) and running the installer.
6. Run start.cmd and Enjoy! ;)