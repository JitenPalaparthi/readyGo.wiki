## Installing

- At present readyGo does not support any package manager for installation.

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
2. Download the latest source code from [readyGo source code](https://github.com/JitenPalaparthi/readyGo) .
 - ``` git clone https://github.com/JitenPalaparthi/readyGo.git ```
 - Make sure go is installed in your machine.
 - Go to the download directory 
 - ``` go build -o readyGo main.go ```
 - readyGo binary will be generated.
 - ``` ./readyGo version ```
 - It returns readyGo v0.0.3

