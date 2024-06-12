# Installing Git on WSL2

Our goal is to have our source code deployed within the WSL2 virtual environment, and not on our host file system.  Installing Git on WSL2 will give us the tools we need within the WSL2 terminal. Additionally with GUI Apps support, we can also use GitKraken from within WSL2.

## Installing Git

Install Git from your WSL2 terminal, as per distro. The following instructions are for Ubuntu 22.04

1. Update

    `sudo apt update`

2. Install

    `sudo apt install git`

3. Verify

    `git --version`

When working with Git we want to keep the repositories in the linux file system, such as **/home/<user>**.  Don't checkout or work with files in a windows mount, such as **/mnt/c/Users/<user>**.

------------------

## Installing GitKraken

### Enable GUI Apps for WSL2

To insall GitKraken on your distro you will need to enable GUI Apps for WSL2.  This is included in the latest version of WSL2, if you already have WSL2 installed you can updated with the following commands from an elevated command prompt.

1. Enter the WSL update command

    `wsl --update`

2. Restart WSL2 for the update to take effect. You can restart WSL by running the shutdown command. You must wait until the subsystem running your Linux distribution completely stops running and restarts for configuration setting updates to appear. This typically takes about *8 seconds* after closing ALL instances of the distribution shell. 

    `wsl --shutdown`

### Installing GitKraken

Once you have GUI support for WSL2 install GitKraken from your WSL2 terminal, as per distro. The following instructions are for Ubuntu 22.04

1. Download GitKraken debian package from https://www.gitkraken.com/download

    `wget -c https://release.gitkraken.com/linux/gitkraken-amd64.deb`

12. Update

    `sudo apt update`

3. Install

    `sudo apt install ./gitkraken-amd64.deb`

4. Launch GitKraken

    `gitkraken`

When working with Git we want to keep the repositories in the linux file system, such as **/home/<user>**.  Don't checkout or work with files in a windows mount, such as **/mnt/c/Users/<user>**.  Check that the GitKraken GUI is accessing the Linux filesystem.
