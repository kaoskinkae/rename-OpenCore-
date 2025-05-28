# How to rename OpenCore on startup without changing the hard drive name

The method of pondering assigning a name to the hard drives where we have our system installed without having to rename our hard drive, is a simple method that allows us to put the name of the mounted system "macOS Sequoia or macOS Sequoia beta"

The method described has been documented by InsaleyMac and in order to use it we must do it in an administrator user for each hard drive where we have our Mac system.

First part we need to know UUDI of the hard drive where we have assigned the place where we are going to create the hidden file ".disk_label.contentDetails" with the name macOS Sequoia or the one we have in our system

## diskutil info / | grep "APFS Volume Group"

Once we get the UUID value, we will copy it and add it to the CD to be able to enter the mentioned directory.

## cd /System/Volumes/Preboot/YOUR-UUID/System/Library/CoreServices/ 

Then, depending on the system mounted, we must change the name, be careful to change it from "" since if the name is changed, the model can be changed from ""

## sudo bless --folder . --label "macOS Sequoia"  

It will ask us for the administrator password to be able to apply the terminal command

## printf "macOS Sequoia" | sudo tee .disk_label.contentDetails; echo

With this command the name we have given or assigned appears

## sudo chgrp wheel .disk*

With this last command we will finish and we will be able to restart the system and if everything was done correctly we will have assigned the new name of our boot in opecore

The place where this hidden file is located and we can see it with some program or some terminal command

## Preboot/YOUR-ID/System/Library/CoreServices

.disk_label.contentDetails

I hope that this topic in some cases can help us rename the OpenCore boot to our liking.





