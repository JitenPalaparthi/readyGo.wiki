## Installing

- At preset readyGo does not support any package manager for installation.

- There are two ways to install readyGo

1. Download the latest release from the release page.
   ### [releases](https://github.com/JitenPalaparthi/readyGo/releases/)

- How to in Linux and in Mac

   ```
   # make sure the version and OS and its type 

   sudo gzip -d readyGo_v0.0.3_linux_amd64.gz

   mv readyGo_v0.0.3_linux_amd64 readyGo

   sudp mv readyGo /usr/local/bin

   cd /usr/local/bin

   sudo chown 777 readyGo

   # go to home directory 

   cd ~

   readyGo version 

   # it returns readyGo  v0.0.3
   ```