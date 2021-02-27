# WINE - Windows Intergration Not Emulation
* [Wine HQ https://www.winehq.org/](https://www.winehq.org/)
* [Wine Users Guild https://wiki.winehq.org/Wine_User%27s_Guide](https://wiki.winehq.org/Wine_User%27s_Guide)
* [Mono https://wiki.winehq.org/Mono](https://wiki.winehq.org/Mono)
* [Arch Linux Manjaro https://wiki.archlinux.org/index.php/Wine](https://wiki.archlinux.org/index.php/Wine)
* wine start 'C:\Games\Tron\tron.exe' or wine start /unix ~/installers/TronSetup.exe
* wine msiexec /i whatever.msi or wine start whatever.msi
* wine uninstaller
* WINEDEBUG=warn+heap wine program_name or WINEDEBUG=heap wine program_name or WINEDEBUG=+all,-relay wine program_name
* WINEARCH win32 or win64
* WINEPREFIX default ~/.wine

I will try to fully explain how to use Wine and Mono on any Linux Distribution so you can run Windows 10 applications.

Note that any text you see with a line through it or strike out characters,
this is due to Markdown converting the tilde key ~ into a strick out character, 
it should only do this if you have two tilde keys in a row,
in this case, it sees one at the beginning and one in another part of the same line and treats it incorrectly.

To install a Wine or Windows 10 system in Linux you need to set two things, the Wine Architech called WINEARCH to win32 or win64,
and you need a Wine Prefix pointing to the folder where Wine is installed for that WINEARCH,
to keep it simple I will make 2 system folders called WINEPREFIX=~/win32 and WINEPREFIX=~/win64 and update the default ~/.wine.

There are Environment variables you can set, and others that must be set before running the session, so do not confuse them, the following is an Environment variable used by Wine:

export WINEARCH=win32; # could be win64

export WINEPREFIX=~/.wine; # could be win32 or win64 instead of .wine which is the default

You need to pass them in on one line so they are in the same session (a session is a terminal command space in which the command was launched) like the following examples:

WINEARCH=win32 WINEPREFIX=~/.wine winecfg

WINEARCH=win32 WINEPREFIX=~/.wine wine wineboot

WINEARCH=win32 WINEPREFIX=~/.wine winetricks -q;

or one line like this

WINEARCH=win32 WINEPREFIX=~/.wine winecfg && WINEARCH=win32 WINEPREFIX=~/.wine wine wineboot && WINEARCH=win32 WINEPREFIX=~/.wine winetricks -q;

There are a few commands you need to know like "wine", it can be used to call a function, it looks to see what type of verb is passed to it, 
for example, wineboot is a function that runs when called, and winetricks is a separate wine app that helps you deal with wine easier, 
winetricks has a -q for quiet mode, you will see a blue screen that may or may not have icons on it, 
if you watch the screen you will see prompts that will be automatically answered by the winetricks app when -q is present, 
without it, you will have the options to pick what you want,
but do not try to override the -q by clicking on the interface unless it is just hung for some reason and is waiting for input, 
this happens when winetricks does not know the sequence of events for this installer for this specific app it is installing, 
so give it time and do not rush it, it takes a long time to load Windows and Linux does not change the installation process much.

Normally you just click on an exe file in the File Explorer and Lanch it automatically with Wine, and it will create Desktop Icons and Menu items under Wine submenu.
You can delete Icons from the Desktop or edit them, same with Menu items, and you want to use "wine uninstaller" or "wine control" to manage Windows.

You have the option of using many different Windows Versions, but must have the right apps installed, for example, in this document I use Windows 10 since it is the latest,
so I only want to install "win10", whereas I would want to use "winxp" if I am working with XP, I will try to list the options in the Matrix at the end.

You will see some code that looks like this:

WINEARCH="${WINEARCH:-win32}" WINEPREFIX=${WINEPREFIX:-~/.wine} wine --version

WINEARCH="${WINEARCH:-win64}" WINEPREFIX=${WINEPREFIX:-~/.wine} wine --version

WINEARCH can be set to win32 or win64, if it is not set it will be set to win64,
and the same with WINEPREFIX, it can be ~/.wine, ~/win32, or ~/win64, but if not set will default to ~/.wine which is the default for Linux.
This convention is only for the sh script, at run-time the variables WINEARCH and WINEPREFIX are set by the commands and passed into the wine app.

One thing to remember about wine is that it makes a folder where ever your WINEPREFIX points to, so if it points to ~/.wine,
the tilde or ~ character is replaced but /home/user-name/.wine,
and if it does not know the WINEARCH it will first look for what is passed in, 
then what the Environment Variables are set to,
it will use the OS default mode which will be win64 on an x64 machine, if running this script on a 32-bit machine you will need to change the default to win32.

# Step 1 - OS Specific Installation of Wine and Mono
## Arch Linux Manjaro
### Removal only for a clean start
```bash
sudo pacman -R wine-staging playonlinux winetricks wine-gecko wine-mono wine-nine dxvk-bin q4wine wine-installer wine-libusb-git wine-mono-gecko-version-fix wineasio
```

### Installation


* if using gtk3 

```bash
sudo pacman --noconfirm --needed -S gtk3 lib32-gtk3 
```
* or gtk2
```bash
sudo pacman --noconfirm --needed -S gtk2 lib32-gtk2
```

```bash
sudo pacman --needed -S jack2
sudo pacman --noconfirm --needed -S base-devel mono mono-tools xterm wine-staging playonlinux winetricks wine-gecko wine-mono zenity unixodbc wine-nine
sudo pacman --noconfirm --needed -S pywinery bottles cabextract p7zip unrar unzip wget xosd cups samba dosbox ncurses giflib gnutls mpg123 openal v4l-utils opencl-icd-loader
sudo pacman --noconfirm --needed -S libldap libpulse alsa-plugins alsa-lib libjpeg-turbo libxcomposite libxinerama libxslt libva gst-plugins-base-libs vulkan-icd-loader
sudo pacman --noconfirm --needed -S lib32-mpg123 lib32-giflib lib32-libldap lib32-v4l-utils lib32-libjpeg-turbo lib32-libxcomposite lib32-gst-plugins-base lib32-gst-plugins-good 
sudo pacman --noconfirm --needed -S lib32-gnutls lib32-libcups lib32-libxrandr lib32-libxinerama lib32-alsa-lib lib32-alsa-plugins lib32-libpulse lib32-alsa-oss lib32-openal lib32-ncurses 
sudo pacman --noconfirm --needed -S lib32-opencl-icd-loader lib32-libxslt lib32-libva lib32-gst-plugins-base-libs lib32-vulkan-icd-loader
```

```bash
sudo pacman --noconfirm --needed -S libpng-apng lib32-libpng
* or
sudo pacman --noconfirm --needed -S libpng lib32-libpng
```
  
```bash
sudo winetricks --self-update

yay --noconfirm --needed -S q4wine dxvk-bin mono-basic wineasio wine-installer wine-browser-installer wine-libusb-git wine-mono-gecko-version-fix lib32-gst-plugins-ugly
```

1. You need to add your user to 'realtime' group to use wineasio.
2. You also need to register wineasio in your Wine prefix:
* For 32bit, run: 
```bash
regsvr32 wineasio.dll 
```
* For 64bit, run: 
```bash
wine64 regsvr32 wineasio.dll 
```

* In order to solve the ar-lib not found error, edit the prepare() section for lib32-libsrtp, "Edit Build" and only edit the one and save

```bash
yay --noconfirm --needed -S lib32-gst-plugins-bad
```

* Edit Build for libsrtp and change "autoreconf -fvi" to the two lines below
  
```bash
autoreconf -fvi || true
sed -i -e 's|install-sh ar-lib|install-sh|' configure
```

* then run these to wild card installs to make sure everything is installed
  
```bash
sudo pacman -S --noconfirm --needed "$(pacman -Qq | grep lib32-*)"
sudo pacman -S --noconfirm --needed "$(pactree -l wine-staging)"
```
### Linux Mint Ubuntu
```bash
sudo dpkg  --add-architecture i386
wget -qO- https://dl.winehq.org/wine-builds/Release.key | sudo apt-key add -
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv F987672F
sudo apt-add-repository 'deb https://dl.winehq.org/wine-builds/ubuntu/ focal main'
```

* For Linux Mint 17.x:
```bash
sudo apt-add-repository 'deb https://dl.winehq.org/wine-builds/ubuntu/ trusty main'
```
* For Linux Mint 18.x:
```bash
sudo apt-add-repository 'deb https://dl.winehq.org/wine-builds/ubuntu/ xenial main'
```
* For Linux Mint 19.x:
```bash
sudo apt-add-repository 'deb https://dl.winehq.org/wine-builds/ubuntu/ bionic main'
```
* For Linux Mint 20 LTS:
```bash
sudo apt-add-repository 'deb https://dl.winehq.org/wine-builds/ubuntu/ focal main'
```
* For Linux Mint 20.1:
```bash
sudo apt-add-repository 'deb https://dl.winehq.org/wine-builds/ubuntu/ groovy main'
```
 
```bash
sudo dpkg --configure -a && sudo apt-get --fix-broken install && sudo apt-get update -y && sudo apt-get upgrade -y && sudo apt-get full-upgrade -y && sudo apt-get autoremove -y
sudo apt-get dist-upgrade -y && sudo apt-get dist-upgrade -y

sudo aptitude install software-properties-common
sudo aptitude install -y build-essential fonts-wine mono-complete automake autoconf checkinstall clang cmake gcc-multilib g++-multilib cabextract unzip p7zip wget curl zenity
```
  
```bash
sudo apt install --install-recommends winehq-stable
```
or
```bash
sudo apt install --install-recommends winehq-devel
```
  
```bash
sudo aptitude install -y winetricks playonlinux
```

### Solus
```bash
sudo eopkg install wine wine-devel wine-32bit-devel winetricks
```
### Debian
```bash
sudo dpkg --add-architecture i386
wget -qO- https://dl.winehq.org/wine-builds/Release.key | sudo apt-key add -
```

* For Debian Wheezy
```bash
sudo apt-add-repository 'deb https://dl.winehq.org/wine-builds/debian/ wheezy main'
```
* For Debian Jessie
```bash
sudo apt-add-repository 'deb https://dl.winehq.org/wine-builds/debian/ jessie main'
```
* For Debian Stretch
```bash
sudo apt-add-repository 'deb https://dl.winehq.org/wine-builds/debian/ stretch main'
```
* For Debian Buster
```bash
sudo apt-add-repository 'deb https://dl.winehq.org/wine-builds/debian/ buster main'
```
* For Debian Sid
```bash
sudo apt-add-repository 'deb https://dl.winehq.org/wine-builds/debian/ sid main'
```

```bash
sudo apt-get update
sudo apt-get install winehq-staging
sudo apt-get install -y winetricks
```

### Fedora
```bash
sudo dnf install -y alsa-plugins-pulseaudio.i686 glibc-devel.i686 glibc-devel libgcc.i686 libX11-devel.i686 freetype-devel.i686 libXcursor-devel.i686 libXi-devel.i686 libXext-devel.i686 
sudo dnf install -y libXxf86vm-devel.i686 libXrandr-devel.i686 libXinerama-devel.i686 mesa-libGLU-devel.i686 mesa-libOSMesa-devel.i686 libXrender-devel.i686 libpcap-devel.i686 
sudo dnf install -y libzip-devel.i686 lcms2-devel.i686 zlib-devel.i686 libv4l-devel.i686 libgphoto2-devel.i686 cups-devel.i686 libxml2-devel.i686 openldap-devel.i686 libxslt-devel.i686 
sudo dnf install -y gnutls-devel.i686 libpng-devel.i686 flac-libs.i686 json-c.i686 libICE.i686 libSM.i686 libXtst.i686 libasyncns.i686 liberation-narrow-fonts.noarch libieee1284.i686 
sudo dnf install -y libogg.i686 libsndfile.i686 libuuid.i686 libva.i686 libvorbis.i686 libwayland-client.i686 libwayland-server.i686 llvm-libs.i686 mesa-dri-drivers.i686 ncurses-devel.i686
sudo dnf install -y mesa-filesystem.i686 mesa-libEGL.i686 mesa-libgbm.i686 nss-mdns.i686 ocl-icd.i686 pulseaudio-libs.i686 sane-backends-libs.i686 tcp_wrappers-libs.i686 
sudo dnf install -y unixODBC.i686 samba-common-tools.x86_64 samba-libs.x86_64 samba-winbind.x86_64 samba-winbind-clients.x86_64 samba-winbind-modules.x86_64 mesa-libGL-devel.i686 
sudo dnf install -y fontconfig-devel.i686 libXcomposite-devel.i686 libtiff-devel.i686 openal-soft-devel.i686 mesa-libOpenCL-devel.i686 opencl-utils-devel.i686 alsa-lib-devel.i686 
sudo dnf install -y gsm-devel.i686 libjpeg-turbo-devel.i686 pulseaudio-libs-devel.i686 pulseaudio-libs-devel gtk3-devel.i686 libattr-devel.i686 libva-devel.i686 libexif-devel.i686 
sudo dnf install -y libexif.i686 glib2-devel.i686 mpg123-devel.i686 mpg123-devel.x86_64 libcom_err-devel.i686 libcom_err-devel.x86_64 libFAudio-devel.i686 libFAudio-devel.x86_64

sudo dnf groupinstall -y "C Development Tools and Libraries"
sudo dnf groupinstall -y "Development Tools"
sudo dnf install -y wine
```

# Step 2 Configuring Wine

wine --version

## Configuration Start from scratch backs up and deletes wine folders
* Ensures bak folders exist before deleting them and Back up all folders

```bash
mkdir -p ~/.wine; mkdir -p ~/win32; mkdir -p ~/win64; mkdir -p ~/.wine-bak; mkdir -p ~/win32-bak; mkdir -p ~/win64-bak; rm -Rf ~/.wine-bak; rm -Rf ~/win32-bak; rm -Rf ~/win64-bak; mv ~/.wine ~/.wine-bak; mv ~/win32 ~/win32-bak; mv ~/win64 ~/win64-bak;
```

Select your Windows version these instructions only use Windows 10 so make sure you set it after running the below commands
1. First run winetricks and pick default which should be "Select the default wineprefix"
2. The first time or before installing apps you will see a blue blank screen, this is normal, it will fill with desktop icons after they are installed.
3. Pick "Run winecfg" and make sure you pick the same Windows version, in this example Windows 10 in both dialog boxes, then cancel out twice to get back to the command line.

* Default can be set win32 or
```bash
export WINEARCH=win32; export WINEPREFIX=~/.wine;
WINEARCH=win32 WINEPREFIX=~/.wine winecfg && WINEARCH=win32 WINEPREFIX=~/.wine wine wineboot && WINEARCH=win32 WINEPREFIX=~/.wine winetricks -q;
```
* or Default can be set win64
```bash
export WINEARCH=win64; export WINEPREFIX=~/.wine;
WINEARCH=win64 WINEPREFIX=~/.wine winecfg && WINEARCH=win64 WINEPREFIX=~/.wine wine wineboot && WINEARCH=win64 WINEPREFIX=~/.wine winetricks -q;
```
  
* win32
```bash
export WINEARCH=win32; export WINEPREFIX=~/win32;
WINEARCH=win32 WINEPREFIX=~/win32 winecfg && WINEARCH=win32 WINEPREFIX=~/win32 wine wineboot && WINEARCH=win32 WINEPREFIX=~/win32 winetricks -q;
```
* win64
```bash
export WINEARCH=win64; export WINEPREFIX=~/win64;
WINEARCH=win64 WINEPREFIX=~/win64 winecfg && WINEARCH=win64 WINEPREFIX=~/win64 wine wineboot && WINEARCH=win64 WINEPREFIX=~/win64 winetricks -q;
```

# Step 3 Installation of Windows 10 components, dlls, and applications 
* do not install win64 this will install win10

```bash
echo "WINEARCH=${WINEARCH} and WINEPREFIX=${WINEPREFIX}"

FREETYPE_PROPERTIES="truetype:interpreter-version=35"
```

Default
* win32
```bash
WINEARCH=win32 WINEPREFIX=~/.wine winetricks vd=1920x1080 -q 
```

* win64
```bash
WINEARCH=win64 WINEPREFIX=~/.wine winetricks vd=1920x1080 -q 
```

win32

* faudio does not work on a 32-bit
```bash
WINEARCH=win32 WINEPREFIX=~/win32 winetricks vd=1920x1080 -q win10 gdiplus corefonts allfonts riched20 msxml6 python26 python27 native_oleaut32 vcrun2010 vcrun6 galliumnine dbghelp shockwave ffdshow icodecs quartz dirac amstream qasf qcap qdvd qedit directshow dotnet40 mdac28 wmi
```

win64

* mdac28 does not work on a 64-bit installation
* wmi    does not work on a 64-bit installation

```bash
WINEARCH=win64 WINEPREFIX=~/win64 winetricks vd=1920x1080 -q win10 gdiplus corefonts allfonts riched20 msxml6 python26 python27 native_oleaut32 vcrun2010 vcrun6 galliumnine dbghelp shockwave ffdshow icodecs quartz dirac amstream qasf qcap qdvd qedit directshow dotnet40 faudio
```

## Fonts creates soft links to existing fonts in usr/share/fonts

```bash
echo "WINEARCH=${WINEARCH} and WINEPREFIX=${WINEPREFIX} ignore warnings that files exist"

cd ${WINEPREFIX:-~/.wine}/drive_c/windows/Fonts && for i in /usr/share/fonts/**/*.{ttf,otf}; do ln -s "$i" ; done
```

## Wine Control Panel
* Environment
```bash
WINEARCH="${WINEARCH:-win64}" WINEPREFIX=${WINEPREFIX:-~/.wine} wine control
```

* Default
```bash
WINEARCH=win64 WINEPREFIX=~/.wine wine control
```
* win32
```bash
WINEARCH=win32 WINEPREFIX=~/win32 wine control
```
* win64
```bash
WINEARCH=win64 WINEPREFIX=~/win64 wine control
```
## Wine Config
* Environment
```bash
WINEARCH="${WINEARCH:-win64}" WINEPREFIX=${WINEPREFIX:-~/.wine} winecfg
```
* Default
```bash
WINEARCH=win64 WINEPREFIX=~/.wine winecfg
```
* win32
```bash
WINEARCH=win32 WINEPREFIX=~/win32 winecfg
```
* win64

```bash
WINEARCH=win64 WINEPREFIX=~/win64 winecfg
```

## Regedit
* Environment

```bash
WINEARCH="${WINEARCH:-win64}" WINEPREFIX=${WINEPREFIX:-~/.wine} regedit
```
* Default
```bash
WINEARCH=win64 WINEPREFIX=~/.wine regedit
```
* win32
```bash
WINEARCH=win32 WINEPREFIX=~/win32 regedit
```
* win64
```bash
WINEARCH=win64 WINEPREFIX=~/win64 regedit
```

## uninstaller / installer
* Environment

```bash
WINEARCH="${WINEARCH:-win64}" WINEPREFIX=${WINEPREFIX:-~/.wine} wine uninstaller
```
* Default
```bash
WINEARCH=win64 WINEPREFIX=~/.wine wine uninstaller
```
* win32
```bash
WINEARCH=win32 WINEPREFIX=~/win32 wine uninstaller
```
* win64
```bash
WINEARCH=win64 WINEPREFIX=~/win64 wine uninstaller
```

* First run winetricks and pick default which should be "Select the default wineprefix"
* Install a Windows DLL or Component
* Pick a few at a time or one at a time if it will not install, switch between acrh 64 and 32
* The first time you will see a blue blank screen, this is normal, it will fill with desktop icons after they are installed

* Environment
* Default
```bash
WINEARCH="${WINEARCH:-win64}" WINEPREFIX=${WINEPREFIX:-~/.wine} winetricks -q
```
* or not quiet
```bash
WINEARCH="${WINEARCH:-win64}" WINEPREFIX=${WINEPREFIX:-~/.wine} winetricks
```

* Default
```bash
WINEARCH=win64 WINEPREFIX=~/.wine wine winetricks -q
```
* Default quiet automatic install do not try to interact with the screens they run in Autofill Mode in time running a script
```bash
WINEARCH=win64 WINEPREFIX=~/.wine winetricks -q
```
* or Default not quiet
```bash
WINEARCH=win64 WINEPREFIX=~/.wine winetricks 
```
* win32
```bash
WINEARCH=win32 WINEPREFIX=~/win32 winetricks -q
```
* or not quiet
```bash
WINEARCH=win32 WINEPREFIX=~/win32 winetricks
```

* win64
```bash
WINEARCH=win64 WINEPREFIX=~/win64 winetricks -q
```
* or not quiet
```bash
WINEARCH=win64 WINEPREFIX=~/win64 winetricks
```

# Installation of all things needed in Windows 10
Quiet with -q automatically installs and will flicker blue screens that may or may not have icons on them, 
so, do not try to interact with the screens they run in Autofill Mode in time running a script and this takes time.

* Environment
```bash
echo "WINEARCH=${WINEARCH} and WINEPREFIX=${WINEPREFIX}"
```

* quiet
```bash
WINEARCH="${WINEARCH:-win64}" WINEPREFIX=${WINEPREFIX:-~/.wine} winetricks vd=1920x1080 -q
```

* or not quiet
```bash
WINEARCH="${WINEARCH:-win64}" WINEPREFIX=${WINEPREFIX:-~/.wine} winetricks vd=1920x1080 
```

* Default
```bash
WINEARCH=win64 WINEPREFIX=~/.wine winetricks vd=1920x1080 -q
```

* or Default not quiet
```bash
WINEARCH=win64 WINEPREFIX=~/.wine winetricks vd=1920x1080 
```

* win32
```bash
WINEARCH=win32 WINEPREFIX=~/win32 winetricks vd=1920x1080 -q cabinet cmd mf mfc40 mfc42 msasn1 msctf msvcrt40 msdelta msdxmocx msflxgrd msftedit mshflxgd msls31 msmask mspatcha msscript msvcirt msxml6 riched20 riched30 richtx32 vb2run vb3run vb4run vb5run amstream atmlib avifil32 binkw32 iertutil
WINEARCH=win32 WINEPREFIX=~/win32 winetricks vd=1920x1080 -q vcrun2008 cnc_ddraw comctl32ocx comctl32 comdlg32ocx crypt32 d3dcompiler_47 d3drm d3dxof d3dcompiler_43 d3dx9 d9vk devenum dinput8 dinput dmband dmcompos dmime dmloader dmscript dmstyle dmsynth dmusic dmusic32 dsound dswave directmusic 3m_library 7zip urlmon usp10
WINEARCH=win32 WINEPREFIX=~/win32 winetricks vd=1920x1080 -q cinepak cmake colorprofile wsh57 controlpad controlspy emu8086 mozillabuild firefox fontxplorer itircl itss hhw iceweasel irfanview kindle mpc mspaint nook npp ollydbg201 openwatcom protectionid dxvk esent ffdshow filever directplay sapi sdl secur32 setupapi tabctl32 updspapi
WINEARCH=win32 WINEPREFIX=~/win32 winetricks vd=1920x1080 -q win10
```

* win64
```bash
WINEARCH=win64 WINEPREFIX=~/win64 winetricks vd=1920x1080 -q ole32 oleaut32 comctl32ocx comctl32 comdlg32ocx crypt32 cabinet cmd mf mfc40 mfc42 mfc70 mfc71 mfc80 mfc90 mfc100 mfc110 mfc120 mfc140 msls31 msvcrt40 msasn1 msflxgrd msftedit mshflxgd msmask mspatcha msscript msacm32 msvcirt msctf msdelta msdxmocx vb2run vb3run vb4run vb5run vb6run vcrun2003 riched20 riched30 richtx32 sapi sdl secur32 setupapi cnc_ddraw
WINEARCH=win64 WINEPREFIX=~/win64 winetricks vd=1920x1080 -q vcrun2008 pngfilt prntvpt tabctl32 updspapi urlmon usp10 webio mdx ogg ogg pdh fontfix dxtrans dmband dmcompos dmime dmloader dmscript dmstyle dmsynth dmusic dmusic32 directmusic directplay dxvk esent filever colorprofile directx9 glidewrapper glut vulkanrt gmdls hid iertutil fontxplorer itircl itss hhw controlpad controlspy fontfix
WINEARCH=win64 WINEPREFIX=~/win64 winetricks vd=1920x1080 -q cinepak amstream atmlib avifil32 binkw32 d3dcompiler_47 d3drm d3dx11_43 d3dx9 d3dxof d3dcompiler_43 d9vk dotnet_verifier dpvoice dsdmo dsound dswave dx8vb devenum dinput8 dinput 3m_library 7zip adobe_diged4 autohotkey cmake wsh57 emu8086 mozillabuild firefox iceweasel irfanview kindle mpc nook npp ollydbg201 openwatcom protectionid mspaint
WINEARCH=win64 WINEPREFIX=~/win64 winetricks vd=1920x1080 -q win10
```

* Make sure the permissions are set correcly
```bash
sudo setcap cap_net_raw+epi /usr/bin/wine-preloader
```

# Forces
* Use the above "wine control" to see what is installed
```bash
WINEARCH=win32 WINEPREFIX=~/win32 winetricks --force dxdiagn
WINEARCH=win32 WINEPREFIX=~/win32 winetricks --force dxdiagn_feb2010

WINEARCH=win64 WINEPREFIX=~/win64 winetricks --force dxdiagn
WINEARCH=win64 WINEPREFIX=~/win64 winetricks --force dxdiagn_feb2010
```

# Kindle
Kindle installs to 

* kindle install completed, but installed file ~/.wine/dosdevices/c:/Program Files/Amazon/Kindle/Kindle.exe not found
* ~/.wine/drive_c/Program Files (x86)/Amazon/Kindle

# Circuit Maker
* Environment
```bash
echo "WINEARCH=${WINEARCH} and WINEPREFIX=${WINEPREFIX}"
```
* Default
```bash
env WINEPREFIX=~/.wine /usr/bin/wine C:\\windows\\command\\start.exe /Unix ~/.wine/dosdevices/c:/ProgramData/Microsoft/Windows/Start\ Menu/CircuitMaker.lnk
```
* win32
```bash
env WINEPREFIX=~/win32 /usr/bin/wine C:\\windows\\command\\start.exe /Unix ~/win32/dosdevices/c:/ProgramData/Microsoft/Windows/Start\ Menu/CircuitMaker.lnk
```
* win64
```bash
env WINEPREFIX=~/win64 /usr/bin/wine C:\\windows\\command\\start.exe /Unix ~/win64/dosdevices/c:/ProgramData/Microsoft/Windows/Start\ Menu/CircuitMaker.lnk
```
* To download the latest version of Circuit Maker to Downloads folder [https://circuitmaker.com/installer-download](https://circuitmaker.com/installer-download)
```bash
cd ~/Downloads
```

  
```bash
WINEARCH="${WINEARCH:-win64}" WINEPREFIX=${WINEPREFIX:-~/.wine} wine ~/Downloads/CircuitMakerSetup.exe

WINEARCH="${WINEARCH:-win64}" WINEPREFIX=${WINEPREFIX:-~/.wine} wine /mnt/qnap-light-wizzard/Windows/CircuitMakerSetup.exe

WINEARCH="${WINEARCH:-win64}" WINEPREFIX=${WINEPREFIX:-~/.wine} wine msiexec /i ~/.wine/drive_c/Program Files/Altium/CM/System/Installation/TeighaX_Setup_3.9.0.msi
```

# Wine Matrix


App/Component/Library | win32 | win64
--------------------- | ----- | -------
win10 | y | y
winxp | y | y
faudio | n | y
mdac28 | y | n
wmi | y | n
gdiplus | y | y
corefonts | y | y
allfonts | y | y
riched20 | y | y
msxml6 | y | y
python26 | y | y
python27 | y | y
native_oleaut32 | y | y
vcrun2010 | y | y
vcrun6 | y | y
galliumnine | y | y
dbghelp | y | y
shockwave | y | y
ffdshow | y | y
icodecs | y | y
quartz | y | y
dirac | y | y
amstream | y | y
qasf | y | y
qcap | y | y
qdvd | y | y
qedit | y | y
directshow | y | y
dotnet40 | y | y
cabinet | y | y
cmd | y | y
mf | y | y
mfc40 | y | y
mfc42 | y | y
msasn1 | y | y
msctf | y | y
msvcrt40 | y | y
msdelta | y | y
msdxmocx | y | y
msflxgrd | y | y
msftedit | y | y
mshflxgd | y | y
msls31 | y | y
msmask | y | y
mspatcha | y | y
msscript | y | y
msvcirt | y | y
msxml6 | y | y
riched20 | y | y
riched30 | y | y
richtx32 | y | y
vb2run | y | y
vb3run | y | y
vb4run | y | y
vb5run | y | y
amstream | y | y
atmlib | y | y
avifil32 | y | y
binkw32 | y | y
iertutil
vcrun2008 | y | y
cnc_ddraw | y | y
comctl32ocx | y | y
comctl32 | y | y
comdlg32ocx | y | y
crypt32 | y | y
d3dcompiler_47 | y | y
d3drm | y | y
d3dxof | y | y
d3dcompiler_43 | y | y
d3dx9 | y | y
d9vk | y | y
devenum | y | y
dinput8 | y | y
dinput | y | y
dmband | y | y
dmcompos | y | y
dmime | y | y
dmloader | y | y
dmscript | y | y
dmstyle | y | y
dmsynth | y | y
dmusic | y | y
dmusic32 | y | y
dsound | y | y
dswave | y | y
directmusic | y | y
3m_library | y | y
7zip | y | y
urlmon | y | y
usp10
cinepak | y | y
cmake | y | y
colorprofile | y | y
wsh57 | y | y
controlpad | y | y
controlspy | y | y
emu8086 | y | y
mozillabuild | y | y
firefox | y | y
fontxplorer | y | y
itircl | y | y
itss | y | y
hhw | y | y
iceweasel | y | y
irfanview | y | y
kindle | y | y
mpc | y | y
mspaint | y | y
nook | y | y
npp | y | y
ollydbg201 | y | y
openwatcom | y | y
protectionid | y | y
dxvk | y | y
esent | y | y
ffdshow | y | y
filever | y | y
directplay | y | y
sapi | y | y
sdl | y | y
secur32 | y | y
setupapi | y | y
tabctl32 | y | y
updspapi | y | y

# The End