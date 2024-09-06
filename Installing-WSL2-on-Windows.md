Installing Ubuntu using Windows Subsystem for Linux:

**Note:** Do not try to piggyback on docker-desktop, install a new wsl2 distribution.


## Enabling required optional features

1. Lauch Powershell and run the following commands.
2. Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux.
3. Enable-WindowsOptionalFeature -Online -FeatureName VirtualMachinePlatform.

## Install Windows Subsystem for Linux

1. Open the Windows 10 Start menu and search for "Turn Windows features on or off."
2. Select "Turn Windows features on or off" from the search results.
3. Scroll down to "Windows Subsystem for Linux" in the list of features and check the box next to it.
4. Click "OK" and wait for Windows to install the necessary files. You may be prompted to restart your computer.

## Install Ubuntu

1. Search for "Ubuntu" in the Microsoft Store and select "Ubuntu" from the search results.
2. Click the "Get" button to download and install Ubuntu on your computer. This step requires administrator access.
3. Once Ubuntu is installed, open the Start menu and search for "Ubuntu" to launch it.
4. The first time you launch Ubuntu, you will be prompted to create a new username and password. Record the credentials in your vault as you won't be able to use privileged commands without.

## Verify installation is correct

To Check Ubuntu has been installed correctly launch a command prompt and run the following command:

`wsl --list -v`

You should see an entry for your chosen distribution. Ensure that your entry is listed as version 2. If you see version 1, it is likely that the VirtualMachinePlatform feature has not been enabled.


## Fix DNS

You may find that you can not access remote services from within wsl2. This can be fixed by adding a DNS record to **/etc/resolv.conf**, see step 2.

By default WSL2 generates /etc/resolv.conf, removing any entries you may have created.  You can disable this option adding the following to **/etc/wsl.conf** in your wsl2 distribution.  Create **/etc/wsl.conf** if it doesn't already exist. After making the change to /etc/wsl.conf, you _should_ not be required to fix /etc/resolv.conf each time wsl2 starts. Unfortunately, I've found my mileage varies, so I keeo the 2nd command to handy.

1. Edit **/etc/wsl.conf** to disable generate resolv.conf, create this file if it's not present
```
[network]
generateResolvConf=false
```

2. Add google DNS to **/etc/resolv.conf**
```
echo "nameserver 8.8.8.8" | sudo tee /etc/resolv.conf > /dev/null
```