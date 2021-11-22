Welcome to the B365M-DS3H-Hackintosh wiki!


# Table of contents
1. [Requirements](#Requirements)
2. [Create macOS Catalina Installer](#paragraph)
    1. [Format USB Flash Drive](#subparagraph1)
    2. [Flash macOS Catalina installer to USB Flash Drive](#subparagraph2)
    3. [Mount EFI Partition](#subparagraph3)
3. [Configure BIOS and Boot using USB Flash Drive](#paragraph2)
    1. [Configure BIOS](#subparagraph1)
    2. [Boot into Clover Boot Loader](#subparagraph2)


# Requirements
- Intel integrated graphics or an AMD graphics card
- Compatible Bluetooth/WIFI Card or Ethernet
- Real Mac computer 
- 16GB flash drive or higher
- A partition or HDD/SSD to install macOS on

# Create macOS Catalina Installer <a name="paragraph"></a>
Download [macOS Catalina Installer](https://apps.apple.com/sg/app/macos-catalina/id1466841314?mt=12#) from the Mac App Store
## Format USB Flash Drive <a name="subparagraph1"></a>
1. Insert a USB Flash Drive
2. Open Disk Utility
3. Select the Flash Drive on the left column
4. Click Erase
5. Set the following settings:  
  Name: Hackintosh USB
  Format: Mac OS Extended (Journaled)  
  Scheme: GUID Partition Map  
6. Click Erase
7. Click Done upon finish
## Flash macOS Catalina installer to USB Flash Drive <a name="subparagraph2"></a>
Make sure the macOS Catalina installer is in the Applications folder. Open up terminal and type in the following. 
```
sudo /Applications/Install\ macOS\ Catalina.app/Contents/Resources/createinstallmedia --volume /Volumes/Hackintosher /Applications/Install\ macOS\ Catalina.app --nointeraction
```
## Mount EFI Partition <a name="subparagraph3"></a>
Download the [EFI](https://github.com/Goldstriker208/B365M-DS3H-Hackintosh.git)
1. Download Clover [Configurator](https://mackie100projects.altervista.org/download-clover-configurator/)
2. Open Clover Configurator
3. Select Mount EFI under TOOLS
4. Click Mount Partition for Install macOS….
5. Click Open Partition and drag the EFI folder into there

# Configure BIOS and Boot using USB Flash Drive <a name="paragraph2"></a>
You must change the BIOS settings or else macOS will not boot. Restart your PC and repeatably press the F8 key to enter the BIOS. 

## Configure BIOS <a name="subparagraph1"></a>
```
    Save & Exit → Load Optimized Defaults
    M.I.T. → Advanced Memory Settings  Extreme Memory Profile(X.M.P.) : Profile1
    BIOS → Fast Boot : Disabled
    BIOS → LAN PXE Boot Option ROM : Disabled
    BIOS → Storage Boot Option Control : UEFI
    Peripherals → Trusted Computing → Security Device Support : Disabled
    Peripherals → Network Stack Configuration → Network Stack : Disabled
    Peripherals → USB Configuration → Legacy USB Support : Auto
    Peripherals → USB Configuration → XHCI Hand-off : Enabled
    Chipset → Vt-d : Disabled
    Chipset → Wake on LAN Enable : Disabled
    Chipset → IOAPIC 24-119 Entries : Enabled
```
## Boot into Clover Boot Loader <a name="subparagraph2"></a>
Insert your flash drive in USB 2.0 port in your PC. Save your BIOS settings and reset then repeatably press the F12 key to enter the Boot Menu then select your flash drive and it should start booting into the Clover Boot Loader. 

## Install macOS
Select the macOS installer in the clover boot loader. It should began to boot in the macOS's installer. 

1. Open Disk Utility
2. Select the hard drive on the left column (macOS will be installed on this drive)
3. Click Erase
4. Set the following settings:  
  Name: Hackintosh   
  Format: Apple File System (APFS)  
  Scheme: GUID Partition Map  
5. Click Erase
6. Click Done upon finish
7. Click on install macOS






