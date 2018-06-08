## Case n°1: No computer, including Recalbox, is visible from Windows network

If you don't see any computer in Windows 10 network, it's because by default network discover is disabled and network configuration is set on "public".

You must go to network settings and set your network on "private".

## Case n°2: Recalbox is not accessible since Windows 10 update n°1709

Since this update, you can see Recalbox in your network, but you can't access it anymore.

Official explanation: https://tech.nicolonsky.ch/windows-10-1709-cannot-access-smb2-share-guest-access/ or https://support.microsoft.com/fr-fr/help/4046019/guest-access-smb2-disabled-by-default-in-windows-10-server-2016

Quick fix: Download and apply [this patch](https://mega.nz/#!rUA3xDgI!a14w9TqQWinLriLANpk7BF_WkoNg8mw6fHloyPEZMPg)

The patch will turn the guest security off in Windows to allow Recalbox access back.