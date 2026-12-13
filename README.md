# How to Rename OpenCore Boot Entries Without Changing Your Drive Name

> **Original work and credits**
>
> The **[InsanelyMac community](https://www.insanelymac.com/forum/)** originally documented this labeling technique. **Acidanthera** maintains [OpenCore](https://github.com/acidanthera/OpenCorePkg).

[![focus · APFS](https://img.shields.io/badge/focus-APFS-166b72?style=flat)](https://github.com/kaoskinkae/rename-OpenCore-#readme)

This guide explains how to customize the name of your macOS installation in the OpenCore boot picker (for example, displaying *"macOS Sequoia"* or *"macOS Sequoia Beta"*) without actually renaming your physical hard drive or volume.

---

## Prerequisites
* You must be logged into an **Administrator** account on the macOS volume you want to rename.
* Repeat this process for each macOS installation/drive you wish to customize.

---

## Step-by-Step Instructions

### 1. Find your Volume Group UUID
Open the **Terminal** app and run the following command to get the UUID of your current startup disk:

```bash
diskutil info / | grep "APFS Volume Group"
```

Copy the **UUID** string shown in the output (it looks something like `XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX`).

### 2. Navigate to the Preboot CoreServices directory
Use the `cd` command to enter the Preboot folder using the UUID you just copied (replace `YOUR-UUID` with your actual UUID):

```bash
cd /System/Volumes/Preboot/YOUR-UUID/System/Library/CoreServices/
```

Run `pwd` and check the full path before continuing. Stop if the directory change failed or the UUID differs. Back up existing `.disk_label*` files outside Preboot so you can restore the previous label.

### 3. Set the custom boot label
Run the `bless` command with your desired label name inside the quotation marks. You will be prompted to enter your administrator password:

```bash
sudo bless --folder . --label "macOS Sequoia"
```

### 4. Create the `.disk_label.contentDetails` file
To ensure OpenCore reads and displays the custom name properly, write the exact same name into the hidden `.disk_label.contentDetails` file:

```bash
printf '%s' 'macOS Sequoia' | sudo tee .disk_label.contentDetails; echo
```

### 5. Fix file permissions
Update the group ownership of the newly created label files so the system can read them on boot:

```bash
sudo chgrp wheel .disk_label.contentDetails
```

### 6. Reboot
Restart your computer. Your custom name should now appear in the OpenCore boot menu!

---

## Troubleshooting & File Location

If you need to verify or manually inspect the generated file later, it is located at:
```text
/System/Volumes/Preboot/YOUR-UUID/System/Library/CoreServices/.disk_label.contentDetails
```
*(Note: Because the filename starts with a dot `.`, it is hidden by default in Finder. Press `Cmd + Shift + .` in Finder to toggle hidden files.)*

[![GitHub · kaoskinkae | YouTube · Hackintosh España — More than a club...](https://raw.githubusercontent.com/kaoskinkae/kaoskinkae/main/assets/signature.svg)](https://www.youtube.com/channel/UC9ZWGmlQehkUruNIhNRYwBw)
