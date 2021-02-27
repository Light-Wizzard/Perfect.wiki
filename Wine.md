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

WINEARCH=win32 WINEPREFIX=~/.wine wineboot --init

WINEARCH=win32 WINEPREFIX=~/.wine winetricks -q;

or one line like this

WINEARCH=win32 WINEPREFIX=~/.wine winecfg && WINEARCH=win32 WINEPREFIX=~/.wine wineboot --init && WINEARCH=win32 WINEPREFIX=~/.wine winetricks -q;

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
WINEARCH=win32 WINEPREFIX=~/.wine winecfg && WINEARCH=win32 WINEPREFIX=~/.wine wineboot --init && WINEARCH=win32 WINEPREFIX=~/.wine winetricks -q;
```
* or Default can be set win64
```bash
export WINEARCH=win64; export WINEPREFIX=~/.wine;
WINEARCH=win64 WINEPREFIX=~/.wine winecfg && WINEARCH=win64 WINEPREFIX=~/.wine wineboot --init && WINEARCH=win64 WINEPREFIX=~/.wine winetricks -q;
```
  
* win32
```bash
export WINEARCH=win32; export WINEPREFIX=~/win32;
WINEARCH=win32 WINEPREFIX=~/win32 winecfg && WINEARCH=win32 WINEPREFIX=~/win32 wineboot --init && WINEARCH=win32 WINEPREFIX=~/win32 winetricks -q;
```
* win64
```bash
export WINEARCH=win64; export WINEPREFIX=~/win64;
WINEARCH=win64 WINEPREFIX=~/win64 winecfg && WINEARCH=win64 WINEPREFIX=~/win64 wineboot --init && WINEARCH=win64 WINEPREFIX=~/win64 winetricks -q;
```

# Step 3 Installation of Windows 10 Libraries and applications 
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
WINEARCH=win64 WINEPREFIX=~/win64 winetricks vd=1920x1080 -q win10 dotnet40 vcrun2010 gdiplus corefonts riched20 msxml6 python26 python27 native_oleaut32 vcrun6 galliumnine dbghelp shockwave ffdshow icodecs quartz dirac amstream qasf qcap qdvd qedit directshow faudio

WINEARCH=win64 WINEPREFIX=~/win64 winetricks vd=1920x1080 -q allfonts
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

WINEPREFIX=~/.wine/prefix wine uninstaller --remove '{E45D8920-A758-4088-B6C6-31DBB276992E}'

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

WINEARCH=win32 WINEPREFIX=~/win32 winetricks vd=1920x1080 -q adobe_diged4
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
cd /mnt/qnap-light-wizzard/Windows 

  
```bash
WINEARCH="${WINEARCH:-win64}" WINEPREFIX=${WINEPREFIX:-~/.wine} wine ~/Downloads/CircuitMakerSetup.exe

WINEARCH="${WINEARCH:-win64}" WINEPREFIX=${WINEPREFIX:-~/.wine} wine /mnt/qnap-light-wizzard/Windows/CircuitMakerSetup.exe

WINEARCH="${WINEARCH:-win64}" WINEPREFIX=${WINEPREFIX:-~/.wine} wine msiexec /i ~/.wine/drive_c/Program Files/Altium/CM/System/Installation/TeighaX_Setup_3.9.0.msi
```

# Wine Matrix
Application Name | Application Description | win32 | win64
---------------- | ----------------------- | ----- | -------
3m_library | 3M Cloud Library (3M Company, 2015)  | y | y
7zip | 7-Zip 19.00 (Igor Pavlov, 2019)  | y | y
adobe_diged4 | Adobe Digital Editions 4.5 (Adobe, 2015)  | y | y
adobe_diged | Adobe Digital Editions 1.7 (Adobe, 2011)  | y | y
autohotkey | AutoHotKey (autohotkey.org, 2010)  | y | y
busybox | BusyBox FRP-2121 (Ron Yorston / Busybox authors, 2015)  | y | y
cmake | CMake 2.8 (Kitware, 2013)  | y | y
colorprofile | Standard RGB color profile (Microsoft, 2005)  | y | y
controlpad | MS ActiveX Control Pad (Microsoft, 1997)  | y | y
controlspy | Control Spy 6  (Microsoft, 2005)  | y | y
dotnet20sdk | MS .NET 2.0 SDK (Microsoft, 2006)  | y | y
dxsdk_jun2010 | MS DirectX SDK, June 2010 (developers only) (Microsoft, 2010)  | y | y
dxsdk_nov2006 | MS DirectX SDK, November 2006 (developers only) (Microsoft, 2006)  | y | y
emu8086 | emu8086 (emu8086.com, 2015)  | y | y
ev3 | Lego Mindstorms EV3 Home Edition (Lego, 2014)  | y | y
firefox | Firefox 51.0 (Mozilla, 2017)  | y | y
fontxplorer | Font Xplorer 1.2.2 (Moon Software, 2001)  | y | y
foobar2000 | foobar2000 v1.4 (Peter Pawlowski, 2018) 
hhw | HTML Help Workshop (Microsoft, 2000)  | y | y
iceweasel | GNU Icecat 31.7.0 (GNU Foundation, 2015)  | y | y
irfanview | Irfanview (Irfan Skiljan, 2016)  | y | y
kindle | Amazon Kindle (Amazon, 2017)  | y | y
kobo | Kobo e-book reader (Kobo, 2011)  | y | y
mingw | Minimalist GNU for Windows, including GCC for Windows (GNU, 2013)  | y | y
mozillabuild | Mozilla build environment (Mozilla Foundation, 2015)  | y | y
mpc | Media Player Classic - Home Cinema (doom9 folks, 2014)  | y | y
mspaint | MS Paint (Microsoft, 2010)  | y | y
mt4 | Meta Trader 4 (, 2005)  | y | y
njcwp_trial | NJStar Chinese Word Processor trial (NJStar, 2015)  | y | y
njjwp_trial | NJStar Japanese Word Processor trial (NJStar, 2009)  | y | y
nook | Nook for PC (e-book reader) (Barnes & Noble, 2011)  | y | y
npp | Notepad++ (Don Ho, 2019)  | y | y
office2003pro | Microsoft Office 2003 Professional (Microsoft, 2002) 
office2007pro | Microsoft Office 2007 Professional (Microsoft, 2006) 
office2013pro | Microsoft Office 2013 Professional (Microsoft, 2013)  | y | y
ollydbg110 | OllyDbg (ollydbg.de, 2004)  | y | y
ollydbg200 | OllyDbg (ollydbg.de, 2010)  | y | y
ollydbg201 | OllyDbg (ollydbg.de, 2013)  | y | y
openwatcom | Open Watcom C/C++ compiler (can compile win16 code!) (Watcom, 2010)  | y | y
protectionid | Protection ID (CDKiLLER & TippeX, 2016) [cached]
psdk2003 | MS Platform SDK 2003 (Microsoft, 2003)  | y | y
psdkwin71 | MS Windows 7.1 SDK (Microsoft, 2010)  | y | y
qqintl | QQ International Instant Messenger 2.11 (Tencent, 2014)  | y | y
qq |  QQ 8.9.6(Chinese chat app) (Tencent, 2017)  | y | y
safari | Safari (Apple, 2010)  | y | y
sketchup | SketchUp 8 (Google, 2012)  | y | y
steam | Steam (Valve, 2010)  | y | y
uplay | Uplay (Ubisoft, 2013)  | y | y
utorrent3 | µTorrent 3.4 (BitTorrent, 2011)  | y | y
utorrent | µTorrent 2.2.1 (BitTorrent, 2011) 
vc2005expresssp1 | MS Visual C++ 2005 Express SP1 (Microsoft, 2007)  | y | y
vc2005express | MS Visual C++ 2005 Express (Microsoft, 2005)  | y | y
vc2005trial | MS Visual C++ 2005 Trial (Microsoft, 2005)  | y | y
vc2008express | MS Visual C++ 2008 Express (Microsoft, 2008)  | y | y
vc2010express | MS Visual C++ 2010 Express (Microsoft, 2010)  | y | y
vlc | VLC media player 2.2.1 (VideoLAN, 2015)  | y | y
vstools2019 | MS Visual Studio Build Tools 2019 (Microsoft, 2019)  | y | y
vulkansdk121412 |  Vulkan SDK 1.2.141.2 (developers only) (LunarG, 2020)  | y | y
vulkansdk | Vulkan SDK (latest) (developers only) (LunarG, 2018)  | y | y
winamp | Winamp (Radionomy (AOL (Nullsoft)), 2013)  | y | y
wme9 | MS Windows Media Encoder 9 (broken in Wine) (Microsoft, 2002)  | y | y

* Library

Library DLL | Description of Library DLL Date Dependancies | win32 | win64
----------- | -------------------------------------------- | ----- | -----
allcodecs | All codecs (dirac, ffdshow, icodecs, cinepak, l3codecx, xvid) except wmp (various, 1995-2009)  | y | y
amstream | MS amstream.dll (Microsoft, 2011)  | y | y
art2k7min | MS Access 2007 runtime (Microsoft, 2007)  | y | y
art2kmin | MS Access 2000 runtime (Microsoft, 2000)  | y | y
atmlib | Adobe Type Manager (Adobe, 2009)  | y | y
avifil32 | MS avifil32 (Microsoft, 2004)  | y | y
binkw32 | RAD Game Tools binkw32.dll (RAD Game Tools, Inc., 2000)  | y | y
cabinet | Microsoft cabinet.dll (Microsoft, 2002)  | y | y
cinepak | Cinepak Codec (Radius, 1995)  | y | y
cmd | MS cmd.exe (Microsoft, 2004)  | y | y
cnc_ddraw | Reimplentation of ddraw for CnC games (CnCNet, 2020)  | y | y
comctl32ocx | MS comctl32.ocx and mscomctl.ocx, comctl32 wrappers for VB6 (Microsoft, 2012)  | y | y
comctl32 | MS common controls 5.80 (Microsoft, 2001)  | y | y
comdlg32ocx | Common Dialog ActiveX Control for VB6 (Microsoft, 2012)  | y | y
crypt32 | MS crypt32 (Microsoft, 2004)  | y | y
d3dcompiler_42 | MS d3dcompiler_42.dll (Microsoft, 2010)  | y | y
d3dcompiler_43 | MS d3dcompiler_43.dll (Microsoft, 2010)  | y | y
d3dcompiler_46 | MS d3dcompiler_46.dll (Microsoft, 2010)  | y | y
d3dcompiler_47 | MS d3dcompiler_47.dll (Microsoft, FIXME)  | y | y
d3drm | MS d3drm.dll (Microsoft, 2010)  | y | y
d3dx10_43 | MS d3dx10_43.dll (Microsoft, 2010)  | y | y
d3dx10 | MS d3dx10_??.dll from DirectX user redistributable (Microsoft, 2010)  | y | y
d3dx11_42 | MS d3dx11_42.dll (Microsoft, 2010)  | y | y
d3dx11_43 | MS d3dx11_43.dll (Microsoft, 2010)  | y | y
d3dx9_24 | MS d3dx9_24.dll (Microsoft, 2010)  | y | y
d3dx9_25 | MS d3dx9_25.dll (Microsoft, 2010)  | y | y
d3dx9_26 | MS d3dx9_26.dll (Microsoft, 2010)  | y | y
d3dx9_27 | MS d3dx9_27.dll (Microsoft, 2010)  | y | y
d3dx9_28 | MS d3dx9_28.dll (Microsoft, 2010)  | y | y
d3dx9_29 | MS d3dx9_29.dll (Microsoft, 2010)  | y | y
d3dx9_30 | MS d3dx9_30.dll (Microsoft, 2010)  | y | y
d3dx9_31 | MS d3dx9_31.dll (Microsoft, 2010)  | y | y
d3dx9_32 | MS d3dx9_32.dll (Microsoft, 2010)  | y | y
d3dx9_33 | MS d3dx9_33.dll (Microsoft, 2010)  | y | y
d3dx9_34 | MS d3dx9_34.dll (Microsoft, 2010)  | y | y
d3dx9_35 | MS d3dx9_35.dll (Microsoft, 2010)  | y | y
d3dx9_36 | MS d3dx9_36.dll (Microsoft, 2010)  | y | y
d3dx9_37 | MS d3dx9_37.dll (Microsoft, 2010)  | y | y
d3dx9_38 | MS d3dx9_38.dll (Microsoft, 2010)  | y | y
d3dx9_39 | MS d3dx9_39.dll (Microsoft, 2010)  | y | y
d3dx9_40 | MS d3dx9_40.dll (Microsoft, 2010)  | y | y
d3dx9_41 | MS d3dx9_41.dll (Microsoft, 2010)  | y | y
d3dx9_42 | MS d3dx9_42.dll (Microsoft, 2010)  | y | y
d3dx9_43 | MS d3dx9_43.dll (Microsoft, 2010)  | y | y
d3dx9 | MS d3dx9_??.dll from DirectX 9 redistributable (Microsoft, 2010)  | y | y
d3dxof | MS d3dxof.dll from DirectX user redistributable (Microsoft, 2010)  | y | y
d9vk010 | Vulkan-based D3D9/D3D10/D3D11 implementation for Linux / Wine (0.10) (Joshua Ashton, 2019)  | y | y
d9vk011 | Vulkan-based D3D9/D3D10/D3D11 implementation for Linux / Wine (0.11) (Joshua Ashton, 2019)  | y | y
d9vk012 | Vulkan-based D3D9/D3D10/D3D11 implementation for Linux / Wine (0.12) (Joshua Ashton, 2019)  | y | y
d9vk013f | Vulkan-based D3D9/D3D10/D3D11 implementation for Linux / Wine (0.13f) (Joshua Ashton, 2019)  | y | y
d9vk013 | Vulkan-based D3D9/D3D10/D3D11 implementation for Linux / Wine (0.13) (Joshua Ashton, 2019)  | y | y
d9vk020 | Vulkan-based D3D9/D3D10/D3D11 implementation for Linux / Wine (0.20) (Joshua Ashton, 2019)  | y | y
d9vk021 | Vulkan-based D3D9/D3D10/D3D11 implementation for Linux / Wine (0.21) (Joshua Ashton, 2019)  | y | y
d9vk022 | Vulkan-based D3D9/D3D10/D3D11 implementation for Linux / Wine (0.22) (Joshua Ashton, 2019)  | y | y
d9vk030 | Vulkan-based D3D9/D3D10/D3D11 implementation for Linux / Wine (0.30) (Joshua Ashton, 2019)  | y | y
d9vk040 | Vulkan-based D3D9/D3D10/D3D11 implementation for Linux / Wine (0.40.1) (Joshua Ashton, 2019)  | y | y
d9vk | Vulkan-based D3D9/D3D10/D3D11 implementation for Linux / Wine (latest) (Joshua Ashton, 2019)  | y | y
dbghelp | MS dbghelp (Microsoft, 2008)  | y | y
devenum | MS devenum.dll from DirectX user redistributable (Microsoft, 2010)  | y | y
dinput8 | MS DirectInput 8 from DirectX user redistributable (Microsoft, 2010)  | y | y
dinput | MS dinput.dll; breaks mouse, use only on Rayman 2 etc. (Microsoft, 2010)  | y | y
dirac | The Dirac directshow filter v1.0.2 (Dirac, 2009)  | y | y
directmusic | MS DirectMusic from DirectX user redistributable (Microsoft, 2010)  | y | y
directplay | MS DirectPlay from DirectX user redistributable (Microsoft, 2010)  | y | y
directshow | DirectShow runtime DLLs (amstream, qasf, qcap, qdvd, qedit, quartz) (Microsoft, 2011)  | y | y
directx9 | MS DirectX 9 (Deprecated, no-op) (Microsoft, 2010)  | y | y
dmband | MS dmband.dll from DirectX user redistributable (Microsoft, 2010)  | y | y
dmcompos | MS dmcompos.dll from DirectX user redistributable (Microsoft, 2010)  | y | y
dmime | MS dmime.dll from DirectX user redistributable (Microsoft, 2010)  | y | y
dmloader | MS dmloader.dll from DirectX user redistributable (Microsoft, 2010)  | y | y
dmscript | MS dmscript.dll from DirectX user redistributable (Microsoft, 2010)  | y | y
dmstyle | MS dmstyle.dll from DirectX user redistributable (Microsoft, 2010)  | y | y
dmsynth | MS dmsynth.dll from DirectX user redistributable (Microsoft, 2010)  | y | y
dmusic32 | MS dmusic32.dll from DirectX user redistributable (Microsoft, 2006)  | y | y
dmusic | MS dmusic.dll from DirectX user redistributable (Microsoft, 2010)  | y | y
dotnet11sp1 | MS .NET 1.1 SP1 (Microsoft, 2004)  | y | y
dotnet11 | MS .NET 1.1 (Microsoft, 2003)  | y | y
dotnet20sp1 | MS .NET 2.0 SP1 (Microsoft, 2008)  | y | y
dotnet20sp2 | MS .NET 2.0 SP2 (Microsoft, 2009)  | y | y
dotnet20 | MS .NET 2.0 (Microsoft, 2006)  | y | y
dotnet30sp1 | MS .NET 3.0 SP1 (Microsoft, 2007)  | y | y
dotnet30 | MS .NET 3.0 (Microsoft, 2006)  | y | y
dotnet35sp1 | MS .NET 3.5 SP1 (Microsoft, 2008)  | y | y
dotnet35 | MS .NET 3.5 (Microsoft, 2007)  | y | y
dotnet40_kb2468871       MS .NET 4.0 KB2468871 (Microsoft, 2011)  | y | y
dotnet40 | MS .NET 4.0 (Microsoft, 2011)  | y | y
dotnet452 | MS .NET 4.5.2 (Microsoft, 2012)  | y | y
dotnet45 | MS .NET 4.5 (Microsoft, 2012)  | y | y
dotnet461 | MS .NET 4.6.1 (Microsoft, 2015)  | y | y
dotnet462 | MS .NET 4.6.2 (Microsoft, 2016)  | y | y
dotnet46 | MS .NET 4.6 (Microsoft, 2015)  | y | y
dotnet471 | MS .NET 4.7.1 (Microsoft, 2017)  | y | y
dotnet472 | MS .NET 4.7.2 (Microsoft, 2018)  | y | y
dotnet48 | MS .NET 4.8 (Microsoft, 2019)  | y | y
dotnetcore2 | MS .NET Core Runtime 2.1 LTS (Microsoft, 2020)  | y | y
dotnetcore3 | MS .NET Core Runtime 3.1 LTS (Microsoft, 2020)  | y | y
dotnetcoredesktop3       MS .NET Core Desktop Runtime 3.1 LTS (Microsoft, 2020)  | y | y
dotnet_verifier | MS .NET Verifier (Microsoft, 2016)  | y | y
dpvoice | Microsoft dpvoice dpvvox dpvacm Audio dlls (Microsoft, 2002)  | y | y
dsdmo | MS dsdmo.dll (Microsoft, 2010)  | y | y
dsound | MS DirectSound from DirectX user redistributable (Microsoft, 2010)  | y | y
dswave | MS dswave.dll from DirectX user redistributable (Microsoft, 2010)  | y | y
dx8vb | MS dx8vb.dll from DirectX 8.1 runtime (Microsoft, 2001)  | y | y
dxdiagn_feb2010 | DirectX Diagnostic Library (February 2010) (Microsoft, 2010)  | y | y
dxdiagn | DirectX Diagnostic Library (Microsoft, 2011)  | y | y
dxdiag | DirectX Diagnostic Tool (Microsoft, 2010)  | y | y
dxtrans | MS dxtrans.dll (Microsoft, 2002)  | y | y
dxvk054 | Vulkan-based D3D11 implementation for Linux / Wine (0.54) (Philip Rebohle, 2017)  | y | y
dxvk060 | Vulkan-based D3D11 implementation for Linux / Wine (0.60) (Philip Rebohle, 2017)  | y | y
dxvk061 | Vulkan-based D3D11 implementation for Linux / Wine (0.61) (Philip Rebohle, 2017)  | y | y
dxvk062 | Vulkan-based D3D11 implementation for Linux / Wine (0.62) (Philip Rebohle, 2017)  | y | y
dxvk063 | Vulkan-based D3D11 implementation for Linux / Wine (0.63) (Philip Rebohle, 2017)  | y | y
dxvk064 | Vulkan-based D3D11 implementation for Linux / Wine (0.64) (Philip Rebohle, 2017)  | y | y
dxvk065 | Vulkan-based D3D11 implementation for Linux / Wine (0.65) (Philip Rebohle, 2017)  | y | y
dxvk070 | Vulkan-based D3D10/D3D11 implementation for Linux / Wine (0.70) (Philip Rebohle, 2017)  | y | y
dxvk071 | Vulkan-based D3D10/D3D11 implementation for Linux / Wine (0.71) (Philip Rebohle, 2017)  | y | y
dxvk072 | Vulkan-based D3D10/D3D11 implementation for Linux / Wine (0.72) (Philip Rebohle, 2017)  | y | y
dxvk080 | Vulkan-based D3D10/D3D11 implementation for Linux / Wine (0.80) (Philip Rebohle, 2017)  | y | y
dxvk081 | Vulkan-based D3D10/D3D11 implementation for Linux / Wine (0.81) (Philip Rebohle, 2017)  | y | y
dxvk090 | Vulkan-based D3D10/D3D11 implementation for Linux / Wine (0.90) (Philip Rebohle, 2017)  | y | y
dxvk091 | Vulkan-based D3D10/D3D11 implementation for Linux / Wine (0.91) (Philip Rebohle, 2017)  | y | y
dxvk092 | Vulkan-based D3D10/D3D11 implementation for Linux / Wine (0.92) (Philip Rebohle, 2017)  | y | y
dxvk093 | Vulkan-based D3D10/D3D11 implementation for Linux / Wine (0.93) (Philip Rebohle, 2017)  | y | y
dxvk094 | Vulkan-based D3D10/D3D11 implementation for Linux / Wine (0.94) (Philip Rebohle, 2017)  | y | y
dxvk095 | Vulkan-based D3D10/D3D11 implementation for Linux / Wine (0.95) (Philip Rebohle, 2017)  | y | y
dxvk096 | Vulkan-based D3D10/D3D11 implementation for Linux / Wine (0.96) (Philip Rebohle, 2017)  | y | y
dxvk100 | Vulkan-based D3D10/D3D11 implementation for Linux / Wine (1.0) (Philip Rebohle, 2017)  | y | y
dxvk101 | Vulkan-based D3D10/D3D11 implementation for Linux / Wine (1.0.1) (Philip Rebohle, 2017)  | y | y
dxvk102 | Vulkan-based D3D10/D3D11 implementation for Linux / Wine (1.0.2) (Philip Rebohle, 2017)  | y | y
dxvk103 | Vulkan-based D3D10/D3D11 implementation for Linux / Wine (1.0.3) (Philip Rebohle, 2017)  | y | y
dxvk111 | Vulkan-based D3D10/D3D11 implementation for Linux / Wine (1.1.1) (Philip Rebohle, 2017)  | y | y
dxvk120 | Vulkan-based D3D10/D3D11 implementation for Linux / Wine (1.2) (Philip Rebohle, 2017)  | y | y
dxvk121 | Vulkan-based D3D10/D3D11 implementation for Linux / Wine (1.2.1) (Philip Rebohle, 2017)  | y | y
dxvk122 | Vulkan-based D3D10/D3D11 implementation for Linux / Wine (1.2.2) (Philip Rebohle, 2017)  | y | y
dxvk123 | Vulkan-based D3D10/D3D11 implementation for Linux / Wine (1.2.3) (Philip Rebohle, 2017)  | y | y
dxvk130 | Vulkan-based D3D10/D3D11 implementation for Linux / Wine (1.3) (Philip Rebohle, 2017)  | y | y
dxvk131 | Vulkan-based D3D10/D3D11 implementation for Linux / Wine (1.3.1) (Philip Rebohle, 2017)  | y | y
dxvk132 | Vulkan-based D3D10/D3D11 implementation for Linux / Wine (1.3.2) (Philip Rebohle, 2017)  | y | y
dxvk133 | Vulkan-based D3D10/D3D11 implementation for Linux / Wine (1.3.3) (Philip Rebohle, 2017)  | y | y
dxvk134 | Vulkan-based D3D10/D3D11 implementation for Linux / Wine (1.3.4) (Philip Rebohle, 2017)  | y | y
dxvk140 | Vulkan-based D3D10/D3D11 implementation for Linux / Wine (1.4) (Philip Rebohle, 2017)  | y | y
dxvk141 | Vulkan-based D3D10/D3D11 implementation for Linux / Wine (1.4.1) (Philip Rebohle, 2017)  | y | y
dxvk142 | Vulkan-based D3D10/D3D11 implementation for Linux / Wine (1.4.2) (Philip Rebohle, 2017)  | y | y
dxvk143 | Vulkan-based D3D10/D3D11 implementation for Linux / Wine (1.4.3) (Philip Rebohle, 2017)  | y | y
dxvk144 | Vulkan-based D3D10/D3D11 implementation for Linux / Wine (1.4.4) (Philip Rebohle, 2017)  | y | y
dxvk145 | Vulkan-based D3D10/D3D11 implementation for Linux / Wine (1.4.5) (Philip Rebohle, 2017)  | y | y
dxvk146 | Vulkan-based D3D10/D3D11 implementation for Linux / Wine (1.4.6) (Philip Rebohle, 2017)  | y | y
dxvk150 | Vulkan-based D3D9/D3D10/D3D11 implementation for Linux / Wine (1.5) (Philip Rebohle, 2017)  | y | y
dxvk151 | Vulkan-based D3D9/D3D10/D3D11 implementation for Linux / Wine (1.5.1) (Philip Rebohle, 2017)  | y | y
dxvk152 | Vulkan-based D3D9/D3D10/D3D11 implementation for Linux / Wine (1.5.2) (Philip Rebohle, 2017)  | y | y
dxvk153 | Vulkan-based D3D9/D3D10/D3D11 implementation for Linux / Wine (1.5.3) (Philip Rebohle, 2017)  | y | y
dxvk154 | Vulkan-based D3D9/D3D10/D3D11 implementation for Linux / Wine (1.5.4) (Philip Rebohle, 2017)  | y | y
dxvk155 | Vulkan-based D3D9/D3D10/D3D11 implementation for Linux / Wine (1.5.5) (Philip Rebohle, 2017)  | y | y
dxvk160 | Vulkan-based D3D9/D3D10/D3D11 implementation for Linux / Wine (1.6) (Philip Rebohle, 2017)  | y | y
dxvk161 | Vulkan-based D3D9/D3D10/D3D11 implementation for Linux / Wine (1.6.1) (Philip Rebohle, 2017)  | y | y
dxvk170 | Vulkan-based D3D9/D3D10/D3D11 implementation for Linux / Wine (1.7) (Philip Rebohle, 2017)  | y | y
dxvk171 | Vulkan-based D3D9/D3D10/D3D11 implementation for Linux / Wine (1.7.1) (Philip Rebohle, 2017)  | y | y
dxvk172 | Vulkan-based D3D9/D3D10/D3D11 implementation for Linux / Wine (1.7.2) (Philip Rebohle, 2017)  | y | y
dxvk173 | Vulkan-based D3D9/D3D10/D3D11 implementation for Linux / Wine (1.7.3) (Philip Rebohle, 2017)  | y | y
dxvk180 | Vulkan-based D3D9/D3D10/D3D11 implementation for Linux / Wine (1.8) (Philip Rebohle, 2017)  | y | y
dxvk | Vulkan-based D3D9/D3D10/D3D11 implementation for Linux / Wine (latest) (Philip Rebohle, 2017)  | y | y
esent | MS Extensible Storage Engine (Microsoft, 2011)  | y | y
faudio1901 | FAudio (xaudio reimplementation, with xna support) builds for win32 (19.01) (Kron4ek, 2019)  | n | y
faudio1902 | FAudio (xaudio reimplementation, with xna support) builds for win32 (19.02) (Kron4ek, 2019)  | n | y
faudio1903 | FAudio (xaudio reimplementation, with xna support) builds for win32 (19.03) (Kron4ek, 2019)  | n | y
faudio1904 | FAudio (xaudio reimplementation, with xna support) builds for win32 (19.04) (Kron4ek, 2019)  | n | y
faudio1905 | FAudio (xaudio reimplementation, with xna support) builds for win32 (19.05) (Kron4ek, 2019)  | n | y
faudio190607 | FAudio (xaudio reimplementation, with xna support) builds for win32 (19.06.07) (Kron4ek, 2019)  | n | y
faudio1906 | FAudio (xaudio reimplementation, with xna support) builds for win32 (19.06) (Kron4ek, 2019)  | n | y
faudio | FAudio (xaudio reimplementation, with xna support) builds for win32 (latest) (Kron4ek, 2019)  | n | y
ffdshow | ffdshow video codecs (doom9 folks, 2010)  | y | y
filever | Microsoft's filever, for dumping file version info (Microsoft, 20??)  | y | y
galliumnine02 | Gallium Nine Standalone (v0.2) (Gallium Nine Team, 2019)  | y | y
galliumnine03 | Gallium Nine Standalone (v0.3) (Gallium Nine Team, 2019)  | y | y
galliumnine04 | Gallium Nine Standalone (v0.4) (Gallium Nine Team, 2019)  | y | y
galliumnine05 | Gallium Nine Standalone (v0.5) (Gallium Nine Team, 2019)  | y | y
galliumnine06 | Gallium Nine Standalone (v0.6) (Gallium Nine Team, 2020)  | y | y
galliumnine07 | Gallium Nine Standalone (v0.7) (Gallium Nine Team, 2020)  | y | y
galliumnine | Gallium Nine Standalone (latest) (Gallium Nine Team, 2019)  | y | y
gdiplus | MS GDI+ (Microsoft, 2011)  | y | y
gdiplus_winxp | MS GDI+ (Microsoft, 2009) [cached]
gfw | MS Games For Windows Live (xlive.dll) (Microsoft, 2008)  | y | y
glidewrapper | GlideWrapper (Rolf Neuberger, 2005)  | y | y
glut | The glut utility library for OpenGL (Mark J. Kilgard, 2001)  | y | y
gmdls | General MIDI DLS Collection (Microsoft / Roland, 1999)  | y | y
hid | MS hid (Microsoft, 2003)  | y | y
icodecs | Indeo codecs (Intel, 1998)  | y | y
ie6 | Internet Explorer 6 (Microsoft, 2002)  | y | y
ie7 | Internet Explorer 7 (Microsoft, 2008)  | y | y
ie8_kb2936068 | Cumulative Security Update for Internet Explorer 8 (Microsoft, 2014)  | y | y
ie8 | Internet Explorer 8 (Microsoft, 2009)  | y | y
iertutil | MS Runtime Utility (Microsoft, 2011)  | y | y
itircl | MS itircl.dll (Microsoft, 1999)  | y | y
itss | MS itss.dll (Microsoft, 1999)  | y | y
jet40 | MS Jet 4.0 Service Pack 8 (Microsoft, 2003)  | y | y
l3codecx | MPEG Layer-3 Audio Codec for Microsoft DirectShow (Microsoft, 2010)  | y | y
lavfilters702 | LAV Filters 0.70.2 (Hendrik Leppkes, 2017)  | y | y
lavfilters | LAV Filters (Hendrik Leppkes, 2019)  | y | y
mdac27 | Microsoft Data Access Components 2.7 sp1 (Microsoft, 2006)  | y | y
mdac28 | Microsoft Data Access Components 2.8 sp1 (Microsoft, 2005)  | y | n
mdx | Managed DirectX (Microsoft, 2006)  | y | y
mfc100 | Visual C++ 2010 mfc100 library; part of vcrun2010 (Microsoft, 2010)  | y | y
mfc110 | Visual C++ 2012 mfc110 library; part of vcrun2012 (Microsoft, 2012)  | y | y
mfc120 | Visual C++ 2013 mfc120 library; part of vcrun2013 (Microsoft, 2013)  | y | y
mfc140 | Visual C++ 2015 mfc140 library; part of vcrun2015 (Microsoft, 2015)  | y | y
mfc40 | MS mfc40 (Microsoft Foundation Classes from win7sp1) (Microsoft, 1999)  | y | y
mfc42 | Visual C++ 6 SP4 mfc42 library; part of vcrun6 (Microsoft, 2000)  | y | y
mfc70 | Visual Studio (.NET) 2002 mfc70 library (Microsoft, 2006)  | y | y
mfc71 | Visual C++ 2003 mfc71 library; part of vcrun2003 (Microsoft, 2003)  | y | y
mfc80 | Visual C++ 2005 mfc80 library; part of vcrun2005 (Microsoft, 2011)  | y | y
mfc90 | Visual C++ 2008 mfc90 library; part of vcrun2008 (Microsoft, 2011)  | y | y
mf | MS Media Foundation (Microsoft, 2011)  | y | y
msacm32 | MS ACM32 (Microsoft, 2003)  | y | y
msasn1 | MS ASN1 (Microsoft, 2003)  | y | y
msctf | MS Text Service Module (Microsoft, 2003)  | y | y
msdelta | MSDelta differential compression library (Microsoft, 2011)  | y | y
msdxmocx | MS Windows Media Player 2 ActiveX control for VB6 (Microsoft, 1999)  | y | y
msflxgrd | MS FlexGrid Control (msflxgrd.ocx) (Microsoft, 2012)  | y | y
msftedit | Microsoft RichEdit Control (Microsoft, 2011)  | y | y
mshflxgd | MS Hierarchical FlexGrid Control (mshflxgd.ocx) (Microsoft, 2012)  | y | y
msls31 | MS Line Services (Microsoft, 2001)  | y | y
msmask | MS Masked Edit Control (Microsoft, 2009)  | y | y
mspatcha | MS mspatcha (Microsoft, 2004)  | y | y
msscript | MS Windows Script Control (Microsoft, 2004)  | y | y
msvcirt | Visual C++ 6 SP4 msvcirt library; part of vcrun6 (Microsoft, 2000)  | y | y
msvcrt40 | fixme (Microsoft, 2011)  | y | y
msxml3 | MS XML Core Services 3.0 (Microsoft, 2005)  | y | y
msxml4 | MS XML Core Services 4.0 (Microsoft, 2009)  | y | y
msxml6 | MS XML Core Services 6.0 sp2 (Microsoft, 2009)  | y | y
nuget | NuGet Package manager (Outercurve Foundation, 2013)  | y | y
ogg | OpenCodecs 0.85: FLAC, Speex, Theora, Vorbis, WebM (Xiph.Org Foundation, 2011)  | y | y
ole32 | MS ole32 Module (ole32.dll) (Microsoft, 2004)  | y | y
oleaut32 | MS oleaut32.dll (Microsoft, 2011)  | y | y
pdh | MS pdh.dll (Performance Data Helper) (Microsoft, 2011)  | y | y
peverify | MS peverify (from .NET 2.0 SDK) (Microsoft, 2006)  | y | y
physx | PhysX (Nvidia, 2014)  | y | y
pngfilt | pngfilt.dll (from winxp) (Microsoft, 2004)  | y | y
prntvpt | prntvpt.dll (Microsoft, 2011)  | y | y
python26 | Python interpreter 2.6.2 (Python Software Foundaton, 2009)  | y | y
python27 | Python interpreter 2.7.16 (Python Software Foundaton, 2019)  | y | y
qasf | qasf.dll (Microsoft, 2011)  | y | y
qcap | qcap.dll (Microsoft, 2011)  | y | y
qdvd | qdvd.dll (Microsoft, 2011)  | y | y
qedit | qedit.dll (Microsoft, 2011)  | y | y
quartz_feb2010 | quartz.dll (February 2010) (Microsoft, 2010)  | y | y
quartz | quartz.dll (Microsoft, 2011)  | y | y
quicktime72 | Apple QuickTime 7.2 (Apple, 2010)  | y | y
quicktime76 | Apple QuickTime 7.6 (Apple, 2010)  | y | y
riched20 | MS RichEdit Control 2.0 (riched20.dll) (Microsoft, 2004)  | y | y
riched30 | MS RichEdit Control 3.0 (riched20.dll, msls31.dll) (Microsoft, 2001)  | y | y
richtx32 | MS Rich TextBox Control 6.0 (Microsoft, 2012)  | y | y
sapi | MS Speech API (Microsoft, 2011)  | y | y
sdl | Simple DirectMedia Layer (Sam Lantinga, 2012)  | y | y
secur32 | MS Security Support Provider Interface (Microsoft, 2011)  | y | y
setupapi | MS Setup API (Microsoft, 2004)  | y | y
shockwave | Shockwave (Adobe, 2018)  | y | y
speechsdk | MS Speech SDK 5.1 (Microsoft, 2009)  | y | y
tabctl32 | Microsoft Tabbed Dialog Control 6.0 (tabctl32.ocx) (Microsoft, 2012)  | y | y
updspapi | Windows Update Service API (Microsoft, 2004)  | y | y
urlmon | MS urlmon (Microsoft, 2011)  | y | y
usp10 | Uniscribe (Microsoft, 2011)  | y | y
vb2run | MS Visual Basic 2 runtime (Microsoft, 1993)  | y | y
vb3run | MS Visual Basic 3 runtime (Microsoft, 1998)  | y | y
vb4run | MS Visual Basic 4 runtime (Microsoft, 1998)  | y | y
vb5run | MS Visual Basic 5 runtime (Microsoft, 2001)  | y | y
vb6run | MS Visual Basic 6 runtime sp6 (Microsoft, 2004)  | y | y
vcrun2003 | Visual C++ 2003 libraries (mfc71,msvcp71,msvcr71) (Microsoft, 2003)  | y | y
vcrun2005 | Visual C++ 2005 libraries (mfc80,msvcp80,msvcr80) (Microsoft, 2011)  | y | y
vcrun2008 | Visual C++ 2008 libraries (mfc90,msvcp90,msvcr90) (Microsoft, 2011)  | y | y
vcrun2010 | Visual C++ 2010 libraries (mfc100,msvcp100,msvcr100) (Microsoft, 2010)  | y | y
vcrun2012 | Visual C++ 2012 libraries (atl110,mfc110,mfc110u,msvcp110,msvcr110,vcomp110) (Microsoft, 2012)  | y | y
vcrun2013 | Visual C++ 2013 libraries (mfc120,mfc120u,msvcp120,msvcr120,vcomp120) (Microsoft, 2013)  | y | y
vcrun2015 | Visual C++ 2015 libraries (concrt140.dll,mfc140.dll,mfc140u.dll,mfcm140.dll,mfcm140u.dll,msvcp140.dll,vcamp140.dll,vccorlib140.dll,vcomp140.dll,vcruntime140.dll) (Microsoft, 2015)  | y | y
vcrun2017 | Visual C++ 2017 libraries (concrt140.dll,mfc140.dll,mfc140u.dll,mfcm140.dll,mfcm140u.dll,msvcp140.dll,msvcp140_1.dll,msvcp140_2.dll,vcamp140.dll,vccorlib140.dll,vcomp140.dll,vcruntime140.dll) (Microsoft, 2017)  | y | y
vcrun2019 | Visual C++ 2015-2019 libraries (concrt140.dll,mfc140.dll,mfc140u.dll,mfcm140.dll,mfcm140u.dll,msvcp140.dll,msvcp140_1,msvcp140_2,vcamp140.dll,vccorlib140.dll,vcomp140.dll,vcruntime140.dll) (and vcruntime140_1.dll on win64) (Microsoft, 2019)  | y | y
vcrun6sp6 | Visual C++ 6 SP6 libraries (with fixes in ATL and MFC) (Microsoft, 2004)  | y | y
vcrun6 | Visual C++ 6 SP4 libraries (mfc42, msvcp60, msvcirt) (Microsoft, 2000)  | y | y
vjrun20 | MS Visual J# 2.0 SE libraries (requires dotnet20) (Microsoft, 2007)  | y | y
vulkanrt121412 | Vulkan Runtime 1.2.141.2 (LunarG, 2020)  | y | y
vulkanrt | Vulkan Runtime (latest) (LunarG, 2020)  | y | y
webio | MS Windows Web I/O (Microsoft, 2011)  | y | y
windowscodecs | MS Windows Imaging Component (Microsoft, 2006)  | y | y
winhttp | MS Windows HTTP Services (Microsoft, 2005)  | y | y
wininet | MS Windows Internet API (Microsoft, 2011)  | y | y
wininet_win2k | MS Windows Internet API (Microsoft, 2008)  | y | y
wmi | Windows Management Instrumentation (aka WBEM) Core 1.5 (Microsoft, 2000)  | y | n
wmp10 | Windows Media Player 10 (Microsoft, 2006)  | y | y
wmp11 | Windows Media Player 11 (Microsoft, 2007)  | y | y
wmp9 | Windows Media Player 9 (Microsoft, 2003)  | y | y
wmv9vcm | MS Windows Media Video 9 Video Compression Manager (Microsoft, 2013)  | y | y
wsh57 | MS Windows Script Host 5.7 (Microsoft, 2007)  | y | y
xact | MS XACT Engine (32-bit only) (Microsoft, 2010)  | y | y
xact_x64 | MS XACT Engine (64-bit only) (Microsoft, 2010)  | y | y
xinput | Microsoft XInput (Xbox controller support) (Microsoft, 2010)  | y | y
xmllite | MS xmllite dll (Microsoft, 2011)  | y | y
xna31 | MS XNA Framework Redistributable 3.1 (Microsoft, 2009)  | y | y
xna40 | MS XNA Framework Redistributable 4.0 (Microsoft, 2010)  | y | y
xvid | Xvid Video Codec (xvid.org, 2009)  | y | y


# The End