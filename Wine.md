# WINE - Windows Integration Not Emulation
* [Wine HQ https://www.winehq.org/](https://www.winehq.org/)
* [Wine Users Guild https://wiki.winehq.org/Wine_User%27s_Guide](https://wiki.winehq.org/Wine_User%27s_Guide)
* [Mono https://wiki.winehq.org/Mono](https://wiki.winehq.org/Mono)
* [Winetricks https://wiki.winehq.org/Winetricks](https://wiki.winehq.org/Winetricks)
* [Arch Linux Manjaro https://wiki.archlinux.org/index.php/Wine](https://wiki.archlinux.org/index.php/Wine)
* wine start 'C:\Games\Tron\tron.exe' or wine start /unix ~/installers/TronSetup.exe
* wine msiexec /i whatever.msi or wine start whatever.msi
* wine uninstaller
* WINEARCH win32 or win64
* WINEPREFIX default ~/.wine

I will try to fully explain how to use Wine and Mono on any Linux Distribution so you can run Windows applications.

To understand Wine you need to stop thinking in terms of a Windows System, or Windows Version, since Wine only knows one version of Windows,
you can configure it to say whatever version you want, but it does not change anything internally, only what it reports itself as,
as such instead of saying run a Window program in Linux, you say run a Wine program, since it is not being ran as a Windows Application,
but as a Wine Application, so you cannot do Microsoft Updates, since Wine is not Microsoft Code, Wine Libraries run in Linux mode and not Windows mode.

Window Intergration is achieved by writting all Windows DLL into code for Linux to run, so you do not want the Windows DLLs,
you want the Source code, but normally cannot get it, so Wine writes its own version of all Windows DLLs, 
so when you install a Windows application in Wine, it links all Windows Dlls to Wine Dlls, so only its own static libraries DLLs are left to link at run-time.

Wine deals with Applications on a per App basis at [Wine HQ App DB https://appdb.winehq.org/](https://appdb.winehq.org/),
you will want to search there before attempting to install any Windows Application, just to find out all you can first.

Wine can only run one version of Window yet report any version you configure it to say, so if you have some old Microsoft Programs from back in the 1 to 3.11 days,
or Windows 10, Wine runs them all the same way, if your software stops and states it will not run on this version of Windows, then run winecfg and change it to one it likes.

I tend to load everything and hope it works knowing that is the best I can ask for since it is Windows on Linux making it Winux,
but the Windows crowd Whined about it and how Wine was born, figuring out what library calls you need to handle is what Wine does, 
and I have installed [Saturn PCB Design Toolkit https://saturnpcb.com/pcb_toolkit/](https://saturnpcb.com/pcb_toolkit/) with no problems, it just works,
see instructuctions below, I am writing these instructions to install Electrionic Software,
it does not mean you need to, so edit anything you want.

Note that any text you see with a line through it or strike out characters,
this is due to Markdown converting the tilde key ~ into a strick out character,
in the context I am using it, it means the home folder path like /home/user-name, 
it should only do this if you have two tilde keys in a row,
in this case, it sees one at the beginning and one in another part of the same line and treats it incorrectly due to an older API, 
if you hight and copy it will work fine.

To install a Wine or Windows System in Linux you need to set two things, the Wine Architech called WINEARCH to win32 or win64,
and you need a Wine Prefix pointing to the folder where Wine is installed for that WINEARCH,
to keep it simple I will make 2 system folders called WINEPREFIX=~/win32 and WINEPREFIX=~/win64 and update the default ~/.wine.

There are Environment variables you can set, and others that must be set before running the session, so do not confuse them, the following is an Environment variable used by Wine:

* It makes it easier to use Environment Variables, Wine uses a few, and you need to understand them
* export tells the shell or terminal you run commands from to store a variable name in this case WINEARCH and set it = to a value like win32

```bash
export WINEARCH=win32; # could be win64

export WINEPREFIX=~/.wine; # could be win32 or win64 instead of .wine which is the default
```

You will see some code that looks like this: ${WINEARCH:-win32} the Environment variable is WINEARCH and if it does not = -,
where a dash - in this case means if it exists, the colon: is a test to see if it is set, in the above example it would be set to win32,
but in either case it would have, but if I wanted win64 I would do this ${WINEARCH:-win64},
but if ran the above example it would still equal win32, but if I did not set it, it would equal win64.

```bash
WINEARCH="${WINEARCH:-win32}" WINEPREFIX=${WINEPREFIX:-~/.wine} wine --version

WINEARCH="${WINEARCH:-win64}" WINEPREFIX=${WINEPREFIX:-~/.wine} wine --version
```

You need to pass them in on one line so they are in the same session (a session is a terminal command space in which the command was launched) like the following examples:

* Run wineboot --init only once to create the file system (it only adds and does not delete from what I have seen, so delete the folder if you want to start over) 
* Run winecfg to change which Windows Version is reported

```bash
WINEARCH=win32 WINEPREFIX=~/.wine wineboot --init

WINEARCH=win32 WINEPREFIX=~/.wine winecfg
```

In line Environment variables are ones on the same line WINEARCH=win32 WINEPREFIX=~/.wine winecfg, 
this overrides the Environment variables setting them to an absolote value,
a much better way of doing it.

You can make a Wine folder by runing where .wine is the default name,
you can use win32 and win64, or make one for just one application.

```bash
WINEARCH=win64 WINEPREFIX=~/.wine wineboot --init
```

For example I can create if I wanted to install Saturn PCB to its own Wine Folder:

```bash
WINEARCH=win64 WINEPREFIX=~/win64-saturn-pcb wineboot --init
```

The purpose of creating Wine folder is to ensure other apps do not cause this one to fail,
while at the same time adding overhead and disk space since you need to install all the software it needs,
so you need to figure out what solution works better for your needs,
in the case of Saturn PCB just reinstall it,
if that does not help, then the above solution of making its own folder is a better solution.

winetricks has two modes: -q or quiet, or the default which is not quiet.
You need to understand quiet, it means it will make all the decissions,
if you want to make those decissions you do not use the -q

```bash
WINEARCH=win32 WINEPREFIX=~/.wine winetricks -q;

# or one line like this

WINEARCH=win32 WINEPREFIX=~/.wine winecfg && WINEARCH=win32 WINEPREFIX=~/.wine wineboot --init && WINEARCH=win32 WINEPREFIX=~/.wine winetricks -q;
```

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

You have the option of using many different Windows Versions, but they are all the same version and only what it reports changes, so I will stick with Windows 7 the default.


WINEARCH can be set to win32 or win64, if it is not set it will be set to win64,
and the same with WINEPREFIX, it can be ~/.wine, ~/win32, or ~/win64, but if not set will default to ~/.wine which is the default for Linux.
This convention is only for the sh script, at run-time the variables WINEARCH and WINEPREFIX are set by the commands and passed into the wine app.

One thing to remember about wine is that it makes a folder where ever your WINEPREFIX points to, so if it points to ~/.wine,
the tilde or ~ character is replaced but /home/user-name/.wine,
and if it does not know the WINEARCH it will first look for what is passed in, 
then what the Environment Variables are set to,
it will use the OS default mode which will be win64 on an x64 machine, if running this script on a 32-bit machine you will need to change the default to win32.

When debugging you can use many commands to make it easier:

```bash
WINEDEBUG=warn+heap wine program_name or WINEDEBUG=heap wine program_name or WINEDEBUG=+all,-relay wine program_name
```

You can also specify what wine to run:

    env WINE=~/wine-git/wine sh winetricks mfc40 

The easiest way to run a Windows application is to create its own folder and only install apps it needs in that fold,
the Wine-Installer.sh is my version of a base Wine Installer for any application you can think of,
just modifiy the concepts to your needs. 

For example, if I wanted to install Kindle, you can see the instructions for Kindle in this Document,
but to make it easier for you to make a different version of it for a project, a simple bash file will work.

```bash
#!/bin/sh
thisArch;  thisArch=0; # 1=win32 or 0=win64
if [ "${thisArch}" -eq 1 ]; then
    WINEARCH=win32;
    WINEPREFIX=~/win32-kindle;
else
    WINEARCH=win64;
    WINEPREFIX=~/win64-kindle;
fi
WINEARCH="${WINEARCH:-win32}" WINEPREFIX=${WINEPREFIX:-~/.wine} wineboot --init;
WINEARCH="${WINEARCH:-win32}" WINEPREFIX=${WINEPREFIX:-~/.wine} winetricks -q kindle;
```

If you have any errors, the below might help to solve them, in time someone will fix this and you can ignore it,
Kindle installs to a differnt folder, you need to soft link them

* kindle install completed, but installed file ${WINEPREFIX:-~/win64-kindle}/dosdevices/c:/Program Files/Amazon/Kindle/Kindle.exe not found
This is where it installed it: 

    Exec=env WINEPREFIX=~/win64-kindle /usr/bin/wine "C:\\\\Program\\ Files\\ \\(x86\\)\\\\Amazon\\\\Kindle\\\\Kindle.exe" 

    Path=~/"win64-kindle/dosdevices/c:/Program Files (x86)/Amazon/Kindle/content"

* Note that content is located inside this folder.

Always make sure you do not delete your files, 
go into options in the menu and change your content location to be in your home folder or somewhere other than in a path that can be deleted.

In this example I install it without the -q option

```bash
#!/bin/sh
thisArch;  thisArch=0; # 1=win32 or 0=win64
if [ "${thisArch}" -eq 1 ]; then
    WINEARCH=win32;
    WINEPREFIX=~/win32-kindle;
else
    WINEARCH=win64;
    WINEPREFIX=~/win64-kindle;
fi
WINEARCH="${WINEARCH:-win32}" WINEPREFIX=${WINEPREFIX:-~/.wine} wineboot --init;
WINEARCH="${WINEARCH:-win32}" WINEPREFIX=${WINEPREFIX:-~/.wine} winetricks kindle;
```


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
sudo dpkg --add-architecture i386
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

Select your Windows version these instructions only use Windows 7 or the Default so make sure you set it after running the below commands
1. First run winetricks and pick default which should be "Select the default wineprefix"
2. The first time or before installing apps you will see a blue blank screen, this is normal, it will fill with desktop icons after they are installed.
3. Pick "Run winecfg" and make sure you pick the same Windows version, in this example Windows 7 (Default) in both dialog boxes, then cancel out twice to get back to the command line.

* Default can be set win32 or
```bash
export WINEARCH=win32; export WINEPREFIX=~/.wine;
WINEARCH=win32 WINEPREFIX=~/.wine wineboot --init
```
* or Default can be set win64
```bash
export WINEARCH=win64; export WINEPREFIX=~/.wine;
WINEARCH=win64 WINEPREFIX=~/.wine wineboot --init
```
 
* win32
```bash
export WINEARCH=win32; export WINEPREFIX=~/win32;
WINEARCH=win32 WINEPREFIX=~/win32 wineboot --init
```
* win64
```bash
export WINEARCH=win64; export WINEPREFIX=~/win64;
WINEARCH=win64 WINEPREFIX=~/win64 wineboot --init
```

# Step 3 Installation of Windows Libraries and applications 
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
WINEARCH=win32 WINEPREFIX=~/win32 winetricks vd=1920x1080 -q vcrun2008 vcrun2010 vcrun2019 gdiplus gdiplus_winxp corefonts dotnet40 dbghelp vcrun6 riched20 msxml6 python26 python27 native_oleaut32 galliumnine shockwave ffdshow icodecs quartz dirac amstream qasf qcap qdvd qedit directshow mdac28 wmi
WINEARCH=win32 WINEPREFIX=~/win32 winetricks vd=1920x1080 -q allfonts fontfix
```

win64

* mdac28 does not work on a 64-bit installation
* wmi    does not work on a 64-bit installation

```bash
WINEARCH=win64 WINEPREFIX=~/win64 winetricks vd=1920x1080 -q vcrun2008 vcrun2010 vcrun2019 gdiplus gdiplus_winxp corefonts dotnet40 dbghelp vcrun6 riched20 msxml6 python26 python27 native_oleaut32 galliumnine shockwave ffdshow icodecs quartz dirac amstream qasf qcap qdvd qedit directshow faudio
WINEARCH=win64 WINEPREFIX=~/win64 winetricks vd=1920x1080 -q allfonts fontfix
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

Example of how you uninstall an app using its Windows designation ID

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

# Installation of all things needed in Windows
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
WINEARCH=win32 WINEPREFIX=~/win32 winetricks vd=1920x1080 -q cnc_ddraw comctl32ocx comctl32 comdlg32ocx crypt32 d3dcompiler_47 d3drm d3dxof d3dcompiler_43 d3dx9 d9vk devenum dinput8 dinput dmband dmcompos dmime dmloader dmscript dmstyle dmsynth dmusic dmusic32 dsound dswave directmusic 3m_library 7zip urlmon usp10
WINEARCH=win32 WINEPREFIX=~/win32 winetricks vd=1920x1080 -q cinepak cmake colorprofile wsh57 controlpad controlspy emu8086 mozillabuild firefox fontxplorer itircl itss hhw iceweasel irfanview mpc mspaint nook npp ollydbg201 openwatcom protectionid dxvk esent ffdshow filever directplay sapi sdl secur32 setupapi tabctl32 updspapi

WINEARCH=win32 WINEPREFIX=~/win32 winetricks vd=1920x1080 -q adobe_diged4
```

* win64
```bash
WINEARCH=win64 WINEPREFIX=~/win64 winetricks vd=1920x1080 -q ole32 oleaut32 comctl32ocx comctl32 comdlg32ocx crypt32 cabinet cmd mf mfc40 mfc42 mfc70 mfc71 mfc80 mfc90 mfc100 mfc110 mfc120 mfc140 msls31 msvcrt40 msasn1 msflxgrd msftedit mshflxgd msmask mspatcha msscript msacm32 msvcirt msctf msdelta msdxmocx vb2run vb3run vb4run vb5run vb6run vcrun2003 riched20 riched30 richtx32 sapi sdl secur32 setupapi cnc_ddraw
WINEARCH=win64 WINEPREFIX=~/win64 winetricks vd=1920x1080 -q pngfilt prntvpt tabctl32 updspapi urlmon usp10 webio mdx ogg ogg pdh dxtrans dmband dmcompos dmime dmloader dmscript dmstyle dmsynth dmusic dmusic32 directmusic directplay dxvk esent filever colorprofile directx9 glidewrapper glut vulkanrt gmdls hid iertutil fontxplorer itircl itss hhw controlpad controlspy
WINEARCH=win64 WINEPREFIX=~/win64 winetricks vd=1920x1080 -q cinepak amstream atmlib avifil32 binkw32 d3dcompiler_47 d3drm d3dx11_43 d3dx9 d3dxof d3dcompiler_43 d9vk dotnet_verifier dpvoice dsdmo dsound dswave dx8vb devenum dinput8 dinput 3m_library 7zip adobe_diged4 autohotkey cmake wsh57 emu8086 mozillabuild firefox iceweasel irfanview mpc nook npp ollydbg201 openwatcom protectionid mspaint
WINEARCH=win64 WINEPREFIX=~/win64 winetricks vd=1920x1080 -q fontfix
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

# Saturn PCB Design Toolkit
This software is something incredable for Electronic Designers working on a PCB.

This just works, download it, double click in your File Explorier and install it, the links work after that.

* Download to ~/Downloads [Saturn PCB Design Toolkit https://saturnpcb.com/pcb_toolkit/](https://saturnpcb.com/pcb_toolkit/)
```bash
cd ~/Downloads
```
 
```bash
WINEARCH="${WINEARCH:-win64}" WINEPREFIX=${WINEPREFIX:-~/win64-saturn-pcb} wine ~/Downloads/Saturn_PCB_Toolkit_V8.02_Setup.exe
```


# Circuit Maker
Circuit Maker is a community driven project based on Windows with the very intent to try to get it to work in Wine,
so far I have got it to install, and the errors I got I know I can fix, but still working on a good script to install it.

You will need to make a legimate email verified account in order to download it,
the reason is due to it being a Community Driven Project meaning you need to be a Member of that Community.

The software is free to use, and from everything I have heard great, so I will try to make this work.

* Environment
```bash
echo "WINEARCH=${WINEARCH} and WINEPREFIX=${WINEPREFIX}"
```
* Default
```bash
env WINEPREFIX=~/win64-circuitmaker /usr/bin/wine C:\\windows\\command\\start.exe /Unix ~/win64-circuitmaker/dosdevices/c:/ProgramData/Microsoft/Windows/Start\ Menu/CircuitMaker.lnk
```

* To download the latest version of Circuit Maker to Downloads folder [Download https://circuitmaker.com/installer-download](https://circuitmaker.com/installer-download)

```bash
cd ~/Downloads
```
 
```bash
WINEARCH="${WINEARCH:-win64}" WINEPREFIX=${WINEPREFIX:-~/win64-circuitmaker} wine ~/Downloads/CircuitMakerSetup.exe
# Not sure if this gets called during install, if you have issues run it again
WINEARCH="${WINEARCH:-win64}" WINEPREFIX=${WINEPREFIX:-~/win64-circuitmaker} wine msiexec /i ~/win64-circuitmaker/drive_c/Program Files/Altium/CM/System/Installation/TeighaX_Setup_3.9.0.msi
```

# Wine Matrix
Application Name | Application Description | win32 | win64
---------------- | ----------------------- | ----- | -------
3m_library | 3M Cloud Library (3M Company, 2015) | Y | Y
7zip | 7-Zip 19.00 (Igor Pavlov, 2019) | Y | Y
adobe_diged4 | Adobe Digital Editions 4.5 (Adobe, 2015) | Y | Y
adobe_diged | Adobe Digital Editions 1.7 (Adobe, 2011) | Y | Y
autohotkey | AutoHotKey (autohotkey.org, 2010) | Y | Y
busybox | BusyBox FRP-2121 (Ron Yorston / Busybox authors, 2015) | Y | Y
cmake | CMake 2.8 (Kitware, 2013) | Y | Y
colorprofile | Standard RGB color profile (Microsoft, 2005) | Y | Y
controlpad | MS ActiveX Control Pad (Microsoft, 1997) | Y | Y
controlspy | Control Spy 6 (Microsoft, 2005) | Y | Y
dotnet20sdk | MS .NET 2.0 SDK (Microsoft, 2006) | Y | Y
dxsdk_jun2010 | MS DirectX SDK, June 2010 (developers only) (Microsoft, 2010) | Y | Y
dxsdk_nov2006 | MS DirectX SDK, November 2006 (developers only) (Microsoft, 2006) | Y | Y
emu8086 | emu8086 (emu8086.com, 2015) | Y | Y
ev3 | Lego Mindstorms EV3 Home Edition (Lego, 2014) | Y | Y
firefox | Firefox 51.0 (Mozilla, 2017) | Y | Y
fontxplorer | Font Xplorer 1.2.2 (Moon Software, 2001) | Y | Y
foobar2000 | foobar2000 v1.4 (Peter Pawlowski, 2018) | Y | Y
hhw | HTML Help Workshop (Microsoft, 2000) | Y | Y
iceweasel | GNU Icecat 31.7.0 (GNU Foundation, 2015) | Y | Y
irfanview | Irfanview (Irfan Skiljan, 2016) | Y | Y
kindle | Amazon Kindle (Amazon, 2017) | Y | Y
kobo | Kobo e-book reader (Kobo, 2011) | Y | Y
mingw | Minimalist GNU for Windows, including GCC for Windows (GNU, 2013) | Y | Y
mozillabuild | Mozilla build environment (Mozilla Foundation, 2015) | Y | Y
mpc | Media Player Classic - Home Cinema (doom9 folks, 2014) | Y | Y
mspaint | MS Paint (Microsoft, 2010) | Y | Y
mt4 | Meta Trader 4 (, 2005) | Y | Y
njcwp_trial | NJStar Chinese Word Processor trial (NJStar, 2015) | Y | Y
njjwp_trial | NJStar Japanese Word Processor trial (NJStar, 2009) | Y | Y
nook | Nook for PC (e-book reader) (Barnes & Noble, 2011) | Y | Y
npp | Notepad++ (Don Ho, 2019) | Y | Y
office2003pro | Microsoft Office 2003 Professional (Microsoft, 2002) | Y | Y
office2007pro | Microsoft Office 2007 Professional (Microsoft, 2006) | Y | Y
office2013pro | Microsoft Office 2013 Professional (Microsoft, 2013) | Y | Y
ollydbg110 | OllyDbg (ollydbg.de, 2004) | Y | Y
ollydbg200 | OllyDbg (ollydbg.de, 2010) | Y | Y
ollydbg201 | OllyDbg (ollydbg.de, 2013) | Y | Y
openwatcom | Open Watcom C/C++ compiler (can compile win16 code!) (Watcom, 2010) | Y | Y
protectionid | Protection ID (CDKiLLER & TippeX, 2016) | Y | Y
psdk2003 | MS Platform SDK 2003 (Microsoft, 2003) | Y | Y
psdkwin71 | MS Windows 7.1 SDK (Microsoft, 2010) | Y | Y
qqintl | QQ International Instant Messenger 2.11 (Tencent, 2014) | Y | Y
qq | QQ 8.9.6(Chinese chat app) (Tencent, 2017) | Y | Y
safari | Safari (Apple, 2010) | Y | Y
sketchup | SketchUp 8 (Google, 2012) | Y | Y
steam | Steam (Valve, 2010) | Y | Y
uplay | Uplay (Ubisoft, 2013) | Y | Y
utorrent3 | µTorrent 3.4 (BitTorrent, 2011) | Y | Y
utorrent | µTorrent 2.2.1 (BitTorrent, 2011) | Y | Y
vc2005expresssp1 | MS Visual C++ 2005 Express SP1 (Microsoft, 2007) | Y | Y
vc2005express | MS Visual C++ 2005 Express (Microsoft, 2005) | Y | Y
vc2005trial | MS Visual C++ 2005 Trial (Microsoft, 2005) | Y | Y
vc2008express | MS Visual C++ 2008 Express (Microsoft, 2008) | Y | Y
vc2010express | MS Visual C++ 2010 Express (Microsoft, 2010) | Y | Y
vlc | VLC media player 2.2.1 (VideoLAN, 2015) | Y | Y
vstools2019 | MS Visual Studio Build Tools 2019 (Microsoft, 2019) | Y | Y
vulkansdk121412 | Vulkan SDK 1.2.141.2 (developers only) (LunarG, 2020) | Y | Y
vulkansdk | Vulkan SDK (latest) (developers only) (LunarG, 2018) | Y | Y
winamp | Winamp (Radionomy (AOL (Nullsoft)), 2013) | Y | Y
wme9 | MS Windows Media Encoder 9 (broken in Wine) (Microsoft, 2002) | Y | Y

* Library

Library DLL | Description of Library DLL Date | win32 | win64
----------- | ------------------------------- | ----- | -----
allcodecs | All codecs except wmp (various, 1995-2009) | Y | Y
amstream | MS amstream.dll (Microsoft, 2011) | Y | Y
art2k7min | MS Access 2007 runtime (Microsoft, 2007) | Y | Y
art2kmin | MS Access 2000 runtime (Microsoft, 2000) | Y | Y
atmlib | Adobe Type Manager (Adobe, 2009) | Y | Y
avifil32 | MS avifil32 (Microsoft, 2004) | Y | Y
binkw32 | RAD Game Tools binkw32.dll (RAD Game Tools, Inc., 2000) | Y | Y
cabinet | Microsoft cabinet.dll (Microsoft, 2002) | Y | Y
cinepak | Cinepak Codec (Radius, 1995) | Y | Y
cmd | MS cmd.exe (Microsoft, 2004) | Y | Y
cnc_ddraw | Reimplentation of ddraw for CnC games (CnCNet, 2020) | Y | Y
comctl32ocx | MS comctl32.ocx and mscomctl.ocx, comctl32 (Microsoft, 2012) | Y | Y
comctl32 | MS common controls 5.80 (Microsoft, 2001) | Y | Y
comdlg32ocx | Common Dialog ActiveX Control for VB6 (Microsoft, 2012) | Y | Y
crypt32 | MS crypt32 (Microsoft, 2004) | Y | Y
d3dcompiler_42 | MS d3dcompiler_42.dll (Microsoft, 2010) | Y | Y
d3dcompiler_43 | MS d3dcompiler_43.dll (Microsoft, 2010) | Y | Y
d3dcompiler_46 | MS d3dcompiler_46.dll (Microsoft, 2010) | Y | Y
d3dcompiler_47 | MS d3dcompiler_47.dll (Microsoft, FIXME) | Y | Y
d3drm | MS d3drm.dll (Microsoft, 2010) | Y | Y
d3dx10_43 | MS d3dx10_43.dll (Microsoft, 2010) | Y | Y
d3dx10 | MS d3dx10_??.dll from DirectX user redistributable (Microsoft, 2010) | Y | Y
d3dx11_42 | MS d3dx11_42.dll (Microsoft, 2010) | Y | Y
d3dx11_43 | MS d3dx11_43.dll (Microsoft, 2010) | Y | Y
d3dx9_24 | MS d3dx9_24.dll (Microsoft, 2010) | Y | Y
d3dx9_25 | MS d3dx9_25.dll (Microsoft, 2010) | Y | Y
d3dx9_26 | MS d3dx9_26.dll (Microsoft, 2010) | Y | Y
d3dx9_27 | MS d3dx9_27.dll (Microsoft, 2010) | Y | Y
d3dx9_28 | MS d3dx9_28.dll (Microsoft, 2010) | Y | Y
d3dx9_29 | MS d3dx9_29.dll (Microsoft, 2010) | Y | Y
d3dx9_30 | MS d3dx9_30.dll (Microsoft, 2010) | Y | Y
d3dx9_31 | MS d3dx9_31.dll (Microsoft, 2010) | Y | Y
d3dx9_32 | MS d3dx9_32.dll (Microsoft, 2010) | Y | Y
d3dx9_33 | MS d3dx9_33.dll (Microsoft, 2010) | Y | Y
d3dx9_34 | MS d3dx9_34.dll (Microsoft, 2010) | Y | Y
d3dx9_35 | MS d3dx9_35.dll (Microsoft, 2010) | Y | Y
d3dx9_36 | MS d3dx9_36.dll (Microsoft, 2010) | Y | Y
d3dx9_37 | MS d3dx9_37.dll (Microsoft, 2010) | Y | Y
d3dx9_38 | MS d3dx9_38.dll (Microsoft, 2010) | Y | Y
d3dx9_39 | MS d3dx9_39.dll (Microsoft, 2010) | Y | Y
d3dx9_40 | MS d3dx9_40.dll (Microsoft, 2010) | Y | Y
d3dx9_41 | MS d3dx9_41.dll (Microsoft, 2010) | Y | Y
d3dx9_42 | MS d3dx9_42.dll (Microsoft, 2010) | Y | Y
d3dx9_43 | MS d3dx9_43.dll (Microsoft, 2010) | Y | Y
d3dx9 | MS d3dx9_??.dll from DirectX 9 redistributable (Microsoft, 2010) | Y | Y
d3dxof | MS d3dxof.dll from DirectX user redistributable (Microsoft, 2010) | Y | Y
d9vk010 | Vulkan-based (0.10) (Joshua Ashton, 2019) | Y | Y
d9vk011 | Vulkan-based (0.11) (Joshua Ashton, 2019) | Y | Y
d9vk012 | Vulkan-based (0.12) (Joshua Ashton, 2019) | Y | Y
d9vk013f | Vulkan-based (0.13f) (Joshua Ashton, 2019) | Y | Y
d9vk013 | Vulkan-based (0.13) (Joshua Ashton, 2019) | Y | Y
d9vk020 | Vulkan-based (0.20) (Joshua Ashton, 2019) | Y | Y
d9vk021 | Vulkan-based (0.21) (Joshua Ashton, 2019) | Y | Y
d9vk022 | Vulkan-based (0.22) (Joshua Ashton, 2019) | Y | Y
d9vk030 | Vulkan-based (0.30) (Joshua Ashton, 2019) | Y | Y
d9vk040 | Vulkan-based (0.40.1) (Joshua Ashton, 2019) | Y | Y
d9vk | Vulkan-based (latest) (Joshua Ashton, 2019) | Y | Y
dbghelp | MS dbghelp (Microsoft, 2008) | Y | Y
devenum | MS devenum.dll from DirectX user redistributable (Microsoft, 2010) | Y | Y
dinput8 | MS DirectInput 8 from DirectX user redistributable (Microsoft, 2010) | Y | Y
dinput | MS dinput.dll; breaks mouse, use only on Rayman 2 etc. (Microsoft, 2010) | Y | Y
dirac | The Dirac directshow filter v1.0.2 (Dirac, 2009) | Y | Y
directmusic | MS DirectMusic from DirectX user redistributable (Microsoft, 2010) | Y | Y
directplay | MS DirectPlay from DirectX user redistributable (Microsoft, 2010) | Y | Y
directshow | DirectShow runtime DLLs (Microsoft, 2011) | Y | Y
directx9 | MS DirectX 9 (Deprecated) (Microsoft, 2010) | Y | Y
dmband | MS dmband.dll from DirectX user redistributable (Microsoft, 2010) | Y | Y
dmcompos | MS dmcompos.dll from DirectX user redistributable (Microsoft, 2010) | Y | Y
dmime | MS dmime.dll from DirectX user redistributable (Microsoft, 2010) | Y | Y
dmloader | MS dmloader.dll from DirectX user redistributable (Microsoft, 2010) | Y | Y
dmscript | MS dmscript.dll from DirectX user redistributable (Microsoft, 2010) | Y | Y
dmstyle | MS dmstyle.dll from DirectX user redistributable (Microsoft, 2010) | Y | Y
dmsynth | MS dmsynth.dll from DirectX user redistributable (Microsoft, 2010) | Y | Y
dmusic32 | MS dmusic32.dll from DirectX user redistributable (Microsoft, 2006) | Y | Y
dmusic | MS dmusic.dll from DirectX user redistributable (Microsoft, 2010) | Y | Y
dotnet11sp1 | MS .NET 1.1 SP1 (Microsoft, 2004) | Y | Y
dotnet11 | MS .NET 1.1 (Microsoft, 2003) | Y | Y
dotnet20sp1 | MS .NET 2.0 SP1 (Microsoft, 2008) | Y | Y
dotnet20sp2 | MS .NET 2.0 SP2 (Microsoft, 2009) | Y | Y
dotnet20 | MS .NET 2.0 (Microsoft, 2006) | Y | Y
dotnet30sp1 | MS .NET 3.0 SP1 (Microsoft, 2007) | Y | Y
dotnet30 | MS .NET 3.0 (Microsoft, 2006) | Y | Y
dotnet35sp1 | MS .NET 3.5 SP1 (Microsoft, 2008) | Y | Y
dotnet35 | MS .NET 3.5 (Microsoft, 2007) | Y | Y
dotnet40_kb2468871 | MS .NET 4.0 KB2468871 (Microsoft, 2011) | Y | Y
dotnet40 | MS .NET 4.0 (Microsoft, 2011) | Y | Y
dotnet452 | MS .NET 4.5.2 (Microsoft, 2012) | Y | Y
dotnet45 | MS .NET 4.5 (Microsoft, 2012) | Y | Y
dotnet461 | MS .NET 4.6.1 (Microsoft, 2015) | Y | Y
dotnet462 | MS .NET 4.6.2 (Microsoft, 2016) | Y | Y
dotnet46 | MS .NET 4.6 (Microsoft, 2015) | Y | Y
dotnet471 | MS .NET 4.7.1 (Microsoft, 2017) | Y | Y
dotnet472 | MS .NET 4.7.2 (Microsoft, 2018) | Y | Y
dotnet48 | MS .NET 4.8 (Microsoft, 2019) | Y | Y
dotnetcore2 | MS .NET Core Runtime 2.1 LTS (Microsoft, 2020) | Y | Y
dotnetcore3 | MS .NET Core Runtime 3.1 LTS (Microsoft, 2020) | Y | Y
dotnetcoredesktop3 | MS .NET Core Desktop Runtime 3.1 LTS (Microsoft, 2020) | Y | Y
dotnet_verifier | MS .NET Verifier (Microsoft, 2016) | Y | Y
dpvoice | Microsoft dpvoice dpvvox dpvacm Audio dlls (Microsoft, 2002) | Y | Y
dsdmo | MS dsdmo.dll (Microsoft, 2010) | Y | Y
dsound | MS DirectSound from DirectX user redistributable (Microsoft, 2010) | Y | Y
dswave | MS dswave.dll from DirectX user redistributable (Microsoft, 2010) | Y | Y
dx8vb | MS dx8vb.dll from DirectX 8.1 runtime (Microsoft, 2001) | Y | Y
dxdiagn_feb2010 | DirectX Diagnostic Library (February 2010) (Microsoft, 2010) | Y | Y
dxdiagn | DirectX Diagnostic Library (Microsoft, 2011) | Y | Y
dxdiag | DirectX Diagnostic Tool (Microsoft, 2010) | Y | Y
dxtrans | MS dxtrans.dll (Microsoft, 2002) | Y | Y
dxvk054 | Vulkan-based D3D11 (0.54) (Philip Rebohle, 2017) | Y | Y
dxvk060 | Vulkan-based D3D11 (0.60) (Philip Rebohle, 2017) | Y | Y
dxvk061 | Vulkan-based D3D11 (0.61) (Philip Rebohle, 2017) | Y | Y
dxvk062 | Vulkan-based D3D11 (0.62) (Philip Rebohle, 2017) | Y | Y
dxvk063 | Vulkan-based D3D11 (0.63) (Philip Rebohle, 2017) | Y | Y
dxvk064 | Vulkan-based D3D11 (0.64) (Philip Rebohle, 2017) | Y | Y
dxvk065 | Vulkan-based D3D11 (0.65) (Philip Rebohle, 2017) | Y | Y
dxvk070 | Vulkan-based D3D10/D3D11 (0.70) (Philip Rebohle, 2017) | Y | Y
dxvk071 | Vulkan-based D3D10/D3D11 (0.71) (Philip Rebohle, 2017) | Y | Y
dxvk072 | Vulkan-based D3D10/D3D11 (0.72) (Philip Rebohle, 2017) | Y | Y
dxvk080 | Vulkan-based D3D10/D3D11 (0.80) (Philip Rebohle, 2017) | Y | Y
dxvk081 | Vulkan-based D3D10/D3D11 (0.81) (Philip Rebohle, 2017) | Y | Y
dxvk090 | Vulkan-based D3D10/D3D11 (0.90) (Philip Rebohle, 2017) | Y | Y
dxvk091 | Vulkan-based D3D10/D3D11 (0.91) (Philip Rebohle, 2017) | Y | Y
dxvk092 | Vulkan-based D3D10/D3D11 (0.92) (Philip Rebohle, 2017) | Y | Y
dxvk093 | Vulkan-based D3D10/D3D11 (0.93) (Philip Rebohle, 2017) | Y | Y
dxvk094 | Vulkan-based D3D10/D3D11 (0.94) (Philip Rebohle, 2017) | Y | Y
dxvk095 | Vulkan-based D3D10/D3D11 (0.95) (Philip Rebohle, 2017) | Y | Y
dxvk096 | Vulkan-based D3D10/D3D11 (0.96) (Philip Rebohle, 2017) | Y | Y
dxvk100 | Vulkan-based D3D10/D3D11 (1.0) (Philip Rebohle, 2017) | Y | Y
dxvk101 | Vulkan-based D3D10/D3D11 (1.0.1) (Philip Rebohle, 2017) | Y | Y
dxvk102 | Vulkan-based D3D10/D3D11 (1.0.2) (Philip Rebohle, 2017) | Y | Y
dxvk103 | Vulkan-based D3D10/D3D11 (1.0.3) (Philip Rebohle, 2017) | Y | Y
dxvk111 | Vulkan-based D3D10/D3D11 (1.1.1) (Philip Rebohle, 2017) | Y | Y
dxvk120 | Vulkan-based D3D10/D3D11 (1.2) (Philip Rebohle, 2017) | Y | Y
dxvk121 | Vulkan-based D3D10/D3D11 (1.2.1) (Philip Rebohle, 2017) | Y | Y
dxvk122 | Vulkan-based D3D10/D3D11 (1.2.2) (Philip Rebohle, 2017) | Y | Y
dxvk123 | Vulkan-based D3D10/D3D11 (1.2.3) (Philip Rebohle, 2017) | Y | Y
dxvk130 | Vulkan-based D3D10/D3D11 (1.3) (Philip Rebohle, 2017) | Y | Y
dxvk131 | Vulkan-based D3D10/D3D11 (1.3.1) (Philip Rebohle, 2017) | Y | Y
dxvk132 | Vulkan-based D3D10/D3D11 (1.3.2) (Philip Rebohle, 2017) | Y | Y
dxvk133 | Vulkan-based D3D10/D3D11 (1.3.3) (Philip Rebohle, 2017) | Y | Y
dxvk134 | Vulkan-based D3D10/D3D11 (1.3.4) (Philip Rebohle, 2017) | Y | Y
dxvk140 | Vulkan-based D3D10/D3D11 (1.4) (Philip Rebohle, 2017) | Y | Y
dxvk141 | Vulkan-based D3D10/D3D11 (1.4.1) (Philip Rebohle, 2017) | Y | Y
dxvk142 | Vulkan-based D3D10/D3D11 (1.4.2) (Philip Rebohle, 2017) | Y | Y
dxvk143 | Vulkan-based D3D10/D3D11 (1.4.3) (Philip Rebohle, 2017) | Y | Y
dxvk144 | Vulkan-based D3D10/D3D11 (1.4.4) (Philip Rebohle, 2017) | Y | Y
dxvk145 | Vulkan-based D3D10/D3D11 (1.4.5) (Philip Rebohle, 2017) | Y | Y
dxvk146 | Vulkan-based D3D10/D3D11 (1.4.6) (Philip Rebohle, 2017) | Y | Y
dxvk150 | Vulkan-based (1.5) (Philip Rebohle, 2017) | Y | Y
dxvk151 | Vulkan-based (1.5.1) (Philip Rebohle, 2017) | Y | Y
dxvk152 | Vulkan-based (1.5.2) (Philip Rebohle, 2017) | Y | Y
dxvk153 | Vulkan-based (1.5.3) (Philip Rebohle, 2017) | Y | Y
dxvk154 | Vulkan-based (1.5.4) (Philip Rebohle, 2017) | Y | Y
dxvk155 | Vulkan-based (1.5.5) (Philip Rebohle, 2017) | Y | Y
dxvk160 | Vulkan-based (1.6) (Philip Rebohle, 2017) | Y | Y
dxvk161 | Vulkan-based (1.6.1) (Philip Rebohle, 2017) | Y | Y
dxvk170 | Vulkan-based (1.7) (Philip Rebohle, 2017) | Y | Y
dxvk171 | Vulkan-based (1.7.1) (Philip Rebohle, 2017) | Y | Y
dxvk172 | Vulkan-based (1.7.2) (Philip Rebohle, 2017) | Y | Y
dxvk173 | Vulkan-based (1.7.3) (Philip Rebohle, 2017) | Y | Y
dxvk180 | Vulkan-based (1.8) (Philip Rebohle, 2017) | Y | Y
dxvk | Vulkan-based (latest) (Philip Rebohle, 2017) | Y | Y
esent | MS Extensible Storage Engine (Microsoft, 2011) | Y | Y
faudio1901 | FAudio (19.01) (Kron4ek, 2019) | N | Y
faudio1902 | FAudio (19.02) (Kron4ek, 2019) | N | Y
faudio1903 | FAudio (19.03) (Kron4ek, 2019) | N | Y
faudio1904 | FAudio (19.04) (Kron4ek, 2019) | N | Y
faudio1905 | FAudio (19.05) (Kron4ek, 2019) | N | Y
faudio190607 | FAudio (19.06.07) (Kron4ek, 2019) | N | Y
faudio1906 | FAudio (19.06) (Kron4ek, 2019) | N | Y
faudio | FAudio (latest) (Kron4ek, 2019) | N | Y
ffdshow | ffdshow video codecs (doom9 folks, 2010) | Y | Y
filever | Microsoft's filever, for dumping file version info (Microsoft, 20??) | Y | Y
galliumnine02 | Gallium Nine Standalone (v0.2) (Gallium Nine Team, 2019) | Y | Y
galliumnine03 | Gallium Nine Standalone (v0.3) (Gallium Nine Team, 2019) | Y | Y
galliumnine04 | Gallium Nine Standalone (v0.4) (Gallium Nine Team, 2019) | Y | Y
galliumnine05 | Gallium Nine Standalone (v0.5) (Gallium Nine Team, 2019) | Y | Y
galliumnine06 | Gallium Nine Standalone (v0.6) (Gallium Nine Team, 2020) | Y | Y
galliumnine07 | Gallium Nine Standalone (v0.7) (Gallium Nine Team, 2020) | Y | Y
galliumnine | Gallium Nine Standalone (latest) (Gallium Nine Team, 2019) | Y | Y
gdiplus | MS GDI+ (Microsoft, 2011) | Y | Y
gdiplus_winxp | MS GDI+ (Microsoft, 2009) | Y | Y
gfw | MS Games For Windows Live (xlive.dll) (Microsoft, 2008) | Y | Y
glidewrapper | GlideWrapper (Rolf Neuberger, 2005) | Y | Y
glut | The glut utility library for OpenGL (Mark J. Kilgard, 2001) | Y | Y
gmdls | General MIDI DLS Collection (Microsoft / Roland, 1999) | Y | Y
hid | MS hid (Microsoft, 2003) | Y | Y
icodecs | Indeo codecs (Intel, 1998) | Y | Y
ie6 | Internet Explorer 6 (Microsoft, 2002) | Y | Y
ie7 | Internet Explorer 7 (Microsoft, 2008) | Y | Y
ie8_kb2936068 | Cumulative Security Update for Internet Explorer 8 (Microsoft, 2014) | Y | Y
ie8 | Internet Explorer 8 (Microsoft, 2009) | Y | Y
iertutil | MS Runtime Utility (Microsoft, 2011) | Y | Y
itircl | MS itircl.dll (Microsoft, 1999) | Y | Y
itss | MS itss.dll (Microsoft, 1999) | Y | Y
jet40 | MS Jet 4.0 Service Pack 8 (Microsoft, 2003) | Y | Y
l3codecx | MPEG Layer-3 Audio Codec for Microsoft DirectShow (Microsoft, 2010) | Y | Y
lavfilters702 | LAV Filters 0.70.2 (Hendrik Leppkes, 2017) | Y | Y
lavfilters | LAV Filters (Hendrik Leppkes, 2019) | Y | Y
mdac27 | Microsoft Data Access Components 2.7 sp1 (Microsoft, 2006) | Y | Y
mdac28 | Microsoft Data Access Components 2.8 sp1 (Microsoft, 2005) | Y | N
mdx | Managed DirectX (Microsoft, 2006) | Y | Y
mfc100 | Visual C++ 2010 mfc100 library; part of vcrun2010 (Microsoft, 2010) | Y | Y
mfc110 | Visual C++ 2012 mfc110 library; part of vcrun2012 (Microsoft, 2012) | Y | Y
mfc120 | Visual C++ 2013 mfc120 library; part of vcrun2013 (Microsoft, 2013) | Y | Y
mfc140 | Visual C++ 2015 mfc140 library; part of vcrun2015 (Microsoft, 2015) | Y | Y
mfc40 | MS mfc40 (Microsoft Foundation Classes from win7sp1) (Microsoft, 1999) | Y | Y
mfc42 | Visual C++ 6 SP4 mfc42 library; part of vcrun6 (Microsoft, 2000) | Y | Y
mfc70 | Visual Studio (.NET) 2002 mfc70 library (Microsoft, 2006) | Y | Y
mfc71 | Visual C++ 2003 mfc71 library; part of vcrun2003 (Microsoft, 2003) | Y | Y
mfc80 | Visual C++ 2005 mfc80 library; part of vcrun2005 (Microsoft, 2011) | Y | Y
mfc90 | Visual C++ 2008 mfc90 library; part of vcrun2008 (Microsoft, 2011) | Y | Y
mf | MS Media Foundation (Microsoft, 2011) | Y | Y
msacm32 | MS ACM32 (Microsoft, 2003) | Y | Y
msasn1 | MS ASN1 (Microsoft, 2003) | Y | Y
msctf | MS Text Service Module (Microsoft, 2003) | Y | Y
msdelta | MSDelta differential compression library (Microsoft, 2011) | Y | Y
msdxmocx | MS Windows Media Player 2 ActiveX control for VB6 (Microsoft, 1999) | Y | Y
msflxgrd | MS FlexGrid Control (msflxgrd.ocx) (Microsoft, 2012) | Y | Y
msftedit | Microsoft RichEdit Control (Microsoft, 2011) | Y | Y
mshflxgd | MS Hierarchical FlexGrid Control (mshflxgd.ocx) (Microsoft, 2012) | Y | Y
msls31 | MS Line Services (Microsoft, 2001) | Y | Y
msmask | MS Masked Edit Control (Microsoft, 2009) | Y | Y
mspatcha | MS mspatcha (Microsoft, 2004) | Y | Y
msscript | MS Windows Script Control (Microsoft, 2004) | Y | Y
msvcirt | Visual C++ 6 SP4 msvcirt library; part of vcrun6 (Microsoft, 2000) | Y | Y
msvcrt40 | fixme (Microsoft, 2011) | Y | Y
msxml3 | MS XML Core Services 3.0 (Microsoft, 2005) | Y | Y
msxml4 | MS XML Core Services 4.0 (Microsoft, 2009) | Y | Y
msxml6 | MS XML Core Services 6.0 sp2 (Microsoft, 2009) | Y | Y
nuget | NuGet Package manager (Outercurve Foundation, 2013) | Y | Y
ogg | OpenCodecs 0.85: FLAC, Speex, Theora, Vorbis, WebM (Xiph.Org Foundation, 2011) | Y | Y
ole32 | MS ole32 Module (ole32.dll) (Microsoft, 2004) | Y | Y
oleaut32 | MS oleaut32.dll (Microsoft, 2011) | Y | Y
pdh | MS pdh.dll (Performance Data Helper) (Microsoft, 2011) | Y | Y
peverify | MS peverify (from .NET 2.0 SDK) (Microsoft, 2006) | Y | Y
physx | PhysX (Nvidia, 2014) | Y | Y
pngfilt | pngfilt.dll (from winxp) (Microsoft, 2004) | Y | Y
prntvpt | prntvpt.dll (Microsoft, 2011) | Y | Y
python26 | Python interpreter 2.6.2 (Python Software Foundaton, 2009) | Y | Y
python27 | Python interpreter 2.7.16 (Python Software Foundaton, 2019) | Y | Y
qasf | qasf.dll (Microsoft, 2011) | Y | Y
qcap | qcap.dll (Microsoft, 2011) | Y | Y
qdvd | qdvd.dll (Microsoft, 2011) | Y | Y
qedit | qedit.dll (Microsoft, 2011) | Y | Y
quartz_feb2010 | quartz.dll (February 2010) (Microsoft, 2010) | Y | Y
quartz | quartz.dll (Microsoft, 2011) | Y | Y
quicktime72 | Apple QuickTime 7.2 (Apple, 2010) | Y | Y
quicktime76 | Apple QuickTime 7.6 (Apple, 2010) | Y | Y
riched20 | MS RichEdit Control 2.0 (Microsoft, 2004) | Y | Y
riched30 | MS RichEdit Control 3.0 (Microsoft, 2001) | Y | Y
richtx32 | MS Rich TextBox Control 6.0 (Microsoft, 2012) | Y | Y
sapi | MS Speech API (Microsoft, 2011) | Y | Y
sdl | Simple DirectMedia Layer (Sam Lantinga, 2012) | Y | Y
secur32 | MS Security Support Provider Interface (Microsoft, 2011) | Y | Y
setupapi | MS Setup API (Microsoft, 2004) | Y | Y
shockwave | Shockwave (Adobe, 2018) | Y | Y
speechsdk | MS Speech SDK 5.1 (Microsoft, 2009) | Y | Y
tabctl32 | Microsoft Tabbed Dialog Control 6.0 (tabctl32.ocx) (Microsoft, 2012) | Y | Y
updspapi | Windows Update Service API (Microsoft, 2004) | Y | Y
urlmon | MS urlmon (Microsoft, 2011) | Y | Y
usp10 | Uniscribe (Microsoft, 2011) | Y | Y
vb2run | MS Visual Basic 2 runtime (Microsoft, 1993) | Y | Y
vb3run | MS Visual Basic 3 runtime (Microsoft, 1998) | Y | Y
vb4run | MS Visual Basic 4 runtime (Microsoft, 1998) | Y | Y
vb5run | MS Visual Basic 5 runtime (Microsoft, 2001) | Y | Y
vb6run | MS Visual Basic 6 runtime sp6 (Microsoft, 2004) | Y | Y
vcrun2003 | Visual C++ 2003 libraries (Microsoft, 2003) | Y | Y
vcrun2005 | Visual C++ 2005 libraries (Microsoft, 2011) | Y | Y
vcrun2008 | Visual C++ 2008 libraries (Microsoft, 2011) | Y | Y
vcrun2010 | Visual C++ 2010 libraries (Microsoft, 2010) | Y | Y
vcrun2012 | Visual C++ 2012 libraries (Microsoft, 2012) | Y | Y
vcrun2013 | Visual C++ 2013 libraries (Microsoft, 2013) | Y | Y
vcrun2015 | Visual C++ 2015 libraries (Microsoft, 2015) | Y | Y
vcrun2017 | Visual C++ 2017 libraries (Microsoft, 2017) | Y | Y
vcrun2019 | Visual C++ 2015-2019 libraries (Microsoft, 2019) | Y | Y
vcrun6sp6 | Visual C++ 6 SP6 libraries (Microsoft, 2004) | Y | Y
vcrun6 | Visual C++ 6 SP4 libraries (Microsoft, 2000) | Y | Y
vjrun20 | MS Visual J# 2.0 SE libraries (requires dotnet20) (Microsoft, 2007) | Y | Y
vulkanrt121412 | Vulkan Runtime 1.2.141.2 (LunarG, 2020) | Y | Y
vulkanrt | Vulkan Runtime (latest) (LunarG, 2020) | Y | Y
webio | MS Windows Web I/O (Microsoft, 2011) | Y | Y
windowscodecs | MS Windows Imaging Component (Microsoft, 2006) | Y | Y
winhttp | MS Windows HTTP Services (Microsoft, 2005) | Y | Y
wininet | MS Windows Internet API (Microsoft, 2011) | Y | Y
wininet_win2k | MS Windows Internet API (Microsoft, 2008) | Y | Y
wmi | Windows Management Instrumentation (aka WBEM) Core 1.5 (Microsoft, 2000) | Y | N
wmp10 | Windows Media Player 10 (Microsoft, 2006) | Y | Y
wmp11 | Windows Media Player 11 (Microsoft, 2007) | Y | Y
wmp9 | Windows Media Player 9 (Microsoft, 2003) | Y | Y
wmv9vcm | MS Windows Media Video 9 Video Compression Manager (Microsoft, 2013) | Y | Y
wsh57 | MS Windows Script Host 5.7 (Microsoft, 2007) | Y | Y
xact | MS XACT Engine (32-bit only) (Microsoft, 2010) | Y | Y
xact_x64 | MS XACT Engine (64-bit only) (Microsoft, 2010) | Y | Y
xinput | Microsoft XInput (Xbox controller support) (Microsoft, 2010) | Y | Y
xmllite | MS xmllite dll (Microsoft, 2011) | Y | Y
xna31 | MS XNA Framework Redistributable 3.1 (Microsoft, 2009) | Y | Y
xna40 | MS XNA Framework Redistributable 4.0 (Microsoft, 2010) | Y | Y
xvid | Xvid Video Codec (xvid.org, 2009) | Y | Y

* Library

Game name   | Description of game and details | win32 | win64
----------- | ------------------------------- | ----- | -----
acreedbro | Assassin's Creed Brotherhood (Ubisoft, 2011) | Y | Y
algodoo_demo | Algodoo Demo (Algoryx, 2009) [downloadable] | Y | Y
alienswarm_steam | Alien Swarm (Steam) (Valve, 2010) [downloadable] | Y | Y
amnesia_tdd_demo | Amnesia: The Dark Descent Demo (Frictional Games, 2010) | Y | Y
aoe3_demo | Age of Empires III Trial (Microsoft, 2005) [downloadable] | Y | Y
avatar_demo | James Camerons Avatar: The Game Demo (Ubisoft, 2009) | Y | Y 
bfbc2 | Battlefield Bad Company 2 (EA, 2010) | Y | Y 
bioshock2_steam | Bioshock 2 (Steam) (2k, 2010) [downloadable] | Y | Y
bioshock2 | Bioshock 2 (2K Games, 2010) | Y | Y 
bioshock_demo | Bioshock Demo (2K Games, 2007) [downloadable] | Y | Y
blobby_volley | Blobby Volley (Daniel Skoraszewsky, 2000) | Y | Y 
borderlands_steam | Borderlands (Steam, non-free) (2K Games, 2009) [downloadable] | Y | Y
bttf101 | Back to the Future Episode 1 (Telltale, 2011) | Y | Y 
cim_demo | Cities In Motion Demo (Paradox Interactive, 2010) | Y | Y 
civ4_demo | Civilization IV Demo (Firaxis Games, 2005) | Y | Y 
civ5_demo_steam | Civilization V Demo (Steam) (2K Games, 2010) [downloadable] | Y | Y
cnc3_demo | Command & Conquer 3 Demo (EA, 2007) [downloadable] | Y | Y
cnc_redalert3_demo | Command & Conquer Red Alert 3 Demo (EA, 2008) | Y | Y 
cod1 | Call of Duty (Activision, 2003) | Y | Y 
cod4mw_demo | Call of Duty 4: Modern Warfare (Activision, 2007) | Y | Y 
cod5_waw | Call of Duty 5: World at War (Activision, 2008) | Y | Y 
cod_demo | Call of Duty demo (Activision, 2003) | Y | Y 
crayonphysics_demo | Crayon Physics Deluxe demo (Kloonigames, 2011) [downloadable] | Y | Y
crysis2 | Crysis 2 (EA, 2011) | Y | Y 
csi6_demo | CSI: Fatal Conspiracy Demo (Ubisoft, 2010) | Y | Y 
darknesswithin2_demo | Darkness Within 2 Demo (Zoetrope Interactive, 2010) | Y | Y 
darkspore | Darkspore (EA, 2011) | Y | Y 
dcuo | DC Universe Online (EA, 2011) | Y | Y 
deadspace2 | Dead Space 2 (EA, 2011) | Y | Y 
deadspace | Dead Space (EA, 2008) | Y | Y 
demolition_company_demo | Demolition Company demo (Giants Software, 2010) | Y | Y 
deusex2_demo | Deus Ex 2 / Deus Ex: Invisible War Demo (Eidos, 2003) | Y | Y 
diablo2 | Diablo II (Blizzard, 2000) | Y | Y 
digitanks_demo | Digitanks Demo (Lunar Workshop, 2011) [downloadable] | Y | Y
dirt2_demo | Dirt 2 Demo (Codemasters, 2009) | Y | Y 
dragonage2_demo | Dragon Age II demo (EA/Bioware, 2011) [downloadable] | Y | Y
dragonage_ue | Dragon Age: Origins - Ultimate Edition (Bioware / EA, 2010) | Y | Y 
dragonage | Dragon Age: Origins (Bioware / EA, 2009) | Y | Y 
eve | EVE Online Tyrannis (CCP Games, 2017) [downloadable] | Y | Y
fable_tlc | Fable: The Lost Chapters (Microsoft, 2005) | Y | Y 
fifa11_demo | FIFA 11 Demo (EA Sports, 2010) [downloadable] | Y | Y
gta_vc | Grand Theft Auto: Vice City (Rockstar, 2003) | Y | Y 
hon | Heroes of Newerth (S2 Games, 2018) [downloadable] | Y | Y
hordesoforcs2_demo | Hordes of Orcs 2 Demo (Freeverse, 2010) | Y | Y 
kotor1 | Star Wars: Knights of the Old Republic (LucasArts, 2003) | Y | Y 
lemonysnicket | Lemony Snicket: A Series of Unfortunate Events (Activision, 2004) | Y | Y 
lhp_demo | LEGO Harry Potter Demo [Years 1-4] (Travellers Tales / WB, 2010) | Y | Y 
losthorizon_demo | Lost Horizon Demo (Deep Silver, 2010) | Y | Y 
lswcs | Lego Star Wars Complete Saga (Lucasarts, 2009) | Y | Y 
luxor_ar | Luxor Amun Rising (MumboJumbo, 2006) | Y | Y 
masseffect2_demo | Mass Effect 2 (BioWare, 2010) [downloadable] | Y | Y
masseffect2 | Mass Effect 2 (DRM broken on Wine) (BioWare, 2010) | Y | Y 
maxmagicmarker_demo | Max & the Magic Marker Demo (Press Play, 2010) [downloadable] | Y | Y
mdk | MDK (3dfx) (Playmates International, 1997) | Y | Y 
menofwar | Men of War (Aspyr Media, 2009) | Y | Y 
mfsx_demo | Microsoft Flight Simulator X Demo (Microsoft, 2006) [downloadable] | Y | Y
mfsxde | Microsoft Flight Simulator X: Deluxe Edition (Microsoft, 2006) | Y | Y 
myth2_demo | Myth II demo 1.8.0 (Project Magma, 2011) [downloadable] | Y | Y
nfsshift_demo | Need for Speed: SHIFT Demo (EA, 2009) [downloadable] | Y | Y
oblivion | Elder Scrolls: Oblivion (Bethesda Game Studios, 2006) | Y | Y 
penpenxmas | Pen-Pen Xmas Olympics (Army of Trolls / Black Cat, 2007) [downloadable] | Y | Y
popfs | Prince of Persia: The Forgotten Sands (Ubisoft, 2010) | Y | Y 
rct3deluxe | RollerCoaster Tycoon 3 Deluxe (DRM broken on Wine) (Atari, 2004) | Y | Y 
riseofnations_demo | Rise of Nations Trial (Microsoft, 2003) | Y | Y 
ruse_demo_steam | Ruse Demo (Steam) (Ubisoft, 2010) [downloadable] | Y | Y
sammax301_demo | Sam & Max 301: The Penal Zone (Telltale Games, 2010) | Y | Y 
sammax304_demo | Sam & Max 304: Beyond the Alley of the Dolls (Telltale Games, 2010) | Y | Y 
secondlife | Second Life Viewer (Linden Labs, 2003-2011) [downloadable] | Y | Y
sims3_gen | The Sims 3: Generations (DRM broken on Wine) (EA, 2011) | Y | Y 
sims3 | The Sims 3 (DRM broken on Wine) (EA, 2009) | Y | Y 
simsmed | The Sims Medieval (DRM broken on Wine) (EA, 2011) | Y | Y 
singularity | Singularity (Activision, 2010) | Y | Y 
splitsecond | Split Second (Disney, 2010) | Y | Y 
spore_cc_demo | Spore Creature Creator trial (EA, 2008) [downloadable] | Y | Y
spore | Spore (EA, 2008) | Y | Y 
starcraft2_demo | Starcraft II Demo (Blizzard, 2010) | Y | Y 
supermeatboy_steam | Super Meat Boy (Steam, non-free) (Independent, 2010) [downloadable] | Y | Y
theundergarden_demo | The UnderGarden Demo (Atari, 2010) | Y | Y 
tmnationsforever | TrackMania Nations Forever (Nadeo, 2009) [downloadable] | Y | Y
torchlight | Torchlight - boxed version (Runic Games, 2009) | Y | Y 
trainztcc_2004 | Trainz: The Complete Collection: TRS2004 (Paradox Interactive, 2008) | Y | Y 
trine_demo_steam | Trine Demo (Steam) (Frozenbyte, 2009) [downloadable] | Y | Y
trine_steam | Trine (Steam) (Frozenbyte, 2009) [downloadable] | Y | Y
tropico3_demo | Tropico 3 Demo (Kalypso Media GmbH, 2009) | Y | Y 
twfc | Transformers: War for Cybertron (Activision, 2010) | Y | Y 
typingofthedead_demo | Typing of the Dead Demo (Sega, 1999) | Y | Y
ut3 | Unreal Tournament 3 (Midway Games, 2007) | Y | Y 
wog | World of Goo Demo (2D Boy, 2008) [downloadable] | Y | Y
wormsreloaded_demo_steam | Worms Reloaded Demo (Steam) (Team17, 2010) [downloadable] | Y | Y

* Settings

Settings details | Settings Description
---------------- | -------------------------------
alldlls=builtin | Override most common DLLs to builtin 
alldlls=default | Remove all DLL overrides 
autostart_winedbg=disabled Prevent winedbg from launching when an unhandled exception occurs 
autostart_winedbg=enabled Automatically launch winedbg when an unhandled exception occurs (default) 
bad | Fake verb that always returns false 
cfc=disabled | Disable CheckFloatConstants (default) 
cfc=enabled | Enable CheckFloatConstants 
csmt=force | Enable and force serialisation of OpenGL or Vulkan commands between multiple command streams in the same application 
csmt=off | Disable Command Stream Multithreading 
csmt=on | Enable Command Stream Multithreading (default) 
fontfix | Check for broken fonts 
fontsmooth=bgr | Enable subpixel font smoothing for BGR LCDs 
fontsmooth=disable | Disable font smoothing 
fontsmooth=gray | Enable subpixel font smoothing 
fontsmooth=rgb | Enable subpixel font smoothing for RGB LCDs 
forcemono | Force using Mono instead of .NET (for debugging) 
good | Fake verb that always returns true 
grabfullscreen=n | Disable cursor clipping for full-screen windows (default) 
grabfullscreen=y | Force cursor clipping for full-screen windows (needed by some games) 
gsm=0 | Set MaxShaderModelGS to 0 
gsm=1 | Set MaxShaderModelGS to 1 
gsm=2 | Set MaxShaderModelGS to 2 
gsm=3 | Set MaxShaderModelGS to 3 
heapcheck | Enable heap checking with GlobalFlag 
hidewineexports=disable | Disable hiding Wine exports from applications (wine-staging) 
hidewineexports=enable | Enable hiding Wine exports from applications (wine-staging) 
hosts | Add empty C:\windows\system32\drivers\etc\{hosts,services} files 
isolate_home | Remove wineprefix links to /home/jflesher 
macdriver=mac | Enable the Mac native Quartz driver (default) 
macdriver=x11 | Disable the Mac native Quartz driver, use X11 instead 
mackeyremap=both | Enable mapping opt->alt and cmd->ctrl keys for the Mac native driver 
mackeyremap=left | Enable mapping of left opt->alt and cmd->ctrl keys for the Mac native driver 
mackeyremap=none | Do not remap keys for the Mac native driver (default) 
mimeassoc=off | Disable exporting MIME-type file associations to the native desktop 
mimeassoc=on | Enable exporting MIME-type file associations to the native desktop (default) 
mwo=disable | Set DirectInput MouseWarpOverride to disable 
mwo=enabled | Set DirectInput MouseWarpOverride to enabled (default) 
mwo=force | Set DirectInput MouseWarpOverride to force (needed by some games) 
native_mdac | Override odbc32, odbccp32 and oledb32 
native_oleaut32 | Override oleaut32 
nocrashdialog | Disable crash dialog 
npm=repack | Set NonPower2Mode to repack 
nt351 | Set Windows version to Windows NT 3.51 
nt40 | Set Windows version to Windows NT 4.0 
orm=backbuffer | Set OffscreenRenderingMode=backbuffer 
orm=fbo | Set OffscreenRenderingMode=fbo (default) 
psm=0 | Set MaxShaderModelPS to 0 
psm=1 | Set MaxShaderModelPS to 1 
psm=2 | Set MaxShaderModelPS to 2 
psm=3 | Set MaxShaderModelPS to 3 
remove_mono | Remove builtin wine-mono 
renderer=gdi | Set renderer to gdi 
renderer=gl | Set renderer to gl 
renderer=no3d | Set renderer to no3d 
renderer=vulkan | Set renderer to vulkan 
rtlm=auto | Set RenderTargetLockMode to auto (default) 
rtlm=disabled | Set RenderTargetLockMode to disabled 
rtlm=readdraw | Set RenderTargetLockMode to readdraw 
rtlm=readtex | Set RenderTargetLockMode to readtex 
rtlm=texdraw | Set RenderTargetLockMode to texdraw 
rtlm=textex | Set RenderTargetLockMode to textex 
sandbox | Sandbox the wineprefix - remove links to /home/jflesher 
shader_backend=arb | Set shader_backend to arb 
shader_backend=glsl | Set shader_backend to glsl 
shader_backend=none | Set shader_backend to none 
sound=alsa | Set sound driver to ALSA 
sound=coreaudio | Set sound driver to Mac CoreAudio 
sound=disabled | Set sound driver to disabled 
sound=oss | Set sound driver to OSS 
sound=pulse | Set sound driver to PulseAudio 
ssm=disabled | Disable Struct Shader Math (default) 
ssm=enabled | Enable Struct Shader Math 
usetakefocus=n | Disable UseTakeFocus (default) 
usetakefocus=y | Enable UseTakeFocus 
vd=1024x768 | Enable virtual desktop, set size to 1024x768 
vd=1280x1024 | Enable virtual desktop, set size to 1280x1024 
vd=1440x900 | Enable virtual desktop, set size to 1440x900 
vd=640x480 | Enable virtual desktop, set size to 640x480 
vd=800x600 | Enable virtual desktop, set size to 800x600 
vd=off | Disable virtual desktop 
videomemorysize=1024 | Tell Wine your video card has 1024MB RAM 
videomemorysize=2048 | Tell Wine your video card has 2048MB RAM 
videomemorysize=512 | Tell Wine your video card has 512MB RAM 
videomemorysize=default | Let Wine detect amount of video card memory 
vista | Set Windows version to Windows Vista 
vsm=0 | Set MaxShaderModelVS to 0 
vsm=1 | Set MaxShaderModelVS to 1 
vsm=2 | Set MaxShaderModelVS to 2 
vsm=3 | Set MaxShaderModelVS to 3 
win10 | Set Windows version to Windows 10 
win20 | Set Windows version to Windows 2.0 
win2k3 | Set Windows version to Windows 2003 
win2k8r2 | Set Windows version to Windows 2008 R2 
win2k8 | Set Windows version to Windows 2008 
win2k | Set Windows version to Windows 2000 
win30 | Set Windows version to Windows 3.0 
win31 | Set Windows version to Windows 3.1 
win7 | Set Windows version to Windows 7 
win81 | Set Windows version to Windows 8.1 
win8 | Set Windows version to Windows 8 
win95 | Set Windows version to Windows 95 
win98 | Set Windows version to Windows 98 
windowmanagerdecorated=n Prevent the window manager from decorating windows 
windowmanagerdecorated=y Allow the window manager to decorate windows (default) 
windowmanagermanaged=n | Prevent the window manager from controlling windows 
windowmanagermanaged=y | Allow the window manager to control windows (default) 
winme | Set Windows version to Windows ME 
winver= | Set Windows version to default (win7) 
winxp | Set Windows version to Windows XP 

# Scripts x64
```bash
mkdir -p ~/.wine; mkdir -p ~/win32; mkdir -p ~/win64; mkdir -p ~/.wine-bak; mkdir -p ~/win32-bak; mkdir -p ~/win64-bak; rm -Rf ~/.wine-bak; rm -Rf ~/win32-bak; rm -Rf ~/win64-bak; mv ~/.wine ~/.wine-bak; mv ~/win32 ~/win32-bak; mv ~/win64 ~/win64-bak;
WINEARCH=win64 WINEPREFIX=~/win64 wineboot --init 
WINEARCH=win64 WINEPREFIX=~/win64 winetricks vd=1920x1080 -q vcrun2008 vcrun2010 vcrun2019 gdiplus gdiplus_winxp corefonts dotnet40 dbghelp vcrun6 riched20 msxml6 python26 python27 native_oleaut32 galliumnine shockwave ffdshow icodecs quartz dirac amstream qasf qcap qdvd qedit directshow faudio
WINEARCH=win64 WINEPREFIX=~/win64 winetricks vd=1920x1080 -q allfonts fontfix
```

# The End