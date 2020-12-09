## Installing

- At present readyGo does not support any package manager for installation, yet there are few ways to do that.

- Any versions other than 64 bit of Linux,Windows and Mac , should be compiled from the source.

- readyGo binaries are given as .deb,.rpm and .apk package formats for different Linux OS types.

#### - For deb/rpm:

- Download the .deb or .rpm from the [releases page](https://github.com/JitenPalaparthi/readyGo/releases/) and install with ``` dpkg -i ``` and ``` rpm -i ``` respectively.

- For Linux & Mac [download from releases page](https://github.com/JitenPalaparthi/readyGo/releases/) (respective versions)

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

   # it returns readyGo  vX.X.X
   ```
- For Windows  [download from releases page](https://github.com/JitenPalaparthi/readyGo/releases/) (respective versions)
 
   ``` 
   # Download windows compatible version

   # Extract the file, rename it to readyGo.exe

   # Add it to path environment

   readyGo.exe version

   # it returns readyGo  vX.X.X
   ```
 
### - Compiling from source

   If you just want to build from source for whatever reason, may be you want the binary for arm processor etc, follow these steps:

   #### Clone:

   ``` 
   git clone https://github.com/JitenPalaparthi/readyGo.git 

   cd readyGo
   ```

   #### Get the dependencies:

   ```
   go get ./...
   ```
   #### Build:

   ```
   go build -o readyGo .
   ```
   #### Verify it:

   ```
   ./readyGo --version
   ```